# Référence API interventions

## Base URL

`GET /api/v2/interventions`

## Ressources

### Intervention

| Champ | Type | Obligatoire | Description |
| --- | --- | --- | --- |
| id | UUID | Oui | Identifiant technique |
| statut | string | Oui | État courant |
| type | string | Oui | Catégorie métier |
| dateCreation | date | Oui | Date de création au format ISO 8601 |

## Erreurs communes

| Code | Sens |
| --- | --- |
| 400 | Requête invalide |
| 401 | Authentification absente |
| 404 | Ressource introuvable |
