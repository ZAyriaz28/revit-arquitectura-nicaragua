# Estilo de láminas del equipo

Aplica esta referencia cuando pidan un juego de planos, una lámina, el cajetín o «como los planos que él hace». Se basa en dos juegos A1 horizontales suministrados por el equipo. Usa el cajetín y las plantillas de vista del RVT o RTE si están disponibles. Si el usuario solo aporta estos PDF, úsalos como referencia de composición y prepara la distribución de vistas y cuadros con los datos del encargo.

## Conserva la plantilla del equipo

- Usa el RVT o RTE del equipo como fuente de la organización del proyecto. La captura del Navegador y los PDF sirven de referencia. Para conservar o reutilizar la configuración nativa en otro proyecto, parte del archivo RVT o RTE del equipo.
- Conserva la organización del Navegador, las disciplinas, la agrupación, los nombres y las vistas existentes, incluidas las vistas de anteproyecto, arquitectura, estructura, coordinación e instalaciones. Conserva las plantillas de vista, filtros, parámetros de clasificación, familias, tipos, niveles y ejes de referencia, cajetines, láminas y cuadros existentes. Aplica cambios a esos recursos únicamente cuando el usuario indique qué recurso quiere modificar.
- Trabaja en un proyecto creado desde el RTE si el encargo es nuevo. En un RVT existente, usa las vistas del Navegador como espacio principal de trabajo. Si el encargo requiere variar la escala, el recorte, los filtros, la visibilidad, las anotaciones o la ubicación en lámina, crea o duplica una vista de trabajo compatible con el grupo existente y verifica que el cambio quede en ella. Si hay que modificar una configuración compartida, duplica primero el recurso correspondiente cuando Revit lo permita. Coloca las vistas nuevas en láminas nuevas salvo que se solicite actualizar láminas existentes.
- En la captura, Arquitectura contiene `00- ANTEPROYECTOS`, `01- PLANOS ARQUITECTONICOS` y `02- PLANOS ESTRUCTURALES`. Entre las vistas visibles hay plantas NPT, NVC y NVC-1, un plano de cielo raso, plantas arquitectónicas amobladas y acotadas, y alzados. También se ven Coordinación con vistas 3D y detalles de losa, Electricidad y Fontanería. Lee los nombres completos, las ramas plegadas y la clasificación en el RVT o RTE cuando sean necesarios. Conserva los nombres y grupos tal como estén definidos allí.
- Antes y después de una intervención, comprueba las ramas, vistas y recursos directamente afectados con el acceso disponible. Si solo está disponible `revit-local`, informa qué partes de la organización del Navegador o configuración de vistas requieren inspección en Revit.

## Trabaja en las vistas del Navegador

Para cada tarea, identifica, abre o sitúa el trabajo en las vistas existentes que correspondan. Léelas y verifica su disciplina, clasificación, nivel y alcance cuando tengas acceso. Los nombres de la captura son ejemplos del equipo. Usa los nombres exactos del proyecto. Elige la vista según el trabajo:

| Trabajo | Vista existente de referencia |
| --- | --- |
| Distribución inicial y recorridos | Arquitectura → 00- ANTEPROYECTOS → Planos de planta del nivel correspondiente. |
| Muros, puertas, ventanas y cotas | Arquitectura → 01- PLANOS ARQUITECTONICOS → planta acotada de PB o PA. Contrasta uso, mobiliario y giros en la planta amoblada disponible. |
| Fachada y tratamiento de vanos | Arquitectura → 01- PLANOS ARQUITECTONICOS → elevación frontal. Revisa las elevaciones laterales o posterior afectadas. |
| Escalera de dos plantas | Plantas PB y PA y corte existente que muestre tramos, desembarco y hueco de losa. Si no existe un corte adecuado, crea uno de trabajo en la rama compatible cuando sea necesario. |
| Volumen y coordinación | Coordinación → Vistas 3D → `03 - Vista general vivienda` o `{3D}`, según lo disponible. Usa los detalles de losa para revisar encuentros cuando correspondan. |
| Cielo raso o cubierta | Planos de techo del nivel y, si corresponde, `PLANTA DE CIELO RASO`. |

Para modelar, usa las vistas existentes como contexto de trabajo y verifica el resultado en las otras vistas relacionadas. Las ediciones de elementos BIM afectan el modelo y se reflejan donde sean visibles, incluso cuando se ejecutan desde una copia de vista. Los cambios de presentación que deban mantenerse aislados, como filtros, escalas, recortes o anotaciones auxiliares, van en una vista de trabajo nueva o duplicada solo cuando corresponda. Conserva las vistas y su configuración original, y evita crear duplicados de rutina. Si la herramienta disponible no puede activar o mostrar vistas, identifica las vistas de referencia y trabaja con las plantas, alzados, cortes y capturas correspondientes cuando estén disponibles.


## Formato y cajetín

