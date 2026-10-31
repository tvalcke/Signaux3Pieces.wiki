# Démarrer le projet après le pull initial


## 1) Aller dans le dossier du projet

```bash
cd chemin/Signaux3Pieces
```

## 2) Créer le venv s’il n’existe pas

```bash
python3 -m venv .venv
```

## 3) Activer le venv

```bash
source .venv/bin/activate
```

il devrait y  avoir quelque chose comme :

```bash
(.venv) 
```

## 4) Installer les dépendances

```bash
python -m pip install -r requirements.txt
```

## 5) Vérifier que ça marche

```bash
pytest -q
```

Résultat attendu :

```bash
1 passed
```

## 6) Lancer le projet

```bash
python src/main.py
```

Pour le moment, c’est juste une base vide, prêt à accueillir les prochaines étapes.

## 7) Quand fini de bosser sur le projet:

```bash
deactivate
```

## 8) Important

- `.venv` est local, il ne doit pas être poussé sur GitHub ( il est dans le gitignore deja )
- On ne travaille jamais directement avec Python système
- Le projet doit tourner dans le venv ( mieux pour vous...) 

## 9) Workflow simple pour tous les jours

```bash
cd chemin/Signaux3Pieces
source .venv/bin/activate
pytest -q
python src/main.py
```

Voilà, c’est le workflow simple après un pull du repo


## 10) Lancer l'interface graphique Tkinter

L'application utilise **Tkinter** pour son interface graphique. Elle permet de sélectionner une devise, charger une photographie et visualiser les résultats de l'analyse.

### Installer Tkinter

Sous Linux Mint / Ubuntu, installer Tkinter si ce n'est pas déjà fait :

```bash
sudo apt install python3-tk
```

Pour vérifier que Tkinter fonctionne :

```bash
python -m tkinter
```

Une petite fenêtre de test devrait s'ouvrir.

### Lancer l'interface

Depuis la racine du projet, avec le venv activé :

```bash
python -m src.main
```

Une fenêtre graphique s'ouvre et permet de :

1. Sélectionner une devise (EUR ou TWD).
2. Choisir une photographie dans le dossier correspondant.
3. Visualiser l'image sélectionnée.
4. Lancer l'analyse de l'image.
5. Consulter les résultats du traitement.

### Dossiers des images

Les photographies doivent être placées dans les dossiers suivants :

- **EUR** : `data/raw/EUR/`
- **TWD** : `data/raw/TWD/`

Le programme ouvre automatiquement le dossier correspondant à la devise sélectionnée.

**Remarque :** le traitement d'image n'est pas encore implémenté. Le bouton d'analyse sera opérationnel lors des prochaines étapes du projet.

### Workflow rapide

```bash
cd chemin/Signaux3Pieces
source .venv/bin/activate
python -m src.main
```

Pour quitter l'application, fermer simplement la fenêtre Tkinter.

Une fois terminé :

```bash
deactivate
```


>> réécris azvec gpt pour structurer
