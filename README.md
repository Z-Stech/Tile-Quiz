# Tile Quiz admin backend

Needs Node 22.13+, HTTPS and a persistent disk. GitHub Pages cannot run it.

## Setup
1. `cd server && npm install`
2. Hash your password (12+ characters): `read -rs PW; PW="$PW" node server.js hash`
3. Gmail: enable 2-Step Verification and create an App Password.
4. Set these as host secrets (see `.env.example`), then `npm start`.
5. Set `API` in `../tq-track.js` to the backend URL and push the game.
6. Open `https://YOUR-BACKEND/admin`.

`TRUST_PROXY=1` only behind exactly one reverse proxy that sets X-Forwarded-For. Run one instance.

## API
| Route | Access |
|---|---|
| POST /api/admin/login `{email,password}` | rate limited |
| POST /api/admin/verify `{challenge,otp}` | rate limited |
| GET /api/admin/stats, activity, audit, purchases?status= | admin session |
| POST /api/admin/decide `{id,status,verifiedReference}` | admin session + `x-admin: 1` |
| POST /api/admin/logout `{all}` | admin session + `x-admin: 1` |
| POST /api/visit `{token,registered,name}` | public |
| GET, POST /api/purchases `{product,reference}` | player bearer token |

## Database, backup, recovery
`schema.sql` is the initial migration, applied at start.
Backup: `node -e "new (require('node:sqlite').DatabaseSync)('tilequiz.db').exec(\"VACUUM INTO 'backup.db'\")"`
Restore: stop the server, delete `tilequiz.db-wal` and `-shm`, copy the backup over `tilequiz.db`, start.

## Test
`npm test`
