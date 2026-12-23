# Arquitectura y entregables en Revit

## Encargo y anteproyecto

- Si el equipo ya trabaja en un proyecto o con una plantilla, inspecciona el RVT abierto, la planta de referencia y los estándares que ya contiene. Reutiliza sus ejes, niveles, familias, tipos, nombres y vistas de trabajo cuando correspondan. Si solo entregaron un archivo `.rte` y pidieron un proyecto nuevo, úsalo para iniciar el RVT. No sustituyas la plantilla ni cambies estándares globales para resolver una tarea puntual. Si el modelo estructural está vinculado, coordina en el documento activo y respeta qué equipo es dueño de cada elemento.
- En un lote conocido, parte de los linderos y la vía de acceso, niveles del terreno, norte y puntos de conexión disponibles. Ubica servidumbres, cauces y restricciones documentadas. Cuando falten estos datos, estudia relaciones espaciales de forma conceptual y señala qué verificación permite pasar a escala o a trámite.
- Ordena el programa por uso, privacidad, recorridos y compatibilidad. Comprueba las dimensiones útiles con mobiliario y apertura de puertas. Revisa acceso desde la calle, iluminación, ventilación, soleamiento, lluvia, drenaje, protección solar, privacidad y mantenimiento según el sitio. Justifica las decisiones que cambian la distribución.
- Para reproducir un croquis, prioriza cotas explícitas. Valida una dimensión de control, el cierre geométrico y las unidades antes de trazar. Registra cotas incompatibles. Si queda una contradicción localizada, dibuja las áreas coherentes y marca la zona abierta.
- En reformas, comprueba elementos existentes, demolición y obra nueva con las fases del proyecto.

## Modelado 3D de vivienda

Antes de fijar el volumen de una vivienda de dos plantas, comprueba la distribución de ambos niveles, la escalera, el alzado frontal y los vanos con la [guía de diseño y revisión de vivienda](diseno-residencial.md).

1. **Identifica lo que ya existe.** Distingue líneas de detalle, líneas de modelo, CAD o croquis de los elementos BIM ya creados. Usa el trazado como guía a partir de una dimensión de control. Identifica ejes, caras y pares de líneas que representan un solo muro. Reutiliza los elementos válidos y conserva el trazado original salvo que el usuario pida retirarlo.
2. **Fija niveles y volúmenes.** Reutiliza niveles, tipos y familias del proyecto. Crea muros nativos con base y altura o nivel superior, pisos o losas con contornos cerrados y cubierta con la forma y pendiente del diseño. Inserta puertas y ventanas en sus muros anfitriones y añade escaleras si el alcance incluye circulación vertical. En anteproyecto, puedes proponer alturas y tipos provisionales identificándolos como supuestos de modelado. Para reproducir fielmente un proyecto, marca como pendientes las cotas o alturas sin respaldo.
3. **Comprueba que se vea la casa.** Activa una vista `{3D}` o una isométrica de trabajo y encuadra la vivienda completa. Usa un estilo que permita leer las superficies, como Sombreado o Colores coherentes, si el conector puede aplicarlo. Revisa en 3D la cubierta, los vanos, las alturas y los encuentros visibles. Contrasta una medida de control en planta y usa un corte cuando debas comprobar alturas, pendientes o relaciones entre niveles.
4. **Entrega el estado verificable.** Distingue qué categorías e IDs se crearon de lo que quedó pendiente. Si el MCP puede capturar la vista, úsala como evidencia visual. Si puede consultar los elementos pero no abrir o capturar la vista, verifica propiedades y geometría por ID e indica que falta la comprobación visual. Un trazado o una imagen de referencia se entrega como tal.

## Revisión y documentación

| Revisión | Evidencia esperada |
| --- | --- |
| Implantación | Plano del predio, linderos, acceso, norte y retiros documentados. Indica si la fuente es un levantamiento, dato municipal o geometría provisional. |
| Planta | Habitaciones delimitadas, puertas y giros, mobiliario, anchos libres y recorridos. Mide dimensiones útiles entre caras terminadas cuando el criterio las exija. |
| Corte y envolvente | Alturas libres, niveles de piso terminado, pendientes, escaleras, relación con terreno, cubierta y drenaje. |
| Coordinación | Anfitriones de puertas y ventanas, coherencia de niveles, interferencias, pasos y espacio de mantenimiento. Indica qué vínculos se incluyeron. |
| Láminas | Planta de ubicación y conjunto cuando apliquen, plantas, cortes, elevaciones, cuadro de áreas y detalles solicitados. Comprueba escalas, cotas, etiquetas, norte, cajetín y revisión con la plantilla existente. Ajusta la lista a la autoridad y etapa. |
| Cantidades | Identifica fase, nivel, categorías, unidades, método, vínculos, deduplicación y tratamiento de vanos. Distingue medición BIM, factor de desperdicio y precio. Verifica una muestra antes de totalizar. |

## Estilo de presentación

Emplea unidades métricas en los informes salvo instrucción del proyecto. Expresa por separado área útil, construida, de terreno y otras áreas cuyo método difiera. Ordena por nivel o fase y usa los nombres del modelo. Mantén consistentes escalas, jerarquía de líneas y nomenclatura de vistas. Antes de emitir, revisa el PDF o las láminas si el entorno permite verlas.

Para una revisión, presenta primero los hallazgos que cambian el diseño o el trámite. Registra **ubicación o ID | evidencia | efecto | acción pendiente**. Para una propuesta, muestra **esquema o cambio | supuesto | decisión pendiente**, solo si esos campos aportan información. Identifica claramente el estado de la entrega: conceptual, coordinación, trámite o documentación para obra. Una comprobación visual o BIM solo acredita los criterios que se pudieron verificar.
