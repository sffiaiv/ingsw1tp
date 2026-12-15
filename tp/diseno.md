---
title: "Diseño"
layout: default
---

[← Volver al inicio](index.md)

# Entrega 3 · Diseño

> *Cómo se construirá el sistema: arquitectura y detalle técnico.*

---

## 1. Arquitectura del sistema

**Estilo arquitectónico elegido:** Arquitectura Cliente-Servidor con separación en capas lógicas en el servidor (Presentación / API REST / Lógica de Negocio / Acceso a Datos).

**Diagrama de arquitectura:**

```mermaid
graph LR
    subgraph Cliente [Capa de Presentación]
        UI[Aplicación Web React]
    end

    subgraph Servidor [Servidor Node.js + Express]
        API[Rutas / Controladores API REST]
        SVC[Capa de Servicios / Reglas de Negocio]
        DAL[Capa de Acceso a Datos / Repositorios]
    end

    subgraph Persistencia [Capa de Datos]
        DB[(PostgreSQL)]
    end

    UI <-->|JSON sobre HTTP/REST| API
    API --> SVC
    SVC --> DAL
    DAL <-->|SQL / Transacciones| DB
```

**Justificación:** 

---
El estilo cliente-servidor permite desacoplar la interfaz de mostrador (React) de la lógica de negocio y el acceso a la base de datos (Node.js + Express y PostgreSQL). Para una mini farmacia con un puesto principal en el mostrador (y posible consulta desde otro equipo o navegador), centralizar las reglas de validación, el cálculo de totales/vuelto y las transacciones de inventario en el servidor evita inconsistencias de datos y facilita el mantenimiento del código.

## 2. Diagrama de clases de diseño

```mermaid
classDiagram
    class VentaController {
        +buscarMedicamentos(req, res)
        +crearVenta(req, res)
        +obtenerCierreCaja(req, res)
    }

    class VentaService {
        +registrarVenta(datosVenta)
        +calcularTotales(items, montoRecibido)
        +validarDisponibilidad(loteId, cantidad)
    }

    class InventarioService {
        +listarMedicamentos()
        +crearOModificarMedicamento(datos)
        +descontarStock(loteId, cantidad)
        +obtenerAlertas()
    }

    class RepositorioBD {
        +ejecutarTransaccion(callback)
        +consultarLotesDisponibles(termino)
        +guardarVenta(venta, detalles)
    }

    VentaController --> VentaService : delega
    VentaService --> InventarioService : valida y descuenta
    VentaService --> RepositorioBD : persiste
    InventarioService --> RepositorioBD : consulta y actualiza

```
## Las clases principales se organizan por responsabilidad:

* **`VentaController`:** Recibe las peticiones HTTP desde el front-end (búsqueda de productos, registro de ventas y cierre de caja) y delega el procesamiento a la capa de servicio.
* **`VentaService`:** Aplica las reglas de negocio de las ventas, como calcular totales y vueltos, validar disponibilidad y coordinar el registro atómico de la venta.
* **`InventarioService`:** Gestiona el catálogo y los lotes, verifica fechas de vencimiento y stock, descuenta cantidades vendidas y genera alertas.
* **`RepositorioBD`:** Centraliza las consultas SQL y las transacciones en PostgreSQL, desacoplando la lógica de negocio del acceso directo a la base de datos.

**Patrones de diseño aplicados:** Se aplican **Controller / Service Layer** para separar la interfaz/rutas de las reglas del negocio, y **Repository** para aislar las consultas y transacciones de base de datos.

---

## 3. Diseño de base de datos

**Modelo entidad-relación / diagrama físico:**
```mermaid
erDiagram
    USUARIOS ||--o{ VENTAS : "registra"
    MEDICAMENTOS ||--o{ LOTES_INVENTARIO : "tiene"
    VENTAS ||--|{ DETALLE_VENTA : "contiene"
    LOTES_INVENTARIO ||--o{ DETALLE_VENTA : "descuenta"

    USUARIOS {
        int id_usuario PK
        varchar nombre
        varchar usuario
        varchar rol
        boolean activo
    }

    MEDICAMENTOS {
        int id_medicamento PK
        varchar nombre_comercial
        varchar principio_activo
        varchar forma_farmaceutica
        decimal precio_venta
        boolean activo
    }

    LOTES_INVENTARIO {
        int id_lote PK
        int id_medicamento FK
        varchar numero_lote
        int stock_actual
        int stock_minimo
        date fecha_vencimiento
    }

    VENTAS {
        int id_venta PK
        int id_usuario FK
        timestamp fecha_hora
        decimal total_pagado
        decimal monto_recibido
        decimal vuelto
    }

    DETALLE_VENTA {
        int id_detalle PK
        int id_venta FK
        int id_lote FK
        int cantidad
        decimal precio_unitario
    }
    
```
**Diccionario de datos (tablas principales):**

