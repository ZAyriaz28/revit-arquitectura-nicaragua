# Revit Arquitectura Nicaragua

Skill en español para trabajar con **Revit 2027 en Windows** desde **Codex** o **Claude**. Usa la planta, la plantilla y las familias del proyecto para modelar viviendas en 3D, comprobar encuentros entre zapatas y columnas, preparar documentación y consultar normativa nicaragüense.

**Versión 1.10** · [Descargar el ZIP](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/download/v1.10/revit-arquitectura-nicaragua-v1.10.zip) · [Ver la última publicación](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/latest)

## Ejemplo de vivienda de dos plantas

Anteproyecto revisado para un lote de 10 × 20 m. En planta baja, el recorrido enlaza el acceso con la cocina y el patio. En planta alta, la escalera llega al estar familiar, que comunica con el balcón sin pasar por un dormitorio.

![Vista exterior de la casa revisada con balcón y acceso principal](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion-fachada.png)

![Plantas amobladas de la vivienda con los recorridos principales en azul](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion-vista-de-plantas.png)

![Corte horizontal del IFC que muestra la escalera, los dormitorios y el estar](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion-corte-interior.png)

### Modelo y planos de la revisión

- [Modelo IFC revisado](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion.ifc)
- [Lámina 01 · Plantas baja y alta, amobladas y acotadas (SVG)](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion-lamina-01.svg)
- [Lámina 02 · Fachada frontal y corte por la escalera (SVG)](docs/ejemplos/casa-10x20-revision/casa-10x20-distribucion-lamina-02.svg)

Láminas A1 a escala 1:50. La captura 3D se exportó desde Open IFC Viewer con un corte horizontal. La [primera versión de las láminas](docs/planos/) queda como antecedente.

## Empieza aquí

