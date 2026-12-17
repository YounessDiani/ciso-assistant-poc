# Cadrage du MVP — POC CISO Assistant (Challenge SI4MA-CD)

## 1. Contexte et Objectif
Dans le cadre du challenge technique **SI4MA-CD**, ce Proof of Concept (POC) vise à déployer, sécuriser et démontrer la plateforme GRC open-source **CISO Assistant Community** (`intuitem/ciso-assistant-community`) dans une posture de **Product Owner Cybersécurité** avec une dimension technique **DevSecOps**.

L'objectif n'est pas de redévelopper la solution, mais de prouver la capacité à :
- Comprendre et cadrer un produit GRC modulaire et API-first.
- Organiser et piloter le projet sur GitHub (Backlog, User Stories, Kanban, GANTT).
- Livrer un POC conteneurisé, sécurisé, documenté et testé en **10 jours**.

---

## 2. Définition du MVP (Périmètre)

### IN Scope (Inclus dans le POC)
| Domaine | Livrable MVP |
| :--- | :--- |
| **Infrastructure & DevSecOps** | Déploiement conteneurisé via Docker Compose (`frontend`, `backend`, `caddy`), exposition HTTPS, gestion des variables d'environnement et persistance des données. |
| **Sécurité & IAM** | Gestion des rôles (RBAC), création d'utilisateurs de test et activation de l'authentification multifacteur (MFA / TOTP). |
| **Conformité (GRC)** | Modélisation d'un périmètre (Domaine), import du référentiel **ISO 27001:2022**, lancement d'un audit et rattachement de preuves documentaires. |
| **Gestion des Risques** | Création d'une analyse de risques liée aux contrôles de l'audit et démonstration du suivi de remédiation. |
| **API-First** | Authentification par jeton (Token) et exécution d'au moins 2 appels API REST documentés (`GET` sur les audits/risques). |
| **Gouvernance & QA** | Dépôt GitHub structuré, Board Kanban, User Stories (format Gherkin), planning GANTT, captures d'avancement et cahier de recette validé. |

### OUT of Scope (Exclu volontairement du POC)
- Déploiement haute disponibilité sur Kubernetes (Helm) ou architecture multi-nœuds.
- Intégration SSO d'entreprise (SAML 2.0 / OIDC) ou annuaire Active Directory / SCIM.
- Intégrations tierces avancées (Kafka, Jira, ServiceNow, Power BI, Webhooks sortants).
- Migration de données depuis un outil GRC existant ou personnalisation du code source.

---

## 3. Critères de succès du POC
1. **Reproductibilité :** L'environnement démarre proprement via `docker compose up -d` en suivant la documentation du dépôt.
2. **Sécurité de base :** L'interface est accessible en HTTPS, le compte administrateur est sécurisé et les droits RBAC sont vérifiés.
3. **Valeur métier démontrable :** Un scénario GRC complet (ISO 27001 + Audit + Risques + Rapport) est présentable en moins de 5 minutes.
4. **Validation API :** Les endpoints REST répondent avec un code HTTP `200 OK` sur des requêtes authentifiées.
5. **Traçabilité :** Chaque étape du planning GANTT est justifiée par des Issues clôturées et des captures d'écran dans `/captures`.
