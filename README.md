# AERO MANAGER - Application Desktop Aéronautique en PyQt5

## Présentation du projet

**AERO MANAGER** est une application desktop développée en **Python** avec le framework **PyQt5**. Elle propose une interface graphique claire et professionnelle destinée à la gestion de plusieurs opérations liées au domaine aéronautique.

L'application regroupe trois modules principaux :

1. Enregistrement d'un nouveau vol.
2. Calcul du carburant nécessaire pour un vol.
3. Simulation de réservation d'un billet d'avion.

Ce projet a été réalisé dans un contexte académique afin de démontrer l'utilisation de Python, de la programmation orientée objet et des interfaces graphiques dans une application liée au domaine aéronautique.

---

## Objectif du projet

L'objectif principal de **AERO MANAGER** est de créer une application simple, structurée et fonctionnelle permettant de gérer des informations essentielles dans un environnement aéronautique.

Le projet vise à :

- Concevoir une interface desktop moderne avec PyQt5.
- Organiser plusieurs fonctionnalités dans une seule application.
- Utiliser des widgets avancés de Qt.
- Appliquer une logique métier liée à l'aviation.
- Proposer une expérience utilisateur claire et intuitive.
- Présenter un projet propre et publiable sur GitHub.

---

## Fonctionnalités principales

### 1. Enregistrement de vol

Ce module permet de saisir les informations essentielles d'un vol :

- Numéro de vol.
- Compagnie aérienne.
- Aéroport de départ.
- Aéroport d'arrivée.
- Heure de départ.
- Type d'avion.
- Nombre de passagers.
- Classe du vol.
- Statut du vol.
- Options et services.
- Notes et observations.

Une validation des champs obligatoires est intégrée afin d'éviter les enregistrements incomplets.

### 2. Calculateur de carburant

Ce module permet d'estimer le carburant nécessaire pour effectuer un vol.

Les paramètres utilisés sont :

- Type d'avion.
- Consommation horaire.
- Distance du vol.
- Vitesse de l'avion.
- Vent de face.
- Réserve de sécurité.
- Carburant disponible à bord.

Le module affiche :

- La durée estimée du vol.
- Le carburant nécessaire.
- Le carburant avec réserve.
- Le carburant restant.
- Un verdict de faisabilité du vol.

### 3. Réservation de billet

Ce module simule une réservation de billet d'avion.

Il permet de gérer :

- Les informations du passager.
- La destination.
- La date du vol.
- Le nombre de bagages.
- La classe choisie.
- Les options supplémentaires.
- Le calcul automatique du prix total.

Le prix final dépend de la destination, de la classe, des bagages, des options et d'une éventuelle réduction selon l'âge du passager.

---

## Technologies utilisées

| Technologie | Utilisation |
|------------|-------------|
| Python | Langage principal du projet |
| PyQt5 | Création de l'interface graphique |
| Qt Widgets | Composants graphiques de l'application |
| QMainWindow | Fenêtre principale |
| QTabWidget | Navigation entre les modules |
| QGridLayout | Organisation des formulaires |
| QVBoxLayout / QHBoxLayout | Organisation verticale et horizontale |
| QMessageBox | Messages d'information et d'erreur |
| QSlider / QLCDNumber | Affichage interactif du carburant |

---

## Structure recommandée du projet

```text
aero-manager-pyqt5/
│
├── aero_manager.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
├── run_app.bat
│
├── assets/
│   └── icone_aero.ico
│
├── screenshots/
│   ├── interface-enregistrement-vol.png
│   ├── interface-calculateur-carburant.png
│   └── interface-reservation-billet.png
│
└── docs/
    └── project-description.pdf
```

---

## Installation

### 1. Cloner le repository

```bash
git clone https://github.com/anas-iazza/aero-manager-pyqt5.git
```

### 2. Entrer dans le dossier du projet

```bash
cd aero-manager-pyqt5
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Lancer l'application

```bash
python aero_manager.py
```

---

## Fichier requirements.txt

```txt
PyQt5>=5.15.0
```

---

## Lancement rapide sous Windows

Il est possible d'ajouter un fichier `run_app.bat` pour lancer l'application par double-clic.

```bat
@echo off
python aero_manager.py
pause
```

---

## Organisation du code

Le projet est organisé avec une approche orientée objet.

| Classe | Rôle |
|-------|------|
| EnregistrementVol | Interface d'enregistrement des vols |
| CalculateurCarburant | Interface de calcul du carburant |
| ReservationBillet | Interface de réservation de billet |
| FenetrePrincipale | Fenêtre principale, menus, onglets et barre de statut |

Cette organisation facilite la lecture, la maintenance et l'amélioration future du projet.

---

## Points forts du projet

- Application complète en PyQt5.
- Interface divisée en modules clairs.
- Design structuré et professionnel.
- Utilisation de plusieurs widgets Qt.
- Calculs dynamiques liés au domaine aéronautique.
- Validation des entrées utilisateur.
- Projet adapté à une présentation académique.
- Projet publiable sur GitHub comme portfolio technique.

---

## Améliorations possibles

Le projet peut être amélioré avec les fonctionnalités suivantes :

- Ajout d'une base de données pour sauvegarder les vols et réservations.
- Export des résultats en PDF.
- Ajout d'un tableau de bord statistique.
- Ajout d'un mode sombre.
- Ajout d'une authentification utilisateur.
- Génération automatique de rapports.
- Ajout de plus de types d'avions.
- Packaging en fichier exécutable Windows.

---

## Description courte pour GitHub

```text
Application desktop PyQt5 pour la gestion aéronautique : enregistrement de vols, calcul de carburant et réservation de billets d'avion.
```

---

## Topics GitHub conseillés

```text
python
pyqt5
desktop-application
aeronautics
aviation
flight-management
fuel-calculator
airline-booking
gui-application
qt
```

---

## Licence

Ce projet peut être publié sous licence MIT.
