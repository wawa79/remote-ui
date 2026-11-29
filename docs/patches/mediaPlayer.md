# mediaPlayer

**Objectif :** masquer les boutons Repeat, Shuffle et Browse dans le composant Media Player.

Le patch modifie la visibilité du conteneur QML qui regroupe ces commandes : il force sa propriété `visible` à `false`.

## Effet

- Les boutons Repeat, Shuffle et Browse ne sont plus affichés dans le composant.
- Le changement est purement visuel : il ne modifie pas les fonctionnalités ni les commandes exposées par l'entité Media Player.
- Les autres éléments du composant (informations de lecture, titre, artwork et commandes non concernées) conservent leur comportement.

Il n'y a pas de paramètre utilisateur ni de directive à configurer : le masquage est systématique dans cette branche.
