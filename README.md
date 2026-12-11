# Landing Bravo Consulenza Italia (`bravoconsulenzaitalia.com`)

Stessa struttura di `LandingBravoItaliaOrg`: sito statico in `public/` servito da un **Cloudflare Worker**
(`src/worker.js`) che riceve il form su `POST /api/lead` e lo inoltra allo **stesso** Google Apps Script.

## Sviluppo in locale
VS Code + Live Server → *Go Live* (root già impostata su `public/`). Sulla porta 5500 l'invio è simulato.

## Configurazione Cloudflare (Worker → Settings → Variables and Secrets)
- `LEAD_WEBHOOK_URL` (Secret): **lo stesso** URL `/exec` usato dall'altra landing
- `LEAD_WEBHOOK_TOKEN` (Secret): **lo stesso** TOKEN
- `FORM_ID` (Variable, opzionale): di default `new landing_2` → così nello Sheet distingui le landing

Build: build command `npm run build` (non fa nulla), deploy command `npx wrangler deploy`.

## Clarity
Project ID `zrcdzypyuu` già impostato in `public/app.js` (`CLARITY_ID`). Parte solo dopo il consenso cookie.

## Link campagne
`https://bravoconsulenzaitalia.com/?utm_source=meta&utm_campaign=NOME`
