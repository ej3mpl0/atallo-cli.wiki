## Where does my information go?

Use a trusted device. Search with a public code or a few keywords. Leave names, ID numbers, addresses and other personal details out of searches and commands. Your terminal may retain its history.

**Only sign in on the official service.** Atallo never needs your password, SMS code or Chave365 credentials. It has no access to your Xunta account or case files.

| Action | What happens |
| --- | --- |
| Open the hosted app | Your browser requests static files from Vercel. As with other websites, the host receives the request URL and network information. Avoid putting private details in links. |
| Search in the web app | The browser matches your query against the downloaded catalogue. The optional local search API is available separately. |
| Fill in a profile or prepare a PDF | The tab processes your profile, answers and selected files. Atallo keeps them out of requests to the local server and the static host. |
| Link the terminal | The local server holds the procedure code, language and checked steps. The terminal shows your progress. |
| Check for updates on the website | Your tab checks the version of a public JSON file on Vercel. GitHub Actions fetches the Xunta feeds independently. These checks do not send your searches, PDF or answers. |
| Refresh the local catalogue | The local updater requests public data from the Xunta. It may run in the background. |
| Request requirements or a blank form | The local server receives a code, year, publication number, language and, for a PDF, document number. It looks up the public source without sending your answers. |
| Follow an official link | The destination service handles the visit. Check its address before entering credentials. |

## Clear a profile, conversation or download

- **O meu perfil** is optional. Only add information you want to reuse in that tab. Leave your national ID number out of the profile. Your browser may separately offer saved autofill details.
- **Borrar e saír** closes the conversation and discards its answers. To clear the profile, choose **O meu perfil → Borrar perfil**, reload or close the tab. Details you already copied into a draft remain there.
- Downloads and clipboard contents can persist after closing Atallo. Store PDFs privately. On a shared computer, check the downloads folder, clipboard history and print queue.

## End a linked session

The private link created by `tramitar` works once for two minutes. After opening it, the session lasts 20 minutes. Keep the link, cookie and terminal screenshots private. Choose **Desvincular** to revoke the session or press **Ctrl+C** to stop the server. Keep the port on the loopback interface.

## Work without automatic requests

`ATALLO_OFFLINE=1` disables catalogue refreshes and live lookups of requirements and forms. External links can still open if you follow them. See the [PowerShell and shell instructions](https://github.com/ej3mpl0/atallo-cli/wiki/Catalogue-updates).

## Report a problem safely

Reproduce the problem with **Probar con datos de exemplo** or a public procedure code. Include the version, language, step and error message. Remove personal data before sharing anything. Never post completed documents or session links.

[Forms and attachments](https://github.com/ej3mpl0/atallo-cli/wiki/Forms-and-attachments) · [Local API](https://github.com/ej3mpl0/atallo-cli/wiki/Local-API) · [Frequently asked questions](https://github.com/ej3mpl0/atallo-cli/wiki/Frequently-asked-questions)
