# Operación con Revit 2025 y MCP

## Identifica el modelo y lo que el conector permite

Usa el catálogo disponible en la sesión. BIM MCP Connect y Model MCP usan nombres y argumentos distintos. Empieza con una lectura útil que confirme la conexión y, si devuelve identidad suficiente, el documento. En Model MCP, cuando esté disponible, `revit_document_info` puede cumplir ambas funciones. Usa `revit_ping` para diagnosticar problemas de comunicación. Un estado «configurado» solo confirma el registro del conector.

- Identifica documento, versión, fase, nivel y vista según corresponda. Determina qué es nativo, qué es vínculo y qué es una familia abierta. Si varios archivos o instancias podrían coincidir, resuelve el objetivo antes de escribir. Tras un cambio de documento, verifica nuevamente.
- Constata si hay permisos de escritura o un modo de solo lectura activo. Conserva los permisos establecidos. Si una capacidad falta, ofrece o ejecuta la parte viable de la tarea con las herramientas disponibles. Con PDF, IFC o capturas puedes revisar lo visible y proponer cambios para el RVT con su evidencia.
- Para modelar una vivienda, revisa si el catálogo puede crear las categorías que requiere el alcance y gestionar una vista 3D. Si falta alguna herramienta de creación, completa los elementos que sí admite y enumera las categorías pendientes. Las líneas pueden servir de guía para una operación posterior.
- Usa el esquema y las unidades de la herramienta. Revit puede manejar internamente longitudes en pies y mostrar unidades métricas en el proyecto. Convierte solo cuando la herramienta lo requiera y coteja con una distancia conocida para operaciones geométricas. Para el lote, distingue coordenadas internas, de proyecto y compartidas, así como norte de proyecto y norte verdadero.

## Agrupa lecturas y conserva su alcance

- Filtra por vista, nivel, categoría o IDs según la tarea. Usa consultas agrupadas si el MCP las ofrece y el resultado conserva los campos necesarios. Para recuentos usa una agregación del alcance completo cuando esté disponible. Para un listado completo, procesa las páginas restantes o informa el límite; una muestra sirve para validar el método.
- Reutiliza lo leído del mismo documento mientras siga vigente. Vuelve a consultar los datos que puedan haber cambiado por una edición, un cambio de modelo, fase, vista o selección, una desconexión o una modificación externa conocida. Si el objetivo depende de la selección actual, compruébala al iniciar el encargo.
- Puedes ejecutar lecturas independientes en paralelo si el conector lo admite y no dependen de un estado mutable que compartan. Si el servidor serializa las operaciones de Revit, usa sus consultas agrupadas o envíalas de forma secuencial. Mantén las escrituras en orden y la verificación después de que termine la edición.

## Escribe cambios acotados

1. Resuelve el objetivo a elementos identificables. Lee IDs, valores, tipo o instancia, anfitrión, restricciones, fase, opción de diseño, vínculo o grupo según el caso. Cambiar un tipo puede afectar todas sus instancias. Si solo se debe variar una parte, evalúa qué instancias cambiar y si se necesita duplicar el tipo.
2. Prefiere herramientas específicas del MCP. Si existe vista previa o simulación, úsala para geometría, filtros que seleccionan muchos elementos o cambios con dependencias. Antes de un lote, muestra regla, alcance, recuento y una muestra. Conserva IDs e identifica qué efectos se pueden deshacer.
3. Ejecuta en grupos revisables. En modelos colaborativos, respeta la propiedad de elementos y el estado de edición. Ante un corte o una respuesta ambigua, vuelve a leer el estado por ID antes de repetir la llamada. Registra resultados parciales y envía solo lo que siga pendiente.
4. Verifica con una nueva lectura centrada en los elementos modificados. Agrupa la comprobación por IDs si está disponible y coteja el conjunto esperado con el verificado. Para geometría, revisa una planta y un corte o vista 3D si el MCP lo admite. Para parámetros, contrasta valor y alcance por ID. Para vistas y láminas, comprueba nombres, presentación, escala y ubicación. Reporta diferencias, avisos y elementos omitidos o no verificables.

Si la vista 3D queda vacía pero los elementos existen, comprueba primero la visibilidad de categorías, los filtros, la fase, la opción de diseño, el aislamiento temporal, la caja de sección y el encuadre. Usa una vista de trabajo si la vista de entrega tiene restricciones. Antes de intentar crear elementos otra vez, confirma por categoría e ID si ya existen.

## Nivel de operación según el encargo

| Encargo | Alcance |
| --- | --- |
| Consulta, diagnóstico o expediente preliminar | Lee modelo y documentos. Describe alcance de consulta, filtros y faltantes. |
| Edición puntual especificada | Lee, ejecuta la edición solicitada y comprueba. |
| Cambios masivos, borrados, vínculos o coordenadas | Previsualiza el conjunto y el impacto antes de aplicar. |
| Estructura, rutas de evacuación, sistemas de incendio o redes críticas | Modela cambios que cuenten con criterio técnico confirmado. Puedes medir, señalar conflictos y preparar opciones de coordinación. |

## Documentación de los conectores y ejemplos públicos

- [BIM MCP Connect, documentación del proveedor en Autodesk App Store](https://apps.autodesk.com/RVT/en/Detail/HelpDoc?appId=2797249627696513000&appLang=en&mode=preview&os=Win64).
- [Model MCP para Revit, instalación, conexión y modo de lectura](https://github.com/sharafutdinovdi/revit-model-mcp/blob/main/docs/install.md).
- Referencias consultadas para diseñar este flujo: [Revit Model Coordinator](https://raw.githubusercontent.com/sharafutdinovdi/revit-model-mcp/main/skills/revit-model-coordinator/SKILL.md) y [Nonica Revit MCP Skill](https://github.com/ProfRino/Nonica-Revit-MCP-Skill). Son ejemplos de otros proyectos. Esta skill usa el catálogo de la sesión y funciona sin cargarlos.
