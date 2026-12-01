# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/marouane-quaisse/ai53-leaf-phase2
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `0d87dcab224955acde02339e35863c94be0d7784`

### Question 1 · Explanation

La version identifie le modèle fourni. Le SHA identifie précisément le commit enregistré dans Git.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg`:
  `{"label":"angular_leaf_spot","confidence":0.5016347169876099,"model_version":"phase1-reference-v1"}`

### Question 2 · Explanation

`/ready` vérifie que le modèle est chargé ; `/health` vérifie seulement que le service répond. La version dans la prédiction permet de vérifier quel modèle a produit le résultat.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: `main`
- Local commit SHA: `0d87dcab224955acde02339e35863c94be0d7784`
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): `main`
- Actions run URL: https://github.com/marouane-quaisse/ai53-leaf-phase2/actions/runs/46650372853
- `tests` job status: PASS
- `docker-build` job status: PASS
- Container smoke result or first failed CI step: PASS

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

`needs: tests` empêche la construction de l’image si les tests échouent. Après fusion, vérifier le run sur `main` confirme que le commit réellement intégré a aussi passé la CI.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): `LOCAL`
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: `0d87dcab224955acde02339e35863c94be0d7784`
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): `phase1-reference-v1`
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any: none
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Non. Je vérifierais d’abord le SHA déployé, puis la version du modèle et la configuration du service avant d’approuver.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

`CURRENT` ne montre pas de drift (p = 0.808 > 0.05). `SHIFTED` en montre un (p ≈ 1.69e-17 ≤ 0.05), car sa luminosité moyenne est nettement plus faible. Un éclairage ou une exposition différents peuvent expliquer ce changement. Les labels sont nécessaires pour vérifier l’exactitude ; le drift seul ne dit pas si le modèle se trompe.

Décision : MONITOR pour `CURRENT` ; REPAIR pour `SHIFTED` en vérifiant l’éclairage, puis mesurer à nouveau. Pour choisir entre une autre version et un réentraînement, comparer leur exactitude sur des images récentes étiquetées et vérifier version, prédictions et smoke test en staging.
