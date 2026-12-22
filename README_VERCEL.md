# Déployer MONO sur Vercel (sans badge)

1. Extrais ce `.zip` dans un dossier (ex. `mono-vercel`).
2. **Méthode la plus simple (via GitHub)** :
   - Crée un dépôt gratuit sur GitHub et importe tous les fichiers de ce dossier à la racine (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `vercel.json`).
   - Connecte-toi sur [vercel.com](https://vercel.com/), clique sur **Add New → Project**, choisis ton dépôt et clique sur **Deploy** (aucune commande de build nécessaire).
3. **Méthode rapide (en ligne de commande, si Node.js est installé)** :
   ```bash
   npx vercel --prod
   ```
