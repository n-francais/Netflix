# Netflix - Programmation JavaScript
**Nina Français**

---

##  Objectif du projet

Créer une plateforme de streaming vidéo type Netflix en maîtrisant les fondamentaux de JavaScript ! Ce projet vous permettra de construire une interface interactive pour parcourir, rechercher et afficher des contenus multimédias.

---

## Parcours d'apprentissage

Chaque module vous apporte les compétences nécessaires pour construire votre plateforme :

# Généralités - Les fondations de votre Netflix
- Variables et types de données
- Opérateurs et structures de contrôle
- Fonctions et portée
- Manipulation de tableaux et objets

**Application dans le projet Netflix :**
-  Gérer les catalogues de films et séries (tableaux d'objets)
-  Implémenter la logique de recherche et de filtrage
-  Calculer les notes moyennes et statistiques
-  Créer des recommandations basiques

---

# DOM - Document Object Model - L'interface utilisateur
- Sélection d'éléments
- Modification du contenu et des styles
- Gestion des événements
- Création et suppression d'éléments

**Application dans le projet Netflix :**
-  Créer dynamiquement les cartes de films/séries
-  Gérer les interactions (clic, survol, défilement)
-  Afficher/masquer les détails d'un contenu
-  Construire un carrousel de vignettes
-  Rendre l'interface responsive et interactive

---

# Ajax - Appels API - Les données en temps réel
- Requêtes HTTP asynchrones
- Manipulation des données JSON
- Intégration dans l'interface
- Objectif final : Exercice "Régions" (TP3-AJAX)

**Application dans le projet Netflix :**
- Récupérer les données depuis une API de films (TMDb, OMDb...)
- Charger dynamiquement les contenus sans recharger la page
- Afficher les informations détaillées (synopsis, cast, bande-annonce)
- Mettre à jour le catalogue en temps réel


# Le résultat final

À la fin de ce parcours, vous aurez créé une plateforme capable de :
-  Afficher un catalogue de contenus multimédias
-  Rechercher et filtrer par catégorie, genre, note...
-  Présenter les détails de chaque film/série
-  Récupérer des données depuis des API externes
-  Offrir une expérience utilisateur fluide et moderne

---

# Architecture complète d'un projet Netflix

## Front-end développement
**La vitrine de votre plateforme**

Le front-end est ce que vos utilisateurs voient et avec quoi ils interagent. C'est la partie visible de votre Netflix.

**Technologies utilisées :**
- **HTML5** : Structure des pages (grilles de films, lecteur vidéo, profils)
- **CSS3** : Design moderne et responsive (Netflix-like dark theme)
- **JavaScript** : Interactivité et dynamisme de l'interface

**Fonctionnalités à développer :**
- **Page d'accueil** : Bannière principale avec film mis en avant
- **Carrousels horizontaux** : Navigation par catégories (Tendances, Nouveautés, Films d'action...)
- **Barre de recherche** : Filtrage instantané des contenus
- **Cartes interactives** : Survol pour afficher aperçu et informations
- **Lecteur vidéo** : Interface de lecture avec contrôles personnalisés
- **Gestion de profils** : Sélection et personnalisation des utilisateurs
- **Design responsive** : Adaptation mobile, tablette, desktop

---

## Back-end développement
**Le moteur de votre plateforme**

Le back-end gère la logique métier, les traitements et la communication entre le front-end et la base de données.

**Technologies possibles :**
- **Node.js + Express** : Serveur JavaScript pour API REST
- **PHP / Laravel** : Alternative robuste pour l'API
- **Python / Django / Flask** : Pour des recommandations avancées

**Fonctionnalités à développer :**
- **Authentification** : Inscription, connexion, gestion de sessions
- **Gestion des profils** : CRUD des profils utilisateurs
- **API des contenus** : Endpoints pour récupérer films, séries, détails
- **Moteur de recherche** : Algorithmes de filtrage et tri
- **Système de recommandations** : Suggestions basées sur l'historique
- **Analytics** : Suivi des vues, temps de visionnage, préférences
- **Gestion du catalogue** : Ajout, modification, suppression de contenus
- **Sécurité** : Validation des données, protection contre les injections
- **API externes** : Intégration TMDb, OMDb pour enrichir les métadonnées

---

## Database management
**Le coffre-fort de vos données**

La base de données stocke toutes les informations de votre plateforme de manière structurée et sécurisée.

**Technologies possibles :**
- **MySQL / PostgreSQL** : Bases relationnelles classiques
- **MongoDB** : Base NoSQL pour flexibilité des données
- **Redis** : Cache pour optimiser les performances

**Structure des données :**

**Table `users` (Utilisateurs)**
- Identifiants, email, mot de passe crypté
- Informations d'abonnement
- Préférences utilisateur

**Table `profiles` (Profils)**
- Nom du profil, avatar
- Historique de visionnage
- Liste de favoris ("Ma liste")

**Table `movies` (Films)**
- Titre, description, synopsis
- Genre, durée, année de sortie
- Affiche, bande-annonce
- Note moyenne, nombre de vues

**Table `series` (Séries)**
- Informations similaires aux films
- Saisons et épisodes associés

**Table `categories` (Catégories)**
- Genres : Action, Comédie, Drame...
- Mood : Suspense, Feel-good...
- Collections : Marvel, Disney...

**Table `viewing_history` (Historique)**
- Lien user/contenu
- Progression de visionnage
- Horodatage

**Table `ratings` (Évaluations)**
- Notes et avis des utilisateurs
- Système de likes/dislikes

**Fonctionnalités clés :**
- **Requêtes optimisées** : Index pour recherches rapides
- **Relations** : Liaisons entre tables (foreign keys)
- **Backup réguliers** : Sauvegarde des données
- **Scalabilité** : Gestion de gros volumes de données
- **Sécurité** : Chiffrement des données sensibles

---

## L'intégration des trois couches

```
┌─────────────────────────────────────────────────┐
│           FRONT-END (JavaScript)                │
│  Interface utilisateur + Interactions           │
└──────────────────┬──────────────────────────────┘
                   │ API REST (JSON)
                   ↓
┌─────────────────────────────────────────────────┐
│        BACK-END (Node.js / PHP / Python)        │
│  Logique métier + Authentification + API        │
└──────────────────┬──────────────────────────────┘
                   │ SQL Queries
                   ↓
┌─────────────────────────────────────────────────┐
│      DATABASE (MySQL / MongoDB)                 │
│  Stockage des données                           │
└─────────────────────────────────────────────────┘
```

**Exemple de flux complet :**
1.  L'utilisateur clique sur un film (Front-end)
2.  Requête AJAX envoyée au serveur (API)
3.  Le back-end traite la demande et interroge la BDD
4.  La base de données retourne les informations
6.  Le front-end affiche les détails du film

---

## 🏠 Anatomie d'une page d'accueil parfaite

### 🎯 Vue d'ensemble
La page d'accueil est la vitrine de votre plateforme. Elle doit captiver l'utilisateur dès les premières secondes et lui offrir une navigation intuitive vers les contenus qui l'intéressent.

---

###  Structure de la page (de haut en bas)

####  **Header fixe (Navigation principale)**

**Éléments essentiels :**
- **Logo cliquable** : Retour à l'accueil
- **Menu de navigation** : Accueil, Séries, Films, Nouveautés, Ma Liste
- **Barre de recherche** : Accessible via une icône 🔍
- **Notifications** : Icône 🔔 pour nouveautés et recommandations
- **Profil utilisateur** : Avatar avec dropdown (Changer de profil, Paramètres, Déconnexion)
- **Background semi-transparent** : S'assombrit au scroll pour lisibilité
- **Position fixe** : Toujours visible même en scrollant

---

#### 2️⃣ **Hero Banner (Bannière principale)**

**Caractéristiques clés :**
- **Image plein écran** : Photo haute résolution du contenu mis en avant
- **Gradient de fond** : Transition douce vers le bas pour intégrer les carrousels
- **Overlay sombre** : Sur le texte pour garantir la lisibilité
- **Titre accrocheur** : Grande typographie impactante
- **Métadonnées** : Note, année, durée, catégorie (badges discrets)
- **Synopsis court** : 2-3 lignes maximum pour piquer la curiosité
- **CTA principaux** :
  - Bouton **"▶ Lecture"** (blanc, très visible) → Lance immédiatement
  - Bouton **"+ Ma Liste"** (transparent avec bordure) → Ajoute aux favoris
  - Bouton **"ⓘ Plus d'infos"** → Ouvre la page détaillée
- **Auto-rotation** : Change de contenu toutes les 8-10 secondes (optionnel)
- **Barre de progression** : Indique l'avancement de l'auto-rotation

---

#### 3️⃣ **Carrousels de contenus (Sections scrollables)**

**Organisation stratégique :**


**Ordre optimal des sections :**
1. **"Continuer à regarder"** (si applicable) → Personnalisation immédiate
2. **"Tendances actuellement"** → Effet de popularité/FOMO
3. **"Top 10 [Pays]"** → Classement avec numéros géants
4. **"Nouveautés"** → Contenus récemment ajoutés
5. **"Ma liste"** (si des contenus) → Accès rapide aux favoris
6. **Recommandations personnalisées** → "Parce que vous avez aimé..."
7. **Catégories par genre** → Action, Comédie, Thriller, Documentaires...
8. **Collections thématiques** → "Soirée en famille", "Films oscarisés"...

---

**Fonctionnalités des cartes de contenu :**

```



**Interactions au survol :**
- **Zoom smooth** : Agrandissement de 120-150% (scale + z-index)
- **Apparition d'infos** : Titre, note, durée, genre
- **Boutons d'action rapide** :
  - ▶ **Lecture instantanée**
  - ➕ **Ajouter à ma liste**
  - 👍 **J'aime** / 👎 **Je n'aime pas**
  - ⬇️ **Développer pour plus d'infos**
- **Ombre portée** : Pour détacher la carte
- **Délai de 500ms** : Évite les survols accidentels
- **Lecture auto bande-annonce** : Après 2s de survol (optionnel)

---

#### 4️⃣ **Footer (Pied de page)**


**Éléments :**
- Liens utiles et légaux
- Sélecteur de langue
- Réseaux sociaux
- Design sobre et minimaliste

---

### Design & UX

**Palette de couleurs :**
- **Background principal** : `#141414` (noir profond)
- **Texte principal** : `#FFFFFF` (blanc pur)
- **Texte secondaire** : `#B3B3B3` (gris clair)
- **Accent/CTA** : `#E50914` (rouge Netflix)
- **Hover** : `#FFFFFF` (blanc éclatant)

**Typographie :**
- **Titres** : Netflix Sans / Helvetica Bold (32-48px)
- **Corps** : Netflix Sans / Helvetica Regular (14-18px)
- **Métadonnées** : 12-14px

**Animations & transitions :**
- **Scroll fluide** : Smooth scrolling natif
- **Lazy loading** : Chargement images au fur et à mesure
- **Transitions** : 300ms ease-in-out pour tous les hovers
- **Parallaxe léger** : Sur le hero banner (optionnel)
- **Skeleton screens** : Pendant le chargement des cartes

**Responsive Design :**
- **Desktop** : 5-7 cartes visibles par carrousel
- **Tablette** : 3-4 cartes visibles
- **Mobile** : 2-3 cartes visibles avec swipe horizontal

---

### ⚡ Performance & Optimisation

**Techniques essentielles :**
- **Lazy loading images** : `loading="lazy"` sur les images
- **WebP avec fallback** : Formats d'images optimisés
- **Infinite scroll** : Chargement progressif des carrousels
- **Debouncing** : Sur les événements de scroll
- **Virtual scrolling** : Pour les longues listes
- **CDN** : Pour les assets statiques
- **Compression** : Minification CSS/JS
- **Cache intelligent** : Service Workers pour offline
