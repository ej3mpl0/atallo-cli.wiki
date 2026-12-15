## What would you like to do?

**[Open Atallo in your browser](https://atallo-cli.vercel.app/)** · [Download the CLI](https://github.com/ej3mpl0/atallo-cli/releases/latest) · [Run it locally](https://github.com/ej3mpl0/atallo-cli/wiki/Getting-started) · [Use the agent skill and MCP](https://github.com/ej3mpl0/atallo-cli/wiki/Agent-skill-and-MCP)

Atallo helps you find a procedure in the Xunta de Galicia’s public catalogue, check when applications open and prepare the paperwork on your device. The [getting started guide](https://github.com/ej3mpl0/atallo-cli/wiki/Getting-started) walks you through a fishing licence application using sample data.

**Ready to apply?** Follow the link on the procedure page to the official service. Sign and submit there, then keep the registration receipt. Atallo is an independent guide and cannot file an application for you.

| I want to… | Open this guide |
| --- | --- |
| Find a procedure by name or code | [Getting started](https://github.com/ej3mpl0/atallo-cli/wiki/Getting-started) |
| Understand the Galician and Spanish buttons | [Language guide](https://github.com/ej3mpl0/atallo-cli/wiki/Language-guide) |
| Fish from the coast | [Sea fishing licence · PE405A](https://github.com/ej3mpl0/atallo-cli/wiki/Sea-fishing-licence-PE405A) |
| Fish in a river or reservoir | [Freshwater fishing licence · MT806A](https://github.com/ej3mpl0/atallo-cli/wiki/Freshwater-fishing-licence-MT806A) |
| Fill in a PDF, choose attachments or resume a saved copy | [Forms and attachments](https://github.com/ej3mpl0/atallo-cli/wiki/Forms-and-attachments) |
| Save a deadline, see what changed or find an older listing | [Calendar and change history](https://github.com/ej3mpl0/atallo-cli/wiki/Calendar-and-change-history) |
| Refresh the catalogue or work offline | [Catalogue updates](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates) |
| Clear my profile or end a linked session | [Privacy](https://github.com/ej3mpl0/atallo-cli/wiki/Privacy) |
| Find a receipt or fix a problem | [Frequently asked questions](https://github.com/ej3mpl0/atallo-cli/wiki/Frequently-asked-questions) |

### Already have Atallo?

Run `node atallo.mjs --help` in the project folder. If `calendario`, `cambios` or `arquivo` is missing, your copy predates those features. For a clean Git checkout on `main`, stop the server with **Ctrl+C** and run the following commands.

```sh
git pull --ff-only
node atallo.mjs --help
node atallo.mjs web --abrir
```

If Git reports local changes or cannot fast-forward, review your work before updating. To refresh just the catalogue data, run `node atallo.mjs actualizar`.

### Developer resources

[Terminal commands](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Local API](https://github.com/ej3mpl0/atallo-cli/wiki/Local-API) · [Development and testing](https://github.com/ej3mpl0/atallo-cli/wiki/Development) · [Sources and licences](https://github.com/ej3mpl0/atallo-cli/wiki/Sources-and-licences) · [Repository](https://github.com/ej3mpl0/atallo-cli)
