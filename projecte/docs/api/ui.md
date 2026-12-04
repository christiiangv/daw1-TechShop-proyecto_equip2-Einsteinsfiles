# API de interfaz de usuario

Este documento describe los elementos y métodos que se utilizan para presentar la información en la terminal.

## Paleta de colores ANSI

Las siguientes constantes contienen códigos ANSI para cambiar el aspecto del texto:

| Constante | Uso |
|---|---|
| `RST` | Restablece el formato de la terminal. |
| `BLD` | Texto en negrita. |
| `DIM` | Texto atenuado. |
| `BCK` | Color negro. |
| `RED` | Rojo. |
| `GRN` | Verde. |
| `YLW` | Amarillo. |
| `BLU` | Azul. |
| `PUR` | Morado. |
| `CYN` | Cian. |
| `WHT` | Blanco. |
| `EMP` | Cadena vacía; se utiliza para mantener la alineación. |
| `BRED` | Fondo rojo. |
| `BGRN` | Fondo verde. |
| `BYLW` | Fondo amarillo. |

## Etiquetas de estado (badges)

Las etiquetas se muestran en las tablas para identificar visualmente el estado de cada registro:

| Constante | Texto mostrado | Significado |
|---|---|---|
| `BADGE_ACTIU` | ACTIVO | El cliente está activo. |
| `BADGE_BAIXA` | BAJA | El cliente está dado de baja. |
| `BADGE_EN_ESTOC` | EN STOCK | El producto tiene existencias. |
| `BADGE_BAIX` | BAJO | Quedan pocas unidades. |
| `BADGE_ESGOTAT` | AGOTADO | No quedan unidades disponibles. |

## Métodos de texto y mensajes

Estos métodos muestran distintos tipos de mensajes en la terminal:

| Método | Función |
|---|---|
| `titol(...)` | Muestra un título. |
| `nota(...)` | Muestra una nota o información complementaria. |
| `ok(...)` | Muestra un mensaje de operación correcta. |
| `error(...)` | Muestra un mensaje de error. |
| `avis(...)` | Muestra un aviso. |
| `pregunta(...)` | Muestra una pregunta al usuario. |
| `opcio(...)` | Muestra una opción de menú. |
| `dada(...)` | Muestra un dato o valor. |
| `capcalera(String color, String text)` | Muestra una cabecera con el color indicado y el texto recibido. |

### Ejemplo de cabecera

```java
capcalera(BLU, "GESTIÓN DE CLIENTES");
```

El método utiliza el color recibido para destacar el texto de la cabecera.

## Métodos para mostrar datos

### `mostrarTargetes(...)`

Muestra información en forma de tarjetas. Se utiliza para presentar datos resumidos de manera visual.

### `mostrarTaula(...)`

Muestra información organizada en filas y columnas.

Para calcular correctamente la anchura de las columnas, el método elimina primero los códigos ANSI del texto. Así evita que los códigos de color alteren el cálculo de la longitud visible.

La expresión regular utilizada es:

```java
files[f][c].replaceAll("\u001B\\[[;\\d]*m", "").length()
```

De esta forma, la anchura se calcula teniendo en cuenta los caracteres que ve el usuario y no los códigos de formato.