### Tabla: medicamentos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id_medicamento | SERIAL / INT | PK | Identificador único del medicamento |
| nombre_comercial | VARCHAR(120) | NOT NULL | Nombre comercial del producto |
| principio_activo | VARCHAR(120) | NOT NULL | Componente principal o principio activo del medicamento |
| forma_farmaceutica | VARCHAR(60) | NOT NULL | Presentación o forma farmacéutica (comprimido, jarabe, etc.) |
| precio_venta | NUMERIC(12,2) | NOT NULL, CHECK (precio_venta > 0) | Precio unitario de venta |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica si el producto se encuentra activo en el catálogo |

### Tabla: lotes_inventario

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id_lote | SERIAL / INT | PK | Identificador único del lote |
| id_medicamento | INT | FK → medicamentos(id_medicamento), NOT NULL | Medicamento al que pertenece el lote |
| numero_lote | VARCHAR(60) | NOT NULL | Código de lote asignado al producto |
| stock_actual | INT | NOT NULL, CHECK (stock_actual >= 0) | Cantidad actual disponible en el lote |
| stock_minimo | INT | NOT NULL, CHECK (stock_minimo >= 0) | Cantidad mínima que dispara la alerta de reposición |
| fecha_vencimiento | DATE | NOT NULL | Fecha de caducidad del lote |

### Tabla: ventas

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id_venta | SERIAL / INT | PK | Identificador único de la venta |
| fecha_hora | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Fecha y hora en que se registra la venta |
| total_pagado | NUMERIC(12,2) | NOT NULL, CHECK (total_pagado >= 0) | Monto total de la venta |
| monto_recibido | NUMERIC(12,2) | NOT NULL, CHECK (monto_recibido >= 0) | Efectivo entregado por el cliente |
| vuelto | NUMERIC(12,2) | NOT NULL, CHECK (vuelto >= 0) | Vuelto calculado para entregar al cliente |
| id_usuario | INT | FK → usuarios(id_usuario), NOT NULL | Usuario que registró la venta |

### Tabla: detalle_venta

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id_detalle | SERIAL / INT | PK | Identificador único del ítem de venta |
| id_venta | INT | FK → ventas(id_venta), NOT NULL | Venta a la que pertenece el detalle |
| id_lote | INT | FK → lotes_inventario(id_lote), NOT NULL | Lote del cual se descuentan las unidades vendidas |
| cantidad | INT | NOT NULL, CHECK (cantidad > 0) | Cantidad de unidades vendidas en este ítem |
| precio_unitario | NUMERIC(12,2) | NOT NULL, CHECK (precio_unitario >= 0) | Precio unitario aplicado en la venta |

### Tabla: usuarios

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id_usuario | SERIAL / INT | PK | Identificador único del usuario del sistema |
| nombre | VARCHAR(100) | NOT NULL | Nombre de la persona que opera el sistema |
| usuario | VARCHAR(50) | NOT NULL, UNIQUE | Nombre de usuario para iniciar sesión |
| rol | VARCHAR(30) | NOT NULL | Rol asignado (ej. administrador o encargado_mostrador) |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Indica si el usuario puede acceder al sistema |

**Nivel de normalización alcanzado:** 
**3FN (Tercera Forma Normal):** Cada tabla representa una única entidad o relación bien definida, los atributos dependen únicamente de la clave primaria (sin dependencias parciales en claves compuestas) y no existen dependencias transitivas entre atributos no clave (por ejemplo, los datos base del medicamento están separados de cada lote y de cada transacción de venta).

---

## 4. Diagramas de secuencia de diseño

**Confirmación de venta y descuento de stock — versión técnica:**
```mermaid
sequenceDiagram
    autonumber
    actor Op as Encargado (UI React)
    participant API as VentaController (Express)
    participant Svc as VentaService
    participant Inv as InventarioService
    participant DB as PostgreSQL

    Op->>API: POST /api/ventas (items, monto_recibido)
    API->>Svc: registrarVenta(payload)
    Svc->>DB: BEGIN TRANSACTION
    loop Cada ítem del carrito
        Svc->>Inv: validarDisponibilidad(id_lote, cantidad)
        Inv->>DB: SELECT stock_actual, fecha_vencimiento FROM lotes_inventario
        DB-->>Inv: datos del lote
        Inv-->>Svc: válido / error si vencido o sin stock
        Svc->>Inv: descontarStock(id_lote, cantidad)
        Inv->>DB: UPDATE lotes_inventario SET stock_actual = stock_actual - cantidad
    end
    Svc->>DB: INSERT INTO ventas (...) RETURNING id_venta
    Svc->>DB: INSERT INTO detalle_venta (...)
    Svc->>DB: COMMIT
    DB-->>Svc: confirmación de commit
    Svc-->>API: venta registrada + vuelto calculado
    API-->>Op: HTTP 201 Created (JSON con resumen y vuelto)
```
En este flujo técnico, VentaController recibe el payload JSON desde React y delega a VentaService. VentaService abre una transacción en PostgreSQL, coordina con InventarioService la verificación de fecha de vencimiento y stock de cada lote antes de descontarlo, inserta la cabecera en ventas y los renglones en detalle_venta, y confirma (COMMIT) todo de forma atómica. Si algún lote no tiene stock o está vencido, se revierte (ROLLBACK) para no dejar datos a medias.
[Detalle de clases, componentes y mensajes intercambiados.]

