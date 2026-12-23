# UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)

## Informe de Avance N.° 01 — Componente Práctico-Experimental

**Guía de Prácticas #01:** *Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.*  
**Bloque cubierto:** Entrega 01 — Fundamentos, activos y gestión del riesgo (Secciones 1, 2 y 3).

---

## Datos informativos

| Campo | Detalle |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Tecnologías de la Información |
| **Unidad de Organización Curricular** | Profesional |
| **Campo de estudio** | Profesionalizante |
| **Asignatura** | Seguridad Informática - UEA-L-UFPTI-015-A |
| **N.° de Práctica / Unidad** | Práctica N.° 1 — Entrega Parcial 01 |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración total de la guía** | 32 horas |
| **Periodo Académico** | 2026 - 2027 |
| **Ambiente** | Escritorio / Análisis documental controlado |
| **Docente** | Ing. Edwin Gustavo Fernández Sánchez, Mgs. |
| **Estudiante** | Montoya Zamora Ronnal  |
| **Organización analizada** | **Hospital General Dr. Enrique Ortega Moreira de Durán** — Ministerio de Salud Pública del Ecuador *(modelo académico: datos públicos citados y datos internos ficticios)* |
| **Fecha de presentación** | 31 de diciembre de 2026 |

> **Declaración ética y de alcance:** **Modelo académico, no representa la red real.** Esta entrega es estrictamente documental: no se ejecutaron escaneos, pruebas activas ni accesos a sistemas reales. No incluye contraseñas, credenciales, datos personales, información reservada ni planos o diagramas internos de la institución real. Los equipos, la red, los sistemas, los controles y las carencias descritos son supuestos académicos y **no describen la situación real del hospital**.

---

## 1. Introducción

La seguridad de la información en organizaciones de salud representa un desafío estratégico porque articula la protección legal de datos clínicos altamente sensibles con la continuidad ininterrumpida de servicios esenciales para la vida. De acuerdo con la European Union Agency for Cybersecurity (ENISA, 2023), entre enero de 2021 y marzo de 2023 el *ransomware* (54 %) y las amenazas contra los datos (46 %) estuvieron entre las principales amenazas observadas en el sector salud de la Unión Europea, con capacidad de interrumpir la atención y comprometer los datos de los pacientes.

Para abordar estos riesgos con rigor metodológico, los estándares internacionales vigentes ofrecen una arquitectura complementaria de gobernanza y controles. La norma **ISO/IEC 27001:2022** define los requisitos para establecer, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en riesgos (International Organization for Standardization [ISO] & International Electrotechnical Commission [IEC], 2022a), mientras que **ISO/IEC 27002:2022** proporciona un catálogo actualizado de controles organizacionales, de personas, físicos y tecnológicos (ISO & IEC, 2022b). De forma convergente, el **NIST Cybersecurity Framework (CSF) 2.0** incorpora la función transversal *Govern* junto con *Identify, Protect, Detect, Respond* y *Recover*, reforzando la integración entre liderazgo y resiliencia operativa (National Institute of Standards and Technology [NIST], 2024). Para organizaciones con restricciones presupuestarias, las salvaguardas del grupo de implementación **IG1** de los **CIS Critical Security Controls v8.1** permiten priorizar medidas de higiene cibernética esencial con alto retorno defensivo (Center for Internet Security [CIS], 2024).

En el ámbito ecuatoriano, el **Esquema Gubernamental de Seguridad de la Información (EGSI 3.0)**, establecido por el Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003 y basado en ISO/IEC 27001:2022, ISO/IEC 27002:2022 e ISO/IEC 27005:2022 (Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL], 2024b), prevé en su implementación la figura del Oficial de Seguridad de la Información (OSI) y un Comité de Seguridad de la Información (MINTEL, 2024a). Paralelamente, la **Ley Orgánica de Protección de Datos Personales** clasifica los datos de salud como datos sensibles (Asamblea Nacional del Ecuador, 2021), y su **Reglamento General** (Decreto Ejecutivo Nro. 904) desarrolla la aplicación de la ley (Presidencia de la República del Ecuador, 2023).

El presente informe documenta el primer bloque incremental de la Guía de Prácticas #01, sentando una línea base verificable en sus datos públicos para el caso del **Hospital General Dr. Enrique Ortega Moreira de Durán**, que servirá como fundamento directo para las siguientes entregas de seguridad web, bases de datos y redes LAN/Wi-Fi.

---

## 2. Objetivos

### 2.1 Objetivo general

