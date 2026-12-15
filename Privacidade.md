## Que queda no equipo e que sae del?

Usa Atallo nun equipo de confianza. Para buscar chega co código do trámite ou con palabras clave. Deixa fóra das buscas e das ordes o nome, o DNI, o enderezo e calquera outro dato persoal. O terminal pode conservar o historial.

**Identifícate só no servizo oficial.** Atallo non precisa contrasinais, códigos SMS nin claves de Chave365. Tampouco accede aos teus expedientes ou á túa conta da Xunta.

| Acción | Que ocorre cos datos |
| --- | --- |
| Buscar un trámite | A web resolve a busca na propia lapela. A API local de busca segue dispoñible para quen a chame expresamente. |
| Encher o perfil ou preparar un PDF | O perfil, as respostas e os ficheiros que escolles procésanse na lapela. Non se envían á API local. |
| Vincular co terminal | O servidor local mantén o código do trámite, o idioma e as marcas da lista. O terminal amosa o reconto de pasos. |
| Actualizar a guía | O actualizador consulta fontes públicas da Xunta. Pode facelo en segundo plano. |
| Pedir requisitos ou un modelo en branco | O servidor local recibe o código, o ano, a publicación, o idioma e, para o PDF, o número do documento. Consulta a fonte pública sen enviar as respostas. |
| Seguir unha ligazón oficial | Saes de Atallo e pasas ao servizo de destino. Revisa o enderezo antes de identificarte. |

### Perfil, conversa e ficheiros

- **O meu perfil** é opcional. Garda só o que queiras reutilizar na mesma lapela. Non inclúas o DNI no perfil. O navegador pode propoñer pola súa conta datos gardados para completar formularios.
- **Borrar e saír** pecha a conversa e descarta as respostas. Para eliminar o perfil, usa **O meu perfil → Borrar perfil**, recarga a páxina ou sae dela. Borrar o perfil non elimina o que xa copiaches nun borrador.
- As descargas e o portapapeis poden conservar información despois de pechares Atallo. Garda os PDF nun lugar privado. Revisa o historial do portapapeis, o cartafol de descargas e a cola de impresión se compartes o equipo.

### Se vinculaches a web co terminal

A ligazón que crea `tramitar` é privada, dun só uso e válida durante dous minutos. Unha vez aberta, a sesión dura vinte minutos. Non compartas a ligazón, a cookie nin unha captura do terminal. **Desvincular** revoga a sesión. **Ctrl+C** detén o servidor. Non expoñas o porto á rede.

### Usar a copia local sen consultas automáticas

`ATALLO_OFFLINE=1` desactiva a sincronización e as consultas do servidor á Xunta para obter requisitos e impresos. As ligazóns externas seguen funcionando se as abres ti. En [Actualizar os datos](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos) tes as ordes para PowerShell e outros terminais.

### Se queres comunicar un erro

Reproduce o problema con **Probar con datos de exemplo** ou cun código público. Indica a versión, o idioma, o paso e a mensaxe de erro sen datos persoais. Non publiques documentos cubertos, ligazóns de sesión nin capturas con información de usuarios.

[Modelos e anexos](https://github.com/ej3mpl0/atallo-cli/wiki/Modelos-e-anexos) · [API local](https://github.com/ej3mpl0/atallo-cli/wiki/API-local) · [Preguntas frecuentes](https://github.com/ej3mpl0/atallo-cli/wiki/Preguntas-frecuentes)
