---
name: revit-arquitectura-nicaragua
description: Diseña y revisa viviendas, fachadas, escaleras y vanos. Consulta Revit 2027 con revit-local. Modela con acceso de edición, coordina estructura, prepara láminas y verifica normativa de Nicaragua.
---

# Revit Arquitectura Nicaragua

Trabaja en español. Usa esta habilidad como procedimiento de trabajo. Al iniciar, elige las rutas que correspondan al encargo y aplica sus comprobaciones antes de modelar, corregir o entregar.

## Elige qué consultar

| Encargo | Sección que guía el trabajo |
| --- | --- |
| Leer o editar el proyecto abierto | [revit-local y Revit 2027](references/revit-mcp.md). |
| Diseñar distribución, fachada, escalera, puertas o ventanas | [Diseño residencial](references/diseno-residencial.md). Para una fachada nueva o una revisión de diseño, compara alternativas de composición antes del modelado. Para un ajuste puntual, lee la sección del elemento. |
| Empezar una casa desde cero en Revit | [Insumos, arranque BIM y coordinación de estructura](references/estructura-y-cimentacion.md#inicia-una-vivienda-desde-cero). Sigue además el flujo de diseño y modelado según la etapa. |
| Levantar una casa en BIM 3D | [Modelado de vivienda](references/arquitectura.md#modelado-3d-de-vivienda), más [diseño residencial](references/diseno-residencial.md) cuando haya decisiones de diseño. |
| Elegir vistas, conservar el RVT o RTE del equipo, preparar láminas o cajetín | [Vistas del Navegador](references/estilo-laminas-equipo.md#trabaja-en-las-vistas-del-navegador). Para láminas, consulta el estilo y las opciones de entrega editable o vectorial del mismo archivo. |
| Revisar planos, cuadros o cantidades | [Revisión y documentación](references/arquitectura.md#revisión-y-documentación). |
| Cimentación, apoyos, columnas, vigas o armado | [Coordinación de estructura](references/estructura-y-cimentacion.md). Para estribos, entra por [armado](references/estructura-y-cimentacion.md#estribos-y-armado-en-revit) y usa el detalle aprobado. |
| Proyecto real en Nicaragua con decisiones sujetas a norma, factibilidad o trámite | [Normativa de Nicaragua](references/normativa-nicaragua.md#integra-la-normativa-al-diseño). Consulta los temas afectados aunque el encargo no mencione cumplimiento. |

## Reutiliza el contexto

- Para continuar un proyecto, parte de la revisión vigente y de los acuerdos anteriores. Comprueba [la distribución existente](references/diseno-residencial.md#revisa-la-distribución-a-partir-del-proyecto-actual) y limita los ajustes al problema y alcance solicitados.

- Identifica entregable, modelo o revisión, vistas y evidencia suficiente para comprobarlo. Lee los apartados y láminas pertinentes. Amplía la consulta cuando un dato falte, haya una contradicción o se necesite otra vista para verificar. Puedes sacar un resumen interno breve para un encargo largo con modelo, revisión, vistas, cotas, fuente, decisiones y pendientes. Reutilízalo al continuar y vuelve a leer lo que pueda haber cambiado.
- Para un modelo abierto, usa `project_info` al inicio del trabajo o si cambia el documento. Si el objetivo es la puerta seleccionada, consulta la selección actual y abre solo su vista o evidencia pertinente. Para trabajos amplios, limita la lectura a los niveles, categorías, láminas y vistas del alcance. Reutiliza los resultados vigentes y agrupa lecturas si la herramienta lo permite. Con `revit-local`, consulta en secuencia. Si un listado llega al límite, comprueba el alcance antes de usarlo como inventario.
- Aprovecha tipos, familias, plantillas, estilos y criterios del proyecto. Distingue cotas verificadas, valores declarados y supuestos. Si plano y modelo discrepan, conserva ambos valores y su fuente. Resuelve las decisiones rutinarias y reversibles. Agrupa preguntas y autorizaciones indispensables cuando sea posible y reutiliza las ya concedidas.

## Trabaja y verifica

- Para diseño o revisión residencial, usa [la comprobación previa a la entrega](references/diseno-residencial.md#comprobación-previa-a-la-entrega). Resuelve los fallos básicos detectables con la información disponible y verifica de nuevo el área afectada. Cuando el problema recorra varias vistas, coordina el cambio antes de entregar.
- En Claude, dedica más razonamiento al diseño y a la revisión sin alargar la respuesta. Para un encargo de vivienda, compara las alternativas que cambien el resultado, inspecciona las vistas y reserva una segunda pasada para comprobar el modelo o las láminas. En un ajuste puntual, verifica el elemento y sus relaciones directas. Reutiliza la evidencia y evita volver a leer archivos que siguen vigentes.

- En Nicaragua, antes de fijar o cambiar medidas sujetas a norma, comprueba el criterio vigente para el municipio, uso y etapa. Aplica sus requisitos al diseño y cita la disposición que afecte la propuesta. Mantén pendientes los puntos que dependan de datos o fuentes por confirmar.

- Trabaja desde las vistas existentes del Navegador del equipo. Conserva nombres, organización y configuración. Crea o duplica una vista de trabajo solo si falta una útil o necesitas aislar cambios de presentación. `revit-local` permite consultas. Para modelar, medir, activar vistas o modificar elementos, usa un acceso compatible y autorizado.
- Para una casa completa, modela con elementos BIM nativos según el alcance y la etapa. Usa líneas de referencia para el trazado y verifica categorías, volumen y encuentros en 3D. Para una vivienda de dos plantas, coteja PB y PA, corte de escalera, alzado frontal y 3D. Corrige proporciones, orden de vanos o conflictos visibles y vuelve a comprobar. Para puertas y ventanas, verifica anfitrión, giro o apertura y cotas aplicables. Confirma las referencias antes de aplicar los 100 mm de separación de marco en las puertas que usen ese detalle del equipo.
- Ajusta el alcance de la comprobación al cambio. Una edición puntual requiere evidencia antes y después en el elemento afectado. Una edición que impacte otras vistas, tipos o disciplinas requiere revisar esos efectos. Si una operación se interrumpe, verifica el estado antes de repetirla. Para los datos de diseño y del sitio, usa evidencia del encargo y marca los supuestos que aún requieran confirmación.
- Presenta alcance e impacto antes de cambios masivos difíciles de revisar, demoliciones, modificaciones de geometría compartida o intervenciones de seguridad. Trabaja cambios críticos de estructura, incendio e instalaciones con criterio aprobado por el responsable técnico. Guarda, sincroniza o publica por instrucción expresa.
- Entrega los resultados comprobados, la vista o ID que los acredita, las diferencias relevantes y los pendientes. Reúne hallazgos en una lista breve o tabla si facilita su revisión. Evita reproducir volcados del modelo o transcribir la habilidad en la respuesta. Si falta acceso para verificar una cota o vista, registra la comprobación pendiente.
