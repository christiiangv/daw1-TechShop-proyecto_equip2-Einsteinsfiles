# Manual d'Usuari — TechShop ERP

Benvingut al manual d'usuari de **TechShop**, l'aplicació de gestió comercial en consola. Aquest document detalla el funcionament del panell de control principal i els casos d'ús corresponents als mòduls de **Clients** (`CU-01` a `CU-05`) i **Productes i Estoc** (`CU-06` a `CU-10`).

---

## 1. Panell de Control Principal

En iniciar l'aplicació mitjançant la comanda `java projecte/Main.java`, el sistema carrega les dades inicials (o des del fitxer de persistència si existeix) i mostra el menú principal amb un resum de l'estat del negoci i les opcions disponibles:

```text
========================================================================
                       TECHSHOP - GESTIÓ COMERCIAL
========================================================================
  Clients actius: 4  |  Articles en catàleg: 5  |  Vendes: 3
------------------------------------------------------------------------
  [1] Gestió de Clients
  [2] Gestió de Productes i Estoc
  [3] Gestió de Vendes
  [4] Guardar dades
  [5] Eixir
========================================================================
Selecciona una opció: 
```

---

## 2. Catàleg de Casos d'Ús (Clients i Productes)

A continuació es resumeixen les operacions disponibles en aquesta etapa del projecte:

| Codi | Mòdul | Cas d'Ús | Acció / Entrada d'Usuari | Descripció |
| :--- | :--- | :--- | :--- | :--- |
| **CU-01** | Clients | Consultar directori de clients | Opció `[1]` al menú principal | Llista tots els clients registrats amb el seu ID, nom, correu, telèfon i estat (`ACTIU` / `BAIXA`). |
| **CU-02** | Clients | Cercar client i consultar fitxa | Introduir ID (`101`, `#101`), nom, correu o telèfon | Mostra el detall complet del client seleccionat i el seu historial de compres realitzades. |
| **CU-03** | Clients | Donar d'alta un nou client | Cercar text no existent i confirmar amb `S` | Inicia el formulari de creació de client quan no hi ha cap coincidència exacta. |
| **CU-04** | Clients | Modificar dades d'un client | Opció `M` dins la fitxa del client | Permet editar nom, correu o telèfon. Prémer `INTRO` manté el valor actual sense canvis. |
| **CU-05** | Clients | Donar de baixa un client | Opció `E` dins la fitxa del client | Canvia l'estat del client a `BAIXA` de manera lògica per conservar la integritat del seu historial de vendes. |
| **CU-06** | Productes | Consultar catàleg i nivell d'estoc | Opció `[2]` al menú principal | Mostra el llistat d'articles amb preu, categoria, unitats disponibles i barra visual d'estoc. |
| **CU-07** | Productes | Cercar article i consultar fitxa | Introduir ID (`1`, `01`, `#1`), nom o categoria | Visualitza la fitxa detallada del producte juntament amb el registre de vendes associades. |
| **CU-08** | Productes | Donar d'alta un nou article | Cercar text no existent i confirmar amb `S` | Permet registrar un nou producte al catàleg si el terme cercat no coincideix exactament. |
| **CU-09** | Productes | Modificar dades d'un article | Opció `M` dins la fitxa de l'article | Edita els camps del producte (nom, categoria, preu, estoc mínim), conservant valors amb `INTRO`. |
| **CU-10** | Productes | Reposar estoc o eliminar article | Opció `R` (reposar) o `E` (eliminar) | `R` suma noves unitats a l'estoc actual; `E` dona de baixa o elimina l'article del catàleg. |

*(Nota: Els casos d'ús `CU-11` a `CU-15` corresponents als mòduls de Vendes i Persistència s'incorporaran en etapes posteriors).*

---

## 3. Guia Pas a Pas: Mòdul de Clients (`CU-01` a `CU-05`)

### 3.1. Consultar directori i cercar un client (`CU-01` i `CU-02`)
En prémer `1` al menú principal, es desplega la taula del directori de clients i s'habilita el cercador interactiu a la part inferior:

```text
------------------------------------------------------------------------
  DIRECTORI DE CLIENTS
------------------------------------------------------------------------
  ID     NOM COMPLET              CORREU                   TELÈFON     ESTAT
------------------------------------------------------------------------
  #101   Anna Martínez            anna.m@email.com         611223344   ACTIU
  #102   Marc Soler               marc.soler@email.com     622334455   ACTIU
  #103   Laura Vidal              lvidal@email.com         633445566   ACTIU
  #104   Joan Pons                jpons@email.com          644556677   BAIXA
------------------------------------------------------------------------
Cerca client (ID, #ID, nom, correu, telèfon) o [0] Tornar: #101
```

### 3.2. Fitxa de client, modificació i baixa (`CU-02`, `CU-04` i `CU-05`)
En introduir `#101` (o `101`, `Anna`, etc.), s'accedeix a la fitxa individual del client on es detallen les seues dades, el total acumulat i l'historial de compres, oferint les accions `M` (Modificar) i `E` (Donar de baixa):

