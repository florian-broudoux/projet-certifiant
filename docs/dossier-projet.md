# Dossier de projet – ClubChallenge

## 1. Compétences mises en œuvre

| Compétence du REAC                                                                           | Où, dans le projet ?       |
| -------------------------------------------------------------------------------------------- | -------------------------- |
| Réaliser des interfaces utilisateur statiques web ou web mobile                              | Page d'accueil (jalon 2)   |
| Maquetter des interfaces utilisateur web ou web mobile                                       | Dossier captures (jalon 4) |
| Installer et configurer son environnement de travail en fonction du projet web ou web mobile | Partout (jalon 5)          |

## 2. Expression des besoins

### Objectifs du projet

ClubChallenge est une application web destinée aux clubs sportifs et aux groupes d'amis qui souhaitent organiser des défis et suivre les performances de leurs membres. Son objectif est de centraliser les informations liées aux défis, aux résultats et aux classements afin de remplacer les échanges dispersés par messages et les tableaux réalisés manuellement.

L'application permettra aux utilisateurs de créer un compte, de se connecter, de créer ou de rejoindre des groupes grâce à un code d'invitation et de participer aux défis proposés. Les membres pourront saisir leurs performances, consulter leur historique et suivre les classements. Les capitaines pourront créer et gérer les défis de leur groupe, valider ou refuser les résultats et gérer les membres.

Des fonctionnalités complémentaires pourront également être développées, comme les notifications, la proposition automatique d'un défi du jour et la possibilité de publier des commentaires et des encouragements sur les défis. Un système de modération des commentaires permettra aux capitaines de supprimer les contenus inappropriés dans leur groupe. Les administrateurs pourront intervenir à l'échelle du site pour assurer le respect des règles d'utilisation.

### Utilisateurs concernés

L'application s'adresse principalement aux clubs sportifs et aux groupes d'amis souhaitant se motiver collectivement grâce à des défis. Quatre types d'utilisateurs sont prévus :

- **Visiteur :** personne non connectée pouvant découvrir le site, créer un compte ou se connecter.
- **Membre :** utilisateur inscrit pouvant rejoindre des groupes, participer aux défis, saisir ses performances et consulter les classements.
- **Capitaine :** membre responsable d'un groupe, pouvant gérer les défis, valider les performances, administrer les membres et modérer les commentaires de son groupe.
- **Administrateur :** responsable du site pouvant modérer l'application, désactiver des comptes ou des groupes et intervenir sur les commentaires à l'échelle globale.

Les groupes étant privés, seuls les utilisateurs autorisés pourront accéder aux défis, aux performances, aux classements et aux commentaires associés à leurs groupes.

### Contraintes du projet

L'application devra être responsive afin de s'adapter aux téléphones, aux tablettes et aux ordinateurs. Les interfaces devront respecter les principes d'accessibilité, notamment la navigation au clavier et l'utilisation avec un lecteur d'écran.

La sécurité et la confidentialité des données devront être prises en compte. Les mots de passe devront être stockés sous une forme hachée et sécurisée. Les données personnelles seront limitées au nécessaire et les droits d'accès aux groupes, aux défis, aux performances et aux fonctions de modération seront contrôlés côté serveur.

### Limites du projet

La première version se concentrera sur les fonctionnalités indispensables : la gestion des comptes et des groupes, la création des défis, la saisie et la validation des performances ainsi que la consultation des classements.

Les notifications, le défi du jour proposé automatiquement, les commentaires et encouragements ainsi que le système de modération des commentaires seront des fonctionnalités complémentaires, développées si le temps disponible le permet.

L'application ne proposera pas de messagerie instantanée, de vérification automatique des performances à l'aide d'objets connectés ni d'application mobile native. Elle sera accessible depuis un navigateur web.

## 3. Environnement technique (jalon 5)