Elaborar la línea base documental de seguridad informática para el **Hospital General Dr. Enrique Ortega Moreira de Durán**, abarcando la caracterización de activos, el mapeo a estándares y controles vigentes, y la evaluación y priorización de riesgos conforme a las Secciones 1, 2 y 3 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`).

### 2.2 Objetivos específicos

1. **Caracterizar** el contexto organizacional y levantar un inventario de activos de información en las nueve categorías exigidas por la guía, clasificándolos mediante la escala CID (`1–3`) y elaborando un diagrama general inicial conceptual (Mermaid y Draw.io).
2. **Aplicar** los ocho principios fundamentales de la seguridad informática al caso hospitalario y vincularlo con ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0, CIS Controls v8.1 IG1, EGSI 3.0 y el Reglamento General de la LOPDP, definiendo diez medidas adecuadas al presupuesto y una tabla relacional con justificación de controles prioritarios.
3. **Evaluar y priorizar** amenazas internas y externas, perfiles de atacantes y riesgos en una matriz `5×5` con su mapa de calor, definiendo estrategias de tratamiento y una hoja de ruta escalonada (`0–30 días`, `1–3 meses` y `3–6 meses`).

---

## 3. Desarrollo

### 3.1 Escenario de aprendizaje

- **Modalidad:** Práctica experimental de escritorio basada en fuentes documentales públicas oficiales (fuente secundaria verificable) y modelado conceptual académico.
- **Ubicación geográfica de referencia:** Cantón Durán, provincia del Guayas, Ecuador (km 2,5 vía Durán-Tambo) (Ministerio de Salud Pública del Ecuador [MSP], 2022a).
- **Límite ético:** No se interactuó con infraestructura tecnológica real ni se realizaron pruebas técnicas, escaneos o recopilación de datos personales.

### 3.2 Procedimiento metodológico

1. **Recopilación pública:** Consulta de información oficial del MSP sobre el nivel de atención, capacidad y cartera de servicios del **Hospital General Dr. Enrique Ortega Moreira de Durán**; todo dato interno no publicado se genera como supuesto académico.
2. **Trazabilidad mediante etiquetado de datos:** Clasificación sistemática de cada dato, área, activo, brecha y valoración usando la convención de etiquetas detallada en la Sección 3.3, documentada en el registro de procedencia de datos (Anexo E).
3. **Modelado de activos y arquitectura inicial:** Construcción de un inventario de 21 activos en 9 categorías (valoración CID `1–3`) y diagramación de una arquitectura lógica inicial en Mermaid y Draw.io destacando controles existentes y controles inexistentes.
4. **Alineación normativa y selección de controles:** Comprobación de las subcategorías de NIST CSF 2.0 en su herramienta oficial de referencia y de las salvaguardas de CIS Controls v8.1 y su grupo de implementación en la especificación de evaluación de CIS. Los números de ISO/IEC 27002:2022 se contrastaron con las correspondencias publicadas por NIST y con un listado secundario, porque no se consultó el texto de pago de la norma. Se priorizaron medidas proporcionales al presupuesto de un hospital público.
5. **Análisis de riesgos y hoja de ruta:** Identificación de amenazas y perfiles de atacantes, justificación de probabilidad e impacto, cálculo del nivel de riesgo (`NR = P × I`) en matriz `5×5`, representación en mapa de calor y priorización en tres horizontes temporales.

### 3.3 Convención de etiquetado de datos

| Etiqueta | Significado | Criterio de aplicación en el informe |
| --- | --- | --- |
| 🟢 **Público verificado** | Dato confirmado en fuentes oficiales o normativa pública vigente. | Hechos generales verificables (`salud.gob.ec`, `gob.ec`, estándares ISO/NIST/CIS/ENISA). |
| 🟣 **Generado** | Dato o artefacto ficticio/simulado creado para fines académicos. | Nombres lógicos de servidores, red conceptual, cantidades estimadas de equipos/usuarios. |
| 🟢🟣 **Mixto** | Combinación de un hecho público real con modelado académico. | Áreas hospitalarias reales vinculadas a activos tecnológicos hipotéticos. |
| ⚪ **Juicio del analista** | Valoración técnica, estimación cualitativa o recomendación profesional. | Escalas CID, probabilidad, impacto, clasificación de riesgos, priorización y selección de controles. |

---

## 4. Resultados

### 4.1 Sección 1 — Caracterización del entorno organizacional y activos de información

#### 4.1.1 Contexto general (1.1–1.2)

| Aspecto | Descripción | Origen del dato |
| --- | --- | :-: |
| **Nombre de la organización** | Hospital General Dr. Enrique Ortega Moreira de Durán | 🟢 |
| **Actividad principal** | Prestación pública de servicios de salud de segundo nivel de atención del MSP (consulta externa, emergencia, hospitalización, cirugía, atención gineco-obstétrica, cuidados intensivos, diálisis, diagnóstico y rehabilitación). | 🟢 |
| **Cobertura / capacidad de referencia** | Cerca de 500 000 personas beneficiadas; área de hospitalización con 120 camas (53 disponibles al iniciar la segunda fase, en diciembre de 2022). | 🟢 |
| **Número aproximado de usuarios** | ~420 usuarios internos hipotéticos (personal médico, enfermería, diagnóstico, farmacia, administrativo y TI) y flujo externo variable en el portal informativo y de citas. *(Referencia pública: 125 profesionales a la apertura y una convocatoria posterior para 307.)* | 🟣 |
| **Áreas o departamentos** | *Asistenciales:* Consulta Externa, Emergencia, Hospitalización, Centro Quirúrgico, Centro Gineco-Obstétrico, Unidad de Cuidados Intensivos y Diálisis (🟢). *Diagnóstico y apoyo:* Laboratorio Clínico, Imagenología (rayos X/ecografía), Medicina Transfusional, Endoscopía, Farmacia y Rehabilitación (🟢). *Gestión:* Gerencia, Dirección Asistencial, Admisiones, Calidad, Asesoría Jurídica, Talento Humano, Planificación y Servicios Generales (🟢); Estadística, Bodega y Unidad de TI (🟣). | 🟢🟣 |
| **Servicios tecnológicos utilizados** | Correo institucional, directorio centralizado de usuarios, ofimática, impresión compartida, conectividad LAN cableada y Wi-Fi para el personal, respaldos locales y soporte de mesa de ayuda. | 🟣 |
| **Sistemas de información principales** | Sistema hospitalario ficticio (HIS), portal web de información y citas, intranet administrativa, sistema de laboratorio/imagenología (LIS/RIS ficticio), farmacia e inventario, e IAM centralizado. | 🟣 |
| **Conectividad interna y externa** | LAN cableada interna (inicialmente sin segmentación VLAN formal), red Wi-Fi staff básica, zona DMZ conceptual para servicios web y salida a internet simulada mediante firewall/router básico. | 🟣 |
| **Necesidades de protección** | Resguardar confidencialidad de datos sensibles de salud (Reglamento LOPDP), integridad de diagnósticos y prescripciones, disponibilidad continua (24/7 en Emergencia/Hospitalización), trazabilidad y continuidad operativa. *(Priorización: ⚪)* | 🟢🟣 |

*Fuentes de los datos 🟢 del hospital:* MSP (2022a, 2022b, 2022c, 2024, 2026). El detalle por dato se encuentra en el Anexo E.

#### 4.1.2 Inventario de activos y clasificación CID (1.3–1.4)

**Escala CID *(⚪ Juicio del analista)*:** `1` Bajo · `2` Medio · `3` Alto/Crítico.  
**Criticidad según Total (`C + I + D`, rango `3–9`):** **`9`** Crítico · **`7–8`** Alto · **`5–6`** Medio · **`3–4`** Bajo.

| ID | Categoría | Activo (referencia) | C | I | D | Total | Criticidad | Justificación (⚪) | Origen del dato |
| --- | --- | --- | :-: | :-: | :-: | :-: | --- | --- | :-: |
| `ACT-01` | Equipos | Estaciones de trabajo clínicas (~90 PCs ficticias) | 2 | 3 | 3 | **8** | Alto | Sostienen el registro y consulta continua de atenciones médicas donde un error o caída frena la operación. | 🟢🟣 |
| `ACT-02` | Equipos | Estaciones de trabajo administrativas (~45 PCs ficticias) | 2 | 2 | 2 | **6** | Medio | Manejan trámites administrativos importantes pero toleran interrupciones breves sin comprometer directamente al paciente. | 🟣 |
| `ACT-03` | Equipos | Estaciones de diagnóstico e imagenología (~15 PCs ficticias) | 2 | 3 | 3 | **8** | Alto | Procesan estudios diagnósticos que exigen exactitud e inmediatez para decisiones clínicas oportunas. | 🟢🟣 |
| `ACT-04` | Servidores | Servidor de aplicaciones clínicas (HIS ficticio) | 3 | 3 | 3 | **9** | **Crítico** | Centraliza la operación clínica diaria y su compromiso paraliza o expone todo el flujo asistencial. | 🟣 |
| `ACT-05` | Servidores | Servidor web de portal de citas y consultas | 2 | 2 | 3 | **7** | Alto | Es la cara externa del servicio de citas y requiere disponibilidad constante e integridad de turnos. | 🟣 |
| `ACT-06` | Servidores | Servidor de monitoreo, registros y respaldos | 2 | 3 | 2 | **7** | Alto | Resguarda la evidencia de auditoría y copias locales indispensables para detectar incidentes y recuperar servicios. | 🟣 |
| `ACT-07` | Bases de datos | Base de datos clínica y de historias médicas | 3 | 3 | 3 | **9** | **Crítico** | Almacena datos sensibles de salud cuyo robo, alteración o pérdida tiene impacto clínico y legal máximo. | 🟢🟣 |
| `ACT-08` | Bases de datos | Base de datos de farmacia, inventario y laboratorio | 2 | 3 | 3 | **8** | Alto | La exactitud y disponibilidad de stock y resultados evitan retrasos terapéuticos o errores de medicación. | 🟢🟣 |
| `ACT-09` | Bases de datos | Base de datos administrativa y de usuarios | 2 | 2 | 2 | **6** | Medio | Contiene datos internos de gestión que requieren control pero admiten recuperación programada. | 🟣 |
| `ACT-10` | Aplicaciones web | Portal web institucional y módulo de citas | 2 | 2 | 3 | **7** | Alto | Al estar expuesto a internet, su caída o manipulación afecta directamente el acceso ciudadano a citas. | 🟣 |
| `ACT-11` | Aplicaciones web | Panel administrativo e intranet hospitalaria | 2 | 3 | 2 | **7** | Alto | Permite administrar agendas y permisos internos donde una alteración provoca desorden operativo serio. | 🟣 |
| `ACT-12` | Sistemas de autenticación | Directorio centralizado e IAM (ficticio) | 3 | 3 | 3 | **9** | **Crítico** | Gobierna el acceso a todos los sistemas y su compromiso habilita suplantación o caída generalizada. | 🟣 |
| `ACT-13` | Información sensible | Historiales clínicos y datos de salud (LOPDP) | 3 | 3 | 3 | **9** | **Crítico** | Constituyen el núcleo legal y clínico más sensible cuya divulgación, alteración o pérdida afecta derechos y vidas. | 🟢🟣 |
| `ACT-14` | Información sensible | Resultados de laboratorio e imagenología | 3 | 3 | 2 | **8** | Alto | Exigen estricta privacidad y exactitud diagnóstica aunque pueden reemitirse temporalmente desde respaldo. | 🟢🟣 |
| `ACT-15` | Información sensible | Registros de nómina y documentación contractual | 3 | 2 | 1 | **6** | Medio | Su confidencialidad es alta por impacto legal y financiero, pero su disponibilidad admite ventanas más amplias. | 🟣 |
| `ACT-16` | Redes LAN/Wi-Fi | Infraestructura LAN cableada (switches/cableado) | 2 | 2 | 3 | **7** | Alto | Es la columna vertebral de comunicaciones internas y su fallo desconecta simultáneamente áreas críticas. | 🟣 |
| `ACT-17` | Redes LAN/Wi-Fi | Red inalámbrica corporativa (Wi-Fi staff) | 2 | 2 | 2 | **6** | Medio | Brinda movilidad operativa de apoyo pero existen puntos cableados alternativos para tareas esenciales. | 🟣 |
| `ACT-18` | Redes LAN/Wi-Fi | Red inalámbrica de invitados (aislada propuesta) | 1 | 1 | 2 | **4** | Bajo | No transporta datos institucionales y permanece aislada, por lo que su impacto operativo es mínimo. | 🟣 |
| `ACT-19` | Redes LAN/Wi-Fi | Firewall / router de borde (básico) | 2 | 3 | 3 | **8** | Alto | Filtra todo el tráfico externo e interno y su alteración o caída expone o aísla los servicios web. | 🟣 |
| `ACT-20` | Dispositivos móviles | Tablets y terminales portátiles clínicas (~20 ficticias) | 2 | 2 | 2 | **6** | Medio | Agilizan rondas clínicas pero presentan riesgo moderado de extravío y pueden suplirse con PCs fijas. | 🟣 |
| `ACT-21` | Nube | Almacenamiento de respaldos fuera de sitio (propuesto) | 3 | 3 | 2 | **8** | Alto | Protege la última línea de recuperación ante *ransomware*, por lo que exige cifrado e integridad estrictos. | 🟣 |

- **Resumen de criticidad (`21` activos, `9` categorías):** **4 Críticos (19,0%)** · **11 Altos (52,4%)** · **5 Medios (23,8%)** · **1 Bajo (4,8%)**.
- **Resumen por `Origen del dato`:** **6 🟢🟣** · **15 🟣** *(los `12` datos públicos 🟢 puros se documentan en el registro de procedencia — Anexo E).*

#### 4.1.3 Diagrama general del entorno tecnológico inicial (1.5)

> **Aviso:** **Modelo académico, no representa la red real.** Diagrama completo y versión editable disponibles en [Anexo A (Mermaid)](../evidencias/03_diagrama_general_entorno_inicial.md) y [Anexo B (Draw.io)](../evidencias/03_diagrama_general_entorno_inicial.drawio).

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460, "nodeSpacing": 24, "rankSpacing": 34}, "themeVariables": {"fontSize": "20px"}}}%%
flowchart TB
    TITLE["Hospital General Dr. Enrique Ortega Moreira de Durán — Entorno Inicial<br/>Modelo académico, no representa la red real"]
    EXT["Pacientes / Ciudadanos<br/>e Internet (🟣)"] <--> FW["ACT-19: Router / Firewall<br/>EXISTE: NAT básico (🟣)"]
    FW <--> WEB["ACT-05 Servidor web<br/>ACT-10 Portal de citas<br/>EXISTE: HTTPS básico (🟣)"]
    FW <--> SW["ACT-16: Red LAN sin VLAN<br/>EXISTE: conectividad básica (🟣)"]
    SW <--> AP["ACT-17: Wi-Fi staff<br/>EXISTE: clave compartida (🟣)"]
    SW <--> HIS["ACT-04: Servidor HIS<br/>ACT-06: registros y<br/>copia local manual (🟣)"]
    SW <--> IAM["ACT-12: IAM<br/>EXISTE: usuario y clave (🟣)"]
    SW <--> ADM["ACT-11: Intranet y<br/>panel administrativo (🟣)"]
    WEB <--> HIS
    HIS <--> DBC[("ACT-07: BD clínica<br/>ACT-08: BD farmacia y lab.<br/>(🟣)")]
    ADM <--> DBA[("ACT-09:<br/>BD administrativa (🟣)")]
    AP <--> USR["Usuarios y áreas (🟢🟣)<br/>Asistencial: ACT-01, ACT-20<br/>Diagnóstico: ACT-03<br/>Administrativa y TI: ACT-02"]
    SW <--> USR
    SW -.-> NOEX["NO EXISTE (🟣)<br/>VLAN y ACL · MFA · WAF/IPS<br/>SIEM · EDR · MDM · cifrado en reposo<br/>ACT-18: Wi-Fi de invitados / WPA3<br/>ACT-21: respaldo fuera del sitio 3-2-1"]
    TITLE ~~~ EXT
    classDef exist fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef miss fill:#ffebee,stroke:#c62828,stroke-dasharray: 5 5,color:#b71c1c
    class FW,WEB,SW,AP,IAM exist
    class NOEX miss
```

