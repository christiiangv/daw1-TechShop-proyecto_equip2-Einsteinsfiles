# Documentación de la API interna

Documentación de los métodos y estructuras principales del proyecto de gestión de una tienda en línea (e-commerce).

## Organización

Los archivos de esta carpeta describen la API interna por módulos:

- [`ui.md`](ui.md): colores ANSI, etiquetas de estado y métodos para mostrar información por terminal.
- [`customers.md`](customers.md): gestión de clientes y sus vectores.
- [`products.md`](products.md): documentación del catálogo de productos, correspondiente a la tarea 5.
- [`sales.md`](sales.md): documentación del módulo de ventas, que se completará en su tarea correspondiente.
- [`data.md`](data.md): estructuras de datos, búsquedas por ID, altas e inicialización de datos.

> Nota: esta entrega genera los archivos `README.md`, `ui.md`, `customers.md` y `data.md`. Los archivos `products.md` y `sales.md` se mencionan como parte de la documentación global, pero no se incluyen en esta entrega.

## Convenciones de código

- Los nombres de variables y métodos siguen el estilo `camelCase`.
- Los métodos usan nombres descriptivos que indican la acción que realizan.
- Los datos se almacenan en vectores paralelos: los valores que pertenecen a un mismo registro ocupan la misma posición en sus respectivos vectores.
- Los métodos de búsqueda devuelven la posición del elemento encontrado o `-1` si no existe.
- Los métodos de interfaz se encargan de mostrar información; la lógica de gestión de datos se mantiene en sus métodos correspondientes.
- Los clientes pueden estar dados de baja sin eliminar físicamente sus datos.

## Métodos principales

### Inicio y menú

| Método | Descripción |
|---|---|
| `main()` | Inicializa los datos, carga los datos guardados, muestra la cabecera y controla el menú principal. |
| `mostrarCapcaleraPrincipal()` | Muestra la cabecera principal de la aplicación. |
| `mostrarResumGeneral()` | Muestra un resumen general de la información almacenada. |
| `mostrarMenuPrincipal()` | Muestra las opciones del menú principal. |

### Interfaz

Consulta [`ui.md`](ui.md).

### Clientes

Consulta [`customers.md`](customers.md).

### Productos

Consulta [`products.md`](products.md). Esta documentación se prepara en la tarea 5.

### Ventas

Consulta [`sales.md`](sales.md). Se documentará cuando se complete el módulo de ventas.

### Datos

Consulta [`data.md`](data.md).
