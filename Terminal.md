## Da busca á lista de pasos

Executa as ordes no cartafol de `atallo.mjs` con Node.js 22 ou 24. Usa palabras clave ou un código público. As ordes poden quedar no historial do terminal.

```sh
node atallo.mjs --help
node atallo.mjs buscar "Quero pescar" --limite=2
node atallo.mjs ficha MT806A
node atallo.mjs tramitar "Quero pescar"
```

A última orde pregunta «Onde queres pescar?». Escolle o número ou escribe `MT806A` para [río ou encoro](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-fluvial-MT806A) ou `PE405A` para [mar](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-no-mar-PE405A). Preme **Intro** sen escribir nada para cancelar.

Se escolles un trámite, abre a ligazón privada que aparece no terminal. Na ficha podes marcar pasos e premer **Abrir a conversa** para preparar a licenza. O terminal amosa cantos pasos marcaches. **Ese contador non indica o estado dun expediente.** A ligazón caduca en dous minutos e só se pode usar unha vez. A sesión dura vinte minutos. Usa **Desvincular** para pechala antes e **Ctrl+C** para deter o servidor.

### Que orde me convén?

| Se queres… | Executa |
| --- | --- |
| Buscar en castelán | `node atallo.mjs buscar "Licencia de pesca" --es --limite=5` |
| Obter unha mostra do catálogo | `node atallo.mjs catalogo --limite=5 --json` |
| Ler os pasos e as ligazóns oficiais | `node atallo.mjs ficha BS423A` |
| Obter a lista e o esquema dun escrito | `node atallo.mjs preparar PR004A` |
| Abrir a web local cunha lista vinculada | `node atallo.mjs tramitar PE405A --abrir` |
| Iniciar a web en castelán nun porto concreto | `node atallo.mjs web --es --puerto=8080` |
| Abrir a ficha da Xunta no navegador | `node atallo.mjs abrir MT806A` |
| Renovar os datos e agardar polo resultado | `node atallo.mjs actualizar` |

A lingua predeterminada é o galego. Escolle `--gl` ou `--es`. Nas listaxes, `--limite=N` admite de 1 a 5000 e o valor predeterminado é 10. En `web` o porto escóllese automaticamente se non indicas `--puerto`.

`preparar` escribe texto na saída estándar. Para gardalo podes usar `node atallo.mjs preparar PR004A > borrador.txt`. Ese nome substituirá o contido dun ficheiro previo se xa existe. Usa a [solicitude xenérica PR004A](https://sede.xunta.gal/gl/detalle-procedemento?codtram=PR004A) só cando non haxa procedemento ou modelo específico. Se xa tes un expediente, comproba primeiro as accións dispoñibles na sede.

### Ler as respostas JSON

```sh
node atallo.mjs tramitar "Quero pescar" --json
node atallo.mjs tramitar PE405A --json
node atallo.mjs ficha MT806A --es --json
node atallo.mjs ficha CT111C --json
```

- Con `--json`, `tramitar` non inicia o servidor. Unha consulta ambigua devolve `question` e `items`. Escolle un código e volve consultar a ficha. As respostas de `buscar` e `catalogo` inclúen `date`, `total` e `items`.
- Na ficha actual, `steps` contén a lista de preparación e `finishSteps` os pasos adicionais para rematar. `url` leva á ficha, `startUrl` ao servizo responsable, `formUrl` ao modelo en branco e `printUrl` ao formulario para imprimir. As ligazóns opcionais poden valer `null`.
- `annexes` recolle os documentos dispoñibles. Mira `stage` e `format`. Se `later` vale `true`, o documento corresponde a unha fase posterior. Unha lista baleira non garante que esteas exento de achegar documentación.
- `ALQUILER`, `PADRON`, `EXPEDIENTES` e `VIDA` son accesos informativos de Atallo. Comproba `official` antes de tratar un resultado como código de procedemento da Xunta.

### Prazos, cambios e arquivo

```sh
node atallo.mjs calendario
node atallo.mjs calendario 2026-12 --es --json
node atallo.mjs calendario 2026-12 --ics
node atallo.mjs cambios --json --limite=3
node atallo.mjs arquivo ED202A
node atallo.mjs archivo "formación" --es --json
```

- `calendario` devolve as próximas datas. Con `AAAA-MM` devolve o mes, que pode incluír datas do arquivo. O JSON usa `timeZone: "Europe/Madrid"` e `type` indica `start` ou `end`. Se `time` é `null` ou aparece `unconfirmed: true`, confirma o horario na sede.
- `--ics` escribe **toda a selección** na saída estándar e ignora `--limite`. Para gardala como ficheiro UTF-8 podes usar **Descargar .ics** na web. [Como interpretar as datas](https://github.com/ej3mpl0/atallo-cli/wiki/Calendario-e-historial).
- `cambios --json` agrupa as diferenzas por comprobación. En `entries`, cada rexistro ten `at`, `added`, `removed` e `updated`. As revisións conservan `before` e `after`.
- `arquivo` e `archivo` son equivalentes. Cando un código só figura no arquivo, `ficha` devolve `archived: true`. Podes consultar a edición histórica. `tramitar` e `preparar` non admiten esa ficha.

[API local](https://github.com/ej3mpl0/atallo-cli/wiki/API-local) · [Sincronización e modo sen conexión](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos) · [Privacidade](https://github.com/ej3mpl0/atallo-cli/wiki/Privacidade)
