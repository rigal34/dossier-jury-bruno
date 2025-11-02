# AutoRent - Plateforme de Location de Véhicules

**Projet de fin d'études - Titre Professionnel Développeur Web et Web Mobile**  
Soutenance : 3 novembre 2025 - Mulhouse, France

---

## Table des matières

- [À propos du projet](#à-propos-du-projet)
- [Fonctionnalités](#fonctionnalités)
- [Technologies utilisées](#technologies-utilisées)
- [Architecture](#architecture)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Démonstration](#démonstration)
- [Structure du dépôt](#structure-du-dépôt)
- [Documentation](#documentation)
- [Auteur](#auteur)

---

## À propos du projet

**AutoRent** est une plateforme web complète de location de véhicules développée dans le cadre de mon projet de fin d'études pour l'obtention du Titre Professionnel Développeur Web et Web Mobile.

### Objectifs du projet

- Créer une application web full-stack fonctionnelle
- Mettre en pratique les compétences acquises en développement web
- Démontrer la maîtrise du framework Symfony et de l'architecture MVC
- Développer une solution répondant à un besoin métier réel

### Contexte

Ce projet a été réalisé en autonomie complète sur une période de 3 mois, de la conception à la mise en production, en utilisant une approche de développement itérative et progressive.

---

## Fonctionnalités

### Espace Client

- Inscription et authentification sécurisée
- Consultation du catalogue de véhicules
- Filtrage par catégories (Économique, Berline, SUV, Luxe)
- Réservation de véhicules avec calcul automatique du prix
- Gestion des réservations personnelles
- Modification et annulation de réservations
- Profil utilisateur

### Espace Administration

- Dashboard avec statistiques
- Gestion complète des véhicules (CRUD)
- Gestion des catégories
- Gestion des réservations
- Gestion des utilisateurs
- Interface intuitive et responsive

### Fonctionnalités techniques

- Design responsive (mobile, tablette, desktop)
- Authentification avec gestion des rôles (USER, ADMIN)
- Protection CSRF
- Validation des données côté serveur
- Optimisation SEO (balises meta, sitemap, URLs friendly)
- Sécurité renforcée (mots de passe hashés, échappement XSS)

---

## Technologies utilisées

### Backend

- **Framework** : Symfony 7.x
- **Langage** : PHP 8.2
- **ORM** : Doctrine
- **Templating** : Twig
- **Base de données** : MySQL 8.0

### Frontend

- **Framework CSS** : Bootstrap 5.3
- **Langages** : HTML5, CSS3, JavaScript
- **Assets** : Webpack Encore / AssetMapper

### Outils de développement

- **Versioning** : Git / GitHub
- **Serveur local** : Symfony CLI
- **Gestion des dépendances** : Composer (PHP), npm (JS)
- **Déploiement** : AlwaysData

---

## Architecture

### Pattern MVC (Model-View-Controller)



### Base de données

**Modèle relationnel** avec les entités principales :

- `User` : Utilisateurs (clients et administrateurs)
- `Vehicule` : Véhicules disponibles à la location
- `Categorie` : Catégories de véhicules
- `Reservation` : Réservations effectuées

**Relations :**
- User <-> Reservation (OneToMany)
- Vehicule <-> Reservation (OneToMany)
- Categorie <-> Vehicule (OneToMany)

---

## Installation

### Prérequis

- PHP 8.2 ou supérieur
- Composer
- MySQL 8.0
- Symfony CLI (optionnel mais recommandé)
- Node.js et npm (pour les assets)

### Étapes d'installation

1. **Cloner le dépôt**

```bash
git clone https://github.com/rigal/autorent.git
cd autorent
```

2. **Installer les dépendances PHP**

```bash
composer install
```

3. **Installer les dépendances JavaScript**

```bash
npm install
```

4. **Configurer la base de données**

Créer un fichier `.env.local` à la racine du projet :

```env
DATABASE_URL="mysql://root:@127.0.0.1:3306/autorent?serverVersion=8.0"
```

5. **Créer la base de données**

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

6. **Charger les données de test (optionnel)**

```bash
php bin/console doctrine:fixtures:load
```

7. **Compiler les assets**

```bash
npm run build
```

8. **Lancer le serveur de développement**

```bash
symfony server:start
```

L'application est accessible sur http://localhost:8000

---



### Principales routes

- `/` - Page d'accueil
- `/vehicules` - Catalogue des véhicules
- `/login` - Connexion
- `/register` - Inscription
- `/admin` - Dashboard administrateur (accès restreint)

---

## Démonstration

**Site en production** : https://autorent.alwaysdata.net

### Captures d'écran

Screenshots disponibles dans le dossier /docs/screenshots/

---

## Structure du dépôt

```
AutoRent/
│
├── 01-Dossier-Professionnel/          # Documentation professionnelle
│   ├── CV.pdf
│   ├── Lettre-motivation.pdf
│   └── Parcours-formation.pdf
│
├── 02-Dossier-Projet/                 # Documentation technique du projet
│   ├── Cahier-des-charges.pdf
│   ├── MCD.pdf                     # Modèle de données
│   ├── Maquettes.pdf
│   ├── Presentation-orale.pptx         # Support de présentation
│   └── Documentation-technique.pdf
│
├── 03-Dossier-Evaluation/             # Documents d'évaluation
│   ├── Grille-evaluation.pdf
│   └── Rapport-evaluation-prof.pdf
│
├── src/                                # Code source Symfony
├── templates/                          # Templates Twig
├── public/                             # Fichiers publics
├── migrations/                         # Migrations de base de données
│
├── composer.json                       # Dépendances PHP
├── package.json                        # Dépendances JavaScript
├── .env                                # Configuration (exemple)
└── README.md                           # Ce fichier
```

---

## Documentation

### Documents disponibles

#### Dossier Professionnel


#### Dossier Projet


#### Dossier Évaluation


## Compétences développées

Ce projet m'a permis de développer et démontrer les compétences suivantes :

### Développement Frontend
- Création d'interfaces utilisateur responsive
- Intégration de frameworks CSS (Bootstrap)
- Manipulation du JavaScript


### Développement Backend
- Développement d'applications web avec Symfony
- Architecture MVC et design patterns
- Gestion de base de données avec Doctrine ORM
- Authentification et gestion des rôles
- Validation et sécurisation des données

### Base de données
- Modélisation relationnelle (MCD)
- Migrations et évolution du schéma


### DevOps & Outils
- Versioning avec Git
- Déploiement en production
- Configuration serveur
- Gestion des dépendances (Composer, npm)

### Méthodologie

- Gestion de projet en autonomie
- Documentation technique
- Tests et debugging

---

## Méthodologie de développement



J'ai adopté une approche de développement progressive :

1. **Phase 1** : Création d'une interface statique (HTML/CSS) pour visualiser le design
2. **Phase 2** : Mise en place d'une authentification simplifiée 
3. **Phase 3** : Développement du dashboard et des fonctionnalités administratives
4. **Phase 4** : Implémentation des Controllers et de la logique métier
5. **Phase 5** : Création des entités et intégration complète avec la base de données




---

## Sécurité

Les mesures de sécurité suivantes ont été implémentées :

- Mots de passe hashés avec bcrypt
- Validation des données côté serveur
- Échappement automatique XSS avec Twig
- Gestion des rôles et contrôle d'accès
- Sessions sécurisées
- Prévention des injections SQL avec Doctrine

---

## Optimisations SEO

- Balises title dynamiques et optimisées
- Meta descriptions personnalisées par page
- Structure HTML sémantique (H1, H2, H3)
- Site mobile (responsive design)

---

## Améliorations futures

Pistes d'évolution identifiées pour le projet :


- Notifications par email (confirmation, rappels)
- Système de recherche avancée avec filtres multiples

---

## Auteur

**Prénom NOM**  
 Rigal Développeur Web et Web Mobile  
Mulhouse, France

**Contact :**
- Email : rigalrigal2014@outlook.fr
- GitHub : github.com/rigal


---

## Contexte académique

**Formation** : Titre Professionnel Développeur Web et Web Mobile  
**Organisme de formation** : learningcampus 
**Soutenance** : 3 novembre 2025 - Mulhouse

---

## Remerciements

Je tiens à remercier :
- Mon formateur pour son accompagnement tout au long du projet
- L'équipe pédagogique pour son soutien
- Mes camarades de promotion pour leurs retours constructifs

---

## Licence

Ce projet est un projet académique réalisé dans le cadre d'une formation professionnelle.

Tous droits réservés - 2025
