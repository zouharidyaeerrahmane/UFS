# UFS : Univers France Succès

> Plateforme web de gestion administrative pour l'accompagnement des étudiants internationaux vers l'enseignement supérieur français. Dossiers, paiements, services et communication centralisés dans un espace unique.

<p align="left">
  <img alt="Django" src="https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white">
  <img alt="DRF" src="https://img.shields.io/badge/Django_REST_Framework-A30000?logo=django&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

---

## Le besoin

Candidater dans l'enseignement supérieur français depuis l'étranger suppose d'enchaîner des démarches dispersées : constitution du dossier, justificatifs financiers, assurance, logement, billetterie, paiements. Ces étapes se répartissent aujourd'hui entre e-mails, tableurs, échanges informels et outils bancaires distincts.

Le coût de cette dispersion est double :

- **Côté étudiant** : aucune visibilité sur l'avancement de son dossier, relances subies, démarches à réexpliquer à chaque interlocuteur.
- **Côté organisme** : traitement manuel de volumes croissants de candidatures, traçabilité fragile, tâches répétitives non automatisées.

**UFS centralise l'ensemble du parcours** dans une plateforme unique : l'étudiant dépose, paie et suit ; l'administrateur valide, relance et pilote ; le partenaire consulte ce qui le concerne. Chaque changement d'état déclenche une notification, et chaque action laisse une trace.

---

## Ce que fait la plateforme

### Trois rôles

| Rôle | Périmètre |
|------|-----------|
| **Étudiant** | Compte personnel, dossier de candidature, paiements, suivi en temps réel, support, parrainage |
| **Administrateur** | Gestion et validation des dossiers, communication, statistiques, gestion des comptes et des campagnes de parrainage |
| **Partenaire** | Consultation des dossiers relevant de son périmètre, communication avec les étudiants |

### Fonctionnalités principales

- **Dossier de candidature en ligne** : dépôt de documents, modification avant validation, suivi d'état (en attente, en cours, validé, refusé) visible en continu.
- **Paiement sécurisé** via Stripe, avec historique consultable côté étudiant et côté administration.
- **Notifications temps réel** : mise à jour de statut poussée par WebSocket, sans rechargement de page, doublée de rappels automatiques par e-mail.
- **Messagerie interne et support** entre étudiants, administrateurs et partenaires.
- **Catalogue de services** dédiés à la mobilité étudiante : attestation de virement irrévocable (AVI), assurance, billetterie, recherche de logement.
- **Programme de parrainage** : code unique par utilisateur, récompense côté parrain et filleul, campagnes paramétrables et suivies côté administration.
- **Tableaux de bord et rapports** : taux de validation, volumes de candidatures, paiements, complétion des profils.

---

## Architecture technique

Architecture **client / serveur découplée**, organisée autour d'une API REST.

```
┌─────────────────────────────────────────┐
│         Frontend — React 18 (SPA)       │
│      Étudiant · Admin · Partenaire      │
└──────────┬──────────────────┬───────────┘
           │ REST / JWT       │ WebSocket
           ▼                  ▼
┌─────────────────────────────────────────┐
│         Backend — Django + DRF          │
│   Auth · Dossiers · Paiements ·         │
│   Notifications · Messagerie · Rapports │
└──────┬──────────────┬───────────────────┘
       ▼              ▼
┌──────────────┐  ┌──────────────────────┐
│  PostgreSQL  │  │  Services externes   │
│              │  │  Stripe · E-mail     │
└──────────────┘  └──────────────────────┘
```

### Choix structurants

**Séparation stricte frontend / backend.** Le backend n'expose que des endpoints REST ; l'interface est une application autonome. Les deux évoluent indépendamment, et l'API reste réutilisable par un futur client mobile.

**Authentification par jeton JWT.** Sans état côté serveur, ce qui autorise une montée en charge horizontale. Les droits sont attribués par rôle, chaque utilisateur ne voyant que son périmètre.

**Modèle objet fondé sur l'héritage.** Une classe `Utilisateur` porte les attributs communs ; `Étudiant`, `Administrateur` et `Partenaire` en héritent. Ce polymorphisme évite la duplication et rend l'ajout d'un rôle peu coûteux.

**Temps réel par WebSocket.** Les notifications sont poussées plutôt que sollicitées par interrogation périodique — moins de charge serveur, et une information immédiate pour l'étudiant.

**Conteneurisation complète.** Backend, base de données et frontend sont orchestrés par Docker Compose, garantissant l'identité entre environnements de développement, de test et de production.

---

## Stack technique

### Backend

| Domaine | Technologie |
|---------|-------------|
| Framework | Django |
| API REST | Django REST Framework |
| Base de données | PostgreSQL |
| Authentification | JWT |
| Temps réel | WebSocket |
| Tâches asynchrones | Celery |
| Paiement | Stripe |

### Frontend

| Domaine | Technologie |
|---------|-------------|
| Bibliothèque | React 18 |
| État global | Redux Toolkit |
| Composants | Material-UI |
| Mise en page responsive | Bootstrap |

### Outillage

| Domaine | Technologie |
|---------|-------------|
| Conteneurisation | Docker, Docker Compose |
| Versionnement | Git, GitHub |
| CI/CD | GitHub Actions |

---

## Contexte

**Réalisé par** ZOUHARI Dyae Errahmane 

