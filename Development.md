## Where to start

Run commands from the [repository root](https://github.com/ej3mpl0/atallo-cli). Use Node.js 22 or 24 for the app and JavaScript tests. Python 3.9 or later is required for catalogue refreshes and live requirement lookups. The app has no package installation step.

| Area | Source | Focused tests |
| --- | --- | --- |
| Search and language | `web/motor.mjs` normalises queries and ranks matches. `web/guias.json` provides terms and custom steps. | `node --test motor.test.mjs test/catalogo.test.mjs` |
| Filing routes and documents | `web/itinerario.mjs` resolves routes by period and edition. `web/documentos.mjs` filters templates and attachments. | `node --test test/modelos.test.mjs` |
| Fishing guide | `web/pesca.mjs` interprets choices, `web/chat.mjs` guides the conversation and `web/impreso-campos.mjs` maps known fields. | `node --test test/pesca.test.mjs test/folla.test.mjs` |
| PDF editing | `web/modelo-core.mjs` handles personal PDFs. `web/impreso-core.mjs` and `web/impreso-editor.mjs` handle catalogue forms. | `node --test test/modelo.test.mjs test/impreso.test.mjs` |
| Dates and history | `web/calendario.mjs`, `web/cambios.mjs` and `web/arquivo.mjs`. | `node --test test/calendario.test.mjs test/cambios.test.mjs test/arquivo.test.mjs` |
| Local server and sessions | `atallo.mjs` starts the server, `servidor.mjs` defines routes and public files, and `modelos.mjs` validates the edition before fetching. | `node --test servidor.test.mjs` |
| Automatic updates | `sincronizacion.mjs` decides when to check. `actualizar.py` builds the snapshot and `web/publicacion.mjs` checks the files before a browser switches versions. | `node --test test/sincronizacion.test.mjs test/publicacion.test.mjs` and the Python tests. |
| Agent integration | `mcp.mjs` handles local stdio. `mcp-tools.mjs` defines the tools. The CLI and MCP share catalogue logic in `consultas.mjs`. | `node --test test/mcp.test.mjs` |

## Verify a change

```sh
node --test
node comparar.mjs
python3 -B -m unittest discover -s scripts
```

On Windows, use `python` if that is the installed command. `comparar.mjs` evaluates ranking against [synthetic queries](https://github.com/ej3mpl0/atallo-cli/blob/main/consultas.json). Ranking alone cannot confirm deadlines or forms.

Use [offline mode](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) to reproduce an issue against a stable snapshot. Include synthetic data and exercise both languages. For edition changes, check that links and documents from the previous edition are no longer offered.

## Static hosting

The [public website](https://atallo-cli.vercel.app/) is deployed from `main`. [vercel.json](https://github.com/ej3mpl0/atallo-cli/blob/main/vercel.json) selects the Other preset, skips installation and compilation, and publishes only `web/`. The browser requests images, fonts, data and PDF workers directly. There are no Vercel Functions, image transformations, analytics scripts or Vercel Cron Jobs.

Keep personal files outside `web/`. When adding an asset, also check the public list in `servidor.mjs` and the extensions in `.vercelignore`. The public site can open compatible forms from verified blank files. The local API and linked sessions require a local server.

## Automatic publication

The [GitHub Actions workflow](https://github.com/ej3mpl0/atallo-cli/actions/workflows/catalogue.yml) is scheduled every 15 minutes. [GitHub can delay scheduled jobs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). Each run checks the same six-hour interval, change of day in Madrid and dated events as the local server. To force a refresh, choose **Run workflow** on `main`.

1. `node scripts/actualizar-web.mjs` reads the last public snapshot. When due, it runs `actualizar.py` and checks the result. Add `--force` to skip the time check. Both commands can write to `web/`.
2. The workflow stages only `catalogo.json`, `servizos.json`, `documentos.json` and `cambios.json` in `web/`. It pushes to `main` without forcing. A concurrent change to the branch takes priority. A check can advance the timestamp without creating an entry in **Cambios**.
3. Vercel publishes the new revision. Visible tabs check the catalogue version every five minutes and when they regain visibility or connectivity. A new snapshot is held until an active procedure closes. On failure, the tab keeps its last valid copy.

The [workflow file](https://github.com/ej3mpl0/atallo-cli/blob/main/.github/workflows/catalogue.yml) restricts publication to the upstream repository and `main`. It uses the GitHub job token for the push. Vercel credentials and local profiles are unnecessary.

## How a catalogue is built

1. `scripts/servizos.py` reads both RDF feeds and extracts extra information. Code, year and publication number identify an edition. Matching only the code can combine unrelated listings.
2. `scripts/aperturas.py` cross-checks announcements in both languages. An item missing from a single results page is insufficient evidence for removal. `scripts/documentos.py` extracts times, printable forms and attachments. `scripts/requisitos.py` reads public sections on demand.
3. `actualizar.py` compares snapshots, records changes and writes the new set with one writer at a time. The next update can recover from an interrupted replacement. `scripts/arquivo.py` builds the initial index of closed listings.

## Maintain the bundled data

These commands **write to `web/`**. To refresh only your personal copy, use `node atallo.mjs actualizar`, which writes to `.atallo/`.

| Maintenance task | Command |
| --- | --- |
| Rebuild the guide from the Xunta feeds | `python3 actualizar.py` |
| Use two local feeds, Spanish first | `python3 actualizar.py es.xml gl.xml` |
| Rebuild the initial archive | `python3 -m scripts.arquivo` |
| Refresh the bilingual document index | `python3 scripts/documentos.py --completo` |

Full checks can take several minutes. The last command accepts `--carpeta` with `CODE-lang.html.gz` pages and `--modelos` with blank `CODE-lang.pdf` originals for fingerprinting. Never put completed forms in those directories.

Review the data changes in both languages before publishing, especially editions, dates and filing methods. Preserve [source attribution and licences](https://github.com/ej3mpl0/atallo-cli/wiki/Sources-and-licences).

[Local API](https://github.com/ej3mpl0/atallo-cli/wiki/Local-API) · [Terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Privacy](https://github.com/ej3mpl0/atallo-cli/wiki/Privacy)
