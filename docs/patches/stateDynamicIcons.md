# stateDynamicIcons

**Objectif :** afficher une variante d'une icône personnalisée en fonction de l'état ou de l'option courante de l'entité.

Le patch transmet un suffixe à la résolution de l'icône et cherche un fichier image correspondant à ce suffixe. Il concerne les icônes personnalisées, pas les glyphes intégrés ni les icônes de chaînes TV.

## Convention de nommage

Pour une icône personnalisée de base `thermostat.png`, une variante d'état est nommée :

```text
thermostat-<suffixe>.png
```

Exemples :

- `thermostat-heating.png`
- `thermostat-idle.png`
- `mode-cinema.png`

Le suffixe provient de l'état de l'entité. Pour une entité Select, il provient de l'option courante (`currentOption`).

Avant de construire le nom de fichier, le suffixe est normalisé : minuscules, accents supprimés, caractères séparateurs remplacés par des underscores et underscores de début/fin supprimés. Par exemple, « Éco » devient `eco`, et « Mode cinéma » devient `mode_cinema`.

## Repli

- Si le suffixe est vide, l'icône de base est utilisée.
- Si le fichier de variante correspondant n'existe pas, l'icône de base est utilisée.
- Les icônes intégrées et les icônes de chaînes TV gardent leur résolution habituelle.

## Mise en place

Placer l'icône de base et ses variantes dans le répertoire des icônes personnalisées utilisé par le firmware, en respectant exactement la convention de nommage. Le fichier de base doit rester présent : il sert de repli lorsque la variante n'existe pas.

Ce patch ne génère pas les images ; il sélectionne simplement le fichier correspondant à l'état courant.
