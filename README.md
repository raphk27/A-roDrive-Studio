# 🏎️✈️ Pistons & Réacteurs — Monde Ouvert RPG

**Pistons & Réacteurs** est un jeu de rôle d'aventure et de collection inspiré de l'univers *Pokémon*, entièrement dédié au monde de l'**Automobile** et de l'**Aéronautique**. Conçu en HTML5/Canvas sans aucune dépendance externe, il se joue aussi bien sur ordinateur que sur mobile (**iPhone & Android**) en mode plein écran natif (PWA).

---

## 🌟 Fonctionnalités Principales

* **Deux Carrières Complètes :**
  * 🚗 **Branche Automobile :** Démarre avec un *Tacot Rouillé 1984 (N.3)* et grimpe jusqu'à l'*Hypercar Apex Carbon (N.50)* à travers 12 régions mythiques (*Bourg-Piston, Spa-Francorchamps, Nürburgring, Monaco, Stelvio, Tokyo...*).
  * 🛩️ **Branche Aéronautique :** Décolle aux commandes d'un *Coucou à Hélice 1946 (N.3)* et évolue jusqu'au *Furtif Zone-51 (N.50)* (*Base Edwards, Zone 51, Stratosphère, Pôle Nord, Citadelle Céleste...*).
* **Exploration Monde Ouvert & Mode Piéton :**
  * Conduis ou pilote en vue perspective 3D avec cycle jour/crépuscule/nuit.
  * **Sors de ton véhicule** (`🚶 Sortir`) à tout moment pour marcher librement, parler aux habitants (`A · Parler`), accepter des missions et visiter ta propriété.
* **Maison / Villa Évolutive (`🏠 Villa`) :**
  * Fais évoluer ta propriété sur **6 niveaux** (de la *Cabane en bois* jusqu'au *Domaine Légendaire avec piscine et piste privée*) grâce aux crédits gagnés en mission.
* **Combats Tactiques & Capture (`🔴 Méca-Sphères`) :**
  * Système d'affinités stratégiques : **Puissance > Technique > Aéro > Puissance**.
  * Affronte des rivaux, capture des véhicules ou avions sauvages pour composer ton **équipe de 3 machines**, et décroche les **12 Badges** pour affronter le Professeur Kármán à la Ligue.
* **Atelier de Personnalisation Illimité (`🎨 Custom`) :**
  * Peinture personnalisée, bandes racing, ailerons aérodynamiques et néons sous châssis.
* **Quêtes Annexes, Circuits & Social :**
  * Livraisons de colis inter-villes (`📦 Quêtes`), essais chronométrés sur *Spa*, le *Nürburgring* ou la *Zone 51*, système de **Parrainage** (`PARRAIN-XXXXX`), sauvegarde portable par code (`PKS-...`) et boutique de soutien cosmétique 100 % facultative.

---

## 🎮 Commandes de Jeu

| Touche / Bouton | Action |
| :--- | :--- |
| **`X` / Flèche Haut** | Accélérer (en véhicule) ou marcher vers l'avant (à pied) |
| **`B` / Flèche Bas** | Freiner / Reculer |
| **`A` / Entrée** | Parler aux PNJ à proximité, interagir avec sa Villa ou entrer en ville |
| **`Y` / Minimap** | Ouvrir le **PokéNav** (Carte des 12 villes, Custom, Villa, Quêtes, Garage) |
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
