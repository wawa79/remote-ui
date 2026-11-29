# smartNavigation

**Objectif :** dissocier la navigation dans l'interface de l'utilisation des touches physiques comme commandes de la dernière activité active.

Le patch centralise le routage des touches physiques vers les mappings des activités, ajoute un mécanisme de mappings par défaut et clarifie le passage entre navigation UI et pilotage d'un appareil.

## Contexte de commande

- L'activité ouverte/activée devient le contexte des commandes physiques.
- Le contexte peut rester actif lorsque l'écran de détail de l'activité est fermé : fermer l'écran n'équivaut pas à arrêter l'activité.
- Lorsqu'une activité propriétaire passe à Off, le contexte est effacé et l'interface revient au mode de navigation.
- Une nouvelle activité activée prend le relais comme contexte de commande.

Le comportement exact de conservation du focus après fermeture de l'écran est configurable dans la description de l'activité :

```text
#FOCUS_HARDKEYS=0
```

Cette directive est un opt-out : par défaut, l'activité conserve le focus des touches physiques après fermeture de son écran. La valeur `0` demande explicitement de libérer ce focus. L'ancienne directive `#ACTIVITY_HARDKEYS=1` n'est plus utilisée.

## Mappings des touches

La résolution d'une commande suit cet ordre :

1. mapping défini sur l'activité active ;
2. mapping de l'activité de repli, si la commande ou le type d'appui demandé n'est pas défini ou est invalide ;
3. aucun envoi si aucune commande valide n'est trouvée.

Une commande doit notamment fournir un `entity_id` et un `cmd_id`.

### Activité de mapping par défaut

Une activité nommée exactement `hardkey_defaults` fournit les mappings globaux lorsqu'aucune activité n'est active.

Lorsqu'une activité est active, elle peut désigner une autre activité comme source de mappings par défaut avec :

```text
#DEFAULT_BUTTON_MAPPING=<activity_entity_id>
```

La valeur attendue est l'ID de l'entité activité, et non son nom. Les mappings propres à l'activité restent prioritaires. Le mécanisme ne chaîne pas les activités de repli : il n'y a pas de récursion. Une cible absente ou invalide ne fournit aucun mapping de repli.

## Navigation UI et DPAD

Le patch distingue le mode de navigation dans les tuiles du mode de commande d'une activité. En mode navigation UI, le DPAD déplace la sélection et DPAD_MIDDLE active l'élément sélectionné. Hors de ce mode, les touches sont routées vers le mapping de l'activité active lorsqu'il existe.

Les comportements DPAD_MIDDLE issus de l'ancien patch `dpad-middle` sont désormais intégrés à cette branche ; il n'est pas nécessaire de maintenir ou documenter ce patch séparément.

Le HOME long est également proposé au mapping de l'activité (ou au mapping global en l'absence d'activité) avant de retomber sur son comportement de navigation/menu. Si aucun mapping ne traite HOME long alors qu'une activité est active, le mode de navigation DPAD est activé et la première tuile est sélectionnée.

Le patch ajoute par ailleurs un menu POWER permettant de choisir les activités/entités actives à éteindre, avec une action « tout éteindre » lorsque plusieurs activités sont présentes.

## Touches concernées et limites

Le routage prend en charge les touches physiques configurées dans le code, notamment DPAD, HOME, VOLUME_UP/DOWN, MUTE, PLAY, PREV et NEXT. Les commandes non mappées retombent sur le comportement UI prévu par le gestionnaire de touches, lorsque celui-ci en possède un.

Les mappings doivent être configurés sur les entités activité selon le format attendu par l'API/Core. Ce patch ne crée pas automatiquement de commandes pour les touches non mappées.

## Dépendances

Cette branche dépend de `activityProperties` dans l'historique actuel du fork.
