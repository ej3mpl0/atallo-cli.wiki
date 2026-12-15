## Connect to a local instance

Run `node atallo.mjs web --puerto=8080` and use the exact origin shown in the terminal, here `http://127.0.0.1:8080`. The server is for one person on the same computer. Keep it on loopback. The hosted website serves static files only and has no `/api/` endpoints.

All endpoints require **POST**, `Content-Type: application/json` and a JSON object with the specified keys. The maximum body size is 16,384 bytes. The request origin must match the scheme, host and port. Use `127.0.0.1` consistently, including in the origin.

## Try a search

Run this example from a module on the local site. The browser supplies the origin. The response is an array of matching entries. For more detail in the terminal, run `node atallo.mjs ficha PE405A --json`.

```js
const response = await fetch('/api/buscar', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ q: 'PE405A', lang: 'gl' })
})
if (!response.ok) throw new Error(String(response.status))
const results = await response.json()
console.log(results.map(({ id, title }) => ({ id, title })))
```

## Requests without a linked session

| Endpoint | Example body | Result |
| --- | --- | --- |
| `/api/buscar` | `{"q":"licenza de pesca","lang":"gl"}` | Matches, or the catalogue for an empty query. Maximum of 1,000 characters in `q`. |
| `/api/sincronizacion` | `{}` | `status`, last check in `checkedAt` and manual refresh availability in `manualAt`. |
| `/api/actualizar` | `{}` | Requests a background check and returns the status. Read `/api/sincronizacion` again for the outcome. |
| `/api/requisitos` | `{"id":"BS423A","year":"2015","pub":"1","lang":"gl"}` | Available sections as arrays of text. Possible keys are `audience`, `period` and `documents`. |
| `/api/modelo` | `{"id":"PE405A","year":"2009","pub":"1","lang":"gl","number":"13214966"}` | Blank PDF as `application/octet-stream`. Read it with `arrayBuffer()`. |

The examples reflect editions checked on 15 December 2026. **Send strings** for `year`, `pub` and `number`. Get the code, year and publication number from the current record in `/catalogo.json`. The document number is the last component of `formUrl` or the `id` of a supported PDF attachment in the selected language. The server resolves the official URL itself. It accepts neither arbitrary URLs nor form answers.

`status` can be `idle`, `checking`, `ok` or `error`. `checkedAt` is a UTC timestamp or `null`. `manualAt` is a Unix timestamp in milliseconds, or `null` when another check is available. Manual requests are at least a minute apart. A failed check can increase the delay.

## Linked checklist

Start with `node atallo.mjs tramitar BS423A`. The private link contains a one-time code valid for two minutes. Let the local app exchange it for the session cookie. Keep it out of logs and issue reports.

| Endpoint | Example body | Effect |
| --- | --- | --- |
| `/api/vincular` | `{"code":"…"}` | Redeems the real link code and returns `id`, `lang` and `checks`. |
| `/api/estado` | `{}` | Reads the linked checklist. |
| `/api/progreso` | `{"id":"BS423A","checks":[true,false,false,false]}` | Replaces the check marks and returns the updated state. |
| `/api/cerrar` | `{}` | Revokes the session and returns `{"ok":true}`. |

The cookie is `HttpOnly` with `SameSite=Strict` and path `/api/`. The session expires 20 minutes after linking. Send the same `id` and exactly as many booleans as the server returned in `checks`. The step count varies. A session gives no access to the Xunta.

## Troubleshooting

| HTTP status | What to check |
| --- | --- |
| `400`, `413`, `415` | Exact fields, types, body size and JSON content type. |
| `401` | Missing session, expired link or reused code. Start a fresh link if needed. |
| `403` | Origin, hostname and port. |
| `404`, `409` | Missing route, unavailable document or outdated edition. Read the catalogue again before requesting a form. |
| `429` | Too many simultaneous requests. Wait before retrying. |
| `502`, `503` | External lookup failure or offline mode. Check the official page. |

[Terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Catalogue updates](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) · [Development and testing](https://github.com/ej3mpl0/atallo-cli/wiki/Development)