---

### 4.2 Sección 2 — Fundamentos, modelos, estándares y controles de seguridad

#### 4.2.1 Aplicación de los 8 conceptos fundamentales (2.1) *(⚪ Juicio del analista)*

| Concepto | Ejemplo concreto en el Hospital de Durán |
| --- | --- |
| **Confidencialidad** | Un recepcionista de Admisión agenda citas pero no visualiza diagnósticos médicos ni resultados de laboratorio (`ACT-13`, `ACT-14`). |
| **Integridad** | El registro de una prescripción o alergia medicamentosa en `ACT-07` valida formato, rango y sesión para impedir alteraciones que afecten la dispensación en Farmacia (`ACT-08`). |
| **Disponibilidad** | El personal de Emergencia consulta `ACT-04` y resultados urgentes (`ACT-14`) las 24 horas; ante cortes o fallos deben operar UPS, respaldos verificados y contingencia manual. |
| **Autenticación** | Cada usuario debe ingresar al HIS (`ACT-04`) e intranet (`ACT-11`) con cuenta individual en el IAM (`ACT-12`), sin cuentas compartidas y con MFA para perfiles privilegiados o externos. |
| **Autorización** | Bajo control por roles (RBAC), *Enfermería* registra signos vitales, *Laboratorio* carga resultados y solo *Administrador TI* modifica parámetros del servidor. |
| **Trazabilidad** | Una vez centralizados en `ACT-06`, los logs deben registrar usuario, equipo, módulo y hora sincronizada (NTP) ante consultas de historiales clínicos (`ACT-13`) fuera de horario. |
| **No repudio** | La firma autenticada de una orden quirúrgica o receta controlada queda asociada a la cuenta individual en registros íntegros no repudiables. |
| **Continuidad de servicios** | Frente a *ransomware* en estaciones clínicas (`ACT-01`), los respaldos offline 3-2-1 propuestos (`ACT-21`) permitirían restablecer primero Emergencia y Farmacia. |

