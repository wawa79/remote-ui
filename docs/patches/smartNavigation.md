# smartNavigation

**Objectif :** séparer explicitement le pilotage de la dernière activité active de la navigation dans l'interface YIO.

## Dans l'écran d'une activité

Pour chaque touche et chaque type d'appui, la résolution suit cet ordre :

1. mapping défini sur l'activité ;
2. mapping de repli désigné par `#DEFAULT_BUTTON_MAPPING=<activity_entity_id>`, si le mapping propre ne fournit pas de commande valide pour ce type d'appui ;
3. comportement natif de l'écran uniquement lorsqu'il existe (POWER, VOICE, BACK et HOME).

Le repli est résolu indépendamment pour `short_press` et `long_press`. Il ne chaîne pas plusieurs activités. Les mappings long press sont donc utilisables même lorsque la commande courte de la même touche est définie sur l'activité.

## Après fermeture de l'écran d'activité

L'activité reste le contexte des touches physiques tant qu'elle reste active, sauf si sa description contient :

```text
#FOCUS_HARDKEYS=0
```

Cette directive libère le focus à la fermeture de l'écran. Par défaut, le focus est conservé.

Dans la liste des tuiles, HOME long press bascule entre deux modes :

- **Pilotage de l'activité :** toutes les touches sont envoyées au mapping de l'activité active, puis à son mapping de repli. Une touche non mappée est consommée : elle ne déclenche pas la navigation YIO. Aucune tuile n'est highlightée.
- **Navigation YIO :** les touches retrouvent leur comportement natif : UP/DOWN déplacent la sélection dans la liste et les groupes, CHANNEL_UP/DOWN ouvrent ou ferment le groupe, LEFT/RIGHT changent de page et DPAD_MIDDLE active la tuile. La tuile sélectionnée est highlightée.

Le basculement n'est possible que si une activité conserve le focus. Avec `#FOCUS_HARDKEYS=0`, le mode navigation reste actif après fermeture.

HOME long press est réservé à ce basculement dans la liste : il n'est pas envoyé au mapping de l'activité. Dans l'écran d'activité, le mapping propre ou son repli reste prioritaire pour HOME long press ; à défaut, HOME ferme l'écran.

## Directive de mapping de repli

La valeur de `#DEFAULT_BUTTON_MAPPING` est l'ID d'entité d'une activité, et non son nom :

```text
#DEFAULT_BUTTON_MAPPING=<activity_entity_id>
```

Le mapping propre à l'activité reste prioritaire touche par touche et type d'appui par type d'appui. Une cible absente ou invalide ne fournit aucun repli.

## Gestion des appuis longs

Lorsqu'un appui long est déclenché, la touche physique est verrouillée globalement jusqu'à son événement de relâchement. Les répétitions reçues après un changement d'écran ou de propriétaire de l'entrée sont ignorées : elles ne peuvent donc pas être interprétées comme un nouvel appui court. L'événement de relâchement reste transmis au gestionnaire actif.

## Touches et intégration

Le routage concerne les boutons physiques connus de `InputController`, notamment DPAD, HOME, VOICE, VOLUME, MUTE, PLAY, PREV, NEXT, POWER et CHANNEL. Les mappings restent des commandes d'entités fournies par le Core-API ; ce patch n'en crée pas automatiquement.

Le highlight de tuile suit déjà `uiNavigationMode` dans `Base.qml`. Les contrôles de la barre d'activités ne reprennent les touches qu'en mode navigation.

Les comportements utiles de l'ancien patch `dpad-middle` restent intégrés à cette branche.

## Dépendances

Cette branche dépend de `activityProperties` dans l'historique actuel du fork.
