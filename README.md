# ClubChallenge

> **Objectif de produit :** Permettre aux clubs sportifs et aux groupes d'amis de lancer des défis, de saisir leurs performances et de suivre un classement validé par un responsable, afin de rester motivés sans passer par des messageries éparpillées ni des tableaux faits à la main.

## Présentation

ClubChallenge est une application web réalisée dans le cadre de la formation Développeur Web et Web Mobile (DWWM). Un membre crée un groupe ou en rejoint un avec un code d'invitation. Le capitaine du groupe lance des défis (un jour, une semaine, un mois…), les membres saisissent leurs performances, et le classement se met à jour une fois les performances validées.

| Rôle                | Ce qu'il fait                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------ |
| Visiteur            | Découvre le site, crée un compte ou se connecte                                            |
| Membre (coéquipier) | Rejoint des groupes, saisit ses performances, consulte les classements de ses groupes      |
| Membre (capitaine)  | Crée les défis de son groupe, valide ou refuse les performances, gère le code d'invitation |
| Administrateur      | Modère le site et consulte le journal d'activité                                           |

Les groupes sont privés : un membre ne voit que les défis et les classements des groupes auxquels il appartient.

## Technologies

| Domaine        | Technologie                                            |
| -------------- | ------------------------------------------------------ |
| Interface      | HTML, CSS (Tailwind CSS), JavaScript, React            |
| Outil de build | Vite                                                   |
| Serveur        | Node.js 24 et Express                                  |
| Données        | MySQL (données métier) et MongoDB (journal d'activité) |
| Environnement  | Docker et Docker Compose                               |
| Qualité        | ESLint et Prettier                                     |
| Versionnement  | Git et GitHub (issues et GitHub Projects)              |

Le serveur Node.js et Express est ajouté aux jalons suivants : pour l'instant, le dépôt contient surtout l'interface et la configuration Docker.

## Prérequis

| Outil          | Version | Vérification                                   |
| -------------- | ------- | ---------------------------------------------- |
| Git            | récente | `git --version`                                |
| Node.js        | 24      | `node --version` (doit afficher v24)           |
| Docker Desktop | récente | `docker --version` et `docker compose version` |

- Git : https://git-scm.com/downloads
- Node.js : https://nodejs.org
- Docker Desktop : https://docs.docker.com/desktop/setup/install/windows-install/ (démarrer l'application avant de lancer `docker compose`)

## Installation et lancement

### 1. Récupérer le projet

```powershell
git clone https://github.com/florian-broudoux/clubchallenge.git
cd clubchallenge
```

### 2. Configurer les variables d'environnement

```powershell
Copy-Item .env.example .env
```

Ouvrir `.env` et y mettre ses propres mots de passe de test.

- ⚠️ Le fichier `.env` contient des mots de passe : il ne doit jamais être envoyé sur GitHub (il est listé dans `.gitignore`). Seul `.env.example`, qui ne contient que des valeurs d'exemple, est versionné.

### 3. Démarrer les services avec Docker Compose

```powershell
docker compose up -d
```

Services décrits dans `compose.yaml` : `db` (MySQL 8.4), `mongo` (MongoDB) et `adminer` (Adminer, pour consulter MySQL).

| Service                | Adresse                              |
| ---------------------- | ------------------------------------ |
| Adminer                | http://localhost:8081 (serveur `db`) |
| MySQL depuis Windows   | `localhost`, port 3307               |
| MongoDB depuis Windows | `localhost`, port 27017              |

- Vérifier : `docker compose ps`, `docker compose logs db`
- Arrêter : `docker compose down` (les données sont conservées dans les volumes)
- ⚠️ `docker compose down -v` supprime aussi les volumes : toutes les données des bases sont effacées.

### 4. Lancer l'interface en développement

```powershell
cd front
npm install
npm run dev
```

Vite affiche l'adresse du site dans le terminal (par défaut http://localhost:5173). La page se recharge toute seule à chaque modification du code.

Pour travailler uniquement sur l'interface, les étapes 1, 2 et 4 suffisent : Docker n'est utile que lorsque l'application a besoin des bases de données.

## Scripts disponibles

Dans le dossier `front` :

| Commande               | Rôle                                                           |
| ---------------------- | -------------------------------------------------------------- |
| `npm install`          | Installe les dépendances du projet                             |
| `npm run dev`          | Démarre le serveur de développement                            |
| `npm run build`        | Construit la version de production dans le dossier `dist`      |
| `npm run preview`      | Sert la version construite pour la vérifier avant publication  |
| `npm run lint`         | Vérifie le code avec ESLint (doit s'exécuter sans erreur)      |
| `npm run format`       | Formate tous les fichiers avec Prettier (modifie les fichiers) |
| `npm run format:check` | Vérifie le formatage avec Prettier, sans modifier les fichiers |

À la racine du dépôt :

| Commande                 | Rôle                                     |
| ------------------------ | ---------------------------------------- |
| `docker compose up -d`   | Démarre les services en arrière-plan     |
| `docker compose ps`      | Affiche l'état des services              |
| `docker compose logs db` | Affiche les messages de MySQL            |
| `docker compose down`    | Arrête les services (données conservées) |

## Organisation du dépôt

```
projet-certifiant/
├── front/                   # Interface : Vite, Tailwind CSS, ESLint, Prettier
│   ├── src/                 # Styles, avec le thème issu de la charte graphique
│   ├── index.html           # Page d'accueil
│   ├── vite.config.js       # Configuration de Vite et de Tailwind CSS
│   ├── eslint.config.js     # Configuration d'ESLint
│   ├── .prettierrc          # Configuration de Prettier
│   ├── .prettierignore      # Fichiers ignorés par Prettier
│   ├── package.json         # Dépendances et scripts
│   └── package-lock.json    # Versions exactes des dépendances
├── docs/
│   ├── cahier-des-charges.md
│   ├── fiche-sujet.md
│   ├── dossier-projet.md
│   ├── conception/          # Arborescence, maquettes, thème
│   ├── captures/            # Captures des pages et des maquettes
│   └── jalon-2/             # Page d'accueil statique du jalon 2
├── compose.yaml             # Services Docker : front, db, adminer
├── .env.example             # Modèle des variables d'environnement
├── .editorconfig            # Règles d'édition communes (indentation, fins de ligne)
├── .gitignore               # Fichiers non versionnés (node_modules, dist, .env)
├── .gitattributes           # Règles de Git (fins de ligne)
└── README.md
```

## Organisation du travail

- Chaque **user story** est une issue GitHub, avec ses critères d'acceptation, son estimation en points et ses tâches.
- Le **Product Backlog** est un tableau GitHub Projects relié au dépôt : https://github.com/users/florian-broudoux/projects/3
    - Champ **Status** : Backlog, Todo, In Progress, In Review, Done.
    - Champs **Points**, **MoSCoW** (Must, Should, Could, Won't) et **Iteration** (Sprint 1…).
- Une branche par user story, une pull request relue, puis fusion dans `main`.

## Définition de « terminé »

Une user story est terminée quand :

- [ ] tous ses critères d'acceptation sont vérifiés ;
- [ ] le rendu est conforme à la maquette Figma ;
- [ ] la page est responsive (testée à 390, 768 et 1280 px, sans défilement horizontal) ;
- [ ] elle est utilisable au clavier seul (focus visible, ordre logique) ;
- [ ] les contrastes respectent le niveau AA de la charte graphique ;
- [ ] le HTML est valide (validateur W3C, sans erreur) ;
- [ ] `npm run lint` s'exécute sans erreur ;
- [ ] `npm run format:check` s'exécute sans erreur ;
- [ ] le code a été relu (pull request) puis fusionné dans `main` ;
- [ ] pour une règle métier ou une page privée : les droits et les données sont vérifiés côté serveur.

## Documentation officielle

| Sujet                       | Lien                                      |
| --------------------------- | ----------------------------------------- |
| Vite                        | https://vite.dev                          |
| React                       | https://react.dev                         |
| Tailwind CSS                | https://tailwindcss.com/docs              |
| Node.js                     | https://nodejs.org/docs/latest-v24.x/api/ |
| Express                     | https://expressjs.com                     |
| Docker et Docker Compose    | https://docs.docker.com                   |
| ESLint                      | https://eslint.org/docs/latest/           |
| MySQL 8.4                   | https://dev.mysql.com/doc/refman/8.4/en/  |
| MongoDB                     | https://www.mongodb.com/docs/             |
| Git                         | https://git-scm.com/doc                   |
| GitHub (issues, Projects)   | https://docs.github.com/en/issues         |
| HTML, CSS, JavaScript (MDN) | https://developer.mozilla.org/en-US/      |
| Accessibilité (WCAG 2.2)    | https://www.w3.org/WAI/WCAG22/quickref/   |
