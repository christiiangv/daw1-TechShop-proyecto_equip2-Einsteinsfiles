# 📦 Referència d'API · Mòdul de Productes i Estoc

Documentació tècnica de les estructures de dades i mètodes de consulta, cerca i visualització del catàleg d'articles en `Main.java`.

---

## 1. Estructures de Dades (Vectors Paral·lels)

El catàleg emmagatzema un màxim de `maxProductes = 50` articles distribuïts en vectors paral·lels relacionats pel mateix índex `i` (`0 <= i < producteCount`):

| Variable | Tipus | Descripció |
| :--- | :--- | :--- |
| `producteIds` | `int[]` | Identificador únic de l'article (`1`, `2`, `3`...). Es formata a 2 dígits (`01`, `02`) en les taules. |
| `producteNoms` | `String[]` | Nom comercial del producte (mínim 2 caràcters). |
| `producteCategories` | `String[]` | Categoria a la qual pertany (`Ordinadors`, `Accessoris`, `Monitors`, `Audio`...). |
| `productePreus` | `double[]` | Preu unitari en euros (`> 0`). |
| `producteEstoc` | `int[]` | Quantitat d'unitats disponibles en magatzem (`>= 0`). |
| `producteCount` | `int` | Comptador actual d'articles registrats al catàleg. |

---

## 2. Mètodes de Consulta i Visualització

### `void menuProductes()`
* **Propòsit:** Bucle interactiu principal del mòdul de productes. Mostra la capçalera, el catàleg complet i permet cercar articles.
* **Funcionament:**
  * Si l'usuari prem `INTRO` sense escriure res, torna al menú principal.
  * Cerca coincidència exacta (ignorant majúscules/minúscules) per nom (`producteNoms[i]`) o per identificador en formats `1`, `01` o `#1`.
  * Si troba coincidència exacta, obri `gestionarProducte(idx)`. Si no, filtra coincidències parcials i ofereix donar d'alta l'article (`donarAltaProducte`).

### `void llistarProductes(String filtre)`
* **Propòsit:** Mostra en una taula Unicode tots els articles que continguen el text `filtre` dins del seu ID, nom o categoria (`""` mostra tots els productes).
* **Indicadors visuals d'estoc:**
  * **Barra de progrés:** 10 blocs (`[████░░░░░░]`) calculats amb `Math.min(10, estoc / 3)` (30 unitats o més omplin la barra completa).
  * **Etiqueta (*badge*) i color:**

| Nivell d'estoc (`estoc`) | Color de la barra | Etiqueta (*Badge*) | Significat |
| :--- | :--- | :--- | :--- |
| `estoc > 10` | Verd (`GRN`) | `EN ESTOC` | Disponibilitat normal en magatzem |
| `1 <= estoc <= 10` | Groc (`YLW`) | `BAIX` | Estoc reduït, recomanable reposar |
| `estoc == 0` | Roig (`RED`) | `ESGOTAT` | Sense unitats disponibles |

### `void gestionarProducte(int idx)`
* **Propòsit:** Mostra la fitxa completa de l'article situat a la posició `idx`, el seu historial de vendes (`llistarVendes(-1, producteIds[idx], "")`) i el submenú d'accions.
* **Accions disponibles:**
  * `[M]` Crida a `modificarProducte(idx)` per editar les dades de l'article.
  * `[R]` Crida a `reposarEstoc(idx)` per incrementar les unitats disponibles.
  * `[E]` Crida a `eliminarProducte(idx)` per donar de baixa l'article del catàleg.
  * `INTRO` Torna al llistat general de productes.