# Organisation Scrum — DocMindAI (groupe 08)

## Rôles

| Rôle | Membre | Partie technique |
|---|---|---|
| Product Owner | Membre 4 | Frontend (dropzone + tableau de statut) |
| Scrum Master | Membre 3 | Backend / API |
| Développeuse | Aya | Validation & données fictives |
| Développeur | Membre 2 | Machine learning |
| Développeur | Membre 5 | Lecture (OCR) & extraction |

## Sprints

| Sprint | Dates | Objectif |
|---|---|---|
| Sprint 0 – Lancement | 15 → 21 déc. 2026 | Dépôt, cadrage, architecture, données fictives |
| Sprint 1 – Parcours de bout en bout | 22 déc. → 4 janv. | PDF → texte → type → statut |
| Sprint 2 – Brique ML et validation | 5 → 18 janv. | Modèle évalué, validation, relances, mi-parcours |
| Sprint 3 – Finalisation | 19 → 25 janv. | Corrections, démo, rapport, soutenance |

## Cérémonies

- **Sprint planning** : début de chaque sprint (30 min)
- **Daily** : 10 min, 3 fois par semaine (WhatsApp ou appel) — fait / à faire / blocages
- **Sprint review** : fin de sprint, démo de ce qui marche
- **Rétrospective** : fin de sprint (ce qui va, ce qui ne va pas, une action)

## Tableau

Backlog → To Do → In Progress → Review → Done

## Règles Git

- `main` : version stable, protégée (pull request obligatoire)
- `develop` : intégration
- Une branche par issue : `feature/<numéro>-<nom>`, `fix/<numéro>-<nom>`, `docs/<numéro>-<nom>`
- Commits : `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`
- Chaque membre commite sous son propre compte, régulièrement
- Aucune clé API dans le dépôt (`.env` ignoré, `.env.example` fourni)

## Definition of Done

Une issue est "Done" quand : le code est fusionné dans develop par PR relue, les tests passent, la doc est à jour.

## Règles du projet (sujet Leyton)

- Données fictives ou anonymisées uniquement
- Humain dans la boucle : l'IA propose, le consultant décide
- Usage de l'IA générative déclaré
- Chaque membre doit pouvoir expliquer tout le code
