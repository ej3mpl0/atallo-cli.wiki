## Consultar o servidor de Atallo

Inicia `node atallo.mjs web --puerto=8080` e usa a orixe exacta que imprime o terminal, neste caso `http://127.0.0.1:8080`. O servidor está pensado para unha soa persoa no equipo local. Non o expoñas á rede.

Todas as rutas da API reciben **POST**, `Content-Type: application/json` e un **obxecto JSON** cos campos indicados, sen claves adicionais. O corpo admite ata 16 384 bytes. A orixe debe coincidir en protocolo, servidor e porto. `localhost` e `127.0.0.1` non son intercambiables.

### Proba de lectura

Este exemplo usa `fetch` nun módulo da propia web local. O navegador engade a orixe. O resultado de `/api/buscar` é unha matriz de fichas. Para obter os datos complementarios dunha ficha no terminal, usa `node atallo.mjs ficha PE405A --json`.

```js
const resposta = await fetch('/api/buscar', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ q: 'PE405A', lang: 'gl' })
})
if (!resposta.ok) throw new Error(String(resposta.status))
const fichas = await resposta.json()
console.log(fichas.map(({ id, title }) => ({ id, title })))
```

### Consultas sen sesión vinculada

| Ruta | Corpo de exemplo | Resposta |
| --- | --- | --- |
| `/api/buscar` | `{"q":"licenza de pesca","lang":"gl"}` | Coincidencias. Con `q` baleiro, o catálogo. Máximo de 1000 caracteres na consulta. |
| `/api/sincronizacion` | `{}` | `status`, última comprobación en `checkedAt` e dispoñibilidade da actualización manual en `manualAt`. |
| `/api/actualizar` | `{}` | Solicita unha revisión en segundo plano e devolve o estado. Volve consultar `/api/sincronizacion` para coñecer o resultado. |
| `/api/requisitos` | `{"id":"BS423A","year":"2015","pub":"1","lang":"gl"}` | Apartados dispoñibles da ficha en listas de texto. As claves posibles son `audience`, `period` e `documents`. |
| `/api/modelo` | `{"id":"PE405A","year":"2009","pub":"1","lang":"gl","number":"13214966"}` | PDF en branco como `application/octet-stream`. Le a resposta con `arrayBuffer()`. |

Os identificadores do exemplo corresponden á edición consultada o 15/12/2026. **Envía cadeas**, tamén para `year`, `pub` e `number`. Toma o código, o ano e a publicación da entrada actual en `/catalogo.json`. O número do modelo é o identificador final de `formUrl` ou o `id` dun anexo PDF admitido para ese idioma. O servidor resolve a ligazón. Non acepta un URL arbitrario nin datos para cubrir o documento.

`status` pode valer `idle`, `checking`, `ok` ou `error`. `checkedAt` é unha marca temporal en UTC ou `null`. `manualAt` é un instante en milisegundos desde a época Unix ou `null` se xa se pode pedir outra revisión. As peticións manuais sepáranse polo menos un minuto. Tras un erro pode haber unha espera maior.

### Lista vinculada ao terminal

A sesión créase con `node atallo.mjs tramitar BS423A`. A ligazón contén un código privado dun só uso, válido durante dous minutos. Deixa que a web o troque pola cookie de sesión. Non o gardes en rexistros nin en incidencias.

| Ruta | Corpo | Efecto |
| --- | --- | --- |
| `/api/vincular` | `{"code":"…"}` | Consome o código real da ligazón e devolve `id`, `lang` e `checks`. |
| `/api/estado` | `{}` | Devolve o estado da lista vinculada. |
| `/api/progreso` | `{"id":"BS423A","checks":[true,false,false,false]}` | Substitúe as marcas da lista e devolve o estado actualizado. |
| `/api/cerrar` | `{}` | Revoga a sesión e devolve `{"ok":true}`. |

A cookie é `HttpOnly`, con `SameSite=Strict` e ruta `/api/`. A sesión dura vinte minutos desde a vinculación. Usa o mesmo `id` e tantos valores booleanos como elementos recibises en `checks`. O número de pasos pode variar. A sesión non dá acceso á Xunta.

### Se unha petición falla

| HTTP | Que revisar |
| --- | --- |
| `400`, `413`, `415` | Campos exactos, tipos, tamaño do corpo e formato JSON. |
| `401` | Ligazón xa usada ou caducada, ou sesión ausente. Inicia unha nova vinculación se é preciso. |
| `403` | Orixe, nome do servidor e porto. |
| `404`, `409` | Ruta ou documento non dispoñible, ou edición distinta da actual. Volve ler o catálogo antes de pedir o impreso. |
| `429` | Hai varias consultas simultáneas. Agarda antes de repetir. |
| `502`, `503` | Fallou a consulta externa ou está activo o modo sen conexión. Comproba a ficha na sede. |

[Terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Como se actualizan os datos](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos) · [Código e probas](https://github.com/ej3mpl0/atallo-cli/wiki/Desenvolvemento)