- A1 horizontal, 841 × 594 mm, con doble marco fino negro y la mayor parte del ancho para el dibujo. Como referencia visual, el cajetín ocupa aproximadamente el 13 % del ancho interior en el lado derecho. Conserva el tamaño real del cajetín si existe en el modelo.
- Cajetín vertical modular. Incluye identificación del proyecto, propietario y ubicación, microlocalización, datos del responsable, espacio de firmas, perspectiva si se dispone de ella, contenido específico de la lámina, fecha, escala, unidades, archivos, disciplina y número de hoja sobre total. Usa una rosa de los vientos según la variante y la orientación confirmada.
- Variante comercial con rosa superior, perspectiva de fachada en el cajetín e identificación institucional en el bloque inferior cuando corresponda. Variante de vivienda con marca del equipo arriba, rosa inferior y casilla de perspectiva que puede quedar vacía. Con un modelo nuevo usa solo marcas, imágenes, mapas y datos de ese encargo. Conserva espacios de firma según corresponda.
- Aplica fondo blanco, títulos compactos en mayúsculas, cabezales de tablas en gris, estructura de líneas fina y vistas separadas por líneas discontinuas cuando sea útil. Mantén alineadas las vistas relacionadas. Los títulos de vista llevan burbuja, nombre y escala, bajo la vista cuando hay espacio.
- En plantas, prioriza contornos cortados y jerarquía de cotas. Usa tramas y color selectivo para diferenciar materiales, elementos o redes con leyenda. Repite los ejes, niveles y referencias de corte/elevación donde sirvan para coordinar. Si una hoja contiene varias escalas, indica «Como se indica» en el cajetín y asigna escala a cada vista. En las muestras, 1:75 aparece en plantas y elevaciones generales, 1:25 en ampliaciones interiores y 1:10 en un detalle de cielo falso. Ajusta las escalas al proyecto y rotula los esquemas según corresponda.

## Cómo repartir las láminas

Las secuencias siguientes describen los PDF por página física. El número de láminas, su orden y las disciplinas a entregar se definen según el alcance del proyecto.

| Bloque | Comercial, 16 páginas | Vivienda modificada, 15 páginas |
| --- | --- | --- |
| Arquitectura | 1–5. PB amoblada y acotada en paralelo con ambientes, nomenclatura, puertas, ventanas y acabados. PA amoblada y acotada con cielos falsos de ambos niveles. Cubierta con leyenda y detalles de remates, elevaciones y cortes. Detalles de escalera y perspectivas donde aportan. | 1–4. Plantas amobladas por nivel con ampliaciones, alzados e isométricos interiores. Plantas acotadas de PB/PA y cuadros de ambientes por nivel. Elevaciones en columna grande con cuadros y detalles gráficos de puertas y ventanas al costado. |
| Estructura | 6–12. Cimentación en planta y detalles; cuadros de vigas y elevaciones por eje; entrepiso con planta, secciones e isométricos; estructura de techo, platinas y uniones; axonometrías del sistema completo. | 5–11. Cimentación y cuadro de elementos; elevaciones por eje agrupadas en varias láminas; notas y detalles; entrepiso, cubierta y conexiones; lámina de isométricos estructurales. |
| Eléctrica | 13–14. Iluminación y tomacorrientes por separado, plantas por nivel, simbología, esquemas o detalles y cuadros de panel según el diseño. | 14–15. Iluminación y tomacorrientes por separado. Dos plantas arriba y cuadros de panel abajo. |
| Hidrosanitaria | 15–16. Agua potable y aguas negras por separado, plantas por nivel, detalles, notas, leyenda e isométrico donde aporta. | 12–13. Agua potable y aguas negras por separado, con plantas por nivel y detalles. La hoja de agua potable incluye piezas en 3D y leyenda. |

## Formatos de entrega de planos

- Si el encargo se realiza en Revit y hay acceso de edición, prepara las vistas y láminas nativas en el RVT del equipo. Si el trabajo se realiza fuera de Revit o solo está disponible el IFC, entrega las láminas en SVG vectorial. Conserva su tamaño de impresión, escalas, cotas y textos seleccionables. Usa PNG para vistas previas e imágenes de presentación. Genera PDF solo cuando el usuario pida ese formato.
- Verifica por separado el modelo y las láminas. Contrasta vistas, cortes y cotas con el RVT o IFC del encargo. Si el modelo no incluye un detalle, rotula la propuesta esquemática y documenta el dato que falta.

## Vistas, cuadros y control de entrega

1. Identifica tipo de proyecto, alcance y nivel de definición. Para un anteproyecto usa las láminas de arquitectura que correspondan. Incorpora estructura e instalaciones cuando estén en el alcance y haya información técnica del proyecto. Si hay RTE o RVT de trabajo, inspecciona cajetín, vistas, parámetros de hoja y cuadros antes de crear duplicados.
2. Define el índice de hojas con número, nombre, vistas, escala y cuadros. En una planta amoblada muestra uso y circulación. En la acotada facilita ejecución y lectura de ejes, cotas, etiquetas y niveles. Mantén encuadres coherentes del mismo nivel y vincula llamadas de cortes, elevaciones y ampliaciones con sus destinos.
3. Usa cuadros de ambientes con número, nombre, nivel y área cuando estén disponibles y sean pertinentes. Para puertas y ventanas, coordina marca de tipo, recuento, ancho, alto, descripción y miniaturas o detalles en planta y elevación. Incluye antepecho en ventanas si corresponde. Para acabados usa código, marca y descripción. En cubierta, muestra pendientes, materiales, drenaje y remates que estén definidos.
4. Reutiliza la presentación de detalles, simbología y cuadros de los ejemplos. Toma dimensiones, armados, pendientes, cargas, circuitos, redes y especificaciones del modelo o de documentos aprobados del nuevo proyecto. Verifica la normativa vigente si el encargo incluye cumplimiento o permisos.
5. Antes de emitir, coteja número y total de hojas con el conjunto final. Comprueba llamadas, etiquetas de puertas y ventanas, niveles, escalas, unidades, sumas, nitidez a tamaño de impresión y que el contenido del cajetín coincida con cada lámina. El PDF comercial muestra «8/17» en la página 8 pese a tener 16 páginas. Usa esa diferencia como caso de control y genera el total a partir del conjunto real.
