## Preciso actualizar o programa ou a guía?

Para renovar os prazos e as ligazóns, executa a seguinte orde desde o cartafol de Atallo. Precisas Python 3.9 ou posterior e conexión a Internet. En Windows, comproba que funciona `python --version`. En Linux ou macOS, usa `python3 --version`.

```sh
node atallo.mjs actualizar
```

Agarda polo resumo de fichas, altas, baixas e modificacións. Se che faltan funcións como o calendario, consulta [como actualizar unha copia antiga de Atallo](https://github.com/ej3mpl0/atallo-cli/wiki/Home).

### De onde saen os datos?

A primeira actualización parte de `web/` e garda os datos públicos da túa copia en `.atallo/`, fóra do control de versións. Inclúe catálogo, servizos, historial e, cando está dispoñible, o índice de documentos. O perfil e as respostas non forman parte desa copia.

- Ao iniciar Atallo compróbase a antigüidade dos datos. Co servidor aberto revísanse ao mudar o día en Madrid, ao cumprírense seis horas desde a comprobación e ao pasar unha hora de apertura ou o último minuto dun prazo coñecido.
- Unha consulta breve do terminal pode devolver a copia anterior mentres remata a descarga. Se precisas agardar polo resultado, executa `node atallo.mjs actualizar`.
- Na web local, preme **Actualizar agora** no catálogo, no calendario ou no historial. Mira a hora da última comprobación. Se estás a cubrir unha solicitude, podes seguir escribindo e verás a nova versión ao saír do trámite.
- Non se instala ningún servizo permanente. A versión estática amosa os datos publicados con ela.

A revisión ordinaria busca tamén convocatorias anunciadas na sede que aínda non figuran no RDF. Consulta as dúas primeiras páxinas da guía e ata tres máis por quendas. Para revisar todas as páxinas de aperturas actuais e próximas usa `node atallo.mjs actualizar --completo`. Pode levar varios minutos. A revisión de todos os anexos é unha tarefa de [mantemento independente](https://github.com/ej3mpl0/atallo-cli/wiki/Desenvolvemento).

### Traballar sen conexión

En PowerShell, inicia o servidor así.

```powershell
$env:ATALLO_OFFLINE = '1'
node atallo.mjs web
```

Cando pares o servidor con **Ctrl+C**, executa `Remove-Item Env:ATALLO_OFFLINE` nese terminal para volver permitir as consultas. En Linux ou macOS podes aplicar a variable só a esa execución.

```sh
ATALLO_OFFLINE=1 node atallo.mjs web
```

Este modo permite buscar na copia dispoñible. Impide actualizar desde Atallo e obter en directo requisitos ou modelos en branco. Podes seguir abrindo ti as ligazóns oficiais se tes conexión.

### Se falla unha actualización

1. Comproba a conexión, o reloxo do equipo, a versión de Python e se está activado o modo sen conexión. Se hai outra actualización en curso, agarda a que remate.
2. Consérvase a última copia válida se falla a descarga do RDF, non cadran as edicións, hai menos de 500 fichas ou desaparece máis do 10 % do catálogo. Se o catálogo local non se pode ler, Atallo tenta usar o incluído en `web/`.
3. Un erro ao revisar documentos pode deixar o índice anterior aínda que se renovase o catálogo. Comproba sempre o impreso e o prazo na [guía da Xunta](https://sede.xunta.gal/gl/guia-de-procedementos-e-servizos). Evita borrar `.atallo/` para resolver o problema, pois contén tamén o historial da túa copia.

[Por que non aparece unha convocatoria?](https://github.com/ej3mpl0/atallo-cli/wiki/Preguntas-frecuentes) · [Calendario e historial](https://github.com/ej3mpl0/atallo-cli/wiki/Calendario-e-historial) · [Fontes dos datos](https://github.com/ej3mpl0/atallo-cli/wiki/Fontes-e-licenzas)
