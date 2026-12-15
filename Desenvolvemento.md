## Onde facer un cambio

Para executar Atallo e as probas de JavaScript usa Node.js 22 ou 24. A actualización e a lectura en directo dos requisitos requiren Python 3.9 ou posterior. Non hai que instalar paquetes. Executa as ordes desde a raíz do [repositorio](https://github.com/ej3mpl0/atallo-cli).

| Se o problema está en… | Comeza por… | Como comprobalo |
| --- | --- | --- |
| Selección dun trámite ou idioma | `web/motor.mjs` normaliza as consultas e ordena os resultados. `web/guias.json` engade termos e pasos específicos. | `node --test motor.test.mjs test/catalogo.test.mjs` |
| Ligazóns de presentación e documentos | `web/itinerario.mjs` resolve a canle segundo o prazo e a edición. `web/documentos.mjs` filtra os impresos e os anexos. | `node --test test/modelos.test.mjs` |
| Conversa e fichas de pesca | `web/pesca.mjs` interpreta as opcións. `web/chat.mjs` guía a conversa. `web/impreso-campos.mjs` propón datos para campos coñecidos. | `node --test test/pesca.test.mjs test/folla.test.mjs` |
| Lectura e escritura de PDF | `web/modelo-core.mjs` trata ficheiros propios. `web/impreso-core.mjs` e `web/impreso-editor.mjs` traballan cos impresos do catálogo. | `node --test test/modelo.test.mjs test/impreso.test.mjs` |
| Prazos, cambios ou edicións anteriores | `web/calendario.mjs`, `web/cambios.mjs` e `web/arquivo.mjs`. | `node --test test/calendario.test.mjs test/cambios.test.mjs test/arquivo.test.mjs` |
| Servidor e sesión | `atallo.mjs` inicia o servidor. `servidor.mjs` define as rutas e os recursos públicos. `modelos.mjs` valida a edición antes das consultas externas. | `node --test servidor.test.mjs` |
| Actualización automática | `sincronizacion.mjs` decide cando consultar. `actualizar.py` valida e publica os datos. | `node --test test/sincronizacion.test.mjs` e as probas de Python. |

### Como comprobar unha corrección

```sh
node --test
node comparar.mjs
python3 -B -m unittest discover -s scripts
```

En Windows usa `python` se é o nome do intérprete instalado. `comparar.mjs` mide a orde dos resultados cunha [mostra de consultas sintéticas](https://github.com/ej3mpl0/atallo-cli/blob/main/consultas.json). Que acerte o código non garante que o prazo ou o formulario sigan vixentes.

Para reproducir unha incidencia sen que cambie a copia consultada, activa [o modo sen conexión](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos). Proba a busca nos dous idiomas, por texto e por código. Compara a saída de `ficha --json` coa ficha web. Para os impresos usa orixinais en branco e datos ficticios. Comproba que unha edición diferente non reutilice ligazóns nin respostas da anterior.

### Como se constrúe a guía

1. `scripts/servizos.py` le as dúas versións do RDF e obtén os datos complementarios. O código, o ano e o número de publicación identifican a edición. Coincidir só no código non abonda.
2. `scripts/aperturas.py` contrasta as convocatorias anunciadas nas fichas dos dous idiomas. A ausencia nunha páxina de resultados non xustifica por si soa retirar unha ficha. `scripts/documentos.py` extrae horarios, opcións de impresión e anexos. `scripts/requisitos.py` le baixo demanda os apartados públicos dunha ficha.
3. `actualizar.py` compara a nova copia coa anterior, rexistra as diferenzas e publica o conxunto cun único proceso de escritura. Se se interrompe unha substitución, a seguinte actualización pode recuperar a copia anterior. `scripts/arquivo.py` prepara o índice inicial de convocatorias pechadas.

### Mantemento da copia distribuída

Estas ordes **escriben en `web/`**. Para renovar só a túa copia de uso diario emprega `node atallo.mjs actualizar`, que escribe en `.atallo/`.

| Tarefa de mantemento | Orde |
| --- | --- |
| Reconstruír a guía cos RDF da Xunta | `python3 actualizar.py` |
| Empregar dúas copias locais do RDF, primeiro castelán e despois galego | `python3 actualizar.py es.xml gl.xml` |
| Reconstruír o índice inicial de convocatorias pechadas | `python3 -m scripts.arquivo` |
| Revisar o índice de documentos nos dous idiomas | `python3 scripts/documentos.py --completo` |

As revisións completas poden levar varios minutos. A última orde admite `--carpeta` con fichas `CODIGO-idioma.html.gz` e `--modelos` con **orixinais en branco** `CODIGO-idioma.pdf` para calcular as pegadas. Non gardes formularios cubertos nestes cartafoles.

Antes de compartir unha corrección, revisa as diferenzas nos datos dos dous idiomas e comproba se cambiaron a edición, as datas ou a vía de presentación. Conserva a [atribución das fontes e as licenzas](https://github.com/ej3mpl0/atallo-cli/wiki/Fontes-e-licenzas).

[API local](https://github.com/ej3mpl0/atallo-cli/wiki/API-local) · [Referencia do terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Privacidade](https://github.com/ej3mpl0/atallo-cli/wiki/Privacidade)