```text
========================================================================
  FITXA DE CLIENT: #101 - Anna Martínez
========================================================================
  Estat:       ACTIU
  Correu:      anna.m@email.com
  Telèfon:     611223344
  Total gastat: 1.245,00 €
------------------------------------------------------------------------
  HISTORIAL DE COMPRES:
   - Venda #1001 | Data: 2026-11-15 | Import: 1.200,00 €
   - Venda #1004 | Data: 2026-12-01 | Import:    45,00 €
------------------------------------------------------------------------
Opcions: [M] Modificar dades  |  [E] Donar de baixa  |  [0] Tornar: M
```

* **Modificació (`M`):** El sistema demana cada camp mostrant el valor actual entre claudàtors. Si l'usuari prem `INTRO` sense escriure res, es conserva el valor anterior.
* **Baixa lògica (`E`):** Demana confirmació (`S/N`). En confirmar, el client passa a estat `BAIXA` sense perdre les factures o vendes històriques vinculades.

### 3.3. Alta d'un nou client (`CU-03`)
Si en el cercador del directori introduïm un nom o identificador que no existeix (per exemple, `Pere Costa`), el sistema ofereix donar-lo d'alta directament:

```text
Cerca client (ID, #ID, nom, correu, telèfon) o [0] Tornar: Pere Costa
No s'ha trobat cap coincidència exacta per a "Pere Costa".
Vols donar d'alta un nou client amb aquest nom? (S/N): S

--- ALTA DE NOU CLIENT ---
Nom complet [Pere Costa]: 
Correu electrònic: pere.costa@email.com
Telèfon de contacte: 655667788
[OK] Client #105 registrat correctament.
```

---

## 4. Guia Pas a Pas: Mòdul de Productes i Estoc (`CU-06` a `CU-10`)

### 4.1. Consultar catàleg i nivell d'estoc (`CU-06`)
En seleccionar l'opció `2` des del menú principal, es mostra el catàleg complet d'articles amb indicadors visuals del nivell d'estoc disponible:

```text
----------------------------------------------------------------------------------
  CATÀLEG DE PRODUCTES I CONTROL D'ESTOC
----------------------------------------------------------------------------------
  ID    ARTICLE                  CATEGORIA      PREU        ESTOC   NIVELL
----------------------------------------------------------------------------------
  #01   Portàtil Pro 15"         Portàtils      1.200,00 €    12    [||||||||  ] OK
  #02   Ratolí Sense Fils        Perifèrics        25,00 €     3    [||        ] BAIX
  #03   Monitor 27" 4K           Monitors         350,00 €     8    [||||||    ] OK
  #04   Teclat Mecànic RGB       Perifèrics        85,00 €     0    [          ] SENSE ESTOC
  #05   Auriculars USB-C         Àudio             45,00 €    15    [||||||||||] OK
----------------------------------------------------------------------------------
Cerca article (ID, 01, #1, nom, categoria) o [0] Tornar: #02
```

### 4.2. Fitxa de producte, modificació, reposició i eliminació (`CU-07`, `CU-09` i `CU-10`)
En cercar un article (per exemple `#02`, `02`, `2` o `Ratolí`), s'obre la seua fitxa amb el resum d'unitats venudes i el menú d'accions:

```text
========================================================================
  FITXA D'ARTICLE: #02 - Ratolí Sense Fils
========================================================================
  Categoria:     Perifèrics
  Preu unitari:  25,00 €
  Estoc actual:  3 unitats (Alerta: Estoc baix)
  Unitats venudes: 14 unitats
------------------------------------------------------------------------
  ÚLTIMES VENDES D'AQUEST ARTICLE:
   - Venda #1002 | Client: #102 (Marc Soler) | Quantitat: 2 ud.
------------------------------------------------------------------------
Opcions: [M] Modificar  |  [R] Reposar estoc  |  [E] Eliminar  |  [0] Tornar: R
```

* **Reposar estoc (`R`):** Permet introduir la quantitat d'unitats rebudes del proveïdor (ex. `+10`) i actualitza automàticament l'estoc a `13 unitats`.
* **Modificar dades (`M`):** Permet actualitzar el nom, la categoria o el preu de venda, mantenint els camps actuals amb `INTRO`.
* **Eliminar article (`E`):** Retira el producte del catàleg actiu prèvia confirmació de l'usuari (`S/N`).

### 4.3. Alta d'un nou article (`CU-08`)
Quan es cerca un article inexistent al catàleg, l'aplicació permet crear-lo al moment:

```text
Cerca article (ID, 01, #1, nom, categoria) o [0] Tornar: Webcam HD
No s'ha trobat cap coincidència exacta per a "Webcam HD".
Vols donar d'alta un nou article al catàleg? (S/N): S

--- ALTA DE NOU ARTICLE ---
Nom de l'article [Webcam HD]: 
Categoria: Perifèrics
Preu unitari (€): 59.90
Estoc inicial: 10
[OK] Article #06 afegit correctament al catàleg.
```