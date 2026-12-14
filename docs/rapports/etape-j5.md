# Rapport d'étape – jalon 5 (14/12/2026)

## Fait

- **Poste et outils :** Windows 11 Famille, Docker Desktop, Node.js 24, Git, dépôt GitHub
  `projet-certifiant`, VS Code.
- **Front :** projet Vite créé dans `front/`, avec Tailwind CSS 4 et un thème
  issu de la charte graphique (couleurs, polices, rayon des cartes déclarés
  dans `src/style.css`), ESLint et Prettier . Scripts disponibles : `dev`,
  `build`, `preview`, `lint`, `format`, `format:check`.
- **Conteneurs :** trois services dans `compose.yaml` : `front` (interface),
  `db` (MySQL 8.4, avec un volume pour conserver les données) et `adminer`
  (consultation de la base). Les mots de passe sont dans un fichier `.env`
  non versionné, avec un modèle `.env.example`.
- **Fichiers de configuration du dépôt :** `.gitignore` (`node_modules`,
  `dist`, `.env`), `.gitattributes`, `.editorconfig`, `.prettierrc`,
  `.prettierignore`.
- **Documentation :** `README.md` avec l'objectif de produit, les prérequis,
  l'installation, les scripts, l'organisation du dépôt et la définition de
  « terminé » ; fiches de veille sur Vite et sur Tailwind CSS ; bloc
  « Environnement technique » du dossier de projet.

## Reste à faire

- **User stories :** les 15 user stories du Product Backlog restent toutes à
  faire, soit 64 points.

## Écarts

- Rien pour cette étape.

## Obstacles

- Rien pour cette étape.

## Décisions et questions

- **Décisions :**

- Le premier sprint se limite à ce qui se fait en HTML, CSS et JavaScript :
  pages publiques et validation des formulaires. La vraie connexion arrivera
  avec le serveur.
