# Analyse d'Architecture — CISO Assistant Community

## 1. Vue d'ensemble
**CISO Assistant** repose sur une architecture **modulaire, API-first et conteneurisée**, conçue pour découpler l'interface utilisateur de la logique métier GRC et faciliter l'automatisation.

```mermaid
flowchart LR
    User([Utilisateur / Auditeur]) -->|HTTPS :8443| Caddy[Reverse Proxy\nCaddy]
    ClientAPI([Client API / Postman / CLI]) -->|HTTPS / REST + Token| Caddy

    subgraph Docker_Network [Stack Docker Compose]
        Caddy -->|UI| Frontend[Frontend\nSvelteKit / Node.js]
        Caddy -->|/api/*| Backend[Backend\nDjango / DRF]
        Frontend -->|Appels API internes| Backend
        Backend <--> DB[(Base de données\nSQLite / PostgreSQL)]
        Backend <--> Media[(Volumes persistants\nPreuves & Fichiers)]
    end
```
---

## 2. Décomposition modulaire

| Couche | Technologie | Rôle dans l'architecture |
| :--- | :--- | :--- |
| **Exposition & TLS** | **Caddy** | Reverse proxy unique. Gère le routage entre le frontend et l'API backend ainsi que le chiffrement HTTPS automatique. |
| **Présentation (UI)** | **SvelteKit / Node.js** | Interface web moderne et réactive. Ne contient aucune logique métier critique et consomme exclusivement l'API backend. |
| **Métier & API-First** | **Python / Django / DRF** | Cœur de la plateforme. Gère les objets GRC (Domaines, Référentiels, Audits, Risques, Preuves), le RBAC et expose une API REST documentée (OpenAPI/Swagger). |
| **Persistance** | **SQLite** (POC) / **PostgreSQL** (Prod) | Stockage relationnel des données GRC et des métadonnées. Monté via un volume Docker pour garantir la persistance lors des redémarrages. |

---

## 3. Forces de l'approche API-First et Conteneurisée
- **Découplage total :** L'interface web, la CLI officielle et les outils externes (scripts Python, Postman, CI/CD) consomment tous la même API REST.
- **Portabilité :** L'orchestration via Docker Compose garantit un comportement identique entre un poste de développement, une VM Linux et un serveur de préproduction.
- **Sécurité par défaut :** Les conteneurs s'exécutent en mode non-root (`UID/GID 1001:1001`) et seul le reverse proxy Caddy expose un port vers l'extérieur.
- **Évolutivité :** Le passage d'un POC local (SQLite) à une architecture de production (PostgreSQL, SMTP, SSO, Helm/Kubernetes) s'effectue par simple configuration sans refonte applicative.

    
