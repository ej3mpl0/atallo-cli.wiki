## Choose how to use Atallo

**[In your browser](https://atallo-cli.vercel.app/)** you can search the [automatically updated catalogue](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates), check dates, export calendar entries and prepare paperwork without installing anything. For compatible PDFs, download the blank original from the Xunta first and select it in Atallo. [How to open and save forms](https://github.com/ej3mpl0/atallo-cli/wiki/Forms-and-attachments).

**On your computer** you can also refresh the catalogue from the Xunta, fetch current requirements and open more forms directly. Use Node.js 22 or 24, a recent browser and, for updates and live requirements, Python 3.9 or later. No account or package installation is required.

```sh
git clone https://github.com/ej3mpl0/atallo-cli.git
cd atallo-cli
node --version
node atallo.mjs web --abrir
```

If you already have a copy or have [downloaded the CLI release](https://github.com/ej3mpl0/atallo-cli/releases/latest), open a terminal in the folder containing `atallo.mjs` and run the last two commands. Leave the terminal open. If the browser does not open, follow the `http://127.0.0.1` address with the port printed in the terminal. Press **Ctrl+C** to stop the server.

The interface starts in Galician. Choose **ES** for Spanish, or run `node atallo.mjs web --es --abrir`. The [language guide](https://github.com/ej3mpl0/atallo-cli/wiki/Language-guide) explains the buttons in both languages.

## Try a fishing licence with sample data

1. Search for **Quero pescar** (“I want to fish”) and choose **Comezar**. Select **No mar → En superficie**.
2. Choose a first application or a renewal, a duration and a notification method. Click a previous answer to change it.
3. When asked for your name, select **Probar con datos de exemplo**. Review the choices and select **Crear o meu PDF**.
4. Choose **Ver PDF** and look for the simulation watermark. You can leave without saving a file. No payment or submission took place.

For a real application, follow the [sea fishing](https://github.com/ej3mpl0/atallo-cli/wiki/Sea-fishing-licence-PE405A) or [freshwater fishing](https://github.com/ej3mpl0/atallo-cli/wiki/Freshwater-fishing-licence-MT806A) guide. You can go straight to the official service without creating a PDF.

## Find a procedure by name or code

Try **Como renovo o título de familia numerosa?** (“How do I renew my large family certificate?”) or search for `BS423A`. If several results look similar, compare the titles and filter **Catálogo** by subject, applicant or filing method.

1. Ask **Que documentación preciso?** (“What documents do I need?”) or **Cal é o prazo?** (“When is the deadline?”). Atallo uses rules to match questions. If a phrase fails, try fewer words or use the procedure code.
2. Choose **Preparar os meus datos** in the conversation or **Preparar a miña folla** on the procedure page. Enter only the details you want on your worksheet. Leave the fields blank for a checklist.
3. Select **Revisar o borrador → Crear PDF de preparación**. Compare your checklist with the [official BS423A page](https://sede.xunta.gal/gl/detalle-procedemento?codtram=BS423A). Check who qualifies, which application type to choose and which attachments apply. Keep the worksheet for your own use.
4. Submit through the service indicated on the official page. Complete the application, add the required documents, sign and keep the registration receipt. If you can file on paper, follow that page’s instructions for delivery to a registry.

Use the [calendar and change history](https://github.com/ej3mpl0/atallo-cli/wiki/Calendar-and-change-history) to track deadlines and previous listings. See [catalogue updates](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) to check when your copy was last refreshed.
