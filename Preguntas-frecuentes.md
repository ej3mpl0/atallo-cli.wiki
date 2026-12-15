## Como sei se presentei a solicitude?

Busca o **xustificante de rexistro** da Administración. Se presentaches na sede, entra en [A miña sede → Expedientes](https://sede.xunta.gal/gl/como-podo/consultar-xestionar-meus-expedientes) e abre a presentación. Se só aparece en **Borradores**, revisa que queda por facer. Nin a lista marcada en Atallo nin o recibo dunha taxa pagada no servizo oficial acreditan o rexistro da solicitude.

### Paguei a licenza do mar. Por que non a atopo?

Para superficie en liña, a guía de SIPMAR indica que debes pagar no propio formulario co botón **€** e volver á solicitude para continuar ata a sinatura e o envío. Consulta os [pasos de PE405A](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-no-mar-PE405A) antes de repetir o pagamento. Para o río ou un encoro, segue a [guía MT806A](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-fluvial-MT806A).

### A ficha menciona un anexo e o PDF leva outro número. Cal uso?

Comproba o código, a modalidade e a edición nos dous sitios. En [PE405A](https://github.com/ej3mpl0/atallo-cli/wiki/Pesca-no-mar-PE405A) hai unha diferenza documentada entre a referencia da ficha e o título do PDF para imprimir. Se hai dúbidas, confirma o impreso vixente coa Xunta antes de asinar. Non cambies o número do anexo pola túa conta.

### Por que non aparece o botón para comezar?

Pode que o prazo aínda non abrise, que rematase, que a convocatoria estea pendente de verificación ou que a guía non recolla unha ligazón directa. Abre **Ficha oficial** e consulta a vía admitida. Unha convocatoria en **Anteriores** é só de consulta. O feito de poder ler un anexo antes da apertura non adianta o prazo.

### Non atopo unha convocatoria que vin onte

Proba co código sen filtros. Revisa **Catálogo → Anteriores** e busca unha baixa ou revisión en **Cambios**. Preme **Actualizar agora** e compara coa [guía da sede](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos). Unha baixa local non confirma que pechase o prazo. [Como interpretar o historial](https://github.com/ej3mpl0/atallo-cli/wiki/Calendario-e-historial).

### Teño que cubrir todos os anexos?

Depende da túa situación e da fase. Comproba quen debe cubrir e asinar cada anexo. Se xa presentaches un documento, consulta a opción [Accións → Buscar en documentos xa presentados](https://sede.xunta.gal/gl/como-podo/achegar-documentacion-presentada) cando estea dispoñible na sede. Atallo non pode recuperalo da túa conta.

### Non abre o meu PDF ou non podo retomalo

- Para un PDF propio en branco, usa **Abrir un PDF propio**. Só se recoñecen certos campos de texto AcroForm.
- Para unha copia descargada do editor de impresos, volve abrir o mesmo modelo no mesmo idioma e usa **Retomar un PDF gardado** coa copia sen asinar. Unha folla de apoio ou unha simulación non se poden retomar dese xeito.
- Se o documento se ve mal ou se cambiou a convocatoria, conserva a copia e consulta o modelo vixente. Non retires unha sinatura para intentar editalo. [Como revisar e gardar os impresos](https://github.com/ej3mpl0/atallo-cli/wiki/Modelos-e-anexos).

### A web non se abre ou a ligazón caducou

Executa `node atallo.mjs web` e copia o enderezo completo que imprime o terminal. Se un porto está ocupado, deixa que Atallo elixa outro. Evita abrir `web/index.html` directamente. Se caducou unha ligazón de `tramitar`, detén esa instancia e crea outra para o mesmo código. Non publiques a ligazón privada.

### Podo buscar sen internet?

Si, coa copia local. Para evitar consultas automáticas usa [o modo sen conexión](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos). Sen acceso á Xunta, os requisitos en directo e a descarga de modelos poden non estar dispoñibles. Se faltan ordes enteiras, comproba [se tes unha copia antiga de Atallo](https://github.com/ej3mpl0/atallo-cli/wiki/Home).

### Onde comunico un erro?

Para cuestións do expediente ou da documentación obrigatoria, consulta **Onde obter máis información** na ficha da Xunta. Para un problema de Atallo, revisa as [incidencias do proxecto](https://github.com/ej3mpl0/atallo-cli/issues). Indica o código público, o idioma, a orde ou o botón, o resultado esperado e o que ocorreu. Emprega unha proba reproducible [sen datos persoais](https://github.com/ej3mpl0/atallo-cli/wiki/Privacidade).
