# FOCUS — v6

Jeu de concentration visuelle : repère le point jaune, suis-le des yeux pendant qu'il se fond
parmi les autres, puis désigne-le au bon moment. Mode **Solo** et mode **Multijoueur à
élimination progressive**, jouable depuis un téléphone ou une tablette.

by **twagirumukiza**

---

### Nouveautés v5

En **mode multijoueur uniquement**, le bouton STOP est supprimé et remplacé par :
- un **minuteur d'observation** (2 à 10 s, choisi par l'hôte) au bout duquel les
  points se figent automatiquement pour tout le monde ;
- un **temps de réponse** qui suit (3 à 5 s, choisi par l'hôte) pendant lequel
  chaque joueur doit cliquer sur le bon point, sous peine d'élimination.

Le mode **Solo** n'est pas affecté : le bouton STOP y reste inchangé.

Le multijoueur utilise maintenant une **connexion Firebase réelle (authentification
anonyme)** au lieu d'un simple identifiant local — les règles de sécurité de la base de
données exigent cette connexion pour lire ou écrire un salon.

### Nouveautés v6

Le mode **Solo** a maintenant une **progression par niveaux** : 5 victoires
d'affilée font passer au niveau supérieur, ce qui augmente automatiquement le
nombre de points et la vitesse. Une défaite ne fait pas redescendre de niveau,
elle remet seulement la série en cours à zéro. Le niveau repart à 1 à chaque
nouvelle partie (menu ou changement de réglages), mais se poursuit tant qu'on
reste sur "Rejouer".

---

## 1. Installer le projet sur GitHub Pages (gratuit, sans serveur)

1. Crée un nouveau dépôt GitHub (public), par exemple `focus-game`.
2. Mets-y les fichiers de ce projet tels quels, à la racine :
   - `index.html`
   - `manifest.json`
   - `icon.svg`
   - `firebase-config.js`
   - `database.rules.json`
   - `README.md`
3. Dans le dépôt : **Settings → Pages**.
4. Sous "Build and deployment", choisis **Source: Deploy from a branch**, branche `main`, dossier `/root`.
5. Enregistre. Après 1 à 2 minutes, ton jeu sera en ligne à une adresse du type :
   `https://TON-PSEUDO-GITHUB.github.io/focus-game/`
6. Ouvre cette adresse depuis un téléphone ou une tablette : le jeu fonctionne directement
   dans le navigateur. Sur iOS/Android, tu peux utiliser "Ajouter à l'écran d'accueil"
   pour l'installer comme une app.

Le mode **Solo** fonctionne immédiatement, sans aucune configuration supplémentaire.

---

## 2. Activer le mode Multijoueur (Firebase, gratuit)

Le multijoueur a besoin d'une base de données en ligne pour synchroniser les joueurs en
temps réel. On utilise **Firebase Realtime Database** (offre gratuite "Spark", largement
suffisante pour jouer entre amis).

### Étapes

1. Va sur [https://console.firebase.google.com](https://console.firebase.google.com) et
   connecte-toi avec un compte Google.
2. Clique sur **Ajouter un projet**, donne-lui un nom (ex. `focus-game`), suis les étapes
   (tu peux désactiver Google Analytics, ce n'est pas nécessaire).
3. Une fois le projet créé, dans le menu de gauche : **Build → Authentication**.
4. Onglet **Sign-in method** → active la méthode **Anonyme** (bouton "Activer" puis
   Enregistrer). C'est indispensable : depuis la v5, le jeu exige une connexion
   Firebase réelle (même anonyme) pour accéder au multijoueur — sans ça, la création
   ou l'entrée dans une partie échoue avec une erreur d'authentification.
5. Retourne dans le menu de gauche : **Build → Realtime Database**.
6. Clique sur **Créer une base de données**. Choisis une région proche de toi, puis
   démarre en **mode test** (règles ouvertes temporairement).
7. Une fois la base créée, va dans l'onglet **Règles** de la Realtime Database, remplace
   le contenu par celui du fichier `database.rules.json` fourni dans ce projet, puis
   **Publier**.
8. Retourne dans **Paramètres du projet** (icône ⚙ en haut à gauche) → onglet
   **Général** → section **Vos applications**. Clique sur l'icône Web `</>`.
9. Donne un nom à l'application (ex. `focus-web`), pas besoin de configurer Firebase
   Hosting (on utilise déjà GitHub Pages). Clique sur **Enregistrer l'application**.
10. Firebase affiche un objet JavaScript `firebaseConfig` qui ressemble à ceci :
   ```js
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "focus-game-xxxx.firebaseapp.com",
     databaseURL: "https://focus-game-xxxx-default-rtdb.firebaseio.com",
     projectId: "focus-game-xxxx",
     storageBucket: "focus-game-xxxx.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef"
   };
   ```
11. Ouvre le fichier `firebase-config.js` de ton projet, et remplace les valeurs
   `"REMPLACE_MOI"` par les vraies valeurs copiées à l'étape précédente.
12. Enregistre, mets à jour ton dépôt GitHub (commit + push). GitHub Pages se met à jour
    automatiquement en une minute ou deux.

Le mode **Jouer en ligne** est maintenant fonctionnel : un joueur crée une partie et
obtient un code à 5 caractères (ou un lien à partager), les autres rejoignent avec ce
code depuis leur propre téléphone/tablette.

> ⚠️ Les règles `database.rules.json` fournies exigent une connexion Firebase (même
> anonyme) pour lire ou écrire dans un salon — c'est mieux que des règles totalement
> ouvertes, mais ça reste un accès partagé par code de salon, pas un contrôle fin par
> joueur. Un joueur techniquement averti connaissant le code d'un salon pourrait encore
> en modifier le contenu. Adapté à un jeu entre proches, mais ne mets jamais
> d'informations sensibles dans ce projet.

---

## 3. Règles du mode Multijoueur (élimination progressive) — v5

1. L'hôte, sur l'écran **Créer une partie**, choisit :
   - le **nombre de points de départ**,
   - la **vitesse de départ**,
   - un **minuteur d'observation** (2 à 10 s),
   - un **temps de réponse** (3 à 5 s).
2. L'hôte partage le **code** (ou le **lien d'invitation**) affiché dans la salle
   d'attente. Les autres joueurs rejoignent depuis leur appareil.
3. L'hôte lance la partie quand tout le monde est prêt (2 joueurs minimum).
4. Chaque manche est jouée en même temps par tous les joueurs encore en course.
   Il n'y a **plus de bouton STOP** : une fois le minuteur d'observation écoulé,
   les points se figent **automatiquement**.
5. Chaque joueur doit alors cliquer sur le bon point avant la fin du **temps de
   réponse**. Un mauvais point — ou une absence de réponse à temps — élimine le
   joueur ; la partie continue pour les autres.
6. À chaque manche, le nombre de points et la vitesse **augmentent progressivement**
   (le minuteur d'observation et le temps de réponse restent ceux choisis au départ).
7. La partie se termine dès qu'il ne reste **plus qu'un seul joueur** : il remporte
   la partie. L'hôte peut relancer une nouvelle partie avec les mêmes joueurs depuis
   l'écran de fin.

---

## 4. Structure du projet

```
focus-game/
├── index.html            → tout le jeu (design, moteur solo, moteur multijoueur)
├── firebase-config.js     → tes clés Firebase (à remplir, voir section 2)
├── database.rules.json    → règles de sécurité à coller dans Firebase
├── manifest.json          → permet l'installation sur écran d'accueil (mobile/tablette)
├── icon.svg               → icône de l'application
└── README.md               → ce fichier
```

## 5. Limites connues (prévues pour une v5)

- Si l'hôte quitte une partie en cours, il n'y a pas encore de transfert automatique
  de l'hôte à un autre joueur.
- La synchronisation du départ de chaque manche se base sur l'horloge de chaque
  appareil (léger décalage possible si les horloges des téléphones sont mal réglées).
- Pas de reconnexion automatique après une coupure réseau en pleine manche.