#### 4.2.2 Relación con estándares y marcos verificados (2.2)

| Estándar / Marco | Cláusulas / Controles / Subcategorías verificadas | Aplicación al Hospital de Durán | Origen |
| --- | --- | --- | :-: |
| **ISO/IEC 27001:2022** | **Cl. 4** Contexto · **Cl. 5** Liderazgo · **Cl. 6** Planificación · **Cl. 7** Apoyo · **Cl. 8** Operación · **Cl. 9** Evaluación del desempeño · **Cl. 10** Mejora | Estructura el SGSI hospitalario: alcance (Cl. 4), comité y OSI (Cl. 5), gestión de riesgos (Cl. 6), recursos/capacitación (Cl. 7), operación de controles (Cl. 8), auditorías (Cl. 9) y mejora continua (Cl. 10). | 🟢 |
| **ISO/IEC 27002:2022** | **Org.:** `5.15`, `5.17`, `5.18` · **Personas:** `6.3` · **Físicos:** `7.2`, `7.7`, `7.11` · **Tec.:** `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.26`, `8.28` *(20 controles)* | Mapean salvaguardas de control de acceso, credenciales, concienciación, cuarto técnico, escritorio limpio, endpoints, antimalware, parches, configuración, respaldos, logs, redes, cifrado y seguridad web/código. | 🟢 |
| **NIST CSF 2.0 (2024)** | **GV:** `GV.RM-01`–`03` · **ID:** `ID.RA-01`, `03`–`06` · **PR:** `PR.AA-01`, `03`, `05`, `06`; `PR.AT-01`; `PR.DS-01`, `02`, `11`; `PR.PS-01`, `02`, `04`, `06`; `PR.IR-01`–`03` · **DE:** `DE.CM-01`, `03`, `09` · **RC:** `RC.RP-01`, `03`, `05` | Integra gobernanza de riesgos, identificación de amenazas, protección técnica/física, monitoreo continuo y recuperación verificada. | 🟢 |
| **CIS Controls v8.1 IG1** | `3.3`, `3.6`, `4.1`, `4.3`, `4.6`, `4.7`, `5.1`–`5.3`, `6.1`–`6.5`, `7.1`, `7.2`, `8.2`, `10.1`, `10.2`, `11.1`–`11.4`, `12.1`, `14.2` *(25 salvaguardas IG1)* | Línea base de higiene cibernética esencial de bajo costo. *(Nota: `12.2` y `16.1` corresponden a **IG2**, no a IG1.)* | 🟢 |
| **EGSI 3.0 (2024), LOPDP (2021) y su Reglamento (2023)** | Acuerdo `MINTEL-MINTEL-2024-0003` · Ley de datos personales · Decreto Ejecutivo Nro. `904` | Gobernanza en el sector público ecuatoriano (basada en ISO 2022) y protección de los datos de salud como datos sensibles. | 🟢 |

**Controles de ISO/IEC 27002:2022 utilizados** *(los nombres se muestran en inglés, como en la norma)*:

| N.° | Control | N.° | Control |
| --- | --- | --- | --- |
| `5.15` | Access control | `8.7` | Protection against malware |
| `5.17` | Authentication information | `8.8` | Management of technical vulnerabilities |
| `5.18` | Access rights | `8.9` | Configuration management |
| `6.3` | Information security awareness, education and training | `8.13` | Information backup |
| `7.2` | Physical entry | `8.15` | Logging |
| `7.7` | Clear desk and clear screen | `8.20` | Networks security |
| `7.11` | Supporting utilities | `8.22` | Segregation of networks |
| `8.1` | User endpoint devices | `8.24` | Use of cryptography |
| `8.2` | Privileged access rights | `8.26` | Application security requirements |
| `8.5` | Secure authentication | `8.28` | Secure coding |

#### 4.2.3 Diez medidas físicas y lógicas adecuadas al presupuesto (2.3) *(⚪ Juicio del analista)*

| # | Medida | Tipo | Implementación ajustada al presupuesto público | Costo relativo |
| :-: | --- | --- | --- | :-: |
| 1 | Acceso físico restringido y bitácora (`7.2`) | Física | Control de llaves del cuarto técnico y bitácora de ingresos (escalable a tarjeta). | Bajo |
| 2 | Protección eléctrica y ambiental (`7.11`) | Física | Mantenimiento de UPS, candados en PCs expuestas y control básico de temperatura. | Bajo–Medio |
| 3 | Bloqueo automático y escritorio limpio (`7.7` / `4.3`) | Física/Lógica | Políticas GPO (5 min en PCs, 2 min en tablets) y señalética de escritorio limpio. | Muy bajo |
| 4 | Cuentas únicas, bajas y MFA (`5.17`, `5.18`, `8.5` / `5.2`, `6.3`, `6.5`) | Lógica | Retirar cuentas compartidas, desactivar inactivas (45 días) y activar MFA TOTP gratuito. | Muy bajo |
| 5 | Respaldos 3-2-1 aislados (`8.13` / `11.1–11.4`) | Lógica | Respaldo diario automatizado, disco offline cifrado rotativo y copia externa cifrada con prueba trimestral. | Bajo–Medio |
| 6 | Antimalware y parches mensuales (`8.7`, `8.8` / `7.1–7.2`, `10.1–10.2`) | Lógica | Firmas automáticas actualizadas y ventana mensual fija para parches críticos. | Bajo |
| 7 | Hardening y cuentas por defecto (`8.9` / `4.1`, `4.7`) | Lógica | Desactivar servicios innecesarios, cambiar claves de fábrica y usar checklist anual. | Muy bajo |
| 8 | Segmentación LAN y Wi-Fi (`8.20`, `8.22` / `12.1`) | Lógica | Reutilizar switches/APs administrables para VLANs y SSID de invitados aislado (WPA2/WPA3, sin WPS). | Bajo |
| 9 | Cifrado TLS y cifrado de disco móvil (`8.24`, `8.1` / `3.6`) | Lógica | HTTPS con certificados vigentes en portal y BitLocker/dm-crypt en las ~20 tablets. | Muy bajo |
| 10 | Logs centralizados y concienciación (`8.15`, `6.3` / `8.2`, `14.2`) | Lógica/Org. | Centralización *open source* (p. ej., Wazuh/rsyslog) + charlas semestrales antiphishing. | Bajo |

#### 4.2.4 Tabla relacional de controles (2.4)

