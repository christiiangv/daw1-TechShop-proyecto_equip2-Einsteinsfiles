# API de estructuras y gestión de datos

Este documento describe los métodos que permiten buscar, añadir e inicializar los datos de la aplicación.

## Métodos de búsqueda

### `cercarIndexClientPerId(int id)`

Busca un cliente a partir de su identificador.

- Si encuentra el cliente, devuelve su posición en los vectores.
- Si no lo encuentra, devuelve `-1`.

### `cercarIndexProductePerId(int id)`

Busca un producto a partir de su identificador.

- Si encuentra el producto, devuelve su posición en los vectores.
- Si no lo encuentra, devuelve `-1`.

## Métodos para añadir registros

### `afegirClient(int id, String nom, String email, String telefon, boolean actiu)`

Añade un cliente al final de los vectores de clientes y aumenta `clientCount`.

### `afegirProducte(int id, String nom, String categoria, double preu, int estoc)`

Añade un producto al final de los vectores de productos y aumenta el contador de productos.

### `afegirVenda(int id, int clientId, int producteId, int quantitat, double total, String data)`

Añade una venta con su identificador, el cliente, el producto, la cantidad, el total y la fecha. Después aumenta el contador de ventas.

## Inicialización

### `inicialitzarDadesBase()`

Carga los datos iniciales de ejemplo para que la aplicación pueda utilizarse desde el primer inicio.

En la versión de `Main.java` consultada, este método añade:
- 4 clientes, con identificadores del 101 al 104.
- 5 productos, con identificadores del 1 al 5.
- 2 ventas, con identificadores 1001 y 1002.

## Persistencia de datos

Los métodos `guardarDadesFitxer()` y `carregarDadesFitxer()` están previstos para guardar y recuperar la información desde un archivo.

En la versión consultada, estos métodos todavía están pendientes de desarrollo y se dejan para la etapa 4 del proyecto.
