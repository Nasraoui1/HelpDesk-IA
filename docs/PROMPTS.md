# Documentation des Prompts — HelpDesk IA

Ce document liste les prompts, modèles, paramètres et schémas JSON utilisés dans les workflows n8n du projet **HelpDesk IA (Northwind Industries)**.

---

## 1. Choix du modèle et de l'approche IA

* **API utilisée :** Google Gemini (Free Tier)
* **Modèle :** `models/gemini-flash-latest`
* **Pourquoi ce choix :** Rapide, gratuit (respecte la contrainte sans SaaS payant), et compatible avec le nœud `Structured Output Parser` de n8n pour forcer une sortie JSON propre.

### Pourquoi `Basic LLM Chain` et pas un `AI Agent` ?
On a choisi `Basic LLM Chain` plutôt qu'un `AI Agent` dans W1, W2, W4 et W5 parce que :
1. **On sait déjà quelles données envoyer au modèle** : les requêtes Baserow (`Collaborators`, `Technicians`, `KnowledgeBase`) sont faites avant l'appel IA par des nœuds HTTP classiques. Le LLM n'a pas besoin de choisir des outils tout seul.
2. **Sortie fiable** : avec `Structured Output Parser`, on obtient toujours le même format JSON (catégorie, priorité, score de confiance, etc.).
3. **Économie de quota** : un seul appel Gemini par étape évite les boucles d'un agent et limite les erreurs `429` sur le Free Tier.

---

## 2. Gestion des erreurs IA (quotas / JSON invalide)

* **Retries :** les nœuds LLM et `Structured Output Parser` ont `retryOnFail` activé (3 essais, 2 secondes d'attente entre chaque essai).
* **Plan B (`onError: continueErrorOutput`) :**
  * **W1 :** si Gemini échoue ou si `confidence < 0.6`, le ticket part dans `Set-FallbackData` (catégorie `other`, priorité `P3`, tag `manual_review`) et l'erreur est loguée dans `AuditLog` (`ai_error`).
  * **W2 :** si Gemini échoue, `Create Fallback Draft` crée un brouillon par défaut pour que le technicien prenne le relais manuellement, et `Sub_Log_Audit` enregistre `ai_error`.

---

## 3. Prompts utilisés

### W1 — Triage et classification (`v1.0`)
* **Workflow :** `W1_Ticket_Intake_Triage` (nœud `Classify-DemandWithAI`)
* **Température :** `0.1` (pour avoir une classification stable)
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

### W2 — Brouillon de réponse basé sur la KB (`v1.0`)
* **Workflow :** `W2_Assisted_Reply_Validation` (nœud `Generate Draft Reply`)
* **Température :** `0.2` (réponse naturelle mais fidèle aux articles)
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

### Prompt W5 — Assistant chat KnowledgeBase (`v1.0`)
* **Workflow :** `W5_KB_Assistant` (nœud `Generate-GroundedAnswer`)
* **Température :** `0.1` (réponse factuelle uniquement basée sur les articles)
* **Prompt :**
```text
Tu es l'assistant HelpDesk IT de Northwind Industries.
Ton rôle est d'aider les collaborateurs en répondant à leur question UNIQUEMENT à partir des articles documentaires fournis ci-dessous.

RÈGLES STRICTES DE RÉPONSE :
1. INTERDICTION FORMELLE D'INVENTER : Tu ne dois utiliser aucune connaissance extérieure.
2. Si la réponse ne figure pas explicitement et clairement dans les articles ci-dessous, réponds textuellement :
   "Désolé, aucune information documentée dans notre base de connaissances ne permet de répondre à cette question. Un ticket de support peut être créé si besoin."
3. OBLIGATION DE CITATION : Lorsque tu réponds, termine TOUJOURS ta réponse en citant le titre des articles utilisés sous la forme :
   📌 Sources consultées : [Titre de l'article]

---
ARTICLES DE LA BASE DE CONNAISSANCES :
{{ $json.articles_context }}
---

Question du collaborateur :
{{ $json.user_question }}
```
