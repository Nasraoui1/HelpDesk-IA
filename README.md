# <img src="https://avatars.githubusercontent.com/u/45487711?s=40" alt="n8n" width="28" align="absmiddle" /> HelpDesk IA — Northwind Industries

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Baserow](https://img.shields.io/badge/Baserow-1E56F0?style=flat-square&logo=baserow&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Mailpit](https://img.shields.io/badge/Mailpit-FF6B35?style=flat-square&logo=maildotru&logoColor=white)

Automated IT HelpDesk back-office built with **n8n**, **Baserow**, **Mailpit**, and **Google Gemini (Free Tier)**, designed for Northwind Industries (220 employees, 2 sites).

---

## 🚀 Quick Start (Déploiement complet)

### Prérequis
* **Docker** & **Docker Compose**
* **Python 3** (pour exécuter le script d'initialisation Baserow)
* Une clé API **Google Gemini (Free Tier)** via Google AI Studio

### 1. Cloner le dépôt et préparer l'environnement
```bash
git clone <repository-url>
cd HelpDesk-IA
cp .env.example .env
```

### 2. Démarrer la stack Docker
```bash
docker compose up -d
```

Services exposés localement :
* **n8n (Workflows)** : http://localhost:5678
* **Baserow (Base de données)** : http://localhost:8080
* **Mailpit (Boîte mail de test)** : http://localhost:8025 *(SMTP interne : `mailpit:1025`)*

### 3. Initialiser et peupler Baserow (rejouable)
Attendez que Baserow soit `healthy` (`docker compose ps`), puis lancez :
```bash
python seed/init_baserow.py
```
*(Ou avec vos identifiants personnalisés : `python seed/init_baserow.py --email VOTRE_EMAIL --password VOTRE_MOT_DE_PASSE`)*

Par défaut, le script crée l'administrateur `admin@northwind.com` (`Admin123456!`), les 6 tables avec leurs relations, les données initiales (`Collaborators`, `Technicians`, `KnowledgeBase`), et affiche votre **`BASEROW_API_TOKEN`** ainsi que les **6 IDs de tables**.

### 4. Importer les workflows dans n8n
Vous pouvez importer les 7 fichiers de `workflows/*.json` depuis l'interface n8n (*Import from File*) ou en une commande CLI :
```bash
docker cp ./workflows helpdesk-ia-n8n-1:/tmp/workflows
docker compose exec -T n8n n8n import:workflow --separate --input=/tmp/workflows
```

### 5. Configurer n8n (Credentials, Variables & Activation)
1. **Credentials** (dans *Settings → Credentials*) :
   * **`Google Gemini(PaLM) Api account`** : renseignez votre clé API Gemini.
   * **`SMTP account`** : Host `mailpit`, Port `1025`, SSL/TLS désactivé.
2. **Variables (`$vars`)** : renseignez les variables listées dans [`.env.example`](.env.example) (`BASEROW_API_TOKEN`, `BASEROW_COLLABORATORS_TABLE_ID`…`BASEROW_AUDIT_TABLE_ID`, `SUB_LOG_AUDIT_WORKFLOW_ID`, `W2_ASSISTED_REPLY_WORKFLOW_ID`, seuils SLA `SLA_P1..P4_HOURS`, e-mails).
3. **Gestion d'erreur globale** : dans *Settings → Error Workflow* de **W1, W2, W3 et W4**, sélectionnez **`Error_Handler`**.
4. **Activer les workflows** : activez W1, W2, W3, W4, W5, `Sub_Log_Audit` et `Error_Handler`.

---

## 🛠️ Tech Stack

* **Orchestration :** n8n (auto-hébergé via Docker)
* **Base de données & Back-office :** Baserow (auto-hébergé, image Docker officielle)
* **Intelligence Artificielle :** Google Gemini API (`models/gemini-flash-latest`, Free Tier, sorties structurées via JSON Schema)
* **Messagerie de test :** Mailpit (serveur SMTP local + interface web)

---

## ✨ Workflows & Fonctionnalités

* **W1 — `W1_Ticket_Intake_Triage` (Form Trigger)** : point d'entrée unique via formulaire natif n8n. Normalise la demande, vérifie l'absence de doublon (idempotence), effectue un triage structuré par IA (catégorie, priorité P1–P4, confiance, résumé, compétence requise) avec repli `manual_review` si la confiance < `0.6` ou si l'IA échoue, affecte au technicien disponible le moins chargé, notifie par e-mail (alerte immédiate en P1) et déclenche W2.
* **W2 — `W2_Assisted_Reply_Validation` (Execute Workflow)** : recherche des articles dans `KnowledgeBase`, génère un brouillon strictement sourcé (grounding), enregistre dans `Replies` (`status = draft`), met l'exécution en pause via `Wait` (validation humaine par lien d'approbation/rejet), et n'envoie la réponse qu'après approbation tout en journalisant dans `AuditLog`.
* **W3 — `W3_SLA_Monitoring` (Schedule 1h)** : contrôle toutes les heures les tickets non `closed` et non `late`, envoie une relance préventive à l'approche du SLA ou bascule le statut à `late` en cas de dépassement avec alerte technicien et journalisation `sla_reminder`.
* **W4 — `W4_Weekly_Report` (Schedule vendredi 17h)** : agrège les tickets des 7 derniers jours (`Split Out` + `Aggregate`), génère une synthèse structurée par IA (avec repli statistique si l'IA échoue), envoie le rapport HTML à la DSI et journalise dans `AuditLog`.
* **W5 — `W5_KB_Assistant` (Chat Trigger — Bonus)** : assistant conversationnel interrogeant `KnowledgeBase` et répondant avec citation obligatoire des articles sources.
* **`Sub_Log_Audit` (Sous-workflow réutilisable)** : journalisation centralisée dans `AuditLog` avec contrat typé (`Define Below`) et sortie normalisée (`Edit Fields`).
* **`Error_Handler` (Error Trigger)** : capture globale des erreurs non gérées, journalisation `system_error` dans `AuditLog` via `Sub_Log_Audit` et alerte e-mail administrateur.

---

## 📦 Livrables

* [`workflows/*.json`](workflows/) : exports JSON versionnés de tous les workflows n8n.
* [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) : schéma d'ensemble Mermaid, modèle Baserow, contrat `Sub_Log_Audit` et justifications techniques.
* [`docs/PROMPTS.md`](docs/PROMPTS.md) : prompts versionnés, modèles, températures et JSON Schemas.
* [`seed/`](seed/) : jeu de données et script d'initialisation Baserow rejouable ([`seed/init_baserow.py`](seed/init_baserow.py)).
* [`.env.example`](.env.example) : modèle des variables d'environnement sans secrets.
