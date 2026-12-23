# Operación con revit-local y Revit 2027

Usa `revit-local` como conector de consulta. Corresponde al paquete `revit-mcp-2027.zip`, versión 0.1.0. El servidor usa Node.js y MCP por entrada y salida estándar. El complemento RevitLocal atiende las consultas en Revit 2027. El conector es de solo lectura, independientemente de que el documento permita edición.

## Comprueba la conexión y el documento activo

1. Busca `revit-local` en el catálogo de la sesión y llama a `project_info` con argumentos vacíos. Confirma la conexión al proyecto cuando devuelva el título del documento, la versión y la vista activa. Contrasta esos datos con el encargo antes de trabajar.
2. Si la herramienta no aparece, comprueba el registro con `codex mcp get revit-local`. Si el servidor local está disponible, puedes probar `initialize`, `tools/list` y `tools/call` con `project_info` por su transporte estándar. Los dos primeros comprueban el servidor y su catálogo. La llamada a `project_info` comprueba el puente y el documento activo.
3. Si falla la llamada, distingue entre servidor ausente, complemento inaccesible, Revit ocupado y falta de documento activo según la evidencia. Comprueba si Revit 2027 está en ejecución y si el complemento registrado corresponde a esa versión. El paquete documenta en su README cómo instalar y registrar ambos componentes. Ejecuta la instalación cuando forme parte del encargo.
4. Tras un cambio de documento, vuelve a llamar a `project_info`. Para encargos sobre la selección, consulta `selection` en el momento de trabajar.

## Consulta lo necesario

| Herramienta | Datos y alcance |
| --- | --- |
| `project_info` | Título, versión, vista activa e indicador de solo lectura del documento. |
| `levels` | IDs, nombres y elevaciones en milímetros, ordenados por elevación. |
| `selection` | ID, nombre y categoría de los elementos seleccionados. |
| `elements` | ID, nombre y categoría de instancias del documento activo. Requiere `category` con el nombre localizado que muestra Revit. La consulta abarca el documento y carece de filtro por vista o nivel. |

`levels`, `selection` y `elements` admiten `limit` entre 1 y 1000, con 100 por defecto. El servidor carece de paginación y de recuentos totales. Si la respuesta alcanza el límite, indica que la lista puede estar truncada. Ejecuta las consultas de forma secuencial, ya que el puente atiende una conexión a la vez.

## Modela y verifica con el acceso disponible

- Para crear o editar elementos, consultar propiedades detalladas, medir la geometría, cambiar vistas o capturar una vista 3D, usa una vía de Revit autorizada y disponible que admita la operación. Si solo cuentas con `revit-local`, avanza con las consultas que ofrece y documenta qué queda pendiente. También puedes revisar planos, IFC o capturas aportadas para el encargo.
- Antes de editar, identifica el documento y los elementos objetivo. Comprueba si el cambio afecta a una instancia, a un tipo compartido o a un vínculo. Para cambios amplios, documenta alcance e impacto antes de escribir. Si una operación se interrumpe, revisa el estado antes de reintentar.
- Verifica cada resultado con datos que acrediten el cambio. Usa IDs de `revit-local` para comprobar la presencia de elementos cuando corresponda. Comprueba parámetros, dimensiones y geometría con la vía que pueda leerlos. Para una vivienda modelada, comprueba las categorías creadas y revisa el volumen en una vista 3D.
