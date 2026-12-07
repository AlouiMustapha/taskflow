# TaskFlow

Gestionnaire de tâches en ligne de commande, écrit en Python.
Projet d'équipe du cours DevOps, chapitre 2 : Git et GitHub.

## Fonctionnalités

- `add` : ajouter une tâche (option `--priority` : basse, normale ou haute)
- `list` : lister les tâches (option `--pending` : seulement celles à faire)
- `done <id>` : marquer une tâche comme terminée
- `delete <id>` : supprimer une tâche
- `search <mot>` : chercher une tâche par mot-clé, sans tenir compte de la casse
- `stats` : afficher le total, les tâches terminées et les tâches restantes

## Installation

Prérequis : Python 3.10 ou plus, et Git.

    git clone git@github.com:AlouiMustapha/taskflow.git
    cd taskflow
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

Sous Windows (CMD ou PowerShell), l'activation se fait avec `.venv\Scripts\activate`.

## Utilisation

    python -m taskflow.cli add "Réviser Git" --priority haute
    python -m taskflow.cli list
    python -m taskflow.cli list --pending
    python -m taskflow.cli done 1
    python -m taskflow.cli search git
    python -m taskflow.cli stats
    python -m taskflow.cli delete 1

Les tâches sont enregistrées dans le fichier `tasks.json`, créé dans le dossier courant.

## Tests

    python -m pytest

## Organisation de l'équipe

- @AlouiMustapha : mainteneur, commandes `done` et `delete`
- @Rahalihassiba : commande `search`
- @rahmabenamara-DSI : commande `stats`

Workflow : GitHub Flow. Une issue par fonctionnalité, une branche `feature/...` par issue, une Pull Request relue par un autre membre, aucun commit direct sur `main`. Messages de commit au format Conventional Commits.
