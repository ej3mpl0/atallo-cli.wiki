## Te damos la bienvenida a Atallo

Atallo te ayuda a localizar un trámite de la Xunta de Galicia y a preparar lo que te pedirán. Funciona en tu equipo, en gallego y en castellano. **La identificación, el pago, la firma y el registro se hacen por el canal oficial.** No escribas contraseñas ni códigos de Chave365 en Atallo.

[Volver á portada en galego](https://github.com/ej3mpl0/atallo-cli/wiki/Home) · [Guía de procedimientos de la Xunta](https://sede.xunta.gal/es/guia-de-procedementos-e-servizos)

### Primera consulta

Necesitas Git, Node.js 22 o 24 y un navegador actualizado. Para actualizar los datos y consultar los requisitos en directo también necesitas Python 3.9 o posterior y conexión a internet. Si ya tienes el repositorio, entra en su carpeta y empieza por `node --version`. No necesitas instalar paquetes.

```sh
git clone https://github.com/ej3mpl0/atallo-cli.git
cd atallo-cli
node --version
node atallo.mjs buscar "Licencia de pesca" --es --limite=5
node atallo.mjs web --es --abrir
```

Si no se abre la página, copia en el navegador la dirección local que muestra el terminal. Mantén el terminal abierto. Puedes cambiar de idioma con **ES** y volver al gallego con **GL**. Para salir, pulsa **Ctrl+C** en el terminal.

Escribe «Quiero pescar». Cuando te pregunte el nombre, puedes elegir **Probar con datos de ejemplo**. El PDF de prueba lleva una marca de simulación. Para otros trámites, busca por código o abre **Catálogo**. Comprueba en la ficha oficial el plazo, los requisitos y la documentación que corresponde a tu caso.

### ¿Dónde quieres pescar?

**Mar, PE405A.** Para pescar con caña desde la costa, elige **En el mar → En superficie**. En la [ficha oficial de PE405A](https://sede.xunta.gal/es/detalle-procedemento?codtram=PE405A), entra en **Tramitar en línea**. En SIPMAR elige la modalidad y la opción de concesión o renovación que corresponda. Para superficie, paga **desde el botón «€» del propio formulario**. Vuelve a la solicitud y pulsa **Continuar** hasta **Firmar y enviar**. Conserva el justificante de registro. El recibo del pago por sí solo no acredita la presentación. [Guía oficial de SIPMAR en castellano, PDF](https://ficheiros-web.xunta.gal/sede/procedementos/PE405A/SIPMAR-guia-rapida-cas.pdf).

**Río o embalse, MT806A.** La conversación prepara una ficha de apoyo para determinados casos de pesca con caña desde la orilla. Abre la [ficha oficial de MT806A](https://sede.xunta.gal/es/detalle-procedemento?codtram=MT806A). Para presentar por internet, pulsa **Tramitar en línea**, elige la clase de licencia, revisa las exenciones y adjunta el justificante de la tasa cuando proceda. Firma, presenta y guarda el resguardo. Si puedes usar papel, **Tramitar presencialmente** lleva al formulario de la Xunta para imprimir, firmar y entregar con la documentación exigida.

**Si vas a presentar PE405A en papel**, comprueba el modelo vigente con la Xunta. El 15/12/2026 la ficha menciona el anexo II para superficie, pero el [PDF en castellano de «Tramitar presencialmente»](https://sede.xunta.gal/doc-invia/rest/anexos/11214966) lleva el título «ANEXO I» y reúne superficie y pesca submarina. Confirma el código, la modalidad y el impreso antes de firmar.

### Qué puedes guardar

- Para superficie puedes usar **Completar solicitud en PDF** con las respuestas revisadas. Para el río, **Crear ficha de apoyo** reúne los datos. Las respuestas no pasan automáticamente a la Xunta. Los borradores y las fichas de apoyo carecen de validez administrativa. Un PDF para imprimir no sustituye al formulario electrónico.
- En **Anexos y documentos** comprueba la fase de entrega. En el editor del catálogo, guarda una copia sin firmar con **Descargar PDF**. Para seguir otro día, abre el mismo impreso, edición e idioma y selecciona **Retomar un PDF guardado**.
- El perfil opcional se borra al recargar o cerrar la pestaña. Las descargas y el portapapeles pueden conservar los datos. El editor de PDF propios solo admite determinados campos de texto AcroForm. No hay importación general de PDF.
- En la sede puedes recuperar un formulario guardado en **Mi sede → Borradores**. Tras presentarlo, busca el justificante en **Mi sede → Expedientes**. [Instrucciones de presentación de la Xunta](https://sede.xunta.gal/es/como-podo/presentar-unha-solicitude).

En **Calendario** puedes filtrar por código y descargar las fechas en `.ics`. En **Cambios** verás cuándo detectó Atallo cada modificación. **Catálogo → Anteriores** permite consultar convocatorias pasadas. Si faltan estas opciones, comprueba `node atallo.mjs --help --es` y consulta la [nota para copias antiguas](https://github.com/ej3mpl0/atallo-cli/wiki/Home).

**Guías detalladas en gallego** · [Mar](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-no-mar-PE405A) · [Río](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-fluvial-MT806A) · [PDF y anexos](https://github.com/ej3mpl0/atallo-cli/wiki/Modelos-e-anexos) · [Privacidad](https://github.com/ej3mpl0/atallo-cli/wiki/Privacidade) · [Terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Preguntas frecuentes](https://github.com/ej3mpl0/atallo-cli/wiki/Preguntas-frecuentes) · [Calendario](https://github.com/ej3mpl0/atallo-cli/wiki/Calendario-e-historial) · [Actualizar los datos](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos)
