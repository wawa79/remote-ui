# audioCustom

**Objectif :** ajouter à l'interface des effets sonores personnalisés pour les interactions et certains événements système.

Le patch introduit un contrôleur `SoundEffects` accessible depuis QML et s'appuie sur `QSoundEffect` pour charger et jouer les fichiers audio.

## Effets fournis

Le contrôleur associe les effets suivants à des fichiers WAV :

| Effet | Fichier |
|---|---|
| Clic | `click.wav` |
| Clic discret | `click_lo.wav` |
| Confirmation | `confirm.wav` |
| Erreur | `error.wav` |
| Charge batterie | `zap_future.wav` |

Les fichiers correspondants sont fournis dans `resources/sounds/`.

## Répertoire des sons

Le contrôleur utilise d'abord la variable d'environnement `UC_SOUND_EFFECTS_PATH`. Si elle est vide, il utilise `UC_CONFIG_HOME` comme répertoire de repli.

Les fichiers sont recherchés directement dans ce répertoire. S'ils sont absents, le contrôleur journalise un avertissement et les effets correspondants ne peuvent pas être joués.

## Activation et volume

Le contrôleur reçoit l'état activé/désactivé et le volume depuis les paramètres de configuration existants (`soundEnabled` et `soundVolume`). Le volume est converti en valeur comprise entre 0 et 1 pour `QSoundEffect`.

L'initialisation vérifie également la présence du répertoire, les fichiers attendus et le périphérique audio de sortie par défaut. Des traces de diagnostic détaillées sont émises pour faciliter le dépannage.

## Remarque Git

La branche ajoute aussi `resources/sounds/*` à `.gitignore` dans un commit ultérieur. Les fichiers WAV livrés dans la branche sont déjà suivis par Git ; cette règle évite d'ajouter par inadvertance d'autres fichiers dans ce répertoire.
