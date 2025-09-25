# VolleyStream - Gestion de Diffusion Sportive

## Présentation du projet
VolleyStream est une application de gestion et de diffusion de matchs sportifs, conçue pour automatiser l'affichage des scores, la gestion des équipes, l'envoi des listes de joueurs (rosters) et l'intégration avec vMix pour la production vidéo en direct. L'interface permet de piloter la diffusion, la configuration des équipes et la gestion des replays.

## Architecture du dossier `trav_bachelor/v3_0`
```
trav_bachelor/v3_0/
├── __init__.py
├── requirements.txt
├── run.py
├── app/
│   ├── __init__.py
│   ├── api/
│   │   ├── replay.py
│   │   ├── vmix.py
│   ├── core/
│   │   ├── replay_manager.py
│   │   ├── vmix_manager.py
│   ├── static/
│   │   ├── js/
│   │   │   └── live_broadcast.js
│   │   └── css/
│   ├── templates/
│   │   └── core/
│   │       ├── live_broadcast.html
│   │       ├── teams.html
│   │       ├── config.html
│   ├── data/
│   │   ├── replay_config.json
│   │   ├── replay_events.json
│   │   └── teams.json
```

## Installation et commandes

1. **Installer les dépendances** :
   ```bash
   pip install -r trav_bachelor/v3_0/requirements.txt
   ```

2. **Lancer l'application** :
   ```bash
   python trav_bachelor/v3_0/run.py
   ```

## Fonctionnalités de l'interface utilisateur

### 1. Page Configuration
- Paramétrage des options de diffusion (streaming, enregistrement, canaux, etc.)
- Configuration des paramètres vMix et du buffer de replay (par défaut 1'30")

### 2. Page Équipes
- Création, modification et suppression d'équipes
- Ajout et édition des joueurs (nom, numéro, etc.)
- Envoi du roster (liste des joueurs) vers vMix avec mapping automatique des champs
- Affichage et gestion des détails individuels des joueurs

### 3. Page Diffusion
- Contrôle du streaming et de l'enregistrement
- Gestion des caméras et des sources audio
- Gestion des overlays et affichage des scores
- Gestion des replays (ralentis, marquage d'événements)
- Lecture et marquage des replays, affichage des événements marqués
- Mise à jour automatique du scoreboard et des overlays dans vMix

## Intégration vMix
- Envoi des scores, rosters et overlays via l'API vMix
- Mapping des champs GTTitleDesigner (ex : `Player1Name.Text`, `Player1Number.Text`, `TeamName.Text`)
- Contrôle des inputs, overlays, replays et détails joueurs

## Documentation API vMix
- https://www.vmix.com/help25/index.htm?DeveloperAPI.html
## Contact
Pour toute question ou amélioration, contactez le développeur principal. (kevin.bonga@smartibex-ai.ch)

