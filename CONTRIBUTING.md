# Contribuer

## Ce qui est le plus utile

Une correction venue du terrain. Si vous exercez dans un des métiers couverts et qu'un agent le
décrit mal, ouvrez une issue en disant ce qui est faux et ce qui se passe en réalité. C'est plus
utile que dix ajouts théoriques.

Les sections `Frictions` et `Ce qui décide` sont celles qui se périment le plus vite et où une
correction de praticien vaut le plus.

## Ajouter un secteur ou une fonction

Reprenez la structure décrite dans [CHARTE.md](CHARTE.md). Un agent de connaissance métier tient en
une soixantaine de lignes, section « Dans une petite structure » comprise. Un agent de croissance, qui
fait le travail lui-même, peut aller beaucoup plus loin. Ce qui compte est la densité, pas la longueur : chaque phrase doit apprendre quelque
chose qu'on ne trouve pas dans un article générique.

Nommage : `oriq-secteur-<nom>.md` dans `plugins/agents-secteurs-fr/agents/`,
`oriq-metier-<nom>.md` dans `plugins/agents-fonctions-fr/agents/`. Un agent transverse va dans
`plugins/agents-transverses-fr/agents/`, un agent de croissance dans `plugins/agents-croissance-fr/agents/`.

Tout fait daté (fonctionnalité d'une plateforme, seuil, prix, texte de loi récent) porte sa date de
vérification dans le fichier. Un agent copié dans une conversation n'a pas toujours accès au web :
la date est alors son seul indice de fraîcheur.

## Ce qui sera refusé

Du contenu générique recopié depuis un article de blog. Des promesses de gain non étayées. Des
cas d'usage qui font une bonne démonstration mais aucun gain réel. Tout ce qui contredit la charte.

## Avant d'ouvrir une pull request

L'en-tête de chaque agent est du YAML : la `description` s'écrit **entre guillemets**, puisqu'elle
contient presque toujours « : ». Sans guillemets, GitHub affiche une erreur à la place de l'en-tête,
et `node scripts/index.mjs` refuse de produire `agents.json`.

Vérifiez que votre agent ne renvoie, dans son bloc `Relais`, que vers des agents présents dans ce
dépôt. Un renvoi mort casse la chaîne.
