# activityHideInativeInGroup

**Objectif :** éviter d'afficher simultanément toutes les activités d'un même groupe lorsque ce groupe représente des choix mutuellement exclusifs.

Lorsqu'une activité du groupe est active, les tuiles des autres activités du même groupe sont masquées. Elles réapparaissent lorsque plus aucune activité du groupe n'est active.

Le mécanisme s'appuie sur le regroupement logique des activités et sur leur état. Il ne supprime pas les activités du groupe et ne les arrête pas : il agit uniquement sur la visibilité de leurs tuiles dans l'interface.

## Comportement

- Aucune activité du groupe active : les activités du groupe restent visibles.
- Une activité du groupe active : les autres activités du groupe sont masquées ; l'activité active reste visible.
- L'activité active s'arrête : les autres tuiles redeviennent visibles.

Le traitement concerne les groupes d'activités concernés par le mécanisme de groupe à activité unique. Il ne s'agit pas d'une règle générale qui masque toutes les activités inactives de toutes les pages.

## Dépendances et remarques

- La logique de groupe et les descriptions d'activités doivent être disponibles pour que le Core puisse déterminer l'appartenance au groupe.
- Le changement de cette branche préserve la distinction entre une description d'activité absente et une description présente mais vide. Cette distinction est utilisée par la mise à jour des activités de la page pour reconnaître correctement les entités concernées.
- La branche dépend de `activityProperties` dans l'historique actuel du fork.
