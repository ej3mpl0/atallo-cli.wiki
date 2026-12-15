## From search to checklist

Run these commands in the directory containing `atallo.mjs` with Node.js 22 or 24. Use keywords or a public procedure code. Your shell may keep a history of commands.

```sh
node atallo.mjs --help
node atallo.mjs buscar "Quero pescar" --limite=2
node atallo.mjs ficha MT806A
node atallo.mjs tramitar "Quero pescar"
```

The last command asks **Onde queres pescar?** (“Where do you want to fish?”). Enter the option number or type `MT806A` for [a river or reservoir](https://github.com/ej3mpl0/atallo-cli/wiki/Freshwater-fishing-licence-MT806A) or `PE405A` for [the sea](https://github.com/ej3mpl0/atallo-cli/wiki/Sea-fishing-licence-PE405A). Press **Enter** without typing anything to cancel.

After choosing a procedure, open the private link in the terminal. Check off steps or choose **Abrir a conversa** for guided help. The terminal counts the steps you marked. Only the official service can show your application status.

The one-time link expires after two minutes. A linked session lasts 20 minutes. Choose **Desvincular** to end it early and **Ctrl+C** to stop the server.

## Common commands

| Task | Command |
| --- | --- |
| Search in Spanish | `node atallo.mjs buscar "Licencia de pesca" --es --limite=5` |
| Sample the catalogue | `node atallo.mjs catalogo --limite=5 --json` |
| Read steps and official links | `node atallo.mjs ficha BS423A` |
| Print a checklist and draft letter | `node atallo.mjs preparar PR004A` |
| Open a linked checklist | `node atallo.mjs tramitar PE405A --abrir` |
| Start the local app in Spanish on a chosen port | `node atallo.mjs web --es --puerto=8080` |
| Open the Xunta page | `node atallo.mjs abrir MT806A` |
| Refresh the catalogue and wait for the result | `node atallo.mjs actualizar` |

Galician is the default. Choose `--gl` or `--es`. For lists, `--limite=N` accepts values from 1 to 5,000 and defaults to 10. The web server picks a free port unless you specify `--puerto`.

`preparar` writes text to standard output. To save it, use `node atallo.mjs preparar PR004A > borrador.txt`. This overwrites an existing file of the same name. Use [the general request form PR004A](https://sede.xunta.gal/gl/detalle-procedemento?codtram=PR004A) only when no dedicated procedure or form applies. For an existing case, check available actions on the official portal first.

## Read JSON results

```sh
node atallo.mjs tramitar "Quero pescar" --json
node atallo.mjs tramitar PE405A --json
node atallo.mjs ficha MT806A --es --json
node atallo.mjs ficha CT111C --json
```

- With `--json`, `tramitar` skips the server. An ambiguous query returns `question` and `items`. Choose a code and run the command again. Both `buscar` and `catalogo` return `date`, `total` and `items`.
- For a current procedure, `steps` lists preparation tasks and `finishSteps` explains how to finish. Use `url` for the official page, `startUrl` for the service, `formUrl` for a blank PDF and `printUrl` for a printable form. Optional links can be `null`.
- Check `stage` and `format` in `annexes`. An item with `later: true` belongs to a later stage. Always check the official requirements, even when this list is empty.
- `ALQUILER`, `PADRON`, `EXPEDIENTES` and `VIDA` are Atallo shortcuts. Check `official` before treating a result as a Xunta procedure code.

## Deadlines, changes and archives

```sh
node atallo.mjs calendario
node atallo.mjs calendario 2026-12 --es --json
node atallo.mjs calendario 2026-12 --ics
node atallo.mjs cambios --json --limite=3
node atallo.mjs arquivo ED202A
node atallo.mjs archivo "formación" --es --json
```

- `calendario` lists upcoming dates. A `YYYY-MM` argument selects a month and can include archived dates. JSON uses `timeZone: "Europe/Madrid"` and `type` values of `start` or `end`. If `time` is `null` or `unconfirmed` is `true`, verify the time on the official page.
- `--ics` writes the entire selection to standard output and ignores `--limite`. Use **Descargar .ics** in the [calendar](https://github.com/ej3mpl0/atallo-cli/wiki/Calendar-and-change-history) to save a UTF-8 file directly.
- `cambios --json` groups changes by check. Each record in `entries` contains `at`, `added`, `removed` and `updated`. Revisions retain `before` and `after`.
- `arquivo` and `archivo` are aliases. If a code only exists in the archive, `ficha` returns `archived: true`. You can read the previous edition. Both `tramitar` and `preparar` require a current entry.

[Local API](https://github.com/ej3mpl0/atallo-cli/wiki/Local-API) · [Updates and offline use](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) · [Privacy](https://github.com/ej3mpl0/atallo-cli/wiki/Privacy)
