# Revit Arquitectura Nicaragua

Skill en español para trabajar con **Revit 2025 en Windows** desde **Codex** o **Claude**. Usa la planta, la plantilla y las familias del proyecto para modelar viviendas en 3D, comprobar encuentros entre zapatas y columnas, preparar documentación y consultar normativa nicaragüense.

**Versión 1.4** · [Descargar el ZIP](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/download/v1.4/revit-arquitectura-nicaragua-v1.4.zip) · [Ver la última publicación](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/latest)

## Cómo se vería una vivienda

![Vista 3D seccionada de una vivienda de un piso y visualización de su fachada terminada](docs/images/vivienda-modelo-y-fachada.png)

*Ilustración generada para este README. A la izquierda, una vista 3D seccionada para revisar muros, vanos y distribución. A la derecha, una visualización de cómo podría verse la vivienda terminada. La edición BIM ocurre en Revit y la presentación fotorrealista requiere un flujo de renderizado aparte.*

## Empieza aquí

1. **Instala la skill** en [Codex](#instalación-en-codex), [Claude Desktop o Cowork](#instalación-en-claude-desktop-y-cowork) o [Claude Code](#instalación-en-claude-code).
2. **Conecta Revit** con un [servidor MCP compatible](#conecta-el-mcp-a-revit-2025) si quieres leer o modificar el modelo abierto. Puedes usar la skill para revisar archivos compartidos mientras preparas el conector.
3. **Prueba primero la lectura.** Abre un RVT de prueba. Pídele al asistente que diga el nombre del modelo y sus niveles. Si responde con datos del archivo abierto, pasa a la [prueba de edición](#primera-prueba-con-tu-modelo).

```mermaid
flowchart LR
    A[Skill de arquitectura] --> B[Codex o Claude]
    B <-->|Consultas y ediciones| C[Conector MCP local]
    C <-->|Modelo abierto| D[Revit 2025 en Windows]
```

| Si quieres… | Necesitas |
| --- | --- |
| Analizar un croquis, PDF o cuadro de áreas | La skill y el material compartido. |
| Consultar niveles, elementos o parámetros del RVT abierto | La skill, Revit abierto y un MCP con lectura. |
| Modelar en 3D o editar elementos del RVT | Un MCP con escritura y herramientas para las categorías y vistas que se necesitan. |

## Qué puedes pedirle

| Encargo | Cómo trabaja |
| --- | --- |
| Levantar una planta en 3D | Usa las líneas del croquis como guía. Reutiliza ejes, niveles, familias y tipos del proyecto. Crea muros, pisos, cubierta y vanos según el alcance y comprueba el volumen en una vista 3D cuando el conector lo permite. |
| Coordinar zapatas y columnas | Parte del plano estructural y de la plantilla existente. Comprueba qué apoyo corresponde a cada columna, sus cotas y el encuentro en corte o por geometría. Si hay pedestal, revisa los dos encuentros. |
| Modelar estribos por tramo | Busca el detalle aprobado y los tipos de armadura de la plantilla. Si el MCP admite armadura nativa, coloca los conjuntos en su anfitrión y verifica recubrimiento, separación, cantidades y extremos de cada zona. |
| Revisar arquitectura | Busca datos en el modelo y en los planos antes de preguntar. Revisa circulaciones, medidas útiles, iluminación, ventilación y coordinación según la tarea. |
| Preparar láminas y cantidades | Usa las vistas, convenciones y fases del modelo. Comprueba escalas, cuadros de áreas, categorías, unidades y alcance de los recuentos. |
| Consultar requisitos en Nicaragua | Localiza la norma por municipio, uso y etapa. Cita la fuente, verifica su vigencia para el caso y señala qué datos siguen pendientes. |

Para trabajar con el modelo, el asistente agrupa consultas compatibles y reutiliza los datos que siguen vigentes. Después de editar, lee los elementos afectados y comprueba lo solicitado. Si falta una comprobación, explica qué evidencia quedó pendiente.

## Instalación en Codex

### Opción rápida con PowerShell en Windows

Abre **Windows PowerShell** en la computadora donde usarás Codex. Pega este bloque completo y presiona **Enter**. Descarga la versión 1.4 desde GitHub y la descomprime en la carpeta de skills de tu usuario. Puedes ejecutarlo desde cualquier directorio.

```powershell
$skills = Join-Path $env:USERPROFILE '.agents\skills'
$destino = Join-Path $skills 'revit-arquitectura-nicaragua'

if (Test-Path -LiteralPath $destino) {
    Write-Host "La skill ya está instalada en $destino"
} else {
    $zip = Join-Path $env:TEMP 'revit-arquitectura-nicaragua-v1.4.zip'
    $url = 'https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/download/v1.4/revit-arquitectura-nicaragua-v1.4.zip'
    Invoke-WebRequest -Uri $url -OutFile $zip -UseBasicParsing -ErrorAction Stop
    Expand-Archive -LiteralPath $zip -DestinationPath $skills -ErrorAction Stop
    Write-Host "Skill instalada en $destino"
}
```

Cuando termine, abre un chat nuevo de **Codex** y escribe `$revit-arquitectura-nicaragua` en el cuadro de mensaje. Si no aparece, reinicia Codex. Para acceder al modelo abierto, configura también el [MCP de Revit](#conecta-el-mcp-a-revit-2025).

### Opción manual con el ZIP

1. Descarga el ZIP de la versión actual y descomprímelo. Obtendrás la carpeta `revit-arquitectura-nicaragua` con `SKILL.md` y `references/`.
2. Copia **la carpeta completa** en una de estas ubicaciones. Si ya tienes una versión, reemplaza su carpeta en la misma ubicación para que aparezca una sola vez.

   | Alcance | Ubicación en Windows |
   | --- | --- |
   | Todos tus proyectos | `%USERPROFILE%\.agents\skills\revit-arquitectura-nicaragua\` |
   | Solo un proyecto | `<carpeta-del-proyecto>\.agents\skills\revit-arquitectura-nicaragua\` |

3. Abre una sesión nueva de Codex. Escribe `$revit-arquitectura-nicaragua` o búscala en el selector de skills. Si la instalaste dentro de un proyecto, abre la sesión en ese proyecto.
4. Para operar en vivo, registra el [MCP de Revit](#conecta-el-mcp-a-revit-2025) en Codex y realiza la [prueba de lectura](#primera-prueba-con-tu-modelo).

[Documentación de skills de Codex](https://developers.openai.com/codex/skills/)

## Instalación en Claude Desktop y Cowork

1. Descarga `revit-arquitectura-nicaragua-v1.4.zip` de la [publicación en GitHub](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/tag/v1.4). Para este método, conserva el ZIP intacto. El botón **Code → Download ZIP** de GitHub descarga el repositorio completo con otra estructura.
2. En Claude, abre **Plugins → Add → Upload plugin** y selecciona el ZIP. Si tu interfaz muestra el menú anterior, usa **Customize → Skills → + → Create skill → Upload a skill**.
3. Si no aparece la opción, revisa **Settings → Capabilities → Create and edit files**. En versiones anteriores se llama **Code execution and file creation**. Si usas una cuenta administrada y la opción sigue oculta, consulta los ajustes de skills de tu organización.
4. Comprueba que esté habilitada. En una conversación nueva puedes pedir **«Usa la skill `revit-arquitectura-nicaragua`»**.
5. Para usar el modelo abierto, conecta el MCP en **Claude Desktop para Windows**. En la conversación local, comprueba si aparece en **+ → Connectors**. Si la pestaña Chat no ofrece las herramientas locales, prueba en **Cowork** desde la app o en **Claude Code local**. Abre Revit y Claude en el mismo Windows.

[Carga de skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Conectores locales de Claude](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) · [Disponibilidad de conectores por superficie](https://support.claude.com/en/articles/11725091-when-to-use-desktop-and-web-connectors)

## Instalación en Claude Code

Si ya subiste y activaste la skill en tu cuenta de Claude, verifica si tu sesión de Claude Code la sincroniza. Para instalarla manualmente, descomprime el ZIP y copia la carpeta `revit-arquitectura-nicaragua` a `%USERPROFILE%\.claude\skills\` para usarla en todos tus proyectos, o a `.claude\skills\` dentro del proyecto para limitarla a ese proyecto. Abre una sesión local y usa `/revit-arquitectura-nicaragua` si la instalaste en disco, o selecciona la skill sincronizada que aparezca en el menú. Comprueba el conector con `/mcp`.

[Skills y sincronización en Claude Code](https://code.claude.com/docs/en/skills) · [MCP en Claude Code](https://code.claude.com/docs/en/mcp)

## Conecta el MCP a Revit 2025

El conector se instala en la computadora Windows donde está Revit. Si ya usas un MCP compatible con escritura, conserva ese conector y comprueba las herramientas que expone. Estas son dos rutas documentadas:

### Model MCP para Codex o Claude

1. Cierra Revit. En las [versiones de Model MCP](https://github.com/sharafutdinovdi/revit-model-mcp/releases/latest), busca `RevitModelMcp-<versión>-SingleUser.msi`. Ese paquete incluye tanto el complemento de Revit como el servidor local. Consulta en el proyecto el estado de firma del instalador de la versión que descargues.
2. Instala el complemento y abre Revit 2025 con una copia de un modelo. Si Revit solicita cargar el complemento, comprueba que el nombre y la ubicación coinciden con el paquete instalado.
3. En Revit, entra en **Model MCP → Model MCP → Connect AI app**. Selecciona **Codex**, **Claude Desktop** o **Claude Code**, según dónde vayas a trabajar, y pulsa **Connect** o **Add**, según la versión. Si el cliente no aparece, ábrelo una vez, vuelve al panel y revisa la detección.
4. Cierra por completo y vuelve a abrir el cliente conectado. Mantén Revit abierto con el proyecto cargado. Para probar, usa `revit_ping` o `revit_document_info` si están disponibles en tu sesión.

[Instalación y configuración de Model MCP](https://github.com/sharafutdinovdi/revit-model-mcp/blob/main/docs/install.md)

**Registro manual en Codex CLI**, si instalaste el MSI `SingleUser` y la ruta corresponde a tu instalación:

```powershell
$revitMcpExe = Join-Path $env:LOCALAPPDATA 'Programs\Model MCP\server\revit-model-mcp.exe'
if (!(Test-Path -LiteralPath $revitMcpExe -PathType Leaf)) {
    throw 'Busca el ejecutable de Model MCP y ajusta la ruta antes de registrarlo.'
}
codex mcp add revit-model-mcp --env REVIT_MCP_HOST=local --env REVIT_MCP_REDACT_PATHS=1 -- "$revitMcpExe"
codex mcp list
```

Si ya existe una entrada válida para el conector, usa esa entrada. `codex mcp list` comprueba el registro. El nombre y los niveles que devuelve el modelo abierto comprueban el acceso real. [Configuración de MCP en Codex](https://developers.openai.com/codex/mcp/)

### BIM MCP Connect para Claude Desktop

1. Descarga e instala el complemento de LUBIMKA para Revit 2025. La ficha del proveedor indica que requiere suscripción y que ofrece una prueba cuando está disponible en la tienda.
2. Abre el proyecto en Revit y ve a **Complementos → BIM MCP Connect → MCP Status → Connect Claude Desktop**.
3. Reinicia Claude Desktop. Comprueba que el conector aparezca en tu sesión y que pueda leer el documento activo.

[BIM MCP Connect en Autodesk App Store](https://apps.autodesk.com/RVT/en/Detail/Index?id=2797249627696513000&mode=preview) · [Guía del complemento](https://apps.autodesk.com/RVT/en/Detail/HelpDoc?appId=2797249627696513000&appLang=en&mode=preview&os=Win64)

## Primera prueba con tu modelo

Abre una **copia de trabajo** en Revit 2025. Empieza con una lectura y luego prueba una sola edición para distinguir problemas de conexión de problemas de permisos o de una herramienta específica.

### 1. Lectura

> Usa `revit-arquitectura-nicaragua` y el MCP de Revit. Identifica el documento abierto, los niveles y la vista activa. Lee únicamente lo necesario y deja el modelo sin editar.

**Resultado esperado.** El asistente devuelve el nombre del modelo y datos que puedes contrastar en el navegador de proyectos. Si solo confirma que el conector está instalado, comprueba que haya accedido al RVT.

### 2. Edición puntual

Selecciona una puerta en Revit antes de enviar el mensaje.

> Cambia únicamente el parámetro de instancia Comentarios de la puerta que tengo seleccionada a «Prueba MCP». Lee el valor después del cambio y dime el ID. No guardes ni sincronices.

Comprueba el valor en **Propiedades → Comentarios** de la puerta. Para deshacer la prueba, usa **Ctrl+Z** en Revit tras comprobar que esa edición es la última operación.

## Ejemplos de trabajo en Revit

### De planta a vivienda 3D

> Usa la planta, la plantilla y las familias ya cargadas. Identifica qué está dibujado con líneas y qué son elementos BIM. Modela en 3D las partes del alcance que faltan y comprueba el volumen desde una vista isométrica. Enumera las partes que el conector dejó pendientes.

**Cómo comprobarlo.** En la vista `{3D}` debe verse el volumen de las categorías modeladas. Selecciona un muro o una cubierta y revisa que Revit indique su categoría y tipo. Las líneas de la planta pueden conservarse como guías. [Flujo de modelado 3D](revit-arquitectura-nicaragua/references/arquitectura.md#modelado-3d-de-vivienda)

### Columnas, pedestales y zapatas

![Corte isométrico del terreno con una columna que apoya sobre un pedestal y una zapata aislada](docs/images/encuentro-columna-pedestal-zapata.png)

*Ilustración conceptual generada para mostrar los dos encuentros que se comprueban en el modelo. Las cotas, dimensiones y detalles de una obra se toman del diseño estructural aprobado.*

> Usa el plano estructural aprobado y la plantilla actual. Revisa cada apoyo por eje y nivel. Muéstrame en corte dónde queda una columna suspendida, desplazada o sin apoyo definido. Corrige solo los encuentros con cotas y detalles suficientes. Dame los IDs de los elementos verificados y los pendientes.

**Cómo comprobarlo.** En planta, coteja el eje y la posición del apoyo. En corte, comprueba que la base de la columna llegue a la cara de apoyo indicada. Si hay pedestal, revisa columna–pedestal y pedestal–zapata. Una limpieza gráfica de la unión puede cambiar cómo se ve el encuentro. La revisión geométrica y la aprobación estructural son comprobaciones distintas. [Flujo de cimentación](revit-arquitectura-nicaragua/references/estructura-y-cimentacion.md)

### Estribos en una columna o viga

![Ilustración de una columna de concreto abierta para mostrar estribos resaltados alrededor de las barras verticales](docs/images/estribos-columna.png)

*Ilustración generada para identificar visualmente los estribos. La geometría del cierre, el recubrimiento y la distribución se leen en el detalle de armado del proyecto.*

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
| Puede leer pero no editar | Revisa el modo de solo lectura, los permisos del cliente, si el objeto pertenece a un vínculo y si el MCP expone la herramienta para esa categoría. |
| Claude rechaza el ZIP | Descarga el archivo de **Assets** en la publicación. Si lo abres, la primera carpeta debe ser `revit-arquitectura-nicaragua/` y dentro debe estar `SKILL.md`. |
| Se ven líneas en planta, pero no la casa en 3D | Consulta si existen muros, pisos y cubierta como elementos BIM. Si existen, revisa el encuadre, la caja de sección, la fase y la visibilidad de categorías en la vista. |
| La columna y la zapata parecen alineadas pero siguen separadas | Comprueba las cotas de la base y de la cara real de apoyo en un corte, los desfases de instancia y si hay un pedestal previsto. |
| Falta un criterio municipal o estructural | Revisa el [índice normativo](revit-arquitectura-nicaragua/references/normativa-nicaragua.md) o pide el plano estructural vigente. La comprobación geométrica del modelo no equivale a una aprobación para obra. |

## Archivos del repositorio

```text
README.md
docs/images/                Ilustraciones del README
revit-arquitectura-nicaragua/
├── SKILL.md
└── references/
    ├── arquitectura.md
    ├── estructura-y-cimentacion.md
    ├── normativa-nicaragua.md
    └── revit-mcp.md
```

## Cómo actualizar

Descarga el ZIP de la [última publicación](https://github.com/ZAyriaz28/revit-arquitectura-nicaragua/releases/latest). En Codex o Claude Code, sustituye la carpeta de la skill en la misma ubicación. En Claude Desktop o Cowork, usa la opción de actualización si aparece o desactiva la edición anterior y sube el ZIP nuevo. Abre una conversación nueva y repite la prueba de lectura. Conserva la configuración del MCP si ya funciona.
