# 🎮 Deestore Gaming

> **La boutique en ligne dédiée aux gamers — Équipez-vous pour gagner.**

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Statut](https://img.shields.io/badge/Statut-Actif-00e5ff?style=flat)

-----

## 📌 Présentation

**Deestore Gaming** est un site e-commerce fictif spécialisé dans la vente de périphériques gaming haut de gamme. Il a été conçu dans le cadre d’un projet marketing avec pour objectif de présenter un nouveau produit vedette — la **Logitech G502 X Plus** — et de convertir les visiteurs en acheteurs grâce à une interface moderne et immersive.

Le site est entièrement construit en **HTML, CSS et JavaScript vanilla**, sans aucun framework, dans un **fichier unique autonome**.

-----

## 🚀 Fonctionnalités

### 🛍️ Boutique

- Catalogue de **12 produits** répartis en 4 catégories : Souris, Claviers, Casques, Écrans
- **Filtrage dynamique** par catégorie sans rechargement de page
- Fiches produits avec nom, image, description, note, prix et badge (Best Seller, Nouveau, Promo)
- **Panier interactif** avec compteur, total cumulé et notification toast

### 🖱️ Produit vedette — Logitech G502 X Plus

- Section dédiée avec fiche technique complète (DPI, autonomie, switches, RGB…)
- Prix barré avec badge de réduction (-18%)
- Visuel animé avec tags flottants

### 🌌 Design & Animations

- **Fond galaxie** en arrière-plan fixe (Unsplash)
- Effet **scanlines** façon écran CRT
- **Canvas d’étoiles animées** (scintillement procédural)
- Curseur personnalisé néon cyan
- Animations au scroll (reveal progressif)
- Compteurs chiffrés animés au chargement de la section hero
- Anneaux lumineux rotatifs et effet float sur les images produits

### 📱 Responsive

- Navigation avec **menu burger** sur mobile
- Grille produits adaptative (`auto-fill`)
- Sections réorganisées sur tablette et mobile

### 📧 Newsletter

- Formulaire d’inscription avec validation email
- Code promo affiché à la soumission : `DEEGAMING10`

-----

## 🗂️ Structure du projet

```
deestore/
└── deestore.html       # Fichier unique — HTML + CSS + JS intégrés
```

> Le projet est volontairement condensé en un seul fichier pour faciliter le déploiement et le partage.

-----

## 🛒 Catalogue produits

|Catégorie|Produit                      |Prix    |
|---------|-----------------------------|--------|
|🖱️ Souris |Logitech G502 X Plus ⭐       |139,99 €|
|🖱️ Souris |Razer DeathAdder V3          |89,99 € |
|🖱️ Souris |Logitech G Pro X Superlight 2|119,99 €|
|🖱️ Souris |SteelSeries Aerox 5 Wireless |99,99 € |
|⌨️ Clavier|SteelSeries Apex Pro TKL     |199,99 €|
|⌨️ Clavier|Corsair K100 RGB             |229,99 €|
|⌨️ Clavier|Razer BlackWidow V4 Pro      |249,99 €|
|🎧 Casque |HyperX Cloud Alpha Wireless  |129,99 €|
|🎧 Casque |SteelSeries Arctis Nova Pro  |299,99 €|
|🎧 Casque |Razer BlackShark V2 Pro      |149,99 €|
|🖥️ Écran  |ASUS ROG Swift PG279QM       |649,99 €|
|🖥️ Écran  |Samsung Odyssey G7 32”       |549,99 €|
|🖥️ Écran  |LG UltraGear 27GP850         |399,99 €|

-----

## ⚙️ Technologies utilisées

|Technologie             |Usage                                 |
|------------------------|--------------------------------------|
|**HTML5**               |Structure sémantique du site          |
|**CSS3**                |Mise en page, animations, responsive  |
|**JavaScript ES6+**     |Interactivité, panier, filtres, canvas|
|**Google Fonts**        |Polices Orbitron & Exo 2              |
|**Unsplash**            |Images produits libres de droits      |
|**Canvas API**          |Génération des étoiles animées        |
|**IntersectionObserver**|Animations au scroll et compteurs     |

-----

## 🖥️ Lancer le projet

Aucune installation requise. Il suffit d’ouvrir le fichier dans un navigateur :

```bash
# Option 1 — double-clic sur le fichier
deestore.html

# Option 2 — via un serveur local (recommandé pour éviter les restrictions CORS)
npx serve .
# ou
python -m http.server 8000
```

Puis ouvrir `http://localhost:8000` dans votre navigateur.

-----

## 📐 Sections du site

|Section          |Description                                          |
|-----------------|-----------------------------------------------------|
|**Hero**         |Accroche principale avec stats animées et visuel G502|
|**Nouveauté**    |Fiche complète Logitech G502 X Plus                  |
|**Catalogue**    |12 produits filtrables par catégorie                 |
|**Pourquoi nous**|4 arguments de confiance (livraison, sécurité…)      |
|**Newsletter**   |Formulaire d’inscription avec code promo             |
|**Footer**       |Liens légaux et identité de marque                   |

-----

## 🎨 Charte graphique

|Élément           |Valeur                            |
|------------------|----------------------------------|
|Couleur principale|`#00e5ff` — Cyan néon             |
|Couleur secondaire|`#7c4dff` — Violet                |
|Couleur d’alerte  |`#ff1744` — Rouge                 |
|Fond              |`#04040e` — Noir profond + galaxie|
|Typographie titres|Orbitron (Google Fonts)           |
|Typographie corps |Exo 2 (Google Fonts)              |

-----

## 📋 Objectifs du projet (GOMYCODE)

Ce projet a été réalisé en suivant les étapes suivantes :

1. ✅ Définir un nom de produit — **Logitech G502 X Plus**
1. ✅ Rassembler des images gratuites — via **Unsplash**
1. ✅ Créer une page d’accueil — section **Hero** avec animations
1. ✅ Créer des pages de fonctionnalités — sections Catalogue & Pourquoi nous
1. ✅ Créer une page de destination — section **Nouveauté G502** optimisée conversion

-----

## 👤 Auteur

Projet réalisé par **David Jared Paul Henri** — Étudiant GOMYCODE

-----

*© 2024 Deestore Gaming. Tous droits réservés.*