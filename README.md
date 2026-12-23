# Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`)

Repositorio de trabajo para el **Componente Práctico - Experimental** de la asignatura **Seguridad Informática** (7mo Semestre, Ingeniería en Telecomunicaciones e Informática — Universidad Estatal Amazónica).

> **Documento base:** [guia/Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Estado Actual del Proyecto

| Aspecto | Estado | Detalle |
| --- | --- | --- |
| **Fase actual** | Entrega 01 completada (documental) | Secciones 1, 2 y 3 elaboradas con informe, presentación, guion de video y evidencias. Entregas 02, 03 y 04 pendientes. |
| **Empresa / organización** | **Definida (anonimizada)** | **Hospital General "HG-Durán"** — caso anonimizado basado exclusivamente en información pública del Hospital General Dr. Enrique Ortega Moreira de Durán (MSP Ecuador). Sin datos sensibles ni diagramas internos reales. |
| **Modalidad de trabajo** | Por confirmar | La guía permite trabajo individual o grupal (máximo 3 personas). |
| **Stack de herramientas** | Por confirmar | Se definirá según disponibilidad (simuladores, DBMS, laboratorios web y monitoreo). |
| **Periodo / Ambiente** | Por confirmar | Campos en blanco en el PDF original; completar al elaborar el informe UEA. |
| **Entrega final** | Pendiente (Semana 16) | Informe en formato UEA + video/exposición (10–15 min) vía Aula Virtual (Moodle). |

---

## Ficha Técnica de la Guía

- **Universidad:** Universidad Estatal Amazónica (UEA)
- **Unidad de Organización Curricular:** Profesional
- **Campo de estudio:** Profesional
- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
- **N° de Práctica:** 1
- **Unidad referenciada en encabezado:** Unidad N° 4 — Seguridad en Redes LAN e Inalámbricas *(en la introducción y observaciones se especifica que integra todas las unidades de la asignatura, semanas 1 a 15)*
- **Tipo de práctica:** Prácticas experimentales de escritorio
- **Duración estimada:** 32 horas
- **Título oficial:** *Guía de Prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.*

### Objetivo de la práctica

Desarrollar un esquema integral de seguridad informática que permita:

1. Describir los conceptos, objetivos, modelos, estándares y componentes de la seguridad informática.
2. Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
3. Evaluar amenazas y riesgos en sistemas informáticos y bases de datos.
4. Diseñar soluciones de seguridad para redes de computadores, LAN e inalámbricas, empleando herramientas digitales, simuladores, laboratorios virtuales y análisis técnico en entornos controlados.

### Reglas éticas, legales y metodológicas

- **Solo entornos autorizados:** Todo escaneo, captura de tráfico, prueba web o revisión de base de datos debe realizarse **estrictamente en entornos controlados, simulados, propios o con autorización expresa**. Está prohibida cualquier intervención sobre sistemas reales no autorizados.
- **Fuentes de información:** Fuente primaria en el entorno cercano o seleccionado, y fuentes secundarias en escenarios de escritorio / virtuales.
- **Bibliografía:** Formato **APA 7ma. Edición**. Las citas de la introducción y referencias deben tener **máximo 5 años de antigüedad** (excepciones solo en casos justificados).

### Convención de etiquetas de datos (trazabilidad)

| Etiqueta | Significado |
| --- | --- |
| 🟢 **Público verificado** | Dato confirmado en fuentes oficiales o públicas accesibles. |
| 🟣 **Generado** | Elemento ficticio, simulado o de referencia creado para fines académicos. |
| 🟢🟣 **Mixto** | Base pública real complementada con modelado o supuestos académicos. |
| ⚪ **Juicio del analista** | Valoración técnica, clasificación CIA, niveles de riesgo y recomendaciones. |

---

## Análisis Detallado de las 9 Fases / Actividades

A continuación se desglosan todos los requisitos exigidos por la guía.

### 1. Caracterización del entorno organizacional y activos de información

- **1.1** Seleccionar un entorno organizacional ficticio o realista (ej.: institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica).
- **1.2** Describir el contexto general:
  - Nombre (ficticio o del caso elegido)
  - Actividad principal
  - Número aproximado de usuarios
  - Áreas o departamentos
  - Servicios tecnológicos utilizados
  - Sistemas de información principales
  - Conectividad interna y externa
  - Necesidades de protección de la información
- **1.3** Identificar los principales activos de información:
  - Equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4** Clasificar los activos según su importancia considerando **confidencialidad, integridad y disponibilidad**.
- **1.5** Elaborar un **diagrama general del entorno tecnológico** (Draw.io, Lucidchart, Visio, PowerPoint, Canva o similares) que incluya: usuarios, áreas, red LAN, red inalámbrica, servidores, base de datos, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos.

### 2. Análisis de fundamentos, modelos y estándares de seguridad informática

- **2.1** Describir aplicados al escenario los conceptos: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2** Relacionar el escenario con modelos y estándares: **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST**, buenas prácticas de gestión de riesgos y políticas internas de seguridad.
- **2.3** Identificar medidas de seguridad física y lógica aplicables: control de acceso físico, protección de equipos, copias de seguridad, antivirus o EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado de información.
- **2.4** Elaborar una **tabla relacional**: `Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado`.

### 3. Gestión del riesgo, amenazas y vulnerabilidades

- **3.1** Identificar amenazas internas y externas: malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2** Caracterizar perfiles de posibles atacantes: usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3** Elaborar una **matriz básica de riesgos** con: activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento recomendada.
- **3.4** Priorizar riesgos justificando cuáles requieren **atención inmediata** y cuáles pueden gestionarse con controles **preventivos, correctivos o de monitoreo**.

### 4. Seguridad para sistemas web

- **4.1** Definir un escenario de aplicación web vinculado a la organización (portal institucional, matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta).
- **4.2** Describir la arquitectura web propuesta: cliente, servidor web, servidor de aplicaciones, base de datos, autenticación de usuarios, control de sesiones, API (si aplica), conexión segura HTTPS y roles de usuarios.
- **4.3** Identificar la superficie de ataque: formularios de inicio de sesión, formularios de registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4** Analizar vulnerabilidades críticas tomando como referencia **OWASP**: inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5** Usar (si está disponible) un entorno de práctica controlado: **OWASP Juice Shop, DVWA, WebGoat** u otro laboratorio académico equivalente.
- **4.6** Aplicar una revisión básica de seguridad con **OWASP ZAP, Burp Suite Community**, herramientas del navegador o listas de verificación manuales, incluyendo **capturas de pantalla** y explicación general de hallazgos.
- **4.7** Proponer controles de desarrollo seguro: validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, uso de HTTPS, manejo seguro de errores, registro y monitoreo de eventos y protección de API.

### 5. Seguridad en bases de datos

- **5.1** Definir una base de datos del escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2** Identificar activos, amenazas y riesgos asociados: información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3** Diseñar un esquema básico de control de acceso: usuarios administradores, usuarios operativos, usuarios de consulta, roles y privilegios, **principio de mínimo privilegio** y restricción de permisos innecesarios.
- **5.4** Implementar o describir (según disponibilidad en MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin u otro) controles básicos: creación de usuarios, asignación de privilegios, revocación de permisos, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- **5.5** Analizar **inyección SQL** desde un enfoque preventivo (explicación conceptual + mitigaciones): validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas.
- **5.6** Proponer controles avanzados: cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor y separación de ambientes (desarrollo y producción).

### 6. Seguridad en redes LAN e inalámbricas

- **6.1** Diseñar o simular una red LAN básica (Cisco Packet Tracer, GNS3, EVE-NG, Draw.io u otro).
- **6.2** Incluir en la topología: router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3** Identificar amenazas/problemáticas LAN: acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware.
- **6.4** Proponer o aplicar controles LAN: segmentación VLAN, ACL, contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y buenas prácticas de hardening.
- **6.5** Diseñar o analizar una red inalámbrica segura: SSID, autenticación, cifrado **WPA2 o WPA3**, contraseña robusta, separación de red de invitados, ubicación de puntos de acceso, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6** Comparar configuraciones inalámbricas **inseguras vs. seguras**, explicando riesgos de redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado y falta de segmentación.

### 7. Análisis de tráfico, monitoreo y evidencias técnicas

- **7.1** Utilizar Wireshark, herramientas internas del simulador, registros de sistema o equivalentes en un entorno propio, simulado o autorizado.
- **7.2** Capturar o analizar tráfico básico: **ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP**, tráfico de autenticación (si aplica) y tráfico de pruebas internas del simulador.
- **7.3** Interpretar los resultados observados indicando: dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4** Complementar (cuando sea posible) con monitoreo/revisión de logs: **Wazuh**, registros del sistema operativo, eventos del servidor web, logs de base de datos o equivalentes.
- **7.5** Presentar capturas de pantalla claras y explicación técnica de las evidencias.

### 8. Propuesta integral de seguridad informática

- **8.1** Integrar los resultados de las fases 1 a 7 en una propuesta cohesiva para la organización.
- **8.2** Componentes obligatorios de la propuesta:
  1. Descripción del escenario
  2. Inventario básico de activos
  3. Matriz de riesgos
  4. Controles físicos
  5. Controles lógicos
  6. Controles para aplicación web
  7. Controles para base de datos
  8. Controles para red LAN
  9. Controles para red inalámbrica
  10. Políticas básicas de seguridad
  11. Recomendaciones de monitoreo
  12. Recomendaciones de respaldo y recuperación
  13. Plan básico de respuesta ante incidentes
- **8.3** Elaborar un **diagrama final de la solución de seguridad propuesta**, señalando los principales controles incorporados.
- **8.4** Justificar cómo la propuesta aporta a: **confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos**.

### 9. Presentación final del proyecto

- **9.1** Redactar el **informe final** en el formato oficial de la UEA.
- **9.2** Preparar un **video o exposición virtual de 10 a 15 minutos** que muestre:
  - Escenario organizacional seleccionado
  - Activos de información identificados
  - Matriz de riesgos
  - Análisis de seguridad web
  - Análisis de seguridad en base de datos
  - Diseño o simulación de seguridad LAN e inalámbrica
  - Evidencias de herramientas utilizadas
  - Propuesta integral de seguridad
  - Conclusiones generales
- **9.3** Incluir en **Anexos**: diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y **enlace del video con permisos de acceso habilitados**.

---

## Estructura Obligatoria del Informe (Formato UEA)

1. **Introducción:** Fundamentación teórica, antecedentes y justificación con citas de máximo 5 años de publicación.
2. **Desarrollo:** Actividades ejecutadas, escenarios (escritorio, espacios abiertos, instalaciones), ubicación, características y procedimientos.
3. **Resultados:** Resultados obtenidos en función de cada actividad planteada.
4. **Conclusiones:** Hallazgos más relevantes redactados de forma precisa, concisa y clara según el objetivo.
5. **Bibliografía:** Norma **APA 7ma. Edición** (fuentes ≤ 5 años salvo casos excepcionales).
6. **Anexos:** Fotografías, capturas de pantalla, diagramas, matrices, tablas, evidencias y enlace al video.

---

## Herramientas Sugeridas en la Guía

> *Nota:* La tabla **"Herramientas a utilizar"** de la página 7 del PDF viene en blanco para que el estudiante/equipo la complete. A partir del texto de la guía, las herramientas recomendadas son:

| Categoría | Herramientas mencionadas |
| --- | --- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Análisis de tráfico** | Wireshark, herramientas internas del simulador |
| **Seguridad web y laboratorios** | OWASP ZAP, Burp Suite Community, DevTools del navegador, OWASP Juice Shop, DVWA, WebGoat |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Monitoreo, logs y entorno** | Wazuh, Kali Linux, registros de SO / servidor web / BD |

---

## Estructura del Repositorio y Plan de 4 Entregas Incrementales

El proyecto se organiza en **4 entregas parciales e incrementales** alineadas con los bloques de la guía. Cada carpeta de entrega contiene la misma estructura interna:

- `documento/`: informe de avance en formato UEA (se construye de forma incremental hasta el informe final).
- `presentacion/`: diapositivas de apoyo para la exposición.
- `guion-video/`: guion cronometrado para grabar el video.
- `evidencias/`: diagramas, matrices, scripts, capturas y anexos.

```text
2627-SI-Montoya-Ronnal/
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf
├── entregas/
│   ├── entrega-01-fundamentos-y-riesgos/
│   │   ├── README.md
│   │   ├── documento/
│   │   ├── presentacion/
│   │   ├── guion-video/
│   │   └── evidencias/
│   ├── entrega-02-seguridad-web/
│   │   ├── README.md
│   │   ├── documento/
│   │   ├── presentacion/
│   │   ├── guion-video/
│   │   └── evidencias/
│   ├── entrega-03-seguridad-bases-de-datos/
│   │   ├── README.md
│   │   ├── documento/
│   │   ├── presentacion/
│   │   ├── guion-video/
│   │   └── evidencias/
│   └── entrega-04-redes-y-propuesta-final/
│       ├── README.md
│       ├── documento/
│       ├── presentacion/
│       ├── guion-video/
│       └── evidencias/
└── README.md
```

| Entrega | Carpeta | Secciones de la guía | Estado |
| --- | --- | --- | --- |
| **Entrega 01** | [entrega-01-fundamentos-y-riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) | **Actividades 1, 2 y 3** (Caracterización/activos, fundamentos/estándares y gestión del riesgo) | Completada (documental) |
| **Entrega 02** | [entrega-02-seguridad-web](entregas/entrega-02-seguridad-web/README.md) | **Actividad 4** (Seguridad para sistemas web y revisión OWASP controlada) | Pendiente (estructura lista) |
| **Entrega 03** | [entrega-03-seguridad-bases-de-datos](entregas/entrega-03-seguridad-bases-de-datos/README.md) | **Actividad 5** (Seguridad en bases de datos, privilegios, SQLi y controles avanzados) | Pendiente (estructura lista) |
| **Entrega 04** | [entrega-04-redes-y-propuesta-final](entregas/entrega-04-redes-y-propuesta-final/README.md) | **Actividades 6, 7, 8 y 9** (Redes LAN/Wi-Fi, tráfico/monitoreo, propuesta integral e informe/video final) | Pendiente (estructura lista) |

---

## Hoja de Ruta Propuesta

La guía indica que las actividades se desarrollan a lo largo de las **semanas 1 a 15** y se entregan al cierre de la **semana 16** en Moodle.

| Etapa | Semanas sugeridas | Bloque de entrega | Actividades | Entregables clave | Estado |
| --- | --- | --- | --- | --- | --- |
| **0. Definición previa** | Inicio | — | Definir **empresa real o ficticia**, modalidad y herramientas disponibles | Caso anonimizado **Hospital General "HG-Durán"** aprobado | Completada (empresa definida) |
| **1. Contexto y activos** | Semanas 1–2 | Entrega 01 | Fase 1 (1.1–1.5) | Descripción organizacional, inventario CIA (21 activos), diagrama conceptual | Completada (documental) |
| **2. Fundamentos y estándares** | Semanas 3–4 | Entrega 01 | Fase 2 (2.1–2.4) | Mapeo ISO 27001/27002/NIST/EGSI 3.0/LOPDP, controles físicos/lógicos, tabla relacional | Completada (documental) |
| **3. Gestión de riesgos** | Semanas 5–6 | Entrega 01 | Fase 3 (3.1–3.4) | Catálogo de amenazas/atacantes, matriz 5×5 (14 riesgos), mapa de calor y horizontes 0–30d / 1–3m / 3–6m | Completada (documental) |
| **4. Seguridad web** | Semanas 7–8 | Entrega 02 | Fase 4 (4.1–4.7) | Arquitectura web, análisis OWASP, revisión en lab controlado, capturas y controles | Pendiente |
| **5. Seguridad en BD** | Semanas 9–10 | Entrega 03 | Fase 5 (5.1–5.6) | Diseño de roles (mínimo privilegio), controles básicos/avanzados, mitigación SQLi | Pendiente |
| **6. Redes LAN e inalámbricas** | Semanas 11–12 | Entrega 04 | Fase 6 (6.1–6.6) | Topología simulada (VLAN, ACL, firewall), diseño Wi-Fi WPA2/WPA3, comparativa | Pendiente |
| **7. Tráfico y monitoreo** | Semanas 13 | Entrega 04 | Fase 7 (7.1–7.5) | Capturas/análisis de paquetes (ARP, ICMP, DNS, HTTP/HTTPS, DHCP) y logs | Pendiente |
| **8. Propuesta integral** | Semana 14 | Entrega 04 | Fase 8 (8.1–8.4) | Documento integrador (13 puntos), diagrama final y justificación CIA+Trazabilidad+Continuidad | Pendiente |
| **9. Informe y video final** | Semanas 15–16 | Entrega 04 | Fase 9 (9.1–9.3) | Informe formato UEA (APA 7), anexos completos y video de 10–15 min en Moodle | Pendiente |

---

## Observaciones sobre el PDF Original

- Los campos **Periodo Académico** y **Ambiente** de la portada (página 1) están sin llenar.
- La tabla **Herramientas a utilizar** (página 7) está vacía en la plantilla original y deberá completarse con el software finalmente utilizado.
- Aunque el encabezado cita la *Unidad N° 4*, la práctica es **integradora de toda la asignatura** (semanas 1 a 15).
- La guía no restringe la elección de la empresa ni exige un único motor de BD o simulador: la selección se adapta a los recursos disponibles del estudiante/equipo.

---

## Próximo Paso

1. Completar los campos de portada (`Periodo Académico`, `Ambiente`, `Docente` e integrantes si es grupal) en el informe de la Entrega 01 y exportar a plantilla oficial UEA si se requiere.
2. Confirmar el stack de herramientas locales para iniciar la **Entrega 02 — Seguridad Web (Actividad 4)**.
