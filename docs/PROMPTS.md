# Documentation des Prompts & Ingénierie IA — HelpDesk IA

Ce document recense et versionne les prompts, modèles, paramètres et schémas de sortie structurée utilisés dans les workflows n8n du projet **HelpDesk IA (Northwind Industries)**.

---

## 1. Choix du Modèle & Justification Architecturale

### Modèle retenu
* **Fournisseur :** Google Gemini API (Free Tier)
* **Modèle :** `models/gemini-flash-latest`
* **Justification :** Faible latence, support natif des sorties structurées via `Structured Output Parser` dans n8n, et compatibilité avec la contrainte 100 % sans SaaS payant du cahier des charges.

### LLM Déterministe (`Basic LLM Chain`) vs AI Agent
Dans ce projet, tous les appels IA actuellement implémentés (**W1** et **W2**) utilisent une **Basic LLM Chain** (`@n8n/n8n-nodes-langchain.chainLlm`) plutôt qu'un **AI Agent** :
1. **Déterminisme et prédictibilité :** Le triage (W1) et la rédaction de brouillon à partir d'articles déjà récupérés (W2) sont des transformations à entrée fixe et sortie contrainte par un JSON Schema.
2. **Absence de besoin d'appel dynamique d'outils :** La recherche dans Baserow (`Collaborators`, `Technicians`, `KnowledgeBase`) est exécutée en amont par des nœuds HTTP déterministes, ce qui évite les boucles imprévisibles d'un agent et limite le nombre d'appels API sur le quota gratuit Gemini.
3. **Coût & Latence :** Un appel unique par ticket est plus rapide et plus robuste face aux limites de requêtes (HTTP 429).

---

## 2. Gestion des Quotas & Erreurs API (429 / Timeout)

* **Retry avec backoff :** Chaque nœud LLM (`Classify-DemandWithAI`, `Generate Draft Reply`) et `Structured Output Parser` est configuré avec `retryOnFail: true`, `maxTries: 3` et `waitBetweenTries: 2000`.
* **Branche de repli explicite (`onError: continueErrorOutput`) :**
  * **W1 :** En cas d'échec de parsing, d'erreur API (ex. 429) ou de `confidence < 0.6`, le ticket bascule sur `Set-FallbackData` (catégorie `other`, priorité `P3`, tag `manual_review`) et journalise `ai_error` dans `AuditLog`.
  * **W2 :** En cas d'échec IA sur la génération du brouillon, le flux bascule sur `Create Fallback Draft`, génère un message d'attente manuel pour le technicien et journalise `ai_error` via `Sub_Log_Audit`.

---

## 3. Catalogue des Prompts Versionnés

### Prompt W1 — Triage & Classification de Ticket (`v1.0`)
* **Workflow :** `W1_Ticket_Intake_Triage` (`Classify-DemandWithAI`)
* **Paramètres :** `temperature = 0.1` (quasi-déterministe pour une classification stable)
* **Prompt :**
```text
Analyze and triage the following IT support ticket:

Subject: {{ $('Normalize-DemandData').item.json.subject }}
Description: {{ $('Normalize-DemandData').item.json.description }}
Declared Urgency: {{ $('Normalize-DemandData').item.json.declared_urgency }}

Rules:
- category must be one of: hardware, access, software, network, onboarding, other.
- priority: P1 (critical/blocking all production), P2 (major/impact on work), P3 (normal/minor), P4 (request/info).
- confidence: a float between 0.0 and 1.0. If ambiguous or incomplete, set < 0.6 and needs_human_review to true.
- summary: factual summary strictly under 280 characters.
- required_skill: matching technical skill (e.g. network, access, hardware, software).
```

* **JSON Schema (`Structured Output Parser`) :**
```json
{
  "type": "object",
  "properties": {
    "category": {
      "type": "string",
      "enum": ["hardware", "access", "software", "network", "onboarding", "other"]
    },
    "priority": {
      "type": "string",
      "enum": ["P1", "P2", "P3", "P4"]
    },
    "confidence": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0
    },
    "summary": {
      "type": "string",
      "maxLength": 280
    },
    "required_skill": {
      "type": "string"
    },
    "needs_human_review": {
      "type": "boolean"
    }
  },
  "required": ["category", "priority", "confidence", "summary", "required_skill", "needs_human_review"],
  "additionalProperties": false
}
```

