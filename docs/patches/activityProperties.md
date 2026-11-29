# activityProperties

**Objectif :** enrichir les activités avec des propriétés d'affichage pilotables par les entités qu'elles incluent, et permettre de commander séparément l'affichage de leur écran.

## 1. Affichage dynamique d'une activité

Les directives sont inscrites dans la description de l'activité. Leur valeur désigne une entité incluse et une propriété, sous la forme :

```text
#ACTIVITY_TITLE=<entity_id>.name
#ACTIVITY_STATE=<entity_id>.stateInfo
#ACTIVITY_ICON=<entity_id>.icon
```

Les noms de directives sont ceux effectivement lus par le code de `Activity.qml` :

- **`ACTIVITY_TITLE`** remplace le titre affiché par le nom de l'entité référencée. **Ce n'est pas `ACTIVITY_NAME`** : cette dernière directive n'est pas reconnue.
- **`ACTIVITY_STATE`** remplace le sous-titre / état affiché. Les propriétés acceptées sont `stateInfo`, `stateAsString` et `state` (qui renvoie `stateInfo`).
- **`ACTIVITY_ICON`** remplace l'icône par celle de l'entité référencée. Les propriétés acceptées sont `icon` et `currentOption`. Le suffixe de l'icône est dérivé de l'état de l'entité, ou de son option courante pour une entité Select.

La partie gauche de la valeur doit être l'ID d'une entité figurant dans `includedEntities` de l'activité. La directive doit contenir exactement une référence non vide et correctement formée. Une référence absente, invalide ou ambiguë, ou une propriété non prise en charge, laisse l'affichage standard en place.

## 2. Pilotage de l'écran : `ACTIVITY_VIEW`

Cette directive associe l'activité à une entité Switch incluse :

```text
#ACTIVITY_VIEW=<switch_entity_id>
```

Le Switch sert de commande externe de visibilité de l'écran de l'activité :

- passage du Switch à `On` : ouverture de l'écran de cette activité ;
- passage à `Off` : fermeture de son écran si celui-ci est actuellement affiché ;
- ouverture/fermeture de l'écran depuis la télécommande : mise à jour du Switch correspondant.

**Important :** `ACTIVITY_VIEW` pilote uniquement la visibilité de l'écran. Il ne démarre ni n'arrête la séquence de l'activité et ne change donc pas son état d'alimentation.

Le Switch doit exister, être de type Switch et figurer dans les entités incluses de l'activité. Une référence invalide ne déclenche pas le mécanisme.

## 3. Fermeture après arrêt externe

Le patch reprend également la fonctionnalité historique `closeActivityOnApiStop` :

- une option de configuration permet de fermer l'écran lorsqu'une activité affichée passe à l'état Off à la suite d'un arrêt externe (par exemple via l'API) ;
- la fermeture n'est effectuée que si l'écran actuellement affiché appartient bien à l'activité arrêtée ;
- un arrêt demandé depuis la télécommande n'est pas traité comme un arrêt externe.

L'option est désactivée par défaut. Elle est exposée dans les paramètres de l'interface.

## Dépendances et remarques

- Les directives sont placées dans la description de l'activité.
- Les entités référencées doivent être incluses dans l'activité.
- Les noms des directives sont sensibles à leur orthographe : notamment `ACTIVITY_TITLE`, et non `ACTIVITY_NAME`.
- La fonctionnalité `closeActivityOnApiStop` est intégrée à cette branche : il n'est pas nécessaire de conserver une branche de patch séparée pour ce comportement.
