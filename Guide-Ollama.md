# Estimer les repas avec une IA sur votre PC (Ollama)

Vous pouvez brancher une IA qui tourne entièrement sur votre ordinateur, avec le logiciel gratuit Ollama.<br>
Une fois le modèle téléchargé, la description de vos repas reste sur votre machine.<br>

**À savoir** : ces modèles peuvent se tromper lourdement, même le meilleur des deux proposés ici.<br>
Vérifiez toujours la valeur proposée avant de valider un repas.

Deux choix de modèle :

| Choix | Nom du modèle | Place sur le disque | À savoir |
|---|---|---|---|
| Pas lourd mais peu fiable | `qwen2.5:1.5b` | environ 1 Go | Rapide, mais se trompe très souvent. |
| Un peu plus fiable | `mistral` | environ 4,5 Go | Demande un ordinateur plus puissant et se trompe encore assez souvent. |

Cette place s'ajoute à celle d'Ollama. Sans carte graphique récente, chaque estimation est plus lente.

Claude est meilleur que ces deux modèles, mais il nécessite un abonnement et n'est disponible que dans le Cloud.<br>
La description de vos repas quitte alors votre ordinateur.

Des modèles locaux plus élaborés sont sans doute meilleurs, mais ils n'ont pas été testés.

## 1. Installer Ollama

Téléchargez la version Windows sur <https://ollama.com/download>, puis installez-la.<br>
Ollama se lance et ajoute une icône près de l'horloge.

## 2. Télécharger un modèle

Ouvrez le menu Démarrer, tapez `PowerShell`, lancez-le, puis copiez la ligne et validez avec Entrée.
```
ollama pull <nom du modèle>
Par ex: ollama pull qwen2.5:1.5b
```

Vous pouvez aussi choisir un autre modèle sur <https://ollama.com/library>.

## 3. Régler Nyom

1. Si Nyom était ouvert pendant l'installation d'Ollama, quittez-le puis relancez-le.
2. Ouvrez les réglages (l'engrenage), onglet **Outils**.
3. Choisissez **Personnalisée**.
4. Remplacez tout le contenu du champ par la ligne suivante:
```
ollama run <nom du modèle> --format json "$PROMPT$"
Par ex: ollama run qwen2.5:1.5b --format json "$PROMPT$"
```
Gardez bien les guillemets autour de `$PROMPT$`.

## 4. Essayer

Décrivez un repas, par exemple « pâtes à la bolognaise ».<br>
La première estimation peut prendre une minute, le temps de charger le modèle.<br>
Les suivantes sont plus rapides.

## En cas de problème

Si l'estimation échoue, un « ! » rouge apparaît à côté des carrés.<br>
Survolez-le pour lire le message.

| Le message contient | Que faire |
|---|---|
| `ollama introuvable` | Vérifiez qu'Ollama est installé, puis quittez et relancez Nyom. |
| `could not connect` ou `connectex` | Ollama est arrêté : lancez « Ollama » depuis le menu Démarrer. |
| `pull model manifest` | Le nom du modèle dans la commande est faux, ou le modèle n'est pas téléchargé : reprenez l'étape 2 avec le même nom. |
| `champ ... absent` ou `champ ... invalide` | Le modèle n'a pas répondu dans le format attendu : réessayez, ou changez de modèle. |

Certains modèles « réfléchissent » avant de répondre et font échouer la lecture.<br>
Ajoutez alors `--think=false` avant `"$PROMPT$"`.

## Avec votre propre outil

Si votre outil a déjà ses propres instructions, utilisez `$TEXTE$` au lieu de `$PROMPT$` : il n'est remplacé que par la description du repas.<br>
L'outil doit répondre avec un JSON contenant `carbs`, `fat` et `protein`, en grammes.