# Proyecto-Data-Analytics-Ventas-Tech-DB
# 📊 Proyecto Integral de Data Analytics — Ventas_Tech_DB 

**Autor:** Federico Romero  
**Herramientas:** SQL Server 2025 (SSMS) • GitHub 

---

## 🗂️ Estructura del Repositorio

* **`Modulo_3_SQL/ventas_tech_db.sql`**: Script DDL y DML completo para la creación de la base de datos relacional `Ventas_Tech_DB`, definición de claves primarias/foráneas, carga inicial de 25 registros y consultas de validación.

---

## 🏗️ Modelo de Datos (`Ventas_Tech_DB`)

El esquema está normalizado en Tercera Forma Normal (3NF) con una arquitectura de 3 tablas de dimensión y 1 tabla de hechos:

* **`categorias`** (Dimensión): Clasificación de líneas de producto (`id_categoria` PK, `nombre_categoria`, `descripcion`).
* **`clientes`** (Dimensión): Maestro de clientes (`id_cliente` PK, `nombre`, `email` UNIQUE, `ciudad`, `fecha_registro`).
* **`productos`** (Dimensión): Catálogo comercial (`id_producto` PK, `nombre_producto`, `id_categoria` FK, `precio`, `stock`, `activo`).
* **`ventas`** (Hechos): Registro transaccional (`id_venta` PK, `id_cliente` FK, `id_producto` FK, `cantidad`, `precio_unitario`, `fecha_venta`).

### Cardinalidades
* `categorias` (1) --> (N) `productos`
* `clientes` (1)  --> (N) `ventas`
* `productos` (1)  --> (N) `ventas`

---

## 🚀 Cómo ejecutar el script

1. Abrir **SQL Server Management Studio (SSMS)** y conectarse a la instancia local (`.\SQLEXPRESS`).
2. Ejecutar `CREATE DATABASE Ventas_Tech_DB;`.
3. Abrir y ejecutar el archivo `Modulo_3_SQL/ventas_tech_db.sql` (`F5`). El script incluye sentencias `DROP TABLE IF EXISTS` en orden inverso de dependencias, por lo que es 100% repetible.
