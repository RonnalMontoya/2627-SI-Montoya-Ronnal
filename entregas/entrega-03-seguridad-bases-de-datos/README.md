# Entrega 03 — Seguridad en Bases de Datos

> **Estado:** Pendiente — Estructura creada. Sin contenido técnico aún (depende de la definición de empresa y de los avances de las Entregas 01 y 02).  
> **Tipo:** Entrega parcial incremental (Bloque 3 de 4).  
> **Referencia base:** [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

## Secciones de la Guía que Cubre

Esta entrega abarca la **Actividad 5** de la guía:

### Actividad 5 — Seguridad en bases de datos
- **5.1** Definición de una base de datos relacionada con el escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificación de activos, amenazas y riesgos asociados (información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas).
- **5.3** Diseño de un esquema básico de control de acceso (administradores, operativos, consulta, roles/privilegios, principio de mínimo privilegio y restricción de permisos innecesarios).
- **5.4** Implementación o descripción de controles básicos (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente): creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5** Análisis preventivo de **inyección SQL**: explicación conceptual y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6** Propuesta de controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes (desarrollo y producción).

## Organización de esta Entrega

| Carpeta | Propósito |
| --- | --- |
| `documento/` | Informe de avance incremental en formato UEA (consolida Entregas 01–02 e incorpora la Fase 5 y referencias APA 7 actualizadas). |
| `presentacion/` | Diapositivas de apoyo para exponer la seguridad en bases de datos. |
| `guion-video/` | Guion cronometrado para la grabación del video de este bloque. |
| `evidencias/` | Esquemas/diagramas de BD, matriz de roles y privilegios, scripts SQL de control/respaldo y capturas de pruebas en entorno controlado. |

## Enfoque Incremental

Se construye sobre el contexto organizacional y los riesgos de la [Entrega 01](../entrega-01-fundamentos-y-riesgos/README.md) y la arquitectura de aplicación de la [Entrega 02](../entrega-02-seguridad-web/README.md), sumando la protección de datos y del motor de base de datos.
