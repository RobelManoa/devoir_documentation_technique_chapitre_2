# Exercice 2 – Restructuration et architecture documentaire

La Métropole de Grandval engage la transformation numérique de son SI territorial. La documentation technique existante est dispersée : wikis Confluence obsolètes, fichiers Word non versionnés, emails contenant des décisions d'architecture. Votre mission est de concevoir et de mettre en place une architecture documentaire professionnelle.

## Contexte du projet
- SI concerné : Module de gestion des interventions voirie (signalement,
planification, suivi)
- Équipe : 3 développeurs, 1 chef de projet SI, 2 agents de terrain, 1 prestataire
extérieur
- Situation : documentation existante dispersée, aucun versionning, aucun
processus de revue
- Durée de l'exercice : 90 minutes
- Livrable : dépôt Git avec architecture docs/ opérationnelle + guide de style + templates

## Partie A – Audit et classification Diátaxis (20 min / 3 points)
- Analysez les 8 documents fournis dans le dossier docs-legacy/ (simulated) du projet voirie
- Pour chaque document, identifiez son type Diátaxis actuel (ou l'absence de type) et justifiez
- Listez au minimum 5 problèmes structurels concrets (mélange de types, titres absents, etc.)
- Proposez la classification Diátaxis correcte pour chaque document avec le dossier de destination
- Produisez le rapport d'audit dans audit-report.md sous forme de tableau : Fichier | Type actuel | Type correct | Problèmes | Action recommandée

## Partie B – Architecture et migration (35 min / 4 points)
- Créez l'arborescence docs/ complète selon Diátaxis dans le dépôt Git (avec git mkdir -p et git touch)
- Rédigez un fichier index.md dans chaque dossier principal avec une description de son contenu
- Déplacez les documents legacy vers leur dossier correct avec git mv (conservation de l'historique)
- Créez un ADR pour justifier le choix de MkDocs comme outil de documentation (format MADR)
- Configurez mkdocs.yml avec la navigation complète reflétant la structure Diátaxis

## Partie C – Guide de style et templates (35 min / 3 points)
- Rédigez docs/guide-de-style.md couvrant les 8 conventions du tableau de la section 2.5.1
- Créez docs/_templates/how-to-template.md et docs/_templates/api-reference-template.md adaptés au contexte SI Grandval
- Appliquez votre template How-To sur l'un des documents legacy restructuré pour valider sa pertinence
- Configurez le fichier .markdownlint.json adapté au projet et vérifiez que vos documents passent le lint

### Tableau de la section 2.5.1
Convention               | Règle adoptée pour le SI Grandval
__________________________________________________________________________________________________________________________
Registre                 |Tutoiement des agents internes (« Vous »), vouvoiement dans les documents citoyens.
__________________________________________________________________________________________________________________________
Mode verbal              | (instructions) Impératif : « Exécutez », « Configurez », « Vérifiez ». Jamais de conditionnel.
__________________________________________________________________________________________________________________________
Mode verbal (description)| Présent de l'indicatif : « La fonction retourne », « Le système vérifie ».
__________________________________________________________________________________________________________________________
Longueur des phrases     | Maximum 25 mots par phrase. Au-delà, découpez en deux phrases distinctes.
__________________________________________________________________________________________________________________________
Anglicismes acceptés     | API, endpoint, token, commit, pipeline, payload. Tous les autres doivent être traduits.
__________________________________________________________________________________________________________________________
Code inline              | Toujours entre backticks : `npm install`, `index.js`, `HTTP 404`,`GET /api/v2/`.
__________________________________________________________________________________________________________________________
Nombres                  | En toutes lettres jusqu'à dix, chiffres au-delà : « trois services», « 12 endpoints ».
__________________________________________________________________________________________________________________________
Dates                    | Format ISO 8601 uniquement : `2025-09-01`. Évitez « le 1er septembre 2025 » (ambiguïté)
___________________________________________________________________________________________________________________________

## Critères d'évaluation
- Qualité et exhaustivité du rapport d'audit Diátaxis (3 pts)
- Cohérence et complétude de l'architecture docs/ et de la configuration MkDocs
- Pertinence du guide de style et des templates, validés sur un document réel (3 pts)