La columna `Origen` es 🟣 porque las amenazas aplicadas y las vulnerabilidades son supuestos generados para el caso. Versión en [evidencias/04](../evidencias/04_tablas_controles_y_matriz_riesgos.md) y en [CSV](../evidencias/tabla-relacional-controles.csv).

| ID | Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002 / CIS IG1) | NIST CSF 2.0 | Origen |
| --- | --- | --- | --- | --- | --- | --- | :-: |
| `REL-01` | `ACT-07` BD clínica | Ataques a BD (SQLi / extracción) | Consultas no parametrizadas y privilegios excesivos | Compromiso masivo de datos sensibles | ISO `8.28`, `8.24`, `5.15` · CIS `3.3` *(IG2: `16.1`)* | `PR.DS-01`, `PR.AA-05`, `PR.PS-06` | 🟣 |
| `REL-02` | `ACT-13` / `ACT-07` | Malware (*ransomware*) | Falta de parches y respaldos conectados | Parálisis asistencial y secuestro de datos | ISO `8.7`, `8.13` · CIS `10.1`, `10.2`, `11.2–11.4` | `PR.DS-11`, `PR.PS-02`, `RC.RP-03` | 🟣 |
| `REL-03` | `ACT-12` IAM | Phishing y robo de credenciales | Claves débiles/compartidas, sin MFA | Suplantación y acceso a módulos críticos | ISO `5.17`, `8.5`, `6.3` · CIS `5.2`, `6.3`, `6.5`, `14.2` | `PR.AA-01`, `PR.AA-03`, `PR.AT-01` | 🟣 |
| `REL-04` | `ACT-10` Portal web | Ataques a servicios web | Validación insuficiente y TLS débil | Alteración de turnos o caída ciudadana | ISO `8.26`, `8.28`, `8.24` · CIS `4.1`, `4.6`, `6.3` | `PR.DS-02`, `PR.PS-01`, `PR.PS-06` | 🟣 |
| `REL-05` | `ACT-04` Servidor HIS | Fallas de configuración / parches | Servicios innecesarios y cuentas por defecto | Ejecución remota o caída hospitalaria | ISO `8.8`, `8.9` · CIS `4.1`, `4.7`, `7.1`, `7.2` | `PR.PS-01`, `PR.PS-02`, `ID.RA-01` | 🟣 |
| `REL-06` | `ACT-16` Red LAN | Acceso no autorizado / lateral | LAN plana sin VLAN ni control de puertos | Propagación rápida de malware | ISO `8.20`, `8.22` · CIS `12.1` *(IG2: `12.2`)* | `PR.IR-01`, `DE.CM-01` | 🟣 |
| `REL-07` | `ACT-17` Wi-Fi staff | Interceptación inalámbrica | Clave compartida, WPS activo | Escucha o intrusión a la LAN | ISO `8.20`, `8.22`, `8.24` · CIS `12.1`, `4.7` *(IG2: `12.2`)* | `PR.IR-01`, `PR.DS-02` | 🟣 |
| `REL-08` | `ACT-01` PCs clínicas | Accesos no autorizados / error | Sesiones abiertas sin bloqueo | Exposición o alteración de registros | ISO `7.7`, `5.15`, `8.1` · CIS `4.3`, `3.3` | `PR.AA-05`, `PR.AA-06` | 🟣 |
| `REL-09` | `ACT-04`/`07`/`12` | Pérdida / daño físico-ambiental | Acceso con llave sin bitácora / UPS | Daño de hardware o caída prolongada | ISO `7.2`, `7.11` · CIS `11.1` | `PR.AA-06`, `PR.IR-02`, `PR.IR-03` | 🟣 |
| `REL-10` | `ACT-20` Tablets | Pérdida o robo de equipo | Sin cifrado de disco ni MDM | Fuga de datos fuera del hospital | ISO `8.1`, `8.24` · CIS `3.6`, `4.3` | `PR.DS-01`, `PR.AA-03` | 🟣 |
| `REL-11` | `ACT-06` Logs/Respaldos | Pérdida de trazabilidad | Logs dispersos sin integridad | Imposible auditar o investigar | ISO `8.15`, `8.13` · CIS `8.2`, `11.3` | `PR.PS-04`, `DE.CM-03`, `DE.CM-09` | 🟣 |
| `REL-12` | `ACT-09` BD admin | Abuso de privilegios / ing. social | Cuentas inactivas sin revocar | Acceso persistente o fuga | ISO `5.18`, `8.2` · CIS `5.1`, `5.3`, `6.1`, `6.2` | `PR.AA-01`, `PR.AA-05` | 🟣 |

#### 4.2.5 Justificación de controles prioritarios *(⚪ Juicio del analista)*

Incluye los cuatro riesgos críticos (`R-01` a `R-04`) y los dos altos de impacto 5 (`R-05` y `R-06`).

| Riesgo | Control seleccionado | Por qué este control y no otra alternativa más costosa | Costo / Esfuerzo | Brecha que cierra |
| --- | --- | --- | :-: | --- |
| `R-01` (`20`) | Respaldo offline 3-2-1 + antimalware/parches | Permite recuperar sin pagar rescate; un SOC 24/7 o XDR comercial multiplica el gasto sin sustituir la copia aislada. | Bajo–Medio / Medio | Ausencia de copia offline/inmutable (`ACT-21`). |
| `R-02` (`20`) | MFA TOTP + concienciación antiphishing | Frena el uso de claves robadas; un *sandboxing/SOAR* costoso no suple la falta de segundo factor. | Muy bajo / Bajo | Autenticación solo con usuario y clave (`ACT-12`). |
| `R-03` (`16`) | Cuentas únicas, claves robustas y bloqueo | Corrige la causa raíz con funciones nativas del IAM; un PAM/SSO empresarial es desproporcionado en fase IG1. | Muy bajo / Bajo–Medio | Claves compartidas entre turnos y cuentas huérfanas. |
| `R-04` (`16`) | Validación de entradas, hardening y TLS | Corrige las fallas en origen; un WAF por hardware agrega costo sin eliminar errores del código. | Bajo / Medio | Falta de validación en el servidor y de hardening web (`ACT-10`). |
| `R-05` (`15`) | RBAC de mínimo privilegio + consultas preparadas + auditoría | Reduce SQLi y sobreexposición con funciones de la propia base; un DAM comercial es demasiado caro para empezar. | Bajo / Medio | Privilegios excesivos y falta de trazabilidad SQL (`ACT-07`). |
| `R-06` (`15`) | Bloqueo automático GPO + revisión trimestral | Se despliega sin licencias nuevas; biometría en unas 90 PCs exigiría una inversión alta. | Muy bajo / Bajo | Sesiones desbloqueadas y permisos obsoletos (`ACT-01`). |

---

#### 4.2.6 Políticas internas y gestión del riesgo (2.2) *(⚪ Juicio del analista)*

Como parte del modelo se **proponen** estas políticas internas; no describen las políticas reales del hospital.

| Política propuesta | Regla principal | Control ISO 27002 |
| --- | --- | :-: |
| Control de acceso y cuentas | Cuenta individual, mínimo privilegio y baja inmediata al salir o rotar. | `5.15`, `5.18` |
| Contraseñas y autenticación | Claves no compartidas y MFA en accesos administrativos y externos. | `5.17`, `8.5` |
| Respaldo y recuperación | Copia diaria, una copia aislada y prueba de restauración trimestral. | `8.13` |
| Puesto de trabajo | Bloqueo automático de pantalla y escritorio limpio. | `7.7` |
| Concienciación | Charla semestral sobre *phishing* e ingeniería social. | `6.3` |
| Registro y revisión | Conservar los eventos y revisar periódicamente los accesos. | `8.15` |

