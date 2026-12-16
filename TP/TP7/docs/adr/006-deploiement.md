# ADR 006 : Déploiement de MaintAI et retour arrière

Date : 16/12/2026 · Auteur : Adam Biloul

## Contexte

L'application MaintAI doit pouvoir être déployée sur une
machine sans installer manuellement Python et les dépendances
du projet. Il faut également pouvoir revenir rapidement
à une version précédente lorsqu'une mise à jour pose problème.

## Options étudiées

### Option 1 : Installation manuelle

Cette solution consiste à récupérer le code source,
installer Python, créer un environnement virtuel et installer
les dépendances sur chaque machine.

Avantages :

- Installation directe et facile à comprendre.
- Possibilité de modifier le code sur place.

Inconvénients :

- Risque de différences entre les environnements.
- Installation à répéter sur chaque machine.
- Retour arrière plus difficile à reproduire.

### Option 2 : Image Docker versionnée et modèle séparé

Cette solution consiste à construire une image Docker avec
GitHub Actions, à la publier sur GHCR et à récupérer le modèle
depuis les artefacts du workflow correspondant.

Avantages :

- Environnement reproductible.
- Déploiement avec Docker Compose.
- Versions facilement identifiables.
- Retour arrière rapide.
- Possibilité de mettre à jour le modèle séparément.

Inconvénients :

- Docker doit être installé.
- Le téléchargement des images nécessite une connexion.
- Il faut gérer la compatibilité entre l'image et le modèle.
- Les images et les artefacts nécessitent du stockage.

## Décision

J'ai retenu la deuxième solution car elle permet de reproduire
le même environnement sans réinstaller les dépendances
sur la machine de déploiement.

Le workflow GitHub Actions vérifie le code, entraîne le modèle
et exécute les tests. Lorsque les tests réussissent, l'image
Docker est construite. La publication sur GHCR est déclenchée
par un tag de version.

Le modèle et les données sont téléchargés depuis l'artefact
maintai-modele du même run.

Le dossier de déploiement contient les éléments suivants :

- compose.yaml
- .env
- models/
- data/
- logs/

Le fichier .env contient la référence de l'image et la clé API.
Il reste en dehors du dépôt Git.

Le déploiement s'effectue avec les commandes suivantes :

```bash
docker compose pull
docker compose up -d
```

Pour effectuer un retour arrière, je remplace la version
de MAINTAI_IMAGE dans le fichier .env par la version précédente.

```bash
docker compose up -d
```

Si le modèle a également changé, il faut restaurer le modèle
compatible avec l'ancienne version de l'image.

## Conséquences

Cette décision facilite le déploiement et permet de revenir
rapidement à une version stable.

Pendant le TP, le passage de la version 0.5.0 à 0.5.1
a pris 24 secondes et le retour à la version 0.5.0
a pris 3 secondes.

Le déploiement a été réalisé sur ma propre machine dans
un dossier indépendant, conformément aux indications
du professeur.

Cette solution implique cependant de conserver les anciennes
images et les modèles associés, de surveiller les journaux,
de protéger les clés API et de vérifier la compatibilité
des versions.

Il faut également tenir compte de la durée de conservation
des artefacts GitHub Actions pour pouvoir restaurer
une ancienne version du modèle.