1. **Instala la skill** en [Codex](#instalación-en-codex), [Claude Desktop o Cowork](#instalación-en-claude-desktop-y-cowork) o [Claude Code](#instalación-en-claude-code).
2. **Conecta Revit** con un [servidor `revit-local`](#conecta-el-mcp-a-revit-2027) para consultar el modelo abierto. Puedes usar la skill para revisar archivos compartidos mientras preparas el conector.
3. **Prueba primero la lectura.** Abre un RVT de prueba. Pídele al asistente que diga el nombre del modelo y sus niveles. Si responde con datos del archivo abierto, la consulta al proyecto está funcionando.

```mermaid
flowchart LR
    A[Skill de arquitectura] --> B[Codex o Claude]
    B <-->|Consultas| C[revit-local]
    C <-->|Modelo abierto| D[Revit 2027 en Windows]
```

| Si quieres… | Necesitas |
| --- | --- |
| Analizar un croquis, PDF o cuadro de áreas | La skill y el material compartido. |
| Consultar el proyecto activo, niveles, selección o elementos por categoría | La skill, Revit 2027 abierto y `revit-local` con el complemento cargado. |
| Modelar en 3D o editar elementos del RVT | Una vía compatible y autorizada para editar las categorías y vistas del encargo. |

## Qué puedes pedirle

| Encargo | Cómo trabaja |
| --- | --- |
| Empezar una vivienda desde cero | Identifica los datos del predio y el programa, crea el proyecto desde la plantilla del equipo y coordina niveles, ejes, apoyos y láminas según la etapa. [Flujo de arranque y estructura](revit-arquitectura-nicaragua/references/estructura-y-cimentacion.md#inicia-una-vivienda-desde-cero). |
| Levantar una planta en 3D | Usa las líneas del croquis como guía. Reutiliza ejes, niveles, familias y tipos del proyecto. Crea muros, pisos, cubierta y vanos según el alcance y comprueba el volumen en una vista 3D cuando el conector lo permite. |
| Coordinar zapatas y columnas | Parte del plano estructural y de la plantilla existente. Comprueba qué apoyo corresponde a cada columna, sus cotas y el encuentro en corte o por geometría. Si hay pedestal, revisa los dos encuentros. |
| Modelar estribos por tramo | Busca el detalle aprobado y los tipos de armadura de la plantilla. Si el MCP admite armadura nativa, coloca los conjuntos en su anfitrión y verifica recubrimiento, separación, cantidades y extremos de cada zona. |
| Revisar arquitectura | Busca datos en el modelo y en los planos antes de preguntar. Revisa circulaciones, medidas útiles, iluminación, ventilación y coordinación según la tarea. |
| Preparar planos y láminas | Prepara plantas amobladas y acotadas, alzados y cortes. Con acceso de edición entrega vistas y láminas nativas de Revit. Desde IFC entrega SVG vectorial. |
| Consultar requisitos en Nicaragua | Localiza la norma por municipio, uso y etapa. Cita la fuente, verifica su vigencia para el caso y señala qué datos siguen pendientes. |

Para trabajar con el modelo, el asistente reutiliza los datos vigentes y agrupa las autorizaciones del encargo que puedan resolverse de antemano. Después de editar, lee los elementos afectados y comprueba lo solicitado. Si falta una comprobación, explica qué evidencia quedó pendiente.

## Instalación en Codex

### Opción rápida con PowerShell en Windows

Descarga el ZIP de la [versión 1.10](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/tag/v1.10) con una cuenta que tenga acceso al repositorio o usa una copia del ZIP que te compartieron. Abre **Windows PowerShell** con el usuario de Codex. Pega el bloque completo y, cuando lo pida, indica la ruta del ZIP de la v1.10.

```powershell
$skills = Join-Path $env:USERPROFILE '.agents\skills'
$destino = Join-Path $skills 'revit-arquitectura-nicaragua'
$archivo = Join-Path $destino 'SKILL.md'
$yaInstalada = Test-Path -LiteralPath $archivo -PathType Leaf

$zip = (Read-Host 'Pega la ruta completa del ZIP de la v1.10').Trim('"')
Expand-Archive -LiteralPath $zip -DestinationPath $skills -Force -ErrorAction Stop

if ($yaInstalada) {
    Write-Host "Skill actualizada a v1.10 en $destino"
} else {
    Write-Host "Skill v1.10 instalada en $destino"
}
```

Cuando termine, abre un chat nuevo de **Codex** y escribe `$revit-arquitectura-nicaragua` en el cuadro de mensaje. Si no aparece, reinicia Codex. Para acceder al modelo abierto, configura también el [MCP de Revit](#conecta-el-mcp-a-revit-2027).

### Opción manual con el ZIP

1. Descarga el ZIP de la versión actual y descomprímelo. Obtendrás la carpeta `revit-arquitectura-nicaragua` con `SKILL.md` y `references/`.
2. Copia **la carpeta completa** en una de estas ubicaciones. Si ya tienes una versión, reemplaza su carpeta en la misma ubicación para que aparezca una sola vez.

   | Alcance | Ubicación en Windows |
   | --- | --- |
   | Todos tus proyectos | `%USERPROFILE%\.agents\skills\revit-arquitectura-nicaragua\` |
   | Solo un proyecto | `<carpeta-del-proyecto>\.agents\skills\revit-arquitectura-nicaragua\` |

3. Abre una sesión nueva de Codex. Escribe `$revit-arquitectura-nicaragua` o búscala en el selector de skills. Si la instalaste dentro de un proyecto, abre la sesión en ese proyecto.
4. Para operar en vivo, registra el [MCP de Revit](#conecta-el-mcp-a-revit-2027) en Codex y realiza la [prueba de lectura](#primera-prueba-con-tu-modelo).

[Documentación de skills de Codex](https://developers.openai.com/codex/skills/)

## Instalación en Claude Desktop y Cowork

1. Descarga `revit-arquitectura-nicaragua-v1.10.zip` de la [publicación en GitHub](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/tag/v1.10). Para este método, conserva el ZIP intacto. El botón **Code → Download ZIP** de GitHub descarga el repositorio completo con otra estructura.
2. En Claude, abre **Plugins → Add → Upload plugin** y selecciona el ZIP. Si tu interfaz muestra el menú anterior, usa **Customize → Skills → + → Create skill → Upload a skill**.
3. Si no aparece la opción, revisa **Settings → Capabilities → Create and edit files**. En versiones anteriores se llama **Code execution and file creation**. Si usas una cuenta administrada y la opción sigue oculta, consulta los ajustes de skills de tu organización.
4. Comprueba que esté habilitada. En una conversación nueva puedes pedir **«Usa la skill `revit-arquitectura-nicaragua`»**.
5. Para usar el modelo abierto, conecta el MCP en **Claude Desktop para Windows**. En la conversación local, comprueba si aparece en **+ → Connectors**. Si la pestaña Chat no ofrece las herramientas locales, prueba en **Cowork** desde la app o en **Claude Code local**. Abre Revit y Claude en el mismo Windows.

Para diseño residencial en Claude Desktop o Cowork, elige un nivel de esfuerzo **High** o superior en el menú del modelo cuando esté disponible. La edición para subir al chat usa el ZIP estándar. [Ajustes de esfuerzo y razonamiento en Claude](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings)

[Carga de skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Conectores locales de Claude](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) · [Disponibilidad de conectores por superficie](https://support.claude.com/en/articles/11725091-when-to-use-desktop-and-web-connectors)

## Instalación en Claude Code

1. Descarga [la edición para Claude Code](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/download/v1.10/revit-arquitectura-nicaragua-v1.10-claude-code.zip).
2. Extrae la carpeta `revit-arquitectura-nicaragua` en `%USERPROFILE%\.claude\skills\` o en `.claude\skills\` dentro del proyecto. Actualiza la copia en su ubicación existente si ya la tenías.
3. En una sesión local ejecuta `/revit-arquitectura-nicaragua`. Esta edición solicita `effort: high` para el turno que usa la habilidad en modelos compatibles. Comprueba la conexión a Revit con `/mcp`.

[Configuración de esfuerzo por habilidad](https://code.claude.com/docs/en/skills#frontmatter-reference) · [MCP en Claude Code](https://code.claude.com/docs/en/mcp)

## Conecta el MCP a Revit 2027

La ruta de consulta usa `revit-local`, incluido en el paquete independiente `revit-mcp-2027.zip`. Instala su complemento RevitLocal en el mismo Windows donde está Revit 2027 y registra el servidor en Codex siguiendo el README del paquete. El servidor expone `project_info`, `levels`, `selection` y `elements`. Para crear o modificar elementos hace falta una vía de edición compatible y autorizada. Consulta la [guía de revit-local](revit-arquitectura-nicaragua/references/revit-mcp.md).

## Primera prueba con tu modelo

Abre el RVT en Revit 2027 con RevitLocal cargado. En una sesión nueva de Codex, pide:

> Usa `revit-arquitectura-nicaragua` y llama a `project_info` con `revit-local`. Dime el título del proyecto, la versión y la vista activa. Consulta `levels` si responde.

Contrasta el título y la vista con lo que muestra Revit. Si el servidor está registrado pero la consulta al proyecto falla, revisa si Revit 2027 está abierto y si cargó el complemento.

## Ejemplos de trabajo en Revit

### Vivienda de dos plantas

> Diseña la vivienda desde nuestras vistas de PB y PA. Revisa la escalera en corte y la fachada en el alzado frontal y en la vista 3D. Comprueba los giros de puertas, la separación de marcos según nuestro detalle y la relación de las ventanas con cada ambiente. Aplica las disposiciones nicaragüenses vigentes que afecten al diseño.

[Guía de diseño residencial](revit-arquitectura-nicaragua/references/diseno-residencial.md) · [Normativa de Nicaragua](revit-arquitectura-nicaragua/references/normativa-nicaragua.md)
### Revisión de una distribución existente

> Usa la revisión vigente de nuestra vivienda y conserva las decisiones ya acordadas. Revisa recorridos, privacidad, giros de puertas y espacio para usar los muebles. Indica la vista y la medida donde encuentres un problema y plantea un ajuste puntual.

[Flujo de revisión de distribución](revit-arquitectura-nicaragua/references/diseno-residencial.md#revisa-la-distribución-a-partir-del-proyecto-actual)

### Juego de planos con la plantilla del equipo

> Prepara las láminas con nuestro estilo A1 horizontal. Usa la plantilla del equipo y conserva las vistas y los grupos del Navegador. Crea o duplica vistas de trabajo para los ajustes de presentación.

[Referencia de láminas y conservación de la plantilla](revit-arquitectura-nicaragua/references/estilo-laminas-equipo.md)

### De planta a vivienda 3D

> Usa la planta, la plantilla y las familias ya cargadas. Identifica qué está dibujado con líneas y qué son elementos BIM. Modela en 3D las partes del alcance que faltan y comprueba el volumen desde una vista isométrica. Enumera las partes que el conector dejó pendientes.

**Cómo comprobarlo.** En la vista `{3D}` debe verse el volumen de las categorías modeladas. Selecciona un muro o una cubierta y revisa que Revit indique su categoría y tipo. Las líneas de la planta pueden conservarse como guías. [Flujo de modelado 3D](revit-arquitectura-nicaragua/references/arquitectura.md#modelado-3d-de-vivienda)

### Columnas, pedestales y zapatas

![Corte isométrico del terreno con una columna que apoya sobre un pedestal y una zapata aislada](docs/images/encuentro-columna-pedestal-zapata.png)

*Vista sombreada exportada desde Open IFC Viewer a partir de un IFC de demostración. Muestra la columna, el pedestal y la zapata aislada. Los detalles de obra se toman del diseño estructural aprobado.*

> Usa el plano estructural aprobado y la plantilla actual. Revisa cada apoyo por eje y nivel. Muéstrame en corte dónde queda una columna suspendida, desplazada o sin apoyo definido. Corrige solo los encuentros con cotas y detalles suficientes. Dame los IDs de los elementos verificados y los pendientes.

**Cómo comprobarlo.** En planta, coteja el eje y la posición del apoyo. En corte, comprueba que la base de la columna llegue a la cara de apoyo indicada. Si hay pedestal, revisa columna–pedestal y pedestal–zapata. Una limpieza gráfica de la unión puede cambiar cómo se ve el encuentro. La revisión geométrica y la aprobación estructural son comprobaciones distintas. [Flujo de cimentación](revit-arquitectura-nicaragua/references/estructura-y-cimentacion.md)

### Estribos en una columna o viga

![Vista IFC de los estribos alrededor de las barras longitudinales en concreto seccionado](docs/images/estribos-columna.png)

*Vista sombreada exportada desde Open IFC Viewer a partir de un IFC de demostración. Los estribos están en naranja y las barras longitudinales en gris oscuro. La forma, separación y recubrimiento de obra se toman del detalle aprobado.*

> Haz los estribos de las columnas seleccionadas según el detalle de armado aprobado. Usa las formas y tipos que correspondan en nuestra plantilla. Revisa qué armadura existe, modela lo que falta y verifica anfitrión, recubrimiento, separación y cantidad por tramo. Si un dato indispensable no está en el modelo ni en los planos, dime cuál y a qué tramo afecta.

**Cómo comprobarlo.** Revisa un corte transversal para ver la posición y el recubrimiento. Usa un corte longitudinal para comprobar el comienzo, el final y la distribución de cada conjunto. Si el MCP carece de una herramienta de armadura, la skill puede entregar el cuadro de colocación para completarlo en Revit. [Flujo de estribos](revit-arquitectura-nicaragua/references/estructura-y-cimentacion.md#estribos-y-armado-en-revit)

### Norma y expediente para una alcaldía

> Revisa la planta de esta vivienda para trámite en [municipio]. Usa el plano y las cotas disponibles. Identifica cada requisito aplicable, el artículo o tabla, qué se pudo medir y qué dato debo confirmar con Urbanismo.

**Resultado esperado.** Una lista de criterios vinculados al municipio, el uso y el alcance del proyecto, con fuente y estado de revisión. Las dimensiones de estructura y cimentación se toman del diseño aprobado por el profesional responsable. [Índice normativo de Nicaragua](revit-arquitectura-nicaragua/references/normativa-nicaragua.md)

## Solución de problemas

| Lo que ves | Qué revisar |
| --- | --- |
| La skill no aparece | Verifica que `SKILL.md` y `references/` estén dentro de una sola carpeta `revit-arquitectura-nicaragua`. Comprueba que instalaste en el alcance correcto y abre una sesión nueva. En Claude, carga el ZIP de la publicación. |
| La skill aparece pero el modelo no responde | Abre Revit con un proyecto cargado, revisa el estado del MCP y reinicia el cliente. Confirma en la conversación que aparecen las herramientas locales. Si hay varios modelos abiertos, identifica el objetivo por nombre. |
| Puede leer pero no editar | `revit-local` es de solo lectura. Para editar, comprueba que tienes acceso a una vía compatible y autorizada. |
| Claude rechaza el ZIP | Descarga el archivo de **Assets** en la publicación. Si lo abres, la primera carpeta debe ser `revit-arquitectura-nicaragua/` y dentro debe estar `SKILL.md`. |
| Se ven líneas en planta, pero no la casa en 3D | Consulta si existen muros, pisos y cubierta como elementos BIM. Si existen, revisa el encuadre, la caja de sección, la fase y la visibilidad de categorías en la vista. |
| La columna y la zapata parecen alineadas pero siguen separadas | Comprueba las cotas de la base y de la cara real de apoyo en un corte, los desfases de instancia y si hay un pedestal previsto. |
| Falta un criterio municipal o estructural | Revisa el [índice normativo](revit-arquitectura-nicaragua/references/normativa-nicaragua.md) o pide el plano estructural vigente. La comprobación geométrica del modelo no equivale a una aprobación para obra. |

## Archivos del repositorio

```text
README.md
docs/images/                Ilustraciones del README
docs/ejemplos/              IFC, láminas y capturas del anteproyecto revisado
revit-arquitectura-nicaragua/
├── SKILL.md
└── references/
    ├── arquitectura.md
    ├── diseno-residencial.md
    ├── estilo-laminas-equipo.md
    ├── estructura-y-cimentacion.md
    ├── normativa-nicaragua.md
    └── revit-mcp.md
```

## Cómo actualizar

Descarga el ZIP de la [última publicación](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/latest). En Codex o Claude Code, sustituye la carpeta de la skill en la misma ubicación. En Claude Desktop o Cowork, usa la opción de actualización si aparece o desactiva la edición anterior y sube el ZIP nuevo. Abre una conversación nueva y repite la prueba de lectura. Conserva la configuración del MCP si ya funciona.