**Gestión del riesgo:** se sigue el ciclo identificar, analizar (`P × I`), priorizar, tratar (mitigar, transferir, aceptar o evitar) y revisar. La matriz se actualiza al menos una vez al año o ante cambios importantes.

---

### 4.3 Sección 3 — Gestión del riesgo, amenazas y vulnerabilidades

#### 4.3.1 Amenazas internas y externas aplicadas (3.1) *(⚪ Juicio del analista)*

| # | Amenaza | Tipo | Aplicación al Hospital de Durán |
| :-: | --- | --- | --- |
| 1 | Malware (*ransomware*) | Externa/Mixta | Cifrado de BD clínica (`ACT-07`) o PCs (`ACT-01`), paralizando atención. |
| 2 | Phishing | Externa | Suplantación del MSP/soporte para robar credenciales IAM (`ACT-12`). |
| 3 | Accesos no autorizados | Interna/Externa | Consulta indebida en sesiones abiertas o permisos no revocados. |
| 4 | Pérdida de información | Interna/Accidental | Extravío de tablets sin cifrar (`ACT-20`) o respaldos no verificados. |
| 5 | Robo de credenciales | Externa/Interna | Compromiso de claves compartidas entre turnos (`ACT-04`, `ACT-12`). |
| 6 | Ingeniería social | Externa | Suplantación telefónica para restablecer claves o extraer listados (`ACT-15`). |
| 7 | Errores humanos | Interna | Fallos de digitación en Farmacia (`ACT-08`) o borrado accidental. |
| 8 | Malas configuraciones | Interna | Servicios innecesarios y valores por defecto en servidores. |
| 9 | Ataques web y a BD | Externa/Interna | Explotación de `ACT-10` (XSS/sesiones) o SQLi en `ACT-07`. |
| 10 | Interceptación Wi-Fi | Externa/Interna | Escucha o intrusión en `ACT-17` (clave compartida / WPS activo). |
| 11 | Indisponibilidad externa / LAN plana | Externa/Mixta | Caída del único ISP/nube (`ACT-05`, `ACT-21`) o movimiento lateral en `ACT-16`. |

#### 4.3.2 Perfiles de atacantes (3.2) *(⚪ Juicio del analista)*

| Perfil | Motivación | Capacidad | Vector típico |
| --- | --- | --- | --- |
| Interno negligente | Sin intención maliciosa | Baja | Sesiones abiertas, errores, adjuntos de *phishing*. |
| Interno malintencionado | Beneficio o resentimiento | Baja–Media | Abuso de privilegios y fuga de historiales (`ACT-13`). |
| Externo | Acceso o extracción puntual | Media–Alta | Portal web (`ACT-10`), *phishing* dirigido, Wi-Fi. |
| Ciberdelincuente | Extorsión / venta de datos | Alta | *Ransomware*, robo de credenciales, ataques a BD. |
| Bot automatizado | Explotación masiva | Media (auto.) | Escaneo de portal y fuerza bruta en login. |
| Competidor desleal | Ventaja informativa | Baja–Media | Ingeniería social sobre datos administrativos. |
| Oportunista | Aprovechar descuidos | Baja–Media | Equipos desbloqueados, claves por defecto, Wi-Fi. |

#### 4.3.3 Matriz de riesgos 5×5 (3.3)

**Escalas *(⚪ Juicio del analista)*:**

| Valor | Probabilidad (P) | Impacto (I) |
| :-: | --- | --- |
| 1 | Muy baja: requiere circunstancias excepcionales. | Insignificante: sin efecto apreciable en la atención. |
| 2 | Baja: podría ocurrir, pero rara vez. | Menor: molestia local que se corrige pronto. |
| 3 | Media: requiere una condición adicional (cercanía física o acceso previo). | Moderado: afecta un área o un servidor y es recuperable. |
| 4 | Alta: la debilidad está presente y la amenaza es frecuente o fácil de ejecutar. | Mayor: afecta varias áreas, la red o datos relevantes. |
| 5 | Muy alta: se espera que ocurra de forma repetida o ya está ocurriendo. | Catastrófico: detiene la atención crítica o expone datos de salud de forma masiva. |

**Nivel `NR = P × I`:** **🔴 Crítico `16–25`** · **🟠 Alto `10–15`** · **🟡 Moderado `5–9`** · **🟢 Bajo `1–4`**.

En `Origen`, 🟣 indica que el escenario de riesgo es generado. Los valores de P, I, el nivel, el tratamiento y el plazo son ⚪ juicio del analista. Versión en [evidencias/04](../evidencias/04_tablas_controles_y_matriz_riesgos.md) y en [CSV](../evidencias/matriz-riesgos.csv).

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Clasificación | Tratamiento | Plazo | Origen |
| --- | --- | --- | --- | :-: | :-: | :-: | --- | --- | --- | :-: |
| `R-01` | `ACT-07` / `ACT-13` | Malware (*ransomware*) | Sin copia offline ni EDR | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** respaldos 3-2-1, EDR/antimalware y parches | 0–30 días | 🟣 |
| `R-02` | `ACT-12` | Phishing | Sin MFA y baja concienciación | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** habilitar MFA TOTP y capacitación | 0–30 días | 🟣 |
| `R-03` | `ACT-12` / `ACT-04` | Robo de credenciales | Claves débiles/compartidas | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** cuentas únicas, claves robustas y bloqueo | 0–30 días | 🟣 |
| `R-04` | `ACT-10` | Ataques a servicios web | Validación insuficiente / sin WAF | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** validación server-side, TLS y revisión OWASP | 0–30 días | 🟣 |
| `R-05` | `ACT-07` | Ataques a bases de datos | Consultas sin parametrizar / permisos | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** mínimo privilegio RBAC y consultas preparadas | 1–3 meses | 🟣 |
| `R-06` | `ACT-13` / `ACT-01` | Accesos no autorizados | Sesiones abiertas / permisos viejos | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** bloqueo GPO y revisión trimestral | 0–30 días | 🟣 |
| `R-07` | `ACT-04` / `ACT-07` | Fallas de configuración | Servicios y valores por defecto | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** hardening, control de cambios y parches | 1–3 meses | 🟣 |
| `R-08` | `ACT-17` | Interceptación Wi-Fi | Clave compartida / WPS activo | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** WPA2/WPA3 y aislamiento · **Evitar:** sin WPS | 1–3 meses | 🟣 |
| `R-09` | `ACT-20` / `ACT-06` | Pérdida de información | Tablets sin cifrado / sin pruebas | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** cifrado de disco y pruebas de restauración | 1–3 meses | 🟣 |
| `R-10` | `ACT-16` | Propagación lateral LAN | LAN plana sin VLAN ni control | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** segmentación VLAN, ACL y puertos apagados | 3–6 meses | 🟣 |
| `R-11` | `ACT-09` / `ACT-15` | Ingeniería social | Sin verificación en soporte | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** protocolo de verificación y capacitación | 3–6 meses | 🟣 |
| `R-12` | `ACT-01` / `ACT-08` | Errores humanos | Falta de validaciones y sobrecarga | 4 | 2 | **8** | 🟡 Moderado | **Mitigar:** validaciones de interfaz y doble chequeo | 3–6 meses | 🟣 |
| `R-13` | `ACT-05` / `ACT-21` | Indisponibilidad externa | Único proveedor sin SLA | 2 | 4 | **8** | 🟡 Moderado | **Transferir:** SLA contractual ISP/nube | 3–6 meses | 🟣 |
| `R-14` | `ACT-18` *(propuesto)* | Saturación Wi-Fi invitados | Al implementarla: ancho de banda sin límite | 2 | 2 | **4** | 🟢 Bajo | **Aceptar:** riesgo residual bajo con la red aislada | 3–6 meses | 🟣 |

