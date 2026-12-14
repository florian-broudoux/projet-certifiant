## Fiche de veille : Tailwind CSS 4.3

### Mes sources de veille

- MDN Web Docs (français) : la référence pour HTML, CSS et JavaScript
- Le blog de Vite (anglais) : les nouvelles versions de Vite
- Le blog de Tailwind CSS (anglais) : les nouveautés du framework
- Le CERT-FR (français) : les alertes de sécurité
- Une newsletter francophone sur le développement web

### Fiche

| Élément                 | Contenu                                                               |
| ----------------------- | --------------------------------------------------------------------- |
| Technologie             | Tailwind CSS, framework de styles utilisé dans le front               |
| Source                  | Blog de Tailwind CSS (tailwindcss.com), article « Tailwind CSS v4.3 » |
| Date de l'information   | 8 mai 2026                                                            |
| Date de ma consultation | 28 novembre 2026                                                      |
| Version dans mon projet | `tailwindcss` et `@tailwindcss/vite` en `^4.3.5`                      |

**Ce que j'ai appris**

- La version 4.3 ajoute des utilitaires pour les barres de défilement
  (`scrollbar-thin`, `scrollbar-none`, `scrollbar-thumb-*`,
  `scrollbar-track-*`), pour la largeur de tabulation (`tab-*`) et pour la
  propriété CSS `zoom` (`zoom-*`).
- Elle permet de combiner des variantes dans le CSS, par exemple
  `@variant hover:focus { ... }`, et ajoute `@container-size` pour les
  conteneurs adaptatifs.
- La version 4.2, résumée dans le même article, a ajouté quatre palettes de
  couleurs (`mauve`, `olive`, `mist`, `taupe`), des utilitaires de propriétés
  logiques et un chargeur dédié à webpack.

**Ce que ça change pour mon projet**

- Rien ne casse : je suis déjà sur la 4.3. Mon thème (couleurs de la charte
  graphique, polices, rayon des cartes) est déclaré une seule fois dans
  `src/style.css` avec `@theme`, ce qui donne des classes comme `bg-primaire`
  ou `text-texte`.
- Les utilitaires de défilement pourraient servir pour le tableau des
  dernières performances, qui défile horizontalement sur mobile.
- Les variantes combinées pourraient simplifier les styles des boutons (survol
  et focus clavier) dans le CSS.
- Les nouvelles palettes (`mauve`, `olive`…) ne me servent pas : ma charte
  utilise mes propres couleurs, vérifiées pour leur contraste.

**Décision :** je garde Tailwind 4 avec mon thème de charte. Je mets à jour
`tailwindcss` et `@tailwindcss/vite` ensemble pour qu'ils restent à la même
version, et je lis le blog avant chaque mise à jour majeure.
