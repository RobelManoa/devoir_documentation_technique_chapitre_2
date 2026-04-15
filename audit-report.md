# Rapport d'audit Diátaxis

| Fichier | Type actuel | Type correct | Problèmes | Action recommandée |
| --- | --- | --- | --- | --- |
| `docs-legacy/guide-utilisateur-signalement.docx` | Mélange how-to et référence | How-to | Objectif implicite, étapes et définitions mélangées, pas de prérequis, pas de critères de validation | Scinder le contenu et réécrire le guide pas à pas |
| `docs-legacy/decision-architecture-v1.pptx` | Explication partielle | Explication | Support non versionné, justification incomplète, aucune hypothèse explicite, aucune source de décision | Convertir en note d'explication et extraire les décisions en ADR |
| `docs-legacy/api-interventions.txt` | Référence incomplète | Référence | Endpoints non classés, pas de schéma stable, pas d'exemples, pas de version API | Réécrire en référence structurée avec sections fixes |
| `docs-legacy/faq-agents.md` | Aucun type clair | How-to | Q&A mêlée à des procédures, titres faibles, parcours non séquentiel, réponses trop longues | Réorganiser en actions concrètes et isoler les questions fréquentes |
| `docs-legacy/plan-projet-word.docx` | Explication | Explication | Mélange de contexte, de planning et de décisions, pas de table des matières, pas de liens croisés | Découper en explication et décisions tracées |
| `docs-legacy/procedure-astreinte.md` | How-to brouillé | How-to | Prérequis absents, ton descriptif au lieu de directif, vérification finale absente | Reprendre le document avec un modèle How-to standard |
| `docs-legacy/glossaire-terrain.xlsx` | Référence | Référence | Source tabulaire, définitions dispersées, pas d'ownership, pas de hiérarchie sémantique | Migrer vers un fichier Markdown de référence |
| `docs-legacy/onboarding-prestataire.docx` | Tutorial | Tutorial | But final implicite, étapes non graduées, pas d'exercice guidé, succès non mesuré | Reformuler en parcours d'apprentissage avec validation finale |

Problèmes structurels constatés.

1. Les types Diátaxis sont mélangés dans un même document.
2. Les titres ne reflètent pas toujours le but réel du contenu.
3. Les prérequis et critères de fin manquent souvent.
4. Les décisions d'architecture sont noyées dans le reste du texte.
5. Les documents de référence n'ont pas de structure stable.
