# Ce que j'ai appris (mémoire durable du dépôt)

Lu au début de chaque session, complété à la fin de chaque tâche. Une entrée = un fait vérifié,
pourquoi il compte, et quoi faire. Le plus récent en haut ; une entrée devenue fausse est corrigée, pas contredite.

- **06/12/2026, skill `reanimate`** (`.claude/skills/reanimate/`, MIT) : clone une animation (site, vidéo, gif,
  Lottie) et la vérifie image par image. Dans un conteneur neuf, lancer d'abord
  `bash .claude/skills/reanimate/scripts/setup.sh` (Chromium depuis `cdn.playwright.dev`, autorisé). Preuves dans
  `.reanimate/`, dépendances dans `scripts/node_modules/` : ignorés par git.

## Environnement

- Le propriétaire n'a pas de PC : sessions Claude Code dans le cloud uniquement. Sans les hôtes de données dans
  l'allowlist réseau de l'environnement (liste dans `CLAUDE.md`), chaque widget répond « All data providers are
  temporarily unavailable » : ce n'est pas un bug du code.
- `npm install --no-save` tourne au démarrage (hook SessionStart) ; le lockfile n'est jamais réécrit.

## Code

- Contrôle avant commit : `.githooks/pre-commit` (clés et `.env` refusés ; `tsc` + `npm test` si `server/` est
  indexé ; `tsc` du web si `web/` l'est). Activé par le hook SessionStart (`core.hooksPath`).
- Consommateur en aval : LegacyFX-Ultra- lit `/api/econ-calendar` et `/api/macro`. Changer leur format sans
  mettre à jour `backend/openterminal_bridge/` casse l'agent de scan de LegacyFX.
- Tests hors ligne seulement : `fetch` simulé, jamais un vrai fournisseur.
