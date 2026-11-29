# Documentation des patches

Cette documentation décrit les branches de personnalisation du fork `wawa79/remote-ui`, par rapport à `main`.

## Fonctionnalités

- [activityProperties](activityProperties.md) — propriétés d'affichage dynamiques des activités et pilotage de la visibilité de leur écran.
- [activityHideInativeInGroup](activityHideInativeInGroup.md) — masquage des activités inactives dans un groupe lorsqu'une autre activité du groupe est active.
- [smartNavigation](smartNavigation.md) — routage des touches physiques, mappings d'activités et navigation dans l'interface.
- [stateDynamicIcons](stateDynamicIcons.md) — variantes d'icônes personnalisées selon l'état ou l'option d'une entité.
- [mediaPlayer](mediaPlayer.md) — masquage des commandes repeat, shuffle et browse dans le composant Media Player.
- [audioCustom](audioCustom.md) — effets sonores personnalisés de l'interface.

## Regroupements et historique

- `closeActivityOnApiStop` n'est pas documenté comme une branche fonctionnelle séparée : son comportement est repris dans `activityProperties`.
- `dpad-middle` n'est pas conservé comme patch indépendant : ses évolutions utiles sont intégrées à `smartNavigation`.
- Les branches sont décrites séparément lorsqu'elles apportent une fonctionnalité distincte. Les dépendances entre patches sont indiquées dans chaque fiche.

Ces fiches décrivent le code présent dans les branches, pas une garantie de compatibilité avec toutes les versions du firmware ou de l'API.
