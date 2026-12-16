# Paroles + Traduction — installation (≈ 15 min, une seule fois)

## 1. Mettre l'app en ligne (GitHub Pages, gratuit)
1. Crée un compte sur github.com, puis un dépôt **public** nommé `paroles`.
2. « Add file » → « Upload files » : dépose `index.html`, `manifest.webmanifest` et `icon.png`. Valide (« Commit »).
3. Settings → Pages → Branch : `main`, dossier `/ (root)` → Save.
4. Après 1 à 2 minutes, ton app est en ligne à l'adresse `https://TON-PSEUDO.github.io/paroles/`.

## 2. Créer l'accès Spotify
1. Va sur developer.spotify.com/dashboard (connecte-toi avec ton compte Spotify) → « Create app ».
2. Nom et description : ce que tu veux. Coche **Web API**.
3. Dans **Redirect URIs**, colle exactement `https://TON-PSEUDO.github.io/paroles/` (avec le `/` à la fin). Enregistre.
4. Dans « User Management », ajoute ton propre e-mail Spotify.
5. Copie le **Client ID** (pas le Client Secret, il ne sert pas).

## 3. Installer sur l'iPhone
1. Ouvre l'adresse de l'app dans **Safari**.
2. Partager → « Sur l'écran d'accueil ».
3. Ouvre l'app **depuis l'icône**, colle le Client ID, puis « Se connecter à Spotify ».
   (La connexion se fait dans l'app installée : Safari et l'app de l'écran d'accueil ne partagent pas leurs données.)

## Utilisation
- Lance une musique sur Spotify, puis ouvre l'app : les paroles défilent, avec la traduction en vert dessous.
- Anglais → français, français → anglais, autre langue → anglais.
- **Aa** : masque/affiche la traduction (pour t'entraîner à comprendre sans aide).
- **−0,5 s / +0,5 s** : recale les paroles si elles sont en avance ou en retard.
- L'écran reste allumé tant que l'app est ouverte.

## Limites
- Paroles : base gratuite LRCLIB. Certains titres n'y sont pas, ou sans synchronisation (affichage fixe).
- Traduction : service gratuit de Google Traduction (non officiel), avec MyMemory en secours. Chaque chanson n'est traduite qu'une fois, puis gardée en mémoire.
- L'app doit être ouverte : elle ne s'affiche pas par-dessus Spotify.
