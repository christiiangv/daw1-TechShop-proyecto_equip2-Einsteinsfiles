
# 🖥️ TechShop · Gestió d'una botiga d'informàtica

![Java](https://img.shields.io/badge/Java-25-orange)
![Projecte](https://img.shields.io/badge/Projecte-Educatiu-blue)
![Estat](https://img.shields.io/badge/Estat-En%20desenvolupament-yellow)
![Documentació](https://img.shields.io/badge/Documentació-Markdown-green)

## 📌 Descripció del projecte

**TechShop** és una aplicació interactiva de consola per a gestionar una botiga d'informàtica i tecnologia, dissenyada per a alumnat de **1r de FP d'Informàtica** del IES Benigaslo format per Daniel,Christian,Ariel y Victor.

El projecte està desenvolupat amb **Java 25** i utilitza:

- Tipus de dades primitius.
- Cadenes de text (`String`).
- Vectors paral·lels.
- Classes implícites de Java.

L'objectiu és posar en pràctica els coneixements de programació mitjançant una aplicació funcional que permet administrar clients, productes, inventari i vendes.

---

## 🚀 Funcionalitats principals

| Funcionalitat | Descripció |
| :--- | :--- |
| 👥 **Gestió de clients** | Directori interactiu, cerca per qualsevol camp (ID, nom, correu o telèfon), fitxa amb historial de compres, alta, modificació i baixa lògica (`ACTIU` / `BAIXA`). |
| 📦 **Catàleg i estoc** | Llistat amb barra visual d'estoc i etiquetes (`EN ESTOC`, `BAIX`, `ESGOTAT`), cerca per ID/nom/categoria, alta, modificació, reposició i eliminació física. |
| 💳 **Vendes i facturació** | Targetes d'estadístiques (`Math.max`, `Math.min`, mitjana i total), historial, cerca, registre de venda amb descompte d'estoc i emissió de tiquet amb codi aleatori (`Random`). |
| 💾 **Persistència de dades** | Lectura automàtica en iniciar i guardat manual en `projecte/dades_botiga.txt` amb `Files.readString` i `Files.writeString`. |
| 🎨 **Interfície ANSI** | Taules Unicode (`╭─┬─╮`), targetes KPI i missatges amb colors aïllats exclusivament als mètodes d'interfície. |

---

## 🖥️ Vistes de l'aplicació

### Panell de control principal

Exemple visual orientatiu de l'eixida de l'aplicació:

```text
╭──────────────────────────────────────────────────────────────╮
│                    🖥️ TECHSHOP                               │
│              SISTEMA DE GESTIÓ DE LA BOTIGA                   │
╰──────────────────────────────────────────────────────────────╯

╭────────────────────── RESUM GENERAL ──────────────────────────╮
│                                                              │
│   👥 CLIENTS          📦 PRODUCTES          💳 VENDES          │
│      25                   48                  120             │
│                                                              │
╰──────────────────────────────────────────────────────────────╯

╭──────────────────── MENÚ PRINCIPAL ──────────────────────────╮
│                                                              │
│   [1] 👥 Gestió de clients                                   │
│   [2] 📦 Catàleg i estoc                                     │
│   [3] 💳 Vendes i facturació                                 │
│   [4] 💾 Guardar dades                                       │
│   [0] 🚪 Eixir de l'aplicació                                │
│                                                              │
╰──────────────────────────────────────────────────────────────╯

 Selecciona una opció:
```

**Nota:** Aquesta és una captura orientativa. Cal substituir-la per l'eixida real del programa executant-lo.

### Targetes de resum (KPI)

Les targetes KPI permeten consultar ràpidament les dades més importants de la botiga:

- Nombre de clients.
- Nombre de productes.
- Nombre de vendes.
- Estadístiques de facturació.

---

## ⚡ Execució ràpida

### Requisits
# 🖥️ TechShop · Gestió d'una botiga d'informàtica

![Java](https://img.shields.io/badge/Java-25-orange)
![Projecte](https://img.shields.io/badge/Projecte-Educatiu-blue)
![Estat](https://img.shields.io/badge/Estat-En%20desenvolupament-yellow)
![Documentació](https://img.shields.io/badge/Documentació-Markdown-green)

## 📌 Descripció del projecte

**TechShop** és una aplicació interactiva de consola per a gestionar una botiga d'informàtica i tecnologia, dissenyada per a alumnat de **1r de FP d'Informàtica**.

El projecte està desenvolupat amb **Java 25** i utilitza:

- Tipus de dades primitius.
- Cadenes de text (`String`).
- Vectors paral·lels.
- Classes implícites de Java.

L'objectiu és posar en pràctica els coneixements de programació mitjançant una aplicació funcional que permet administrar clients, productes, inventari i vendes.

---

## 🚀 Funcionalitats principals

| Funcionalitat | Descripció |
| :--- | :--- |
| 👥 **Gestió de clients** | Directori interactiu, cerca per qualsevol camp (ID, nom, correu o telèfon), fitxa amb historial de compres, alta, modificació i baixa lògica (`ACTIU` / `BAIXA`). |
| 📦 **Catàleg i estoc** | Llistat amb barra visual d'estoc i etiquetes (`EN ESTOC`, `BAIX`, `ESGOTAT`), cerca per ID/nom/categoria, alta, modificació, reposició i eliminació física. |
| 💳 **Vendes i facturació** | Targetes d'estadístiques (`Math.max`, `Math.min`, mitjana i total), historial, cerca, registre de venda amb descompte d'estoc i emissió de tiquet amb codi aleatori (`Random`). |
| 💾 **Persistència de dades** | Lectura automàtica en iniciar i guardat manual en `projecte/dades_botiga.txt` amb `Files.readString` i `Files.writeString`. |
| 🎨 **Interfície ANSI** | Taules Unicode (`╭─┬─╮`), targetes KPI i missatges amb colors aïllats exclusivament als mètodes d'interfície. |

---

## 🖥️ Vistes de l'aplicació

### Panell de control principal

Exemple visual orientatiu de l'eixida de l'aplicació:

```text
╭──────────────────────────────────────────────────────────────╮
│                    🖥️ TECHSHOP                               │
│              SISTEMA DE GESTIÓ DE LA BOTIGA                   │
╰──────────────────────────────────────────────────────────────╯

╭────────────────────── RESUM GENERAL ──────────────────────────╮
│                                                              │
│   👥 CLIENTS          📦 PRODUCTES          💳 VENDES          │
│      25                   48                  120             │
│                                                              │
╰──────────────────────────────────────────────────────────────╯

╭──────────────────── MENÚ PRINCIPAL ──────────────────────────╮
│                                                              │
│   [1] 👥 Gestió de clients                                   │
│   [2] 📦 Catàleg i estoc                                     │
│   [3] 💳 Vendes i facturació                                 │
│   [4] 💾 Guardar dades                                       │
│   [0] 🚪 Eixir de l'aplicació                                │
│                                                              │
╰──────────────────────────────────────────────────────────────╯

 Selecciona una opció:
```

**Nota:** Aquesta és una captura orientativa. Cal substituir-la per l'eixida real del programa executant-lo.

### Targetes de resum (KPI)

Les targetes KPI permeten consultar ràpidament les dades més importants de la botiga:

- Nombre de clients.
- Nombre de productes.
- Nombre de vendes.
- Estadístiques de facturació.

---

## ⚡ Execució ràpida

### Requisits

- **JDK 25 o superior**.
- Terminal UTF-8 amb suport ANSI.
- Accés a l'arrel del repositori.

### Ordre d'execució

Des de l'arrel del repositori, executa:

```bash
java projecte/Main.java
```

---

## 📚 Documentació del projecte

La documentació està organitzada per a quatre públics: usuaris, desenvolupadors, col·laboradors i responsables del desplegament.

Consulta l'índex complet en [`docs/README.md`](docs/README.md).

### Els sis elements documentals principals

| Document | Descripció |
| :--- | :--- |
| 📖 [Manual d'usuari](docs/user-guide.md) | Casos d'ús i explicació de les funcionalitats. |
| 🏛️ [Arquitectura](docs/architecture/overview.md) | Organització de `Main.java`, responsabilitats i tecnologies. |
| 🗄️ [Model de dades](docs/architecture/data-model.md) | Vectors paral·lels, relacions i format de les dades. |
| 📊 [Diagrames](docs/architecture/diagrams.md) | Arquitectura, casos d'ús, model de dades i fluxos. |
| 📚 [Referència de mètodes](docs/api/README.md) | Índex dels mètodes de `Main.java` agrupats per mòdul. |
| 🤝 [Contribució](../CONTRIBUTING.md) | Normes per a participar en el desenvolupament. |

### Altres documents

- [Instal·lació](docs/installation.md)
- [Desplegament i manteniment](docs/deployment.md)
- [Resolució de problemes](docs/troubleshooting.md)

---

## 👨‍💻 Objectiu educatiu

TechShop és un projecte pràctic que permet aplicar els coneixements adquirits durant el primer curs de Formació Professional d'Informàtica.

El desenvolupament de l'aplicació ajuda a comprendre com combinar diferents elements de Java per a crear un programa funcional, estructurat i fàcil d'utilitzar.

**TechShop · Aprendre programant.**


- **JDK 25 o superior**.
- Terminal UTF-8 amb suport ANSI.
- Accés a l'arrel del repositori.

### Ordre d'execució

Des de l'arrel del repositori, executa:

```bash
java projecte/Main.java
```

---

## 📚 Documentació del projecte

La documentació està organitzada per a quatre públics: usuaris, desenvolupadors, col·laboradors i responsables del desplegament.

Consulta l'índex complet en [`docs/README.md`](docs/README.md).

### Els sis elements documentals principals

| Document | Descripció |
| :--- | :--- |
| 📖 [Manual d'usuari](docs/user-guide.md) | Casos d'ús i explicació de les funcionalitats. |
| 🏛️ [Arquitectura](docs/architecture/overview.md) | Organització de `Main.java`, responsabilitats i tecnologies. |
| 🗄️ [Model de dades](docs/architecture/data-model.md) | Vectors paral·lels, relacions i format de les dades. |
| 📊 [Diagrames](docs/architecture/diagrams.md) | Arquitectura, casos d'ús, model de dades i fluxos. |
| 📚 [Referència de mètodes](docs/api/README.md) | Índex dels mètodes de `Main.java` agrupats per mòdul. |
| 🤝 [Contribució](../CONTRIBUTING.md) | Normes per a participar en el desenvolupament. |

### Altres documents

- [Instal·lació](docs/installation.md)
- [Desplegament i manteniment](docs/deployment.md)
- [Resolució de problemes](docs/troubleshooting.md)

---

## 👨‍💻 Objectiu educatiu

TechShop és un projecte pràctic que permet aplicar els coneixements adquirits durant el primer curs de Formació Professional d'Informàtica.

El desenvolupament de l'aplicació ajuda a comprendre com combinar diferents elements de Java per a crear un programa funcional, estructurat i fàcil d'utilitzar.

**TechShop · Aprendre programant.**
