# ERP FMTA — Système de Gestion Intégré

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Bun](https://img.shields.io/badge/Bun-Runtime-FBFDF7?logo=bun)

**Application de gestion intégrée pour l'organisation FMTA**

[Prérequis](#-prérequis) · [Installation](#-installation) · [Modules](#-modules) · [Comptes démo](#-comptes-démonstration) · [API](#-api) · [Architecture](#-architecture-technique)

</div>

---

## 📋 Table des matières

- [Aperçu](#-aperçu)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Comptes démonstration](#-comptes-démonstration)
- [Modules fonctionnels](#-modules-fonctionnels)
  - [Tableau de bord](#-tableau-de-bord)
  - [Gestion des membres](#-gestion-des-membres)
  - [Comptabilité & Finance](#-comptabilité--finance)
  - [Logistique & Stock](#-logistique--stock)
  - [Statistiques](#-statistiques)
  - [Gestion des utilisateurs](#-gestion-des-utilisateurs)
- [Rôles & Permissions](#-rôles--permissions)
- [API](#-api)
- [Base de données](#-base-de-données)
- [Architecture technique](#-architecture-technique)

---

## 🎯 Aperçu

**ERP FMTA** est un système de planification des ressources d'entreprise (ERP) conçu pour centraliser et numériser les activités de l'organisation FMTA à Madagascar. L'application couvre la gestion des membres, la comptabilité, la logistique/stock, les statistiques et l'administration des utilisateurs.

### Fonctionnalités principales

| Module | Description |
|---|---|
| 🏠 **Tableau de bord** | Vue d'ensemble avec KPIs, graphiques financiers, démographie des membres |
| 👥 **Membres** | Gestion complète des membres (CRUD, recherche, filtres, pagination) |
| 💰 **Comptabilité** | Suivi des revenus/dépenses, catégorisation, transactions |
| 📦 **Stock** | Gestion des articles, mouvements d'entrée/sortie, alertes de stock bas |
| 📊 **Statistiques** | Analyses multicritères avec graphiques interactifs |
| 🔐 **Utilisateurs** | Administration des comptes avec rôles et permissions |

---

## 📦 Prérequis

- **Bun** (runtime JavaScript)
- **SQLite** (inclus via Prisma, aucune installation externe requise)

---

## 🚀 Installation

```bash
# 1. Cloner le dépôt
git clone <url-du-depot>
cd <nom-du-projet>

# 2. Installer les dépendances
bun install

# 3. Configurer la base de données
bun run db:push

# 4. Alimenter la base avec les données de démonstration
bun run db:seed

# 5. Lancer le serveur de développement
bun run dev
```

L'application est accessible sur **http://localhost:3000**.

---

## 👤 Comptes démonstration

Trois comptes sont créés automatiquement lors du seeding :

| Email | Mot de passe | Rôle | Accès |
|---|---|---|---|
| `admin@fmta.org` | `admin123` | **Admin** | Accès total à tous les modules |
| `gestionnaire@fmta.org` | `gest123` | **Gestionnaire** | Membres, Finance, Stock, Statistiques |
| `user@fmta.org` | `user123` | **Utilisateur** | Lecture seule (Tableau de bord, Membres, Stock) |

---

## 📑 Modules fonctionnels

### 🏠 Tableau de bord

Page d'accueil affichant une synthèse de l'organisation :

- **4 cartes KPI** : Total membres, Solde global, Revenus du mois, Alertes stock
- **Graphique financier** : Bar chart des revenus vs dépenses sur 6 mois
- **Transactions récentes** : Tableau des 8 dernières opérations
- **Démographie membres** : Répartition par ville (top 5) et par genre
- **Résumé du stock** : Nombre d'articles, alertes, taux de disponibilité

### 👥 Gestion des membres

Module complet de gestion des adhérents :

- **Tableau des membres** avec colonnes : Code, Nom complet, Téléphone, Ville, Statut, Date d'adhésion
- **Recherche** par nom, code ou email
- **Filtres** par statut (actif/inactif/suspendu) et par ville
- **Tri** par code, nom, ville, statut ou date d'adhésion
- **Pagination** avec navigation complète
- **Fiche détaillée** du membre avec toutes ses informations
- **Ajout/Modification/Suppression** avec formulaires validés (Zod)
- **Génération automatique** du code membre au format `FMTA-YYYY-NNN`

### 💰 Comptabilité & Finance

Trois onglets pour la gestion financière :

**Onglet Transactions**
- Cartes récapitulatives : Total revenus (vert), Total dépenses (rouge), Solde (bleu)
- Table filtrable par recherche, type (entrée/sortie) et catégorie
- Tri par date ou montant
- Pagination
- Dialogue d'ajout de transaction (type, montant, catégorie, description, date)

**Onglet Catégories**
- Vue divisée : Catégories d'entrée / Catégories de sortie
- Compteur de transactions par catégorie

**Catégories d'entrée (4)**
Cotisations, Dons, Subventions, Ventes

**Catégories de sortie (13)**
Achat, Communication, Formation, Fourniture de bureau, Indemnités, Location, Loyer, Maintenance, Paiement, Publicité, Salaires, Transport, Événements

**Onglet Tableau de bord financier**
- Graphique barres : Revenus vs Dépenses mensuels
- Graphique camembert : Dépenses par catégorie

### 📦 Logistique & Stock

Deux sous-onglets :

**Onglet Articles**
- Cartes récapitulatives : Total articles, Alertes stock, Valeur totale
- Bandeau d'alerte pour les articles sous le seuil
- Tableau : Désignation, Niveau de stock (avec seuil visuel), Prix unitaire, Emplacement
- Dialogues d'ajout/modification/suppression d'articles

**Onglet Mouvements**
- Historique des mouvements : Date, Article, Type (entrée/sortie), Quantité, Motif, Auteur
- Dialogue de saisie avec sélecteur d'article affichant le stock actuel
- **Mise à jour atomique** du stock via transaction Prisma

### 📊 Statistiques

Quatre onglets analytiques avec graphiques interactifs (Recharts) :

- **Financier** : Revenus vs Dépenses (bar chart), Évolution du solde (area chart)
- **Membres** : Répartition par ville (barres horizontales), par genre (pie chart), par statut (barres de progression)
- **Stock** : Résumé avec taux de disponibilité, Transactions récentes
- **Catégories** : Revenus par catégorie (pie), Dépenses par catégorie (pie), Tableau des top catégories

### 🔐 Gestion des utilisateurs

Réservé aux administrateurs :

- **Statistiques** : Total, Actifs, Admins, Gestionnaires
- **Tableau** : Nom (avec initiales), Email, Rôle (badge), Statut, Date de création
- **Changement de rôle** via menu déroulant
- **Activation/Désactivation** avec dialogue de confirmation
- **Protection** : Impossible de modifier son propre rôle ou de désactiver son propre compte

---

## 🔑 Rôles & Permissions

| Fonctionnalité | Admin | Gestionnaire | Utilisateur |
|---|:---:|:---:|:---:|
| Tableau de bord | ✅ | ✅ | ✅ |
| Voir les membres | ✅ | ✅ | ✅ |
| Créer/Modifier/Supprimer membre | ✅ | ✅ | ❌ |
| Comptabilité (transactions) | ✅ | ✅ | ❌ |
| Catégories comptables | ✅ | ✅ | ❌ |
| Voir le stock | ✅ | ✅ | ✅ |
| Mouvements de stock | ✅ | ✅ | ❌ |
| Statistiques | ✅ | ✅ | ❌ |
| Gestion des utilisateurs | ✅ | ❌ | ❌ |

---

## 🌐 API

Toutes les routes API sont préfixées par `/api/`. L'authentification utilise un token JWT passé dans le header `Authorization: Bearer <token>`.

### Authentification

| Méthode | Route | Accès | Description |
|---|---|---|---|
| `POST` | `/api/auth/login` | Public | Connexion → retourne un token et l'utilisateur |
| `GET` | `/api/auth/me` | Token | Vérifie la session → retourne l'utilisateur |
| `POST` | `/api/auth/logout` | Token | Déconnexion → supprime la session |

### Membres

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/members` | Tous | Liste avec recherche, pagination, filtres (statut, ville, genre) |
| `POST` | `/api/members` | Admin, Gest | Création (génère automatiquement le code) |
| `GET` | `/api/members/[id]` | Tous | Détail d'un membre |
| `PUT` | `/api/members/[id]` | Admin, Gest | Mise à jour |
| `DELETE` | `/api/members/[id]` | Admin | Suppression |

### Transactions

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/transactions` | Admin, Gest | Liste avec filtres (type, catégorie, date), retournant les totaux |
| `POST` | `/api/transactions` | Admin, Gest | Création d'une transaction |
| `GET` | `/api/transactions/[id]` | Admin, Gest | Détail d'une transaction |
| `PUT` | `/api/transactions/[id]` | Admin, Gest | Mise à jour |
| `DELETE` | `/api/transactions/[id]` | Admin | Suppression |

### Stock

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/stock` | Tous | Liste des articles avec recherche, pagination, filtre stock bas |
| `POST` | `/api/stock` | Admin, Gest | Création d'un article |
| `GET` | `/api/stock/[id]` | Tous | Détail d'un article avec ses mouvements |
| `PUT` | `/api/stock/[id]` | Admin, Gest | Mise à jour d'un article |
| `DELETE` | `/api/stock/[id]` | Admin | Suppression (bloquée si des mouvements existent) |
| `GET` | `/api/stock/movements` | Tous | Liste des mouvements avec filtres |
| `POST` | `/api/stock/movements` | Admin, Gest | Création d'un mouvement (met à jour le stock atomiquement) |

### Catégories

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/categories` | Tous | Liste avec filtre par type, compteur de transactions |
| `POST` | `/api/categories` | Admin, Gest | Création (vérifie les doublons) |

### Statistiques

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/stats` | Tous | Données agrégées : membres, finance, stock, démographie, revenus mensuels, top catégories |

### Utilisateurs

| Méthode | Route | Rôle | Description |
|---|---|---|---|
| `GET` | `/api/users` | Admin | Liste avec recherche, pagination, filtre par rôle |
| `PUT` | `/api/users/[id]` | Admin | Mise à jour du rôle ou du statut |

---

## 🗄️ Base de données

Le schéma Prisma comprend **7 modèles** :

```
┌─────────────┐       ┌──────────────┐       ┌───────────┐
│    User     │───┐   │  Transaction │──┐   │  Category  │
└─────────────┘   │   └──────────────┘  │   └───────────┘
       │         │         │            │
       │    ┌────┴────┐    │            │
       │    │Activity │    │            │
       │    │  Log    │    │            │
       │    └─────────┘    │            │
       │         │         │            │
       └─────────┼─────────┘            │
                 │                      │
          ┌──────┴──────┐              │
          │StockMovement│              │
          └──────┬──────┘              │
                 │                     │
          ┌──────┴──────┐              │
          │   Article   │              │
          └─────────────┘              │
```

| Modèle | Description |
|---|---|
| **User** | Utilisateurs du système (email, mot de passe hashé, rôle, statut) |
| **Member** | Membres de l'organisation (code unique, coordonnées, ville, genre, profession, statut) |
| **Category** | Catégories comptables (nom, type : entrée ou sortie) |
| **Transaction** | Opérations financières (type, montant, date, description, justificatif, référence) |
| **Article** | Articles en stock (désignation, quantité, unité, prix unitaire, seuil d'alerte, emplacement) |
| **StockMovement** | Mouvements de stock (entrée/sortie, quantité, motif, auteur) |
| **ActivityLog** | Journal d'audit (utilisateur, action, entité, détails, adresse IP) |

---

## 🏗️ Architecture technique

### Stack technique

| Couche | Technologie |
|---|---|
| **Framework** | Next.js 16 (App Router) |
| **Langage** | TypeScript 5 |
| **Frontend** | React 19 |
| **Styles** | Tailwind CSS 4 + shadcn/ui |
| **State** | Zustand (persisté en localStorage) |
| **Formulaires** | React Hook Form + Zod |
| **Graphiques** | Recharts |
| **Base de données** | SQLite via Prisma ORM |
| **Authentification** | Token-based (bcryptjs) |
| **Runtime** | Bun |

### Structure du projet

```
src/
├── app/
│   ├── page.tsx              # Point d'entrée → ERPLayout
│   └── api/
│       ├── auth/             # Authentification (login, me, logout)
│       ├── members/          # CRUD membres
│       ├── transactions/     # CRUD transactions
│       ├── stock/            # CRUD articles + mouvements
│       ├── categories/       # CRUD catégories
│       ├── stats/            # Statistiques agrégées
│       └── users/            # Administration utilisateurs
├── components/
│   ├── erp/
│   │   ├── erp-layout.tsx    # Layout principal (sidebar + contenu)
│   │   └── login-page.tsx    # Page de connexion
│   └── ui/                   # Composants shadcn/ui (~50 composants)
├── lib/
│   ├── db.ts                 # Client Prisma (singleton)
│   ├── auth.ts               # Middleware d'authentification & RBAC
│   ├── api.ts                # Client HTTP typé + formateurs
│   └── utils.ts              # Utilitaires (clsx, tailwind-merge)
├── modules/
│   ├── dashboard-page.tsx    # Tableau de bord
│   ├── members-page.tsx      # Gestion des membres
│   ├── finance-page.tsx      # Comptabilité & Finance
│   ├── stock-page.tsx        # Logistique & Stock
│   ├── statistics-page.tsx   # Statistiques
│   └── users-page.tsx        # Gestion des utilisateurs
└── stores/
    └── index.ts              # Stores Zustand (auth + navigation)
```

### Flux d'authentification

1. **Connexion** : `POST /api/auth/login` → validation bcrypt → création d'un token de session (24h) stocké en mémoire serveur (`globalThis`)
2. **Persistance** : Le token est sauvegardé en localStorage via Zustand (clé : `erp-auth`)
3. **Vérification** : Chaque requête API passe par `requireRole()` qui valide le token et les permissions
4. **Déconnexion** : `POST /api/auth/logout` → suppression du token côté serveur

### Journal d'audit

Toutes les opérations de modification (création, mise à jour, suppression, connexion) sont enregistrées dans la table `ActivityLog` avec :
- L'utilisateur auteur
- Le type d'action (LOGIN, CREATE, UPDATE, DELETE)
- L'entité et son identifiant
- Un descriptif détaillé
- L'adresse IP de la requête

---

<div align="center">

**ERP FMTA** — Gestion Intégrée pour l'Organisation FMTA

Développé avec Next.js · TypeScript · Tailwind CSS · Prisma · SQLite

</div>
