## Cando abre e cando pecha unha convocatoria?

En **Calendario**, busca polo código ou por palabras do título. Escolle **Próximas datas** para ver o que vén, **Mes completo** para repasar un mes ou preme nun día. Podes limitar a axenda a **Aperturas** ou **Peches**.

![Calendario de Atallo o 15/12/2026, filtrado por IN425B. A apertura figura o 22/12/2026 ás 09:00 e o peche o 30/06/2027 ás 23:59, hora de Madrid.](https://raw.githubusercontent.com/wiki/ej3mpl0/atallo-cli/imaxes/prazos.png)

**Como ler esta captura.** O 15/12/2026 a convocatoria [IN425B · edición 2026/1](https://sede.xunta.gal/gl/detalle-procedemento?codtram=IN425B&ano=2026&numPubAno=1) aínda non abrira. A grella amosa decembro e **Próximas datas** inclúe tamén o peche de xuño do ano seguinte. Son dúas datas da mesma convocatoria. Comproba na ficha vixente se houbo cambios antes de contar con ese prazo.

| Vista ou aviso | Como interpretalo |
| --- | --- |
| **En prazo hoxe** | Coñécense o inicio e a fin e, segundo os datos dispoñibles, o prazo abrangue este momento. Comproba posibles peches anticipados. |
| **Sen data de peche** | Só consta o inicio. Unha apertura antiga non se repite cada ano nin garante que aínda se admitan solicitudes. |
| **Sen datas válidas** | Faltan datas que se poidan situar na axenda. Consulta a sede. |
| **Horario sen confirmar** | Comproba a hora na ficha. Se as dúas linguas discrepan, Atallo evita dar por boa unha das horas. |
| **Pendente de verificación** | Pode terse anunciado a convocatoria sen que se confirmase a apertura. Consulta a ligazón oficial. |

### Gardar as datas

- **Descargar .ics** inclúe as datas da selección completa, aínda que só vexas as primeiras filas. En **En prazo hoxe**, **Peches .ics** garda as datas de peche. Para un só trámite, preme **Gardar datas .ics** na ficha cando apareza.
- Atallo usa a hora de Madrid. Cando hai unha hora inequívoca, o ficheiro garda o instante en UTC e o calendario que o importe pode adaptalo ao teu fuso. O evento dun minuto sinala o momento de apertura ou peche. Se só consta o día, aparece un evento de día completo.
- O ficheiro é unha copia da axenda nese momento. Se a Xunta cambia o prazo, revisa os eventos que importaches e descarga unha nova copia. Atallo non os actualiza no teu calendario.

### Que cambiou desde a última consulta?

En **Cambios**, busca o código e filtra por **Altas**, **Baixas** ou **Cambios**. Nunha revisión, compara os valores de **Antes** cos novos. A hora corresponde ao momento en que Atallo detectou a diferenza. Pode ser posterior á publicación oficial.

Unha **alta** indica que o código aparece na guía respecto da copia anterior. Unha **baixa** indica que deixou de figurar nela. A baixa por si soa non confirma o peche. O historial parte da primeira copia dispoñible e pode omitir unha convocatoria que aparecese e desaparecese entre dúas comprobacións.

### Buscar unha edición anterior

En **Catálogo → Anteriores** busca polo título ou polo código. Por exemplo, `ED202A` figuraba no arquivo da copia do 15/12/2026. Abre a [edición 2026/1 na sede](https://sede.xunta.gal/gl/detalle-procedemento?codtram=ED202A&ano=2026&numPubAno=1) para contrastar as datas. As fichas do arquivo son de consulta.

Atallo amosa unha edición anterior por código ausente da guía actual, tendo en conta as baixas rexistradas e o índice de convocatorias pechadas. Se o código volve á guía, ten prioridade a ficha actual. Podes seguir consultando os cambios detectados e as datas pasadas que consten no arquivo.

[Consultar por terminal](https://github.com/ej3mpl0/atallo-cli/wiki/Terminal) · [Actualizar a guía](https://github.com/ej3mpl0/atallo-cli/wiki/Actualizar-os-datos) · [Guía oficial da Xunta](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos)