- **Poste et outils :**
    - Poste : Windows 11 Famille (25H2, 64 bits), 32 Go de mémoire vive,
      virtualisation activée, WSL 3.0.3.0 (vérifié le 29/10/2026).
    - Éditeur : Visual Studio Code, avec les extensions ESLint, Prettier,
      Tailwind CSS IntelliSense et Docker [à adapter à tes extensions].
    - Node.js 24 (la même version que l'image `node:24-alpine` des conteneurs).
    - Docker Desktop (Docker 29.8.2, Docker Compose v5.5.1, moteur WSL 2).
    - Git pour le versionnement, GitHub pour le dépôt distant, les issues et le
      tableau de projet.

- **Front :**
    - Vite pour le serveur de développement et la construction du site.
    - Tailwind CSS, avec un thème issu de la charte graphique : les couleurs de
      la palette (`--color-primaire`, `--color-secondaire`, `--color-fond`,
      `--color-texte`, `--color-bordure`, `--color-succes`, `--color-erreur`)
      sont déclarées une seule fois dans le thème et utilisées partout, par
      exemple `bg-primaire` ou `text-texte`.
    - ESLint pour détecter les erreurs de code (`npm run lint` doit se terminer
      sans erreur) et Prettier pour formater le code de la même façon partout.

- **Conteneurs :**

    Trois services décrits dans `compose.yaml`.

| Service   | Rôle                                                                       |
| --------- | -------------------------------------------------------------------------- |
| `front`   | Exécute l'interface avec Node.js 24 et Vite                                |
| `db`      | Base de données MySQL 8.4, avec un volume pour conserver les données       |
| `adminer` | Interface web pour consulter la base (http://localhost:8081, serveur `db`) |

La base est accessible depuis Windows sur `localhost`, port 3307. Un test de
persistance a confirmé que les données survivent à la suppression du
conteneur `db`. Les mots de passe sont dans un fichier `.env` non versionné,
fourni sous forme de modèle `.env.example`.

- **Organisation du travail :**
    - Le Product Backlog compte 15 user stories, chacune étant une issue GitHub
      avec ses critères d'acceptation « Étant donné… quand… alors… », une
      catégorie MoSCoW (Must, Should, Could, Won't) et une estimation en
      points. Les issues sont ordonnées de la plus importante à la moins
      importante.
    - Un tableau GitHub Projects (vue Board) relié au dépôt, avec les statuts
      Backlog, Todo, In Progress, In Review et Done, un champ Points, un champ
      MoSCoW et une itération par sprint.
    - Le Sprint 1 a pour objectif de rendre les pages publiques utilisables sur
      mobile, sur ordinateur et au clavier, avec des formulaires qui guident
      l'utilisateur. Il contient 5 user stories (11 points).
    - La définition de « terminé » est écrite dans le README : critères
      d'acceptation vérifiés, conforme à la maquette, responsive, accessible au
      clavier, contrastes AA, HTML valide, `npm run lint` sans erreur, code relu
      puis fusionné dans `main`.

- **Veille :**
    - Sources suivies :
        - MDN Web Docs (français) : la référence pour HTML, CSS et JavaScript
        - Le blog de Vite (anglais) : les nouvelles versions de Vite
        - Le blog de Tailwind CSS (anglais) : les nouveautés du framework
        - Le CERT-FR (français) : les alertes de sécurité
        - Une newsletter francophone sur le développement web

    - Ce que la veille a changé dans mes choix : la documentation MDN m'a
      permis de corriger des détails d'accessibilité (valeur `page` de
      `aria-current`, attribut `autocomplete` sur les champs). Les blogs de Vite
      et de Tailwind CSS m'ont amené à partir sur des versions récentes (Vite 8,
      thème Tailwind déclaré en CSS) plutôt que sur d'anciens tutoriels. Les
      alertes du CERT-FR m'ont rappelé de garder mes dépendances à jour et de ne
      jamais versionner les mots de passe, d'où le fichier `.env` ignoré par Git.

- **Mes choix :**
    - Des conteneurs, pour avoir le même environnement sur n'importe quel poste,
      sans dépendre des versions installées sur Windows, et pour pouvoir tout
      recréer avec une commande (`docker compose up -d`).
    - Un volume pour la base, pour ne pas perdre les données quand un conteneur
      est recréé.
    - ESLint et Prettier, pour repérer les erreurs avant la relecture et garder
      un code homogène, ce qui permet de mesurer l'avancement avec la définition
      de « terminé ».
    - Tailwind CSS avec un thème tiré de la charte, pour que la maquette et le
      code utilisent les mêmes noms de couleurs.
    - Un backlog en user stories et un tableau GitHub Projects, pour savoir à
      tout moment ce qui est fait, en cours et à faire.

## 4. Réalisations front-end

### Page d'accueil statique (jalon 2)

- Captures : accueil-mobile.png, accueil-ordinateur.png

- Extrait de code commenté : le formulaire et ses champs accessibles

- Mes choix :
- Utilisation de Grid pour organiser les champs du formulaire, avec une seule colonne sur mobile et deux colonnes à partir de 1024 px.
- Utilisation de Flexbox pour disposer verticalement les labels et les champs de saisie.
- Mise en place de contraintes HTML5 (required, minlength, pattern et type="email") pour vérifier la validité des informations saisies sans JavaScript.
- Ajout d'indicateurs visuels avec les pseudo-classes :valid et :invalid pour afficher une bordure verte ou rouge selon la validité des champs.
- Utilisation de aria-describedby pour associer des indications aux champs concernés et de autocomplete pour faciliter la saisie.
- Adaptation du bouton d'inscription selon la validité du formulaire et ajout d'un texte informatif sur la protection des données personnelles.

### Maquettes (jalon 4)

- Arborescence et parcours principal :
  Le site compte quatre espaces :
    - Pages publiques (Accueil, Connexion, Inscription, Contact, mentions légales, politique de confidentialité)
    - Espace membre (Tableau de bord, Page d'un groupe, Détail d'un défi, Mon profil)
    - Pages réservées au capitaine (créer un défi, performances à valider, gestion du groupe)
    - Administration
      L'arborescence tient sur deux niveaux au plus. Le parcours principal est la déclaration d'une performance : Connexion → Tableau de bord → Détail d'un défi → Saisie d'une performance → Confirmation.

- Maquettes mobile et ordinateur : figma-accueil-mobile.png, figma-accueil-ordinateur.png, figma-tableau-de-bord-mobile.png, figma-tableau-de-bord-ordinateur.png, figma-contact-mobile.png, figma-contact-ordinateur.png

- Schéma d'enchaînement : schema-entrainement.png

- Charte graphique :
    - Palette : bleu nuit #0F1F4B (couleur primaire), orange foncé #C2410C (couleur secondaire), fond de page #F4F6FB, blanc #FFFFFF, texte #1E293B, texte secondaire #475569.
    - Contrastes vérifiés : blanc sur bleu nuit 15,93:1, blanc sur orange foncé 5,17:1, texte sur fond de page 13,52:1, texte secondaire sur fond de page 7:1, orange foncé sur fond de page 4,78:1. Tous dépassent le seuil AA (4,5:1).
    - États des performances : validée ( #166534 sur fond blanc, 7,13:1), refusée ( #B91C1C sur fond blanc, 6,47:1).
    - Typographies : DM Serif Display pour le logo et les titres, Roboto pour
      le texte courant (16 px minimum).
    - Composants : bouton primaire, bouton secondaire, carte de défi avec barre de progression, champ de formulaire, header.

- Mes choix :
- Palette : L'orange attire l'œil sur l'action principale (saisir une performance, créer ungroupe). J'ai pris un orange foncé plutôt qu'un orange vif pour que le texte blanc reste lisible sur les boutons.
- Navigation : Un header avec peu de liens, qui change selon que l'utilisateur est visiteur ou membre.
- Tableau de bord : J'ai fusionné la liste des groupes et les défis en cours sur une seule page, pour éviter une page « Mes groupes » séparée et mettre l'action principale à un clic de la connexion.

- Accessibilité et sécurité prises en compte :
- Contrastes vérifiés (AA minimum)
- Information jamais portée par la couleur seule (les statuts ont une icône et un texte)
- Cibles tactiles d'au moins 44 px
- Bordure de champ à 4,76:1 pour que les champs restent visibles
- Un label relié à chaque champ
- Titres hiérarchisés
- Focus clavier visible, y compris sur fond bleu nuit
- Page active signalée dans le menu.
- Les pages de groupes, de défis et d'administration ne sont accessibles qu'une fois connecté, et selon le groupe d'appartenance
- Le mot de passe est masqué et ses règles sont affichées dès l'inscription
- Aucune donnée sensible n'est demandée
- Le formulaire de contact précise l'usage des données
