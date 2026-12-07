# API del módulo de clientes

Este documento describe los vectores y métodos previstos para gestionar los clientes.

## Estructura de datos

Los clientes se guardan mediante vectores paralelos. La posición de un cliente es la misma en todos los vectores:

| Vector | Tipo | Contenido |
|---|---|---|
| `clientIds` | `int[]` | Identificador del cliente. |
| `clientNoms` | `String[]` | Nombre del cliente. |
| `clientEmails` | `String[]` | Correo electrónico. |
| `clientTelefons` | `String[]` | Teléfono. |
| `clientActius` | `boolean[]` | Indica si el cliente está activo. |

La capacidad inicial está definida por `maxClients = 50` y el número de clientes registrados se controla con `clientCount`.

## Métodos del módulo

### `menuClients()`

Muestra el menú de gestión de clientes y permite acceder a las distintas operaciones del módulo.

### `llistarClients(String filtre)`

Muestra los clientes que coinciden con el filtro recibido.

La búsqueda puede realizarse mediante:
- El identificador del cliente.
- El identificador precedido por `#`.
- El nombre.
- El correo electrónico.
- El teléfono.

Si hay coincidencias parciales, se muestran los resultados encontrados. Si no se encuentra el cliente, se puede ofrecer la opción de registrar uno nuevo.

### `gestionarClient(int idx)`

Gestiona las operaciones disponibles para el cliente situado en la posición `idx` de los vectores.

### `modificarClient(int idx)`

Permite modificar los datos del cliente que ocupa la posición `idx`.

### `eliminarClient(int idx)`

Realiza una baja lógica del cliente. No elimina físicamente sus datos, sino que cambia su estado:

```java
clientActius[idx] = false;
```

### `donarAltaClient(String nom)`

Registra un nuevo cliente con el nombre recibido.

Validaciones previstas:
- El nombre debe tener al menos 3 caracteres.
- El correo electrónico debe contener `@` y `.`.
- El nuevo identificador se calcula mediante `101 + clientCount`.

## Estado de implementación

En el archivo `Main.java` consultado para esta documentación, `menuClients()` todavía muestra un aviso de implementación pendiente. Los demás métodos descritos forman parte de la especificación de la tarea y deberán comprobarse con la versión del código en la que esté implementado el módulo de clientes.
