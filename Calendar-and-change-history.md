## When do applications open and close?

Open the [calendar](https://atallo-cli.vercel.app/?vista=calendario) and search by code or title. Choose **Próximas datas** for upcoming events, **Mes completo** for a whole month or click a day on the grid. Filter by **Aperturas** (openings) or **Peches** (closings).

![Atallo’s calendar filtered by IN425B on 15 December 2026. Applications open on 22 December at 09:00 and close on 30 June 2027 at 23:59, Madrid time.](https://raw.githubusercontent.com/wiki/ej3mpl0/atallo-cli/imaxes/prazos.png)

In this example, [IN425B, edition 2026/1](https://sede.xunta.gal/gl/detalle-procedemento?codtram=IN425B&ano=2026&numPubAno=1) had yet to open on 15 December 2026. The grid shows December, while **Próximas datas** also shows the closing date the following June. Both events belong to the same application period. Check for changes on the official page before relying on a date.

| Label | Meaning |
| --- | --- |
| **En prazo hoxe** | Both dates are known and the current time falls within the published window. Check for early closure. |
| **Sen data de peche** | Only the opening date is known. An old opening date does not imply annual recurrence or continued availability. |
| **Sen datas válidas** | No usable date is available for the calendar. Check the official page. |
| **Horario sen confirmar** | Confirm the time with the Xunta. Atallo omits conflicting times across language versions. |
| **Pendente de verificación** | Atallo found an announcement but has yet to confirm whether applications opened. |

## Save dates

- **Descargar .ics** exports the entire selection, including results beyond the visible rows. Under **En prazo hoxe**, choose **Peches .ics** for closing dates. For a single procedure, use **Gardar datas .ics** on its page when available.
- Dates are shown in Madrid time. For a confirmed time, Atallo exports a one-minute event in UTC. Your calendar may convert it to your own time zone. A date without a confirmed time becomes an all-day event.
- The downloaded file is a snapshot. If the Xunta changes a deadline, review the events you imported and download a fresh copy. Atallo cannot update your calendar automatically.

## See what changed

Open [Cambios](https://atallo-cli.vercel.app/?vista=cambios) and search by code. Filter by **Altas** (added), **Baixas** (removed) or **Cambios** (revised). For a revision, compare **Antes** with the new values. The timestamp is when Atallo detected the difference, which can be later than publication.

A removal means a code disappeared from the guide between two checks. Verify any closure on the official page. History starts with the first available snapshot and can miss listings that appeared and disappeared between checks. The [hosted catalogue updates automatically](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates). Choose **Buscar cambios** to load the latest publication. Checks that find no changes leave the history as it was.

## Find an older edition

Use **Catálogo → Anteriores** and search by code or title. For example, `ED202A` was in the archive on 15 December 2026. Compare the dates with [edition 2026/1 on the Xunta portal](https://sede.xunta.gal/gl/detalle-procedemento?codtram=ED202A&ano=2026&numPubAno=1).

Archived entries are read-only. Atallo combines recorded removals with an index of closed listings and displays one previous edition per code missing from the current guide. If a code returns, the current entry takes priority. Recorded changes remain available.

[Terminal commands](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Catalogue updates](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) · [Official guide](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos)
