## Fai a primeira consulta

Precisas Git para clonar o proxecto, Node.js 22 ou 24 e un navegador actualizado. A busca funciona cos datos incluídos. Podes comezar sen instalar paquetes nin crear unha conta.

```sh
git clone https://github.com/ej3mpl0/atallo-cli.git
cd atallo-cli
node --version
node atallo.mjs web --abrir
```

Se xa tes unha copia, abre o terminal no cartafol que contén `atallo.mjs` e executa as dúas últimas ordes. Mantén o terminal aberto. Se o navegador non se abre, copia o enderezo `http://127.0.0.1:…/` que amosa Atallo, co porto que che indique. Usa este servidor para que funcionen os módulos e os PDF. Ao rematar, preme **Ctrl+C** no terminal.

O idioma inicial é o galego. Preme **ES** na web ou usa `node atallo.mjs web --es --abrir` para comezar en castelán. [Guía en castellano](https://github.com/ej3mpl0/atallo-cli/wiki/En-castellano).

### Primeira proba sen datos persoais

1. Escribe «Quero pescar» e preme **Comezar**. Proba con **No mar → En superficie**.
2. Escolle a primeira solicitude ou a renovación, a duración e a vía de notificación. Se queres corrixir algo, preme a resposta que deches.
3. Cando che pregunte o nome, preme **Probar con datos de exemplo**. Revisa as opcións e preme **Crear o meu PDF**.
4. Abre **Ver PDF** e comproba a marca de simulación. Podes saír sen descargar nada. Non se fixo ningún pagamento nin se enviou unha solicitude.

Para facer o trámite, segue a guía de [pesca no mar](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-no-mar-PE405A) ou a de [pesca fluvial](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-fluvial-MT806A). Podes ir á Xunta sen crear un PDF.

### Outra consulta, paso a paso

Proba con «Como renovo o título de familia numerosa?» ou co código `BS423A`. Se aparecen varias opcións, compara os títulos. En **Catálogo** podes filtrar por área, destinatario e vía de presentación.

1. Na conversa pregunta «Que documentación preciso?» ou «Cal é o prazo?». Atallo emprega regras de busca. Se non entende a pregunta, proba con menos palabras ou co código da ficha.
2. Preme **Preparar os meus datos** ou, na pantalla inicial do trámite, **Preparar a miña folla**. Anota só o que queiras lembrar, preme **Revisar o borrador** e escolle **Crear PDF de preparación**. Podes deixar os datos en branco para obter unha lista de pasos.
3. Contrasta a lista coa [ficha oficial de BS423A](https://sede.xunta.gal/gl/detalle-procedemento?codtram=BS423A). Revisa a modalidade de solicitude, as persoas ás que afecta e os anexos que che correspondan. A folla persoal serve para organizarte. Non a achegues como solicitude.
4. Se vas presentar en liña, entra no servizo indicado na ficha. Cubre o formulario oficial, achega os documentos requiridos, asina e garda o xustificante. Se tes dereito a presentar en papel, segue as instrucións da ficha para a entrega no rexistro.

### Para seguir

En **Catálogo → Todas as vías** podes localizar procedementos con modelo en PDF, formulario para imprimir ou anexos. Abre [Modelos e anexos](https://github.com/ej3mpl0/atallo-cli/wiki/Modelos-e-anexos) para ver como cubrilos. En [Calendario e historial](https://github.com/ej3mpl0/atallo-cli/wiki/Calendario-e-historial) podes gardar prazos e consultar convocatorias anteriores. Para [actualizar a guía](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos) e consultar os requisitos en directo cómpre Python 3.9 ou posterior e conexión a Internet.

[Usar só o terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Preguntas frecuentes](https://github.com/ej3mpl0/atallo-cli/wiki/Preguntas-frecuentes) · [Privacidade](https://github.com/ej3mpl0/atallo-cli/wiki/Privacidade)
