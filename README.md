# Memory photos

Un jeu de memory pour les enfants, à jouer sur iPhone, iPad, Android ou ordinateur.

- **Trois thèmes** : vos propres photos, les lettres de l'alphabet (avec option majuscule/minuscule) ou des animaux.
- **De 6 à 20 paires.**
- **De 1 à 4 joueurs**, avec leurs prénoms et leurs scores.
- **Fonctionne sans connexion** une fois installé.
- **Vos photos restent sur l'appareil** : elles sont stockées dans le navigateur et ne sont envoyées nulle part.

## Mettre le jeu en ligne avec GitHub Pages

1. Créez un dépôt sur GitHub (par exemple `memory-photos`), en mode **Public**.
2. Déposez-y tous les fichiers de ce dossier, à la racine du dépôt (bouton **Add file > Upload files**).
3. Dans le dépôt, ouvrez **Settings > Pages**.
4. Sous **Build and deployment**, choisissez **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistrez.
5. Après une ou deux minutes, le jeu est disponible à l'adresse `https://VOTRE-NOM.github.io/memory-photos/`.

## Installer le jeu sur iPhone ou iPad

1. Ouvrez l'adresse du jeu dans **Safari**.
2. Touchez le bouton **Partager**, puis **Sur l'écran d'accueil**.
3. Le jeu apparaît comme une application, en plein écran.

Sur Android, ouvrez l'adresse dans Chrome puis choisissez **Installer l'application** dans le menu.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | Le jeu complet (HTML, CSS et JavaScript, sans dépendance à installer) |
| `manifest.webmanifest` | Nom, couleurs et icônes de l'application installée |
| `sw.js` | Mise en cache pour jouer sans connexion |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes de l'application |

## Tester sur son ordinateur

Le jeu doit être servi par un petit serveur web (l'installation et le mode hors connexion ne fonctionnent pas en ouvrant directement le fichier) :

```bash
python3 -m http.server 8000
```

Puis ouvrez `http://localhost:8000`.

## Mettre à jour le jeu

Après une modification, changez le numéro de version dans `sw.js` (`memory-photos-v1` devient `memory-photos-v2`) pour que les appareils récupèrent la nouvelle version. Elle apparaît à la deuxième ouverture du jeu.
