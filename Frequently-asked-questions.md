## How can I tell whether I filed successfully?

Look for the administration’s **registration receipt**. If you applied through the Xunta portal, open [A miña sede → Expedientes](https://sede.xunta.gal/gl/como-podo/consultar-xestionar-meus-expedientes) and find the submission. If you only see a draft under **Borradores**, check which steps remain. Ticking off a checklist, saving a PDF or paying a fee alone does not confirm registration.

### Can Atallo upload the completed PDF for me?

You control the handover. Open the official service from the procedure page and follow its instructions. Many services require you to complete their online form. Upload only the documents requested. For filing on paper, check that you qualify and that you have the right edition before signing.

### I paid for a fishing licence. Why can't I find it?

For surface fishing at sea, use the **€** button in SIPMAR, return to the application, sign and send it. Check the [PE405A steps](https://github.com/ej3mpl0/atallo-cli/wiki/Sea-fishing-licence-PE405A) and your receipts before making another payment. For a river or reservoir, see [MT806A](https://github.com/ej3mpl0/atallo-cli/wiki/Freshwater-fishing-licence-MT806A).

### The page and the PDF show different annex numbers. Which should I use?

Compare the procedure code, category and edition. [PE405A](https://github.com/ej3mpl0/atallo-cli/wiki/Sea-fishing-licence-PE405A) is one documented example. Confirm the current form with the Xunta before signing. Keep the original annex number intact.

### Why is there no button to apply?

The application period may be upcoming, closed or awaiting verification. The catalogue may also lack a direct link. Open **Ficha oficial** and check the accepted filing method. Archived entries under **Anteriores** are read-only. Early access to an attachment does not open the application window.

### Where did yesterday’s listing go?

Search for the code without filters. Check **Catálogo → Anteriores** and look in **Cambios** for a removal or revision. Choose **Buscar cambios** on the website or **Actualizar agora** in the local app. Compare the result with the [official guide](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos). A removal alone does not establish a closing date. See [calendar and change history](https://github.com/ej3mpl0/atallo-cli/wiki/Calendar-and-change-history).

### Why does Atallo ask for a blank file before I can resume my PDF?

The hosted editor checks the original template before restoring answers. Save the original from the official page, select it in Atallo, then choose **Retomar un PDF gardado** and select the completed unsigned copy. Match the edition and language. This works for compatible copies saved by the catalogue editor. A worksheet or simulation will not work. Preserve any signed files. See [forms and attachments](https://github.com/ej3mpl0/atallo-cli/wiki/Forms-and-attachments).

### The web app will not open or my link has expired

Try the [hosted app](https://atallo-cli.vercel.app/). For a local copy, run `node atallo.mjs web` and use the exact address printed in the terminal. Let Atallo pick a free port. Opening `web/index.html` directly can block JavaScript modules. If a link from `tramitar` expired, stop that instance and start a fresh session for the same code. Keep the new link private.

### Can I search offline?

Yes. Use the [local app in offline mode](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates). Live requirements and automatic form downloads need access to the Xunta. If entire commands are missing, check [how to update your copy](https://github.com/ej3mpl0/atallo-cli/wiki/Home).

### Where should I report an error?

For questions about an application or required documents, use **Onde obter máis información** on the official page. For an Atallo problem, check [project issues](https://github.com/ej3mpl0/atallo-cli/issues). Include the public code, language, command or button, what you expected and what happened. Use a [reproducible example without personal information](https://github.com/ej3mpl0/atallo-cli/wiki/Privacy).