---

## 5. Diseño de interfaz de usuario

**Punto de Venta (Mostrador) — alta fidelidad:**

![Punto de venta - mostrador](puntodeventa.png)

**Alertas de Vencimiento y Stock Mínimo — alta fidelidad:**
![Alertas y stock minimo](stockminimo.png)

**Prototipo navegable (si aplica):** [Abrir prototipo]([https://github.com/sffiaiv/ingsw1tp/blob/main/tp/Punto%20de%20venta%20farmacia%20-%20Punto%20de%20venta.html])

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| **Service Layer (Capa de Servicio)** | Back-end (`VentaService`, `InventarioService`) | Centraliza las reglas de negocio (cálculo de vuelto, bloqueo de lotes vencidos, alertas) evitando duplicar lógica en las rutas o en el front-end. |
| **Repository / Data Access** | Capa de acceso a datos hacia PostgreSQL | Aísla las consultas SQL y transacciones de la lógica del dominio, facilitando cambios o pruebas sin reescribir reglas de negocio. |
| **Component-Based UI (Componentes)** | Front-end en React (buscador, carrito, modal de cobro, tabla de alertas) | Permite reutilizar elementos visuales claros y con botones grandes, manteniendo la interfaz ágil y consistente. |

---

## 7. Diagrama de despliegue
```mermaid
graph TB
    subgraph Mostrador [Puesto de Trabajo - Farmacia]
        PC[PC / Notebook del Mostrador<br/>Navegador Web]
    end

    subgraph EntornoApp [Servidor Local o VPS del Proyecto]
        WEB[Servidor Web / Archivos Estáticos React]
        NODE[Servicio Node.js + Express<br/>Puerto API]
        PG[(Servicio PostgreSQL)]
    end

    PC -->|HTTPS / HTTP| WEB
    PC -->|Peticiones REST JSON| NODE
    NODE -->|Conexión local / TCP| PG
```

La infraestructura contempla un equipo cliente en el mostrador (PC o notebook con navegador web) conectado a un servidor (local en la farmacia o un servidor/VPS de pruebas) donde se alojan el front-end compilado de React, el servicio de API en Node.js + Express y la base de datos PostgreSQL. El código fuente, la documentación y el despliegue se gestionan mediante Git y el repositorio del equipo.

---

## 8. Plan de pruebas

| Tipo de prueba | Alcance | Criterio de éxito |
|---|---|---|
| Pruebas unitarias | Funciones de cálculo de totales y vuelto, validación de stock y detección de lotes vencidos en los servicios del back-end | Todos los casos de prueba pasan, incluyendo casos límite (stock exacto, monto insuficiente, lote vencido hoy). |
| Pruebas de integración | Endpoints de la API REST (`GET /medicamentos`, `POST /ventas`, `GET /alertas`, cierre de caja) conectados a PostgreSQL | Las peticiones devuelven los códigos y datos esperados y las transacciones actualizan o revierten el stock correctamente. |
| Pruebas de aceptación | Flujos completos de venta en mostrador, carga/edición de inventario y consulta de alertas con la señora Doris | La propietaria y el equipo validan que los flujos son claros, rápidos y cubren las necesidades acordadas. |

---

## 9. Stack tecnológico final

| Componente | Tecnología confirmada | Justificación final |
|---|---|---|
| Lenguaje de programación | JavaScript | Permite compartir lenguaje y estructuras de datos entre front-end y back-end, agilizando el desarrollo del equipo. |
| Framework | React (Front-end) + Node.js con Express (Back-end) | React ofrece una interfaz dinámica y rápida para el mostrador; Node.js + Express permite levantar una API REST ligera y directa. |
| Base de datos | PostgreSQL | Motor relacional gratuito y confiable que soporta transacciones ACID, restricciones de integridad y consultas rápidas para inventario y ventas. |
| Otras herramientas | Git / GitHub (y GitHub Pages para documentación) | Facilita el trabajo colaborativo del grupo, el control de versiones y la publicación ordenada de las entregas del proyecto. |

---

[← Anterior: Análisis](analisis.md)
