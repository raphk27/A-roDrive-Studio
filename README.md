# 🏎️✈️ Pistons & Réacteurs — Monde Ouvert RPG

**Pistons & Réacteurs** est un jeu de rôle d'aventure et de collection inspiré de l'univers *Pokémon*, entièrement dédié au monde de l'**Automobile** et de l'**Aéronautique**. Conçu en HTML5/Canvas sans aucune dépendance externe, il se joue aussi bien sur ordinateur que sur mobile (**iPhone & Android**) en mode plein écran natif (PWA).

---
 
## 🌟 Fonctionnalités Principales

* **Deux Carrières Distinctes au Choix :**
  * 🚗 **Branche Automobile :** Prends le départ avec un modeste véhicule de collection et progresse de ville en ville à travers 12 régions variées.
  * 🛩️ **Branche Aéronautique :** Décolle aux commandes d'un premier appareil à hélice et explore 12 secteurs aériens jusqu'aux plus hautes altitudes.
* **Exploration Monde Ouvert & Mode Piéton :**
  * Conduis ou pilote en vue perspective 3D avec un cycle dynamique jour / crépuscule / nuit.
  * **Sors de ton véhicule** (`🚶 Sortir`) à tout moment pour marcher librement, discuter avec les habitants (`A · Parler`), accepter des missions et explorer les environs.
* **Propriété Évolutive (`🏠 Villa`) :**
  * Améliore ta résidence personnelle sur **6 niveaux** grâce aux crédits gagnés au fil de ton aventure et de tes livraisons.
* **Combats Tactiques & Collection (`🔴 Méca-Sphères`) :**
  * Système d'affinités stratégiques : **Puissance > Technique > Aéro > Puissance**.
  * Affronte des rivaux sur la route, capture des machines sauvages pour former ton **équipe de 3 véhicules**, et collectionne les **12 Badges** des Arènes.
* **Atelier de Personnalisation (`🎨 Custom`) :**
  * Peinture libre, bandes racing, ailerons aérodynamiques et néons sous châssis pour créer un style unique.
* **Quêtes Annexes & Fonctionnalités Sociales :**
  * Livraisons de colis inter-villes (`📦 Quêtes`), défis chronométrés, système de **Parrainage** (`PARRAIN-XXXXX`), sauvegarde portable par code (`PKS-...`) et boutique de soutien cosmétique 100 % facultative.

---

## 🎮 Commandes de Jeu

| Touche / Bouton | Action |
| :--- | :--- |
| **`X` / Flèche Haut** | Accélérer (en véhicule) ou marcher vers l'avant (à pied) |
| **`B` / Flèche Bas** | Freiner / Reculer |
| **`A` / Entrée** | Parler aux personnages à proximité, interagir avec sa Villa ou entrer en ville |
| **`Y` / Minimap** | Ouvrir le **PokéNav** (Carte, Custom, Villa, Quêtes, Garage, Social) |
| **Glisser sur l'écran** | Diriger le véhicule ou le personnage à gauche / à droite |

---

## 📱 Installer sur Téléphone (Plein Écran sans barre navigateur)

Le jeu est configuré comme une **Progressive Web App (PWA)** pour masquer automatiquement les barres d'adresse sur mobile :

### Sur iPhone / iPad (via Safari)
1. Ouvre l'URL GitHub Pages du jeu dans **Safari**.
2. Touche l'icône **Partager** (carré avec flèche vers le haut).
3. Sélectionne **« Sur l'écran d'accueil »**, puis **« Ajouter »**.
4. Lance le jeu depuis ton écran d'accueil pour profiter du mode plein écran natif.

### Sur Android (via Chrome)
1. Ouvre l'URL du jeu dans **Google Chrome**.
2. Appuie sur le menu **`⋮`** en haut à droite.
3. Sélectionne **« Ajouter à l'écran d'accueil »** ou **« Installer l'application »**.

---

## 🚀 Déploiement sur GitHub Pages

1. Place les fichiers `index.html` et `README.md` à la racine de ton dépôt GitHub.
2. Va dans **Settings** > **Pages** de ton dépôt.
3. Sous **Build and deployment**, choisis la branche `main` et le dossier `/ (root)`, puis clique sur **Save**.
4. Ton jeu sera accessible en ligne quelques secondes plus tard à l'adresse `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

---

## 🛠️ Technologies Utilisées

* **HTML5 Canvas 2D** (rendu perspective pseudo-3D temps réel à 60 FPS)
* **CSS3 Responsive & Safe-Area** (adaptation automatique aux encoches iPhone/Android)
* **JavaScript Vanilla (ES6+)** (aucune bibliothèque externe requise)
* **Web Audio API** (synthétiseur sonore intégré pour les bruitages et musiques dynamiques)
* **LocalStorage & Encodage Base64** (sauvegarde automatique et transfert de compte inter-appareils)
