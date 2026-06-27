# Améliorations appliquées

- Ajout de `express-rate-limit` pour limiter les abus sur les appels IA.
- Ajout de `compression` pour accélérer le chargement.
- Ajout de `hpp` contre la pollution des paramètres HTTP.
- Ajout de `morgan` pour suivre les requêtes dans le terminal / Render.
- Ajout de `zod` pour valider les variables `.env`.
- Ajout d’un timeout + retry pour l’appel Gemini.
- Correction du modèle par défaut vers `gemini-1.5-flash`.
- Détection d’élève dupliqué côté enseignant.
- Gestion plus propre du JSON invalide.

## Lancer en local

```bash
npm install
cp .env.example .env
# modifier .env avec ta clé Gemini
npm run dev
```

Puis ouvrir :

```text
http://localhost:3000
```

## Lancer sur Render

Build command :

```bash
npm install
```

Start command :

```bash
npm start
```

Variables d’environnement à ajouter sur Render :

```text
GEMINI_API_KEY
GEMINI_MODEL
TEACHER_PASSWORD
TEACHER_TOKEN
CORS_ORIGIN
```
