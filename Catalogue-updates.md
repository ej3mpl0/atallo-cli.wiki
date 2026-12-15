## Which copy am I using?

The [hosted app](https://atallo-cli.vercel.app/) updates automatically even if your computer is off. Atallo checks the Xunta after six hours, when the date changes in Madrid and as known opening and closing times pass. The calendar uses Madrid time to show whether a published application window is open.

- Check **Última comprobación** in the catalogue, calendar or history to see when Atallo last checked the source.
- A visible tab checks for a new publication every five minutes, when you return to it and when you reconnect. Choose **Buscar cambios** to check immediately.
- If a procedure changes while you are preparing an application, Atallo keeps the form open and applies the new catalogue when you leave. Save your PDF before closing the editor.
- If a download fails, the open tab keeps the last valid data. Check any urgent deadline on the [official page](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos). See [recent checks](https://github.com/ej3mpl0/atallo-cli/actions/workflows/catalogue.yml) for the publication status.

## Refresh your local copy

The [local app](https://github.com/ej3mpl0/atallo-cli/wiki/Getting-started) can fetch new data automatically. To refresh dates and links immediately, open a terminal in the project folder and run the following command. You need internet access and Python 3.9 or later. Check your installation with `python --version` on Windows or `python3 --version` on macOS and Linux.

```sh
node atallo.mjs actualizar
```

Wait for the summary of listings, additions, removals and revisions. If a feature such as the calendar is missing, [update the program itself](https://github.com/ej3mpl0/atallo-cli/wiki/Home).

## How local updates work

Atallo starts with `web/` and keeps local public data in `.atallo/`, outside version control. The snapshot contains the catalogue, service links, change history and, when available, the document index. Your profile and form answers stay out of these files.

- At startup, Atallo checks the age of the data. A running server checks again after six hours, at midnight in Madrid and as known opening and closing times pass. Stopping the server stops the periodic checks.
- Short terminal queries can return the previous snapshot during an update. Run `node atallo.mjs actualizar` to wait for the result.
- In the local catalogue, calendar or history, choose **Actualizar agora** and check the last refresh time. If you have a form open, Atallo lets you finish your work before switching to the new catalogue.
- Some announcements appear on the Xunta portal before the RDF feed. A regular check reads the first two pages and rotates through up to three more. Run `node atallo.mjs actualizar --completo` to check every page of open and upcoming listings. This may take several minutes. Rebuilding the full attachment index is a separate [maintenance task](https://github.com/ej3mpl0/atallo-cli/wiki/Development).

## Work offline

In PowerShell, start the server with the following commands.

```powershell
$env:ATALLO_OFFLINE = '1'
node atallo.mjs web
```

After stopping it with **Ctrl+C**, run `Remove-Item Env:ATALLO_OFFLINE` in that terminal to restore online access. On macOS or Linux, set the variable for just one command.

```sh
ATALLO_OFFLINE=1 node atallo.mjs web
```

Offline mode keeps search and the calendar available. It disables catalogue updates, live requirements and automatic downloads of blank forms. External links still open their destinations if you have a connection.

## If a local update fails

1. Check your connection, system clock, Python version and offline setting. Let any other update finish.
2. Atallo keeps the last valid snapshot if the download fails, the bilingual records disagree on key fields, fewer than 500 listings arrive or more than 10% of the catalogue disappears. If the local catalogue is unreadable, it falls back to the bundled copy.
3. The document index can remain on an older version after a partial refresh. Confirm the form and deadline in the [official guide](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos). Keep `.atallo/` intact so you retain your local history.

[Missing listings](https://github.com/ej3mpl0/atallo-cli/wiki/Frequently-asked-questions) · [Calendar and change history](https://github.com/ej3mpl0/atallo-cli/wiki/Calendar-and-change-history) · [Sources and licences](https://github.com/ej3mpl0/atallo-cli/wiki/Sources-and-licences)