---

### Prompt W2 — Rédaction Assistée avec Grounding Strict (`v1.0`)
* **Workflow :** `W2_Assisted_Reply_Validation` (`Generate Draft Reply`)
* **Paramètres :** `temperature = 0.2` (légère souplesse rédactionnelle tout en restant fidèle aux sources)
* **Prompt :**
```text
Tu es un assistant de support IT interne pour Northwind Industries.

RÈGLE CRITIQUE DE GROUNDING :
- Tu dois rédiger un brouillon de réponse en français en t'appuyant EXCLUSIVEMENT sur les articles de la base de connaissances ci-dessous.
- Il est STRICTEMENT INTERDIT d'inventer des procédures, des URLs, des numéros, des délais ou des informations absentes des articles fournis.
- Dans `cited_articles`, indique obligatoirement le titre exact et l'ID de chaque article utilisé (ex: "Procédure de connexion au VPN Cisco AnyConnect (ID #3)") — ne mets jamais simplement "Article 1".
- Si les articles fournis ne permettent pas de répondre à la demande (ou si la base indique AUCUN_ARTICLE_TROUVE), mets `has_sufficient_info` à `false`, `confidence` < 0.5, et rédige une réponse polie indiquant qu'un technicien analyse la demande manuellement.

Demande du collaborateur :
- Collaborateur : {{ $('Start When Ticket Created').item.json.collaborator_name }}
- Référence : {{ $('Start When Ticket Created').item.json.reference }}
- Catégorie : {{ $('Start When Ticket Created').item.json.category }}
- Sujet : {{ $('Start When Ticket Created').item.json.subject }}
- Description : {{ $('Start When Ticket Created').item.json.description }}

Articles de la KnowledgeBase :
{{ $json.kb_context }}
```

* **JSON Schema (`Structured Output Parser`) :**
```json
{
  "type": "object",
  "properties": {
    "draft_reply": {
      "type": "string",
      "minLength": 20
    },
    "cited_articles": {
      "type": "array",
      "items": { "type": "string" }
    },
    "has_sufficient_info": {
      "type": "boolean"
    },
    "confidence": {
      "type": "number",
      "minimum": 0.0,
      "maximum": 1.0
    }
  },
  "required": ["draft_reply", "cited_articles", "has_sufficient_info", "confidence"],
  "additionalProperties": false
}
```

---

### Prompt W4 — Synthèse Hebdomadaire DSI (`v1.0`)
* **Workflow :** `W4_Weekly_Report` (`Generate-WeeklyReportAI`)
* **Paramètres :** `temperature = 0.3` (synthèse structurée fidèle aux métriques agrégées)
* **Prompt :**
```text
Tu es le responsable du reporting IT de Northwind Industries.

Rédige un rapport hebdomadaire clair, factuel et structuré en français pour la DSI à partir des statistiques agrégées des 7 derniers jours.
Ne invente aucun chiffre : appuie-toi exclusivement sur les données fournies.

Période : {{ $json.period_label }}
Total tickets : {{ $json.total_tickets }}
Métriques agrégées (JSON) : {{ $json.kpi_summary }}
```

* **JSON Schema (`Structured Output Parser`) :**
```json
{
  "type": "object",
  "properties": {
    "executive_summary": { "type": "string", "minLength": 20 },
    "highlights": { "type": "array", "items": { "type": "string" } },
    "sla_and_risks": { "type": "string" },
    "recommendations": { "type": "array", "items": { "type": "string" } }
  },
  "required": ["executive_summary", "highlights", "sla_and_risks", "recommendations"],
  "additionalProperties": false
}
```

---

### Prompt W5 *(À compléter après export)*
* **W5 (Assistant KnowledgeBase)** : Réponse conversationnelle avec citation des articles par Aziz.

