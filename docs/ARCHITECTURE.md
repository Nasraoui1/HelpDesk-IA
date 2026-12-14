# Architecture Technique — HelpDesk IA (Northwind Industries)

Ce document décrit l'architecture d'ensemble du back-office IT automatisé **HelpDesk IA**, déployé en Docker Compose autour de **n8n**, **Baserow**, **Google Gemini API (Free Tier)** et **Mailpit** (SMTP local de test).

---

## 1. Schéma d'ensemble

```mermaid
flowchart TB
    subgraph Triggers["Déclencheurs (Triggers)"]
        T1["Form Trigger (W1)\nDemande collaborateur"]
        T2["Execute Workflow (W2)\nCréation de ticket"]
        T3["Schedule 1h (W3)\nSuivi SLA"]
        T4["Schedule Vendredi 17h (W4)\nRapport hebdo"]
        T5["Chat Trigger (W5)\nAssistant KB"]
        TE["Error Trigger\nErreur non gérée"]
    end

    subgraph Workflows["Orchestration n8n"]
        W1["W1_Ticket_Intake_Triage\nNormalisation, déduplication, triage IA, routage"]
        W2["W2_Assisted_Reply_Validation\nRecherche KB, brouillon IA, Wait approbation"]
        W3["W3_SLA_Monitoring\nCalcul SLA, relance tech, passage en late"]
        W4["W4_Weekly_Report\nAgrégation 7j, synthèse IA, envoi DSI"]
        W5["W5_KB_Assistant\nChat RAG avec citation des sources"]
        SUB["Sub_Log_Audit\nSous-workflow contractuel (Define Below)"]
        ERR["Error_Handler\nCapture globale + alerte admin"]
    end

    subgraph Data["Persistance & Services"]
        BR[("Baserow (6 tables)\nCollaborators, Technicians, Tickets,\nReplies, KnowledgeBase, AuditLog")]
        AI["Google Gemini API\n(gemini-flash-latest + JSON Schema)"]
        SMTP["Mailpit / SMTP\nNotifications & Rapports"]
    end

    T1 --> W1
    T2 --> W2
    T3 --> W3
    T4 --> W4
    T5 --> W5
    TE --> ERR

    W1 -->|"Appelle"| W2
    W1 --> SUB
    W2 --> SUB
    W3 --> SUB
    W4 --> SUB
    ERR --> SUB

    W1 <--> BR
    W2 <--> BR
    W3 <--> BR
    W4 <--> BR
    W5 <--> BR
    SUB -->|"POST /rows"| BR

    W1 <--> AI
    W2 <--> AI
    W4 <--> AI
    W5 <--> AI

    W1 --> SMTP
    W2 --> SMTP
    W3 --> SMTP
    W4 --> SMTP
    ERR --> SMTP
```

---

## 2. Modèle de données (Baserow)

L'application Baserow `HelpDesk-IA` (initialisée de façon rejouable par `seed/init_baserow.py`) repose sur 6 tables :

| Table | Rôle | Relations principales |
| --- | --- | --- |
| `Collaborators` | Référentiel des 220 collaborateurs (nom, prénom, email, équipe, site, rôle) | — |
| `Technicians` | Équipe IT (nom, email, `skills`, `open_tickets`, `available`) | — |
| `Tickets` | Tickets normalisés (`reference`, `subject`, `description`, `category`, `priority`, `status`, `tags`) | → `Collaborators`, → `Technicians` |
| `Replies` | Brouillons générés par l'IA (`content`, `status` `draft/approved/rejected`, `validated_by`) | → `Tickets` |
| `KnowledgeBase` | Articles de résolution internes (`title`, `category`, `content`, `keywords`) | — |
| `AuditLog` | Journal d'audit centralisé (`timestamp`, `action`, `outcome`, `details`) | → `Tickets` |

---

## 3. Contrats & Sous-workflows

### `Sub_Log_Audit`
Sous-workflow réutilisé par **W1**, **W2**, **W3**, **W4** et **Error_Handler** :
* **Déclencheur :** `Execute Workflow Trigger` en mode **Define Below** (entrées typées, jamais en pass-through).
* **Entrées :**
  * `ticket_id` (`number`, `0` si événement global sans ticket)
  * `action` (`string` : `triaged | reply_drafted | reply_sent | ai_error | sla_reminder | weekly_report | system_error`)
  * `outcome` (`string` : `success | failure`)
  * `details` (`string`)
* **Sortie normalisée (`Return Audit Result` — Edit Fields) :** `{ logged, audit_id, ticket_id, action, outcome, timestamp, execution_id }`.

---

## 4. Justifications Techniques

1. **Stack 100 % auto-hébergée (Docker Compose) :**
   * `n8n` + `baserow` + `mailpit` + `sandbox-api` / `sandbox-runner-1` + `searxng` communiquent sur le réseau interne `helpdesk-net`.
   * Aucun SaaS payant : les appels internes utilisent les noms de services Docker (`http://baserow`, `http://sandbox-api:8080`, `http://searxng:8080`) avec l'en-tête `Host: localhost:8080` pour Baserow.
2. **Basic LLM Chain vs AI Agent :**
   * **W1**, **W2** et **W4** utilisent `Basic LLM Chain` (`chainLlm`) avec `Structured Output Parser` (JSON Schema strict avec `enum`, `required`, `minimum/maximum`, `additionalProperties: false`). Les données Baserow sont récupérées en amont de façon déterministe, ce qui réduit la latence, évite les boucles d'outils et préserve le quota gratuit Gemini.
3. **Robustesse, Idempotence & Repli :**
   * **Retry avec backoff :** `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000` sur les appels HTTP Baserow et les nœuds Gemini.
   * **Granularité `onError` :** `continueErrorOutput` sur les nœuds IA (basculant vers un repli déterministe + tag `manual_review` / rapport statistique + log `ai_error`), et `continueRegularOutput` sur les envois d'e-mails pour qu'une erreur SMTP ne bloque jamais l'écriture en base.
   * **Workflow d'erreur global (`Error_Handler`) :** branché sur `Error Trigger`, journalise l'incident (`system_error`) via `Sub_Log_Audit` et alerte l'administrateur.
   * **Idempotence :** W1 déduplique par demandeur + sujet + jour ; W3 exclut les tickets `closed` et `late` pour éviter les relances en double et ne jamais modifier un ticket clôturé.
4. **Externalisation & Sécurité :**
   * Tous les secrets (SMTP, Gemini API) sont stockés dans les **Credentials n8n**.
   * Les paramètres métier (IDs de tables, seuils SLA `SLA_P1..P4_HOURS`, `BASEROW_API_TOKEN`, adresses e-mail) passent par `$vars` sans aucune valeur codée en dur bloquante.
