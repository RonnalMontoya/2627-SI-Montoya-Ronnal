# Entrega 01 — Fundamentos y Riesgos

> **Estado:** Completada (documental) — Secciones 1, 2 y 3 redactadas para el **Hospital General Dr. Enrique Ortega Moreira de Durán** (datos públicos citados y datos internos ficticios) con etiquetas de trazabilidad (🟢 / 🟣 / 🟢🟣 / ⚪). Sin escaneos ni pruebas activas.  
> **Tipo:** Entrega parcial incremental (Bloque 1 de 4).  
> **Referencia base:** [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

## Video de la exposición

▶ [Ver el video del Avance 01](https://ueaeduec-my.sharepoint.com/:v:/r/personal/re_montoyaz_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fre%5Fmontoyaz%5Fuea%5Fedu%5Fec%2FDocuments%2FGrabaciones%2FReuni%C3%B3n%20con%20MONTOYA%20ZAMORA%20RONNAL%20EULOGIO%2D20261223%5F145507%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&share=cQpx8BxkB4AwT5arcuK83xYiEgUDePOOV9KvG7pznA0dTNudyg) *(SharePoint institucional de la UEA)*

## Secciones de la Guía que Cubre

Esta entrega abarca las **Actividades 1, 2 y 3** de la guía:

### Actividad 1 — Caracterización del entorno organizacional y activos de información
- **1.1** Selección del entorno organizacional (real o ficticio).
- **1.2** Contexto general: nombre, actividad principal, N° aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información, conectividad interna/externa y necesidades de protección.
- **1.3** Identificación de activos de información: equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4** Clasificación de activos según importancia (confidencialidad, integridad y disponibilidad).
- **1.5** Diagrama general del entorno tecnológico (usuarios, áreas, LAN, Wi-Fi, servidores, BD, app web, internet y elementos de seguridad existentes o propuestos).

### Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1** Conceptos básicos aplicados al escenario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2** Relación con modelos y estándares: ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST, buenas prácticas de gestión de riesgos y políticas internas.
- **2.3** Medidas de seguridad física y lógica aplicables (acceso físico, protección de equipos, respaldos, antivirus/EDR, actualizaciones, contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado).
- **2.4** Tabla relacional: activo, amenaza, vulnerabilidad, impacto y control de seguridad recomendado.

### Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades
- **3.1** Identificación de amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web, ataques a BD, interceptación inalámbrica).
- **3.2** Caracterización de perfiles de posibles atacantes (usuario interno negligente/malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal, actor oportunista).
- **3.3** Matriz básica de riesgos (activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento).
- **3.4** Priorización de riesgos (atención inmediata vs. controles preventivos, correctivos o de monitoreo).

## Organización de esta Entrega y Archivos Generados

| Carpeta | Archivo | Propósito |
| --- | --- | --- |
| `documento/` | [INFORME_AVANCE_01.docx](documento/INFORME_AVANCE_01.docx) | **Informe en el formato del docente** (portada UEA y plantilla de prácticas), editable en Word. |
| `documento/` | [INFORME_AVANCE_01.pdf](documento/INFORME_AVANCE_01.pdf) | **Informe en PDF** para la entrega (exportado desde el Word). |
| `evidencias/` | [04_tablas_controles_y_matriz_riesgos.md](evidencias/04_tablas_controles_y_matriz_riesgos.md) | Tabla relacional, justificación de controles, matriz 5×5 justificada, mapa de calor y priorización. |
| `documento/` | [INFORME_AVANCE_01.md](documento/INFORME_AVANCE_01.md) | **Informe formal oficial UEA:** datos informativos, introducción (APA 7 ≤ 5 años), objetivos, desarrollo (con etiquetado), resultados (Secciones 1–3), conclusiones parciales, bibliografía y anexos enlazados. |
| `presentacion/` | [DIAPOSITIVAS_AVANCE_01.pdf](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) | **Diapositivas en PDF** para la entrega. |
| `presentacion/` | [DIAPOSITIVAS_AVANCE_01.md](presentacion/DIAPOSITIVAS_AVANCE_01.md) | **Presentación Marp (16:9, 10 diapositivas):** portada, contexto/procedencia, hallazgos, activos CID, arquitectura, estándares, matriz 5×5, mapa de calor, plan de tratamiento y conclusiones. |
| `guion-video/` | [GUION_EXPOSICION_AVANCE_01.md](guion-video/GUION_EXPOSICION_AVANCE_01.md) | **Guion del video** (unos 6 minutos), lámina por lámina, sobre las 10 diapositivas. |
| `evidencias/` | [03_diagrama_general_entorno_inicial.png](evidencias/03_diagrama_general_entorno_inicial.png) | **Imagen** del diagrama general inicial (1.5). |
| `evidencias/` | [03_diagrama_general_entorno_inicial.md](evidencias/03_diagrama_general_entorno_inicial.md) | Diagrama general inicial (Mermaid) con controles existentes vs. inexistentes, leyenda 🟢/🟣 y aviso académico (1.5). |
| `evidencias/` | [03_diagrama_general_entorno_inicial.drawio](evidencias/03_diagrama_general_entorno_inicial.drawio) | Versión editable en Draw.io del diagrama general inicial (1.5). |
| `evidencias/` | [inventario-activos-cia.csv](evidencias/inventario-activos-cia.csv) | Inventario de 21 activos (9 categorías) en escala CID 1–3, total, criticidad, justificación y `Origen del dato` (`🟢`/`🟣`/`🟢🟣`) (1.3–1.4). |
| `evidencias/` | [05_registro_procedencia_datos.md](evidencias/05_registro_procedencia_datos.md) | Registro de procedencia: tabla de datos públicos (con fuente), tabla de datos generados (con plausibilidad) y reglas de generación. |
| `evidencias/` | [tabla-relacional-controles.csv](evidencias/tabla-relacional-controles.csv) | Tabla relacional de 12 entradas: activo, amenaza, vulnerabilidad, impacto, control (`ISO 27002:2022` / `CIS v8 IG1`), `NIST CSF 2.0` y origen (2.4). |
| `evidencias/` | [matriz-riesgos.csv](evidencias/matriz-riesgos.csv) | Matriz 5×5 de 14 riesgos (`R-01`–`R-14`, `Crítico 16–25 / Alto 10–15 / Moderado 5–9 / Bajo 1–4`), tratamiento, plazo y origen (3.3–3.4). |

## Enfoque Incremental

Esta entrega establece la línea base del proyecto (escenario organizacional, activos, estándares y riesgos) que servirá de insumo directo para las entregas 02, 03 y 04.
