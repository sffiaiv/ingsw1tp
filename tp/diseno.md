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

**Justificación:** [por qué se eligió este estilo para este proyecto]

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
    MEDICAMENTOS ||--o{ LOTES_INVENTARIO : "tiene"
    VENTAS ||--|{ DETALLE_VENTA : "contiene"
    LOTES_INVENTARIO ||--o{ DETALLE_VENTA : "descuenta"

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
| id | [tipo] | PK | [descripción] |
| [campo2] | [tipo] | [ej. NOT NULL] | [descripción] |
| [campo3] | [tipo] | [ej. FK → otra_tabla] | [descripción] |

*(Repetir para cada tabla principal.)*

**Nivel de normalización alcanzado:** [ej. 3FN — breve justificación]

---

## 4. Diagramas de secuencia de diseño

**[Nombre del flujo] — versión técnica:**

`[Insertar imagen: diagramas/secuencia-diseno-flujo1.png]`

[Detalle de clases, componentes y mensajes intercambiados.]

---

## 5. Diseño de interfaz de usuario

**[Nombre de la pantalla] — alta fidelidad:**

`[Insertar imagen o enlace a prototipo navegable: diagramas/ui-pantalla1.png]`

**Prototipo navegable (si aplica):** [enlace a Figma / similar]

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| [ej. MVC] | [módulo o capa] | [beneficio que aporta] |
| [ej. Repository] | [módulo o capa] | [beneficio que aporta] |

---

## 7. Diagrama de despliegue

`[Insertar imagen: diagramas/despliegue.png]`

[Descripción de la infraestructura: servidores, servicios, dispositivos cliente y cómo se conectan.]

---

## 8. Plan de pruebas

| Tipo de prueba | Alcance | Criterio de éxito |
|---|---|---|
| Pruebas unitarias | [ej. lógica de negocio en el backend] | [ej. cobertura mínima del 70%] |
| Pruebas de integración | [ej. API ↔ base de datos] | [ej. todos los endpoints responden lo esperado] |
| Pruebas de aceptación | [ej. flujos principales con el usuario real] | [ej. el usuario valida cada caso de uso principal] |

---

## 9. Stack tecnológico final

| Componente | Tecnología confirmada | Justificación final |
|---|---|---|
| Lenguaje de programación | [tecnología] | [justificación] |
| Framework | [tecnología] | [justificación] |
| Base de datos | [tecnología] | [justificación] |
| Otras herramientas | [ej. control de versiones, CI/CD, hosting] | [justificación] |

---

[← Anterior: Análisis](analisis.md)
