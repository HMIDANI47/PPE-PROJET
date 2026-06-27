# Plateforme XLOGO — IA Générative & Pédagogie Différenciée

> Projet Personnel Encadré (PPE) — CRMEF Tanger-Tétouan-Al Hoceïma — 2024/2025  
> Enseignante stagiaire : **Hasnae**  
> Encadrant : **M. Anouar Lechhab**

---

## Description

La **Plateforme XLOGO** est une application web éducative qui combine l'environnement de programmation XLogo avec l'intelligence artificielle générative (Google Gemini), pour offrir :

- 🎯 Des exercices générés automatiquement et adaptés au niveau de chaque élève (2AC / 3AC)
- 🤖 Une correction formative assistée par IA avec feedback personnalisé
- 📊 Un espace enseignant pour la gestion des classes et l'affectation différenciée des exercices
- 🪪 Un passeport numérique IA pour sensibiliser les élèves à un usage responsable de l'IA

---

## Technologies

- **Backend** : Node.js / Express
- **Frontend** : HTML5 / CSS3 / JavaScript (vanilla)
- **IA** : Google Gemini API
- **Persistance** : JSON (fichiers locaux)
- **Déploiement** : Render.com

---

## Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/TON_USERNAME/xlogo-ia.git
cd xlogo-ia

# 2. Installer les dépendances
npm install

# 3. Configurer les variables d'environnement
cp .env.example .env
# Remplir .env avec ta clé API Gemini et le mot de passe enseignant

# 4. Lancer le serveur
node server.js
```

Ouvrir ensuite : [http://localhost:3000](http://localhost:3000)

---

## Variables d'environnement (.env)

```env
GEMINI_API_KEY=ta_clé_gemini
TEACHER_PASSWORD=mot_de_passe_enseignant
TEACHER_TOKEN=token_enseignant
TEACHER_NAME=Nom Enseignant
PORT=3000
```

---

## Structure du projet

```
xlogo-ia/
├── server.js          # Serveur Express + routes API
├── public/
│   ├── index.html     # Interface principale
│   ├── app.js         # Logique frontend
│   └── style.css      # Styles
├── data/
│   ├── users.json     # Profils élèves
│   ├── exercises.json # Exercices
│   ├── classes.json   # Classes
│   ├── submissions.json # Soumissions
│   └── passports.json # Passeports IA
├── .env.example
├── render.yaml        # Config déploiement Render
└── package.json
```

---

## Fonctionnalités principales

### Espace Élève
- Connexion par nom + classe + niveau
- Génération d'exercices XLogo adaptés au niveau
- Éditeur de code avec exécution graphique (tortue)
- Correction IA avec note sur 10 et feedback
- Suivi de progression et badges
- Passeport numérique IA (5 modules)

### Espace Enseignant
- Tableau de bord : élèves, classes, soumissions
- Création et affectation d'exercices (tous / par classe / par élève)
- Génération d'exercices par IA
- Consultation des résultats et corrections manuelles
- Validation des passeports IA

---

## Déploiement sur Render

Le fichier `render.yaml` est préconfiguré. Il suffit de connecter le dépôt GitHub à [Render.com](https://render.com) et d'ajouter les variables d'environnement dans le dashboard.

---

## Licence

Projet académique — CRMEF Tanger-Tétouan-Al Hoceïma © 2025
