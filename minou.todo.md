# minou.todo.md — État exécutif du projet Minou

> Mis à jour à chaque clôture de session. Lire en priorité pour se remettre dans le contexte.

---

## Dernière session — 2026-03-17

### Ce qui a été fait
- Sécurité : rotation de la clé API Firebase après exposition dans le repo public GitHub
- Sortie de la config Firebase du code source vers des variables d'environnement Vite (`VITE_*`)
- Création de `client/.env` (gitignored) avec la nouvelle clé
- Mise à jour `client/.gitignore`, `.env.example`, `client/src/firebase.js`

---

## Tâches

### À faire
- 1 — Installer Firebase Admin SDK dans `/server` (`npm install firebase-admin`)
- 2 — Implémenter le streaming SSE dans `server/routes/chat.js` (OpenAI, Anthropic, Mistral, Gemini)
- 3 — Intégrer `marked` + `highlight.js` dans `MessageList.jsx` pour le rendu Markdown
- 4 — CRUD conversations Firestore + affichage sidebar
- 5 — Dropdown modèle fonctionnel dans `InputArea.jsx`
- V2, conception de l'agent (avant la première ligne de code MCP) — Code Mode ou appels d'outils directs ? Comparer Code Mode (bac à sable requis : Workers, ou sous-processus isolé sur le VPS Node) à la recherche d'outils et aux appels directs, sur les connecteurs prévus (section 19 du CLAUDE.md). Point de départ : `~/dev/wiki/mcp-code-mode.md` (inscrit le 08/12/2026).

### Réalisées
_(aucune pour l'instant)_

---

## État général du projet

| Élément | État |
|---|---|
| Auth Firebase (client) | ✅ Fonctionnel |
| Layout principal | ✅ Scaffoldé |
| GET /api/models | ✅ Fonctionnel |
| ModelSelector.jsx | ✅ Fonctionnel |
| POST /api/chat (streaming SSE) | ❌ Non implémenté (501) |
| CRUD conversations Firestore | ❌ Non implémenté |
| Firebase Admin SDK | ❌ Non installé |
| Rendu Markdown | ❌ Non implémenté |