**Justificación de probabilidad e impacto *(⚪ Juicio del analista)*.** No existen datos históricos del hospital; los valores se estiman a partir de las carencias supuestas en el escenario y, para *ransomware*, de ENISA (2023).

| ID | P | Por qué esa probabilidad | I | Por qué ese impacto |
| --- | :-: | --- | :-: | --- |
| `R-01` | 4 | *Ransomware* es frecuente en salud (ENISA, 2023) y no hay EDR ni copia aislada. | 5 | Detiene la atención y puede perder historias clínicas. |
| `R-02` | 4 | El correo llega a todo el personal y no hay MFA ni capacitación. | 5 | El IAM abre el acceso a todos los sistemas. |
| `R-03` | 4 | Claves compartidas entre turnos y sin bloqueo por intentos. | 4 | Acceso limitado a los permisos de la cuenta robada. |
| `R-04` | 4 | El portal está expuesto a internet las 24 horas y sin WAF. | 4 | Afecta citas y datos del portal, no toda la atención. |
| `R-05` | 3 | Requiere llegar antes a la aplicación o a la red interna. | 5 | La base clínica concentra los datos de salud. |
| `R-06` | 3 | Requiere presencia física o ser usuario interno. | 5 | Expone datos sensibles protegidos por la LOPDP. |
| `R-07` | 4 | No hay un proceso de endurecimiento ni revisión de valores de fábrica. | 3 | Compromete un servidor y suele requerir otro paso para escalar. |
| `R-08` | 3 | Requiere estar dentro del alcance de la señal. | 4 | Da entrada a una LAN sin segmentar. |
| `R-09` | 3 | Las tablets se mueven entre áreas y las copias no se prueban. | 4 | Fuga o pérdida de parte de la información clínica. |
| `R-10` | 3 | Requiere haber comprometido antes un equipo. | 4 | Puede extenderse entre varias áreas. |
| `R-11` | 3 | El soporte no verifica identidades, pero exige un engaño dirigido. | 3 | Afecta listados y trámites administrativos. |
| `R-12` | 4 | Digitación manual con alta carga de trabajo. | 2 | Suele detectarse y corregirse en el mismo proceso. |
| `R-13` | 2 | Los cortes prolongados del proveedor son poco frecuentes. | 4 | Deja sin portal ni copia externa; los sistemas internos siguen. |
| `R-14` | 2 | Solo existirá cuando se implemente la red de invitados. | 2 | Afecta únicamente al servicio de visitantes. |

#### 4.3.4 Mapa de calor 5×5 (3.3) *(⚪ Juicio del analista)*

| Probabilidad ↓ \ Impacto → | `I = 1` | `I = 2` | `I = 3` | `I = 4` | `I = 5` |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`P = 5`** | `5` (🟡) | `10` (🟠) | `15` (🟠) | `20` (🔴) | `25` (🔴) |
| **`P = 4`** | `4` (🟢) | `8` (🟡) **`R-12`** | `12` (🟠) **`R-07`** | `16` (🔴) **`R-03`, `R-04`** | `20` (🔴) **`R-01`, `R-02`** |
| **`P = 3`** | `3` (🟢) | `6` (🟡) | `9` (🟡) **`R-11`** | `12` (🟠) **`R-08`, `R-09`, `R-10`** | `15` (🟠) **`R-05`, `R-06`** |
| **`P = 2`** | `2` (🟢) | `4` (🟢) **`R-14`** | `6` (🟡) | `8` (🟡) **`R-13`** | `10` (🟠) |
| **`P = 1`** | `1` (🟢) | `2` (🟢) | `3` (🟢) | `4` (🟢) | `5` (🟡) |

#### 4.3.5 Priorización justificada y horizontes de ejecución (3.4) *(⚪ Juicio del analista)*

- **Criterios:** (1) **Nivel `NR`** (`16–25` primero), (2) **impacto asistencial/LOPDP** (continuidad 24/7 y datos sensibles), (3) **costo/esfuerzo** (*quick wins* inmediatos antes de proyectos de red estructurales).

Requieren **atención inmediata** `R-01`, `R-02`, `R-03`, `R-04` y `R-06`. Los demás se gestionan en plazos posteriores con controles preventivos, correctivos o de monitoreo, según la última columna.

| Orden | Riesgo (`NR`) | Por qué va en esta posición | Tipo de control |
| :-: | --- | --- | --- |
| 1 | `R-01` (20) | Máximo nivel y puede detener toda la atención. | Preventivo y correctivo |
| 2 | `R-02` (20) | Mismo nivel; el MFA es barato y protege todos los accesos. | Preventivo |
| 3 | `R-03` (16) | Se resuelve con funciones del directorio y complementa a `R-02`. | Preventivo y de monitoreo |
| 4 | `R-04` (16) | Expuesto a internet; corregir código requiere más esfuerzo que `R-03`. | Preventivo y correctivo |
| 5 | `R-06` (15) | Se adelanta a `R-05`: el bloqueo de sesión casi no tiene costo. | Preventivo y de monitoreo |
| 6 | `R-05` (15) | Mismo nivel, pero exige cambios controlados en la base y el código. | Preventivo y de monitoreo |
| 7 | `R-07` (12) | El más probable de los riesgos de nivel 12. | Preventivo y correctivo |
| 8 | `R-08` (12) | Reconfigurar la Wi-Fi es rápido y cierra una entrada a la LAN. | Preventivo |
| 9 | `R-09` (12) | Cifrar tablets y probar copias requiere poca inversión. | Preventivo y correctivo |
| 10 | `R-10` (12) | Segmentar la red exige diseño y ventanas sin cortar la atención. | Preventivo y de monitoreo |
| 11 | `R-11` (9) | Impacto administrativo; se corrige con un procedimiento. | Preventivo |
| 12 | `R-12` (8) | Frecuente, pero de impacto menor y corregible. | Preventivo y correctivo |
| 13 | `R-13` (8) | Poco probable; se transfiere al renovar el contrato. | Correctivo y de monitoreo |
| 14 | `R-14` (4) | Bajo y sobre una red aún no implementada; se acepta. | De monitoreo |

| Horizonte | Riesgos | Justificación | Estrategia predominante |
| --- | --- | --- | --- |
| **`0–30 días`** | `R-01`, `R-02`, `R-03`, `R-04`, `R-06` (`5`) | Cubre los **4 críticos** y `R-06` (alto impacto LOPDP, cierre inmediato con GPO a costo muy bajo). | Mitigar (preventivo, correctivo y monitoreo) |
| **`1–3 meses`** | `R-05`, `R-07`, `R-08`, `R-09` (`4`) | Requieren cambios controlados en BD/código, hardening, Wi-Fi WPA2/WPA3 sin WPS y cifrado/pruebas de restauración. | Mitigar y Evitar (WPS) |
| **`3–6 meses`** | `R-10`, `R-11`, `R-12`, `R-13`, `R-14` (`5`) | Segmentación VLAN planificada, cultura/procesos, transferencia vía SLA y aceptación de riesgo residual aislado. | Mitigar, Transferir y Aceptar |

