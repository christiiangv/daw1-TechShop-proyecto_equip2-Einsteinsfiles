# Diagrames d'Arquitectura i Disseny — TechShop

Aquest document recull els diagrames tècnics i funcionals de l'aplicació **TechShop**, incloent l'arquitectura general del sistema, el diagrama de casos d'ús, el model de dades i la màquina d'estats de navegació entre pantalles.

## 1. Arquitectura General del Sistema

Estructura modular de l'aplicació en consola desenvolupada en Java, separant la capa de presentació, la lògica de negoci i la persistència de dades.

```mermaid
flowchart TB
    subgraph Presentacio["Capa de Presentació (Consola / UI)"]
        UI[Menús i Vistes de Terminal]
        IO[Lectura i Validació d'Entrada]
    end

    subgraph Logica["Capa de Lògica de Negoci"]
        GC[Gestió de Clients]
        GP[Gestió de Productes i Estoc]
        GV[Gestió de Vendes]
    end

    subgraph Dades["Capa de Dades i Persistència"]
        MEM[(Arrays Paral·lels en Memòria)]
        FILE[(Fitxers de Dades CSV/TXT)]
    end

    UI <--> IO
    IO <--> GC
    IO <--> GP
    IO <--> GV
    GC <--> MEM
    GP <--> MEM
    GV <--> MEM
    MEM <--> FILE
```

## 2. Casos d'ús

Representació de les interaccions de l'actor principal amb els diferents mòduls funcionals de l'aplicació (`CU-01` a `CU-15`).

```mermaid
flowchart LR
    Usuari(["👤 Usuari / Administrador"])

    subgraph Clients["1. Clients"]
        CU01["CU-01: Consultar directori de clients"]
        CU02["CU-02: Cercar client i veure fitxa"]
        CU03["CU-03: Donar d'alta nou client"]
        CU04["CU-04: Modificar dades de client"]
        CU05["CU-05: Donar de baixa client"]
    end

    subgraph Productes["2. Productes i estoc"]
        CU06["CU-06: Consultar catàleg i estoc"]
        CU07["CU-07: Cercar article i veure fitxa"]
        CU08["CU-08: Donar d'alta nou article"]
        CU09["CU-09: Modificar dades d'article"]
        CU10["CU-10: Reposar estoc o eliminar article"]
    end

    subgraph Vendes["3. Vendes"]
        CU11["CU-11: Consultar historial de vendes"]
        CU12["CU-12: Cercar venda i veure detall"]
        CU13["CU-13: Registrar nova venda"]
    end

    subgraph Sistema["4. Sistema"]
        CU14["CU-14: Guardar dades a fitxer"]
        CU15["CU-15: Carregar dades / Eixir"]
    end

    Usuari --> CU01
    Usuari --> CU02
    Usuari --> CU03
    Usuari --> CU04
    Usuari --> CU05

    Usuari --> CU06
    Usuari --> CU07
    Usuari --> CU08
    Usuari --> CU09
    Usuari --> CU10

    Usuari --> CU11
    Usuari --> CU12
    Usuari --> CU13

    Usuari --> CU14
    Usuari --> CU15
```

## 3. Model de Dades (Entitat-Relació)

Relació entre les entitats principals del domini comercial de TechShop i la seua correspondència amb els arrays paral·lels en memòria.

```text
+----------------------------------+         +------------------------------------+
|              CLIENT              |         |               VENDA                |
+----------------------------------+         +------------------------------------+
| PK int     clientIds (101..)     | 1    0..* | PK int    vendaIds (1001..)      |
|    String  clientNoms            |--------<| FK int    vendaClientIds           |
|    String  clientEmails          | realitza| FK int    vendaProducteIds         |
|    String  clientTelefons        |         |    int    vendaQuantitats          |
|    boolean clientActius          |         |    double vendaTotals              |
+----------------------------------+         |    String vendaDates (AAAA-MM-DD)  |
                                             +------------------------------------+
                                                               ^ 0..*
                                                               | inclou
                                                               | 1
                                             +------------------------------------+
                                             |              PRODUCTE              |
                                             +------------------------------------+
                                             | PK int    producteIds (1..)        |
                                             |    String producteNoms             |
                                             |    String producteCategories       |
                                             |    double productePreus            |
                                             |    int    producteEstoc            |
                                             +------------------------------------+
```

## 4. Navegació entre pantalles

Màquina d'estats que descriu el flux complet de navegació de l'usuari des de l'arrencada del programa fins a la sortida.

```mermaid
stateDiagram-v2
    [*] --> Inici
    Inici --> MenuPrincipal : inicialitzarDadesBase()\ncarregarDadesFitxer()\nmostrarCapcaleraPrincipal()

    MenuPrincipal --> ModulClients : [1] Clients
    MenuPrincipal --> ModulProductes : [2] Productes
    MenuPrincipal --> ModulVendes : [3] Vendes
    MenuPrincipal --> GuardarDades : [4] Guardar dades
    MenuPrincipal --> Fi : [5] Eixir

    GuardarDades --> MenuPrincipal : Dades desades [OK]

    state ModulClients {
        [*] --> LlistaClients
        LlistaClients --> FitxaClient : Coincidència trobada
        LlistaClients --> AltaClient : Sense coincidència [S]
        AltaClient --> LlistaClients : Client creat / Cancel·lat
        FitxaClient --> FitxaClient : [M] Modificar / [E] Baixa
        FitxaClient --> LlistaClients : [0] Tornar
    }
    ModulClients --> MenuPrincipal : [0] Tornar al menú

    state ModulProductes {
        [*] --> CatalegProductes
        CatalegProductes --> FitxaProducte : Coincidència trobada
        CatalegProductes --> AltaProducte : Sense coincidència [S]
        AltaProducte --> CatalegProductes : Article creat / Cancel·lat
        FitxaProducte --> FitxaProducte : [M] Modificar / [R] Reposar / [E] Eliminar
        FitxaProducte --> CatalegProductes : [0] Tornar
    }
    ModulProductes --> MenuPrincipal : [0] Tornar al menú

    state ModulVendes {
        [*] --> HistorialVendes
        HistorialVendes --> CercaVendes : Cercar per ID / Client
        HistorialVendes --> RegistrarVenda : [N] Nova venda
        CercaVendes --> HistorialVendes : [0] Tornar
        RegistrarVenda --> HistorialVendes : Venda confirmada / Cancel·lada
    }
    ModulVendes --> MenuPrincipal : [0] Tornar al menú

    Fi --> [*]
```