---

## 5. Conclusiones Parciales

1. El uso de información pública del **Hospital General Dr. Enrique Ortega Moreira de Durán** junto con el sistema de etiquetas (`🟢`, `🟣`, `🟢🟣`, `⚪`) y el registro de procedencia permitió elaborar una línea base hospitalaria realista y trazable, que distingue los hechos públicos de los supuestos académicos sin incluir información reservada.
2. El inventario de **21 activos** en las nueve categorías exigidas (escala CID `1–3`) evidenció que **71,4% son prioritarios** (**4 Críticos `9/9`** y **11 Altos `7–8`**), concentrándose la mayor criticidad en el servidor HIS, la base de datos clínica, el sistema IAM y los historiales médicos.
3. La articulación verificada entre **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0**, **CIS Controls v8.1 IG1**, **EGSI 3.0** y el **Reglamento General de la LOPDP** permitió seleccionar **10 medidas físicas y lógicas** viables para el presupuesto de un hospital público, priorizando soluciones nativas y de código abierto antes que plataformas comerciales complejas.
4. La matriz de riesgos `5×5` identificó **14 riesgos** (**4 Críticos**, **6 Altos**, **3 Moderados** y **1 Bajo**), orientando el horizonte inmediato (`0–30 días`) hacia *ransomware*, *phishing*, robo de credenciales, exposición web y accesos no autorizados en sesiones clínicas, y preparando el terreno para las Entregas 02 (Web), 03 (BD) y 04 (Redes LAN/Wi-Fi y Propuesta Final).

---

## 6. Bibliografía (Norma APA 7.ª Edición — Referencias ≤ 5 años)

Asamblea Nacional del Ecuador. (2021, 26 de mayo). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial N.° 459 (Quinto Suplemento). https://www.finanzaspopulares.gob.ec/wp-content/uploads/2021/07/ley_organica_de_proteccion_de_datos_personales.pdf

Center for Internet Security. (2024, 26 de junio). *CIS Critical Security Controls version 8.1*. https://www.cisecurity.org/controls/v8-1

European Union Agency for Cybersecurity. (2023, 5 de julio). *ENISA threat landscape: Health sector*. https://www.enisa.europa.eu/publications/health-threat-landscape

International Organization for Standardization, & International Electrotechnical Commission. (2022a, octubre). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization, & International Electrotechnical Commission. (2022b, febrero). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652

Ministerio de Salud Pública del Ecuador. (2022a, 13 de octubre). *Hospital General Dr. Enrique Ortega Moreira abrirá sus puertas a la comunidad de Durán*. https://www.salud.gob.ec/hospital-general-dr-enrique-ortega-moreira-abrira-sus-puertas-a-la-comunidad-de-duran/

Ministerio de Salud Pública del Ecuador. (2022b, 30 de octubre). *307 ofertas laborales en el Hospital General Dr. Enrique Ortega Moreira de Durán*. https://www.salud.gob.ec/307-ofertas-laborales-en-el-hospital-general-dr-enrique-ortega-moreira-de-duran/

Ministerio de Salud Pública del Ecuador. (2022c, 23 de diciembre). *Inició la fase II de la apertura del Hospital de Durán*. https://www.salud.gob.ec/inicio-la-fase-ii-de-la-apertura-del-hospital-de-duran/

Ministerio de Salud Pública del Ecuador. (2024, 29 de enero). *Hospital de Durán del MSP inauguró su Centro Gineco Obstétrico*. https://www.salud.gob.ec/hospital-de-duran-del-msp-inauguro-su-centro-gineco-obstetrico/

Ministerio de Salud Pública del Ecuador. (2026, 28 de noviembre). *El Gobierno Nacional amplía la capacidad de diálisis en Guasmo Sur y Durán para atender a 564 pacientes en Guayas*. https://www.salud.gob.ec/el-gobierno-nacional-amplia-la-capacidad-de-dialisis-en-guasmo-sur-y-duran-para-atender-a-564-pacientes-en-guayas/

Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024a). *Instructivo: Control de los avances en la implementación del EGSI V3.0 – Sector público* (Versión 1.1). https://www.gobiernoelectronico.gob.ec/wp-content/uploads/2024/03/INSTRUCTIVO-Control-de-Avances-Implementacion-del-EGSI-V3.pdf

Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024b). *Plan de evaluación interna EGSI V3* [Formato]. https://www.gobiernoelectronico.gob.ec/wp-content/uploads/2024/08/FOR-PLAN-EVALUACION-INTERNA-EGSIV3.docx

National Institute of Standards and Technology. (2024, 26 de febrero). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

Presidencia de la República del Ecuador. (2023, 13 de noviembre). *Decreto Ejecutivo Nro. 904: Reglamento General a la Ley Orgánica de Protección de Datos Personales*. Registro Oficial N.° 435 (Tercer Suplemento). https://www.spdp.gob.ec/wp-content/uploads/2026/09/03-Reglamento-General-de-la-Ley-Organica-de-Proteccion-de-Datos-Personales-2023.pdf

---

## 7. Anexos

| Anexo | Archivo en el repositorio | Descripción |
| --- | --- | --- |
| **Anexo A** | [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) | Diagrama general inicial (Mermaid), controles existentes vs. inexistentes y leyenda 🟢/🟣 (1.5). |
| **Anexo B** | [03_diagrama_general_entorno_inicial.drawio](../evidencias/03_diagrama_general_entorno_inicial.drawio) y [PNG](../evidencias/03_diagrama_general_entorno_inicial.png) | Versión editable en Draw.io e imagen del diagrama general inicial (1.5). |
| **Anexo C** | [tabla-relacional-controles.csv](../evidencias/tabla-relacional-controles.csv) | Tabla relacional de 12 registros con controles verificados ISO 27002:2022, CIS v8.1 IG1 y NIST CSF 2.0 (2.4). |
| **Anexo D** | [matriz-riesgos.csv](../evidencias/matriz-riesgos.csv) | Matriz de riesgos `5×5` con los 14 riesgos (`R-01`–`R-14`), tratamiento, plazo y origen (3.3). |
| **Anexo E** | [05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) | Registro de procedencia: tabla de datos públicos (🟢), datos generados (🟣) y reglas de generación. |
| **Anexo F** | [inventario-activos-cia.csv](../evidencias/inventario-activos-cia.csv) | Inventario de 21 activos en escala CID `1–3` con justificación y `Origen del dato` (1.3–1.4). |
| **Anexo G** | [DIAPOSITIVAS_AVANCE_01.pdf](../presentacion/DIAPOSITIVAS_AVANCE_01.pdf) | 10 diapositivas de apoyo para la exposición de la Entrega 01. |
| **Anexo H** | [GUION_EXPOSICION_AVANCE_01.md](../guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado (unos 6 minutos) para la grabación del video de avance. |
| **Anexo I** | [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md) | Tabla relacional, justificación de controles, matriz de riesgos, mapa de calor y priorización (2.4 y Sección 3). |
