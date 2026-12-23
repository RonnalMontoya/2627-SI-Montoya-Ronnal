# Informe de Avance — Entrega 01: Fundamentos y Riesgos

## Portada / Ficha Técnica (Formato UEA)

| Campo | Valor |
| --- | --- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Unidad de Organización Curricular** | Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica N.°** | Guía de Prácticas #01 — Entrega Parcial 01 (Secciones 1, 2 y 3) |
| **Periodo Académico** | `[Por completar]` |
| **Ambiente** | Escritorio / Análisis documental controlado `[Por completar detalle si aplica]` |
| **Docente** | `[Por completar]` |
| **Estudiante / Equipo** | Montoya Ronnal `[Indicar integrantes adicionales si es grupal, máx. 3]` |
| **Organización de estudio (anonimizada)** | **Hospital General "HG-Durán"** *(basado en información pública del Hospital General Dr. Enrique Ortega Moreira de Durán — MSP Ecuador)* |
| **Fecha de elaboración** | 22 de diciembre de 2026 |

> **Declaración ética, legal y de alcance:**  
> Esta entrega es **exclusivamente documental**. No se ejecutaron escaneos, pruebas activas, accesos ni verificaciones sobre sistemas reales. No contiene contraseñas, credenciales, datos personales de pacientes o funcionarios, información reservada ni diagramas internos de la institución real. Toda arquitectura, inventario de equipos, cantidades de usuarios y parámetros técnicos son ficticios y de referencia académica.

---

## Convención de Etiquetas de Datos

Para garantizar trazabilidad entre hechos públicos verificables y supuestos académicos, todo dato, tabla y diagrama de este informe emplea las siguientes etiquetas:

| Etiqueta | Significado | Alcance de uso |
| --- | --- | --- |
| 🟢 **Público verificado** | Dato consultado en fuentes oficiales o públicas accesibles (p. ej., `salud.gob.ec`, `goberguayas.gob.ec`, registros oficiales). | Hechos generales verificables sin acceso interno; respaldados en la Bibliografía. |
| 🟣 **Generado** | Elemento ficticio, simulado o de referencia creado para fines académicos. | Nombres lógicos de servidores, zonas de red, cantidades aproximadas de equipos, sistemas modelados. |
| 🟢🟣 **Mixto** | Combinación de un hecho público verificado con modelado académico complementario. | Áreas hospitalarias reales (p. ej., *Emergencia*, *Farmacia*) asociadas a activos tecnológicos hipotéticos. |
| ⚪ **Juicio del analista** | Valoración técnica, criterio profesional o estimación cualitativa. | Puntajes CIA, probabilidad, impacto, clasificación de riesgos, priorización y recomendaciones de controles. |

---

## 1. Introducción

La protección de la información en instituciones de salud constituye un reto crítico porque converge la sensibilidad legal de los datos clínicos con la necesidad estricta de continuidad asistencial. A diferencia de otros sectores donde una interrupción temporal afecta únicamente procesos administrativos, en un hospital la indisponibilidad o alteración de sistemas de información, resultados diagnósticos o inventarios de farmacia puede repercutir directamente en la seguridad del paciente (European Union Agency for Cybersecurity [ENISA], 2023). Según el reporte sectorial de ENISA (2023), el sector salud concentra incidentes de alto impacto impulsados por *ransomware*, robo de credenciales, fallas de configuración y explotación de servicios expuestos, lo que exige enfoques estructurados de gestión del riesgo y controles defensivos en profundidad.

Desde el punto de vista metodológico, los estándares internacionales actualizados ofrecen la base para diseñar controles proporcionales al contexto organizacional. La norma **ISO/IEC 27001:2022** define los requisitos para establecer, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en riesgos (International Organization for Standardization [ISO] & International Electrotechnical Commission [IEC], 2022a), complementada por el catálogo de controles de **ISO/IEC 27002:2022**, que organiza salvaguardas organizacionales, de personas, físicas y tecnológicas (ISO & IEC, 2022b). De forma articulada, el **NIST Cybersecurity Framework (CSF) 2.0** incorpora la función transversal *Govern* junto con *Identify, Protect, Detect, Respond* y *Recover*, facilitando la alineación entre gobernanza, gestión del riesgo y resiliencia operativa (National Institute of Standards and Technology [NIST], 2024).

En el contexto público ecuatoriano, el **Esquema Gubernamental de Seguridad de la Información (EGSI 3.0)**, expedido mediante el Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003, actualiza el marco obligatorio para entidades del Estado alineándolo con ISO/IEC 27001:2022 e ISO/IEC 27002:2022, incluyendo la designación de un Oficial de Seguridad de la Información (OSI) y la conformación de un comité interno (Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL], 2024). Adicionalmente, los datos relativos a la salud están catalogados como **datos sensibles** por la **Ley Orgánica de Protección de Datos Personales (LOPDP)**, que impone secreto profesional, restricciones de tratamiento y medidas reforzadas de seguridad física y digital (Asamblea Nacional del Ecuador, 2021).

**Justificación:** Este primer avance establece la línea base de la Guía de Prácticas #01 mediante la caracterización de un entorno hospitalario anonimizado —**Hospital General "HG-Durán"**—, el análisis de fundamentos y estándares aplicables, y la construcción de una matriz inicial de riesgos. Este diagnóstico documental servirá como insumo directo para las fases técnicas posteriores de seguridad web (Entrega 02), bases de datos (Entrega 03) y redes LAN/Wi-Fi más propuesta integral final (Entrega 04).

---

## 2. Desarrollo

### Escenario y procedimiento metodológico

- **Tipo de escenario:** Práctica experimental de escritorio (fuentes documentales públicas como referencia contextual + modelado académico controlado).
- **Ubicación geográfica de referencia:** 🟢 Cantón Durán, provincia del Guayas, Ecuador (km 2,5 vía Durán-Tambo).
- **Procedimiento aplicado:**
  1. Revisión de información pública oficial del Ministerio de Salud Pública (MSP) sobre servicios y capacidad general del establecimiento de referencia.
  2. Anonimización del caso bajo la denominación **Hospital General "HG-Durán"** y etiquetado explícito de cada dato (🟢 / 🟣 / 🟢🟣 / ⚪).
  3. Levantamiento conceptual de activos en las nueve categorías exigidas por la guía, valoración cualitativa CIA (escala 1–5) y elaboración de un diagrama arquitectónico de referencia en Mermaid.
  4. Mapeo de principios, marcos normativos (ISO/IEC 27001/27002:2022, NIST CSF 2.0, EGSI 3.0 y LOPDP) y controles físicos/lógicos.
  5. Identificación de amenazas y perfiles de atacantes, estimación de probabilidad × impacto y priorización de riesgos para tratamiento.

---

### 2.1 Actividad 1 — Caracterización del entorno organizacional y activos de información

#### 1.1 Selección del entorno organizacional
🟢 **Entidad de referencia pública:** Establecimiento público de salud de segundo nivel de atención perteneciente al Ministerio de Salud Pública (MSP) del Ecuador en el cantón Durán (Hospital General Dr. Enrique Ortega Moreira).  
🟣 **Caso anonimizado para la práctica:** **Hospital General "HG-Durán"**, concebido como entorno organizacional académico y controlado.

#### 1.2 Contexto general de la organización

| Aspecto | Descripción | Origen del dato |
| --- | --- | :-: |
| **Nombre ficticio / anonimizado** | Hospital General "HG-Durán" *(referencia contextual: Hospital General Dr. Enrique Ortega Moreira de Durán)* | 🟣 |
| **Actividad principal** | Prestación pública de servicios de salud de segundo nivel de atención del MSP (consulta externa, emergencia, hospitalización, centro quirúrgico/gineco-obstétrico, diagnóstico y rehabilitación). | 🟢 |
| **Cobertura / capacidad de referencia** | Proyección aproximada de atención a ~500 000 habitantes de Durán y cantones vecinos; diseño contemplando ~120 camas de hospitalización. | 🟢 |
| **Número aproximado de usuarios** | ~420 usuarios internos hipotéticos (personal médico, enfermería, diagnóstico, farmacia, administrativo y TI) y flujo externo variable de pacientes/ciudadanos que acceden al portal informativo y de citas. | 🟣 |
| **Áreas o departamentos** | *Asistenciales:* Consulta Externa, Emergencia, Hospitalización, Centro Quirúrgico y Gineco-Obstétrico. *Diagnóstico y apoyo:* Laboratorio Clínico, Imagenología (rayos X/ecografía), Medicina Transfusional, Endoscopía, Farmacia y Rehabilitación. *Gestión:* Dirección, Estadística/Admisión, Talento Humano, Área Administrativa/Bodega y Unidad de TI. | 🟢🟣 |
| **Servicios tecnológicos utilizados** | Correo institucional, directorio centralizado de usuarios, ofimática, impresión compartida, conectividad LAN/Wi-Fi segmentada (referencia), respaldos y soporte de mesa de ayuda. | 🟣 |
| **Sistemas de información principales** | Sistema de gestión hospitalaria ficticio (HIS), portal web de información y citas, intranet administrativa, sistema de laboratorio/imagenología (LIS/RIS ficticio), sistema de farmacia e inventario, e IAM centralizado. | 🟣 |
| **Conectividad interna y externa** | Red LAN cableada segmentada lógicamente por zonas (asistencial, diagnóstico, administrativa y servidores), red inalámbrica separada (staff vs. invitados), DMZ para servicios web y enlace de internet simulado mediante firewall perimetral. | 🟣 |
| **Necesidades de protección** | Resguardar confidencialidad de datos sensibles de salud (LOPDP), integridad de diagnósticos y prescripciones, disponibilidad continua (24/7 en Emergencia y Hospitalización), trazabilidad de accesos y continuidad ante fallos o ataques. *(Priorización: ⚪ Juicio del analista)* | 🟢🟣 |

#### 1.3 y 1.4 Identificación y clasificación de activos de información (CID, escala 1–3)

Se utilizó una escala cualitativa de **1 a 3** para valorar **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)**: `1` = Bajo · `2` = Medio · `3` = Alto/Crítico. El **Total** (`C + I + D`, rango `3–9`) define la criticidad:

- **9:** `Crítico` (exposición máxima simultánea en C, I y D)
- **7–8:** `Alto`
- **5–6:** `Medio`
- **3–4:** `Bajo`

*(Nota: la columna `Origen del dato` indica únicamente `🟢`, `🟣` o `🟢🟣`. Todas las valoraciones CID, totales, criticidades y justificaciones corresponden a **⚪ Juicio del analista**. El detalle de fuentes y plausibilidad se documenta en [evidencias/05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) y en formato tabular en [evidencias/inventario-activos-cia.csv](../evidencias/inventario-activos-cia.csv).)*

| ID | Categoría | Activo (referencia) | C | I | D | Total | Criticidad | Justificación (⚪) | Origen del dato |
| --- | --- | --- | :-: | :-: | :-: | :-: | --- | --- | :-: |
| ACT-01 | Equipos | Estaciones de trabajo clínicas (~90 PCs ficticias) | 2 | 3 | 3 | **8** | Alto | Sostienen el registro y consulta continua de atenciones médicas donde un error o caída frena la operación. | 🟢🟣 |
| ACT-02 | Equipos | Estaciones de trabajo administrativas (~45 PCs ficticias) | 2 | 2 | 2 | **6** | Medio | Manejan trámites administrativos importantes pero toleran interrupciones breves sin comprometer directamente al paciente. | 🟣 |
| ACT-03 | Equipos | Estaciones de diagnóstico e imagenología (~15 PCs ficticias) | 2 | 3 | 3 | **8** | Alto | Procesan estudios diagnósticos que exigen exactitud e inmediatez para decisiones clínicas oportunas. | 🟢🟣 |
| ACT-04 | Servidores | Servidor de aplicaciones clínicas (HIS ficticio) | 3 | 3 | 3 | **9** | **Crítico** | Centraliza la operación clínica diaria y su compromiso paraliza o expone todo el flujo asistencial. | 🟣 |
| ACT-05 | Servidores | Servidor web de portal de citas y consultas | 2 | 2 | 3 | **7** | Alto | Es la cara externa del servicio de citas y requiere disponibilidad constante e integridad de turnos. | 🟣 |
| ACT-06 | Servidores | Servidor de monitoreo, registros y respaldos | 2 | 3 | 2 | **7** | Alto | Resguarda la evidencia de auditoría y copias locales indispensables para detectar incidentes y recuperar servicios. | 🟣 |
| ACT-07 | Bases de datos | Base de datos clínica y de historias médicas | 3 | 3 | 3 | **9** | **Crítico** | Almacena datos sensibles de salud cuyo robo, alteración o pérdida tiene impacto clínico y legal máximo. | 🟢🟣 |
| ACT-08 | Bases de datos | Base de datos de farmacia, inventario y laboratorio | 2 | 3 | 3 | **8** | Alto | La exactitud y disponibilidad de stock y resultados evitan retrasos terapéuticos o errores de medicación. | 🟢🟣 |
| ACT-09 | Bases de datos | Base de datos administrativa y de usuarios | 2 | 2 | 2 | **6** | Medio | Contiene datos internos de gestión que requieren control pero admiten recuperación programada. | 🟣 |
| ACT-10 | Aplicaciones web | Portal web institucional y módulo de citas | 2 | 2 | 3 | **7** | Alto | Al estar expuesto a internet, su caída o manipulación afecta directamente el acceso ciudadano a citas. | 🟣 |
| ACT-11 | Aplicaciones web | Panel administrativo e intranet hospitalaria | 2 | 3 | 2 | **7** | Alto | Permite administrar agendas y permisos internos donde una alteración provoca desorden operativo serio. | 🟣 |
| ACT-12 | Sistemas de autenticación | Directorio centralizado e IAM (ficticio) | 3 | 3 | 3 | **9** | **Crítico** | Gobierna el acceso a todos los sistemas y su compromiso habilita suplantación o caída generalizada. | 🟣 |
| ACT-13 | Información sensible | Historiales clínicos y datos de salud (LOPDP) | 3 | 3 | 3 | **9** | **Crítico** | Constituyen el núcleo legal y clínico más sensible cuya divulgación, alteración o pérdida afecta derechos y vidas. | 🟢🟣 |
| ACT-14 | Información sensible | Resultados de laboratorio e imagenología | 3 | 3 | 2 | **8** | Alto | Exigen estricta privacidad y exactitud diagnóstica aunque pueden reemitirse temporalmente desde respaldo. | 🟢🟣 |
| ACT-15 | Información sensible | Registros de nómina y documentación contractual | 3 | 2 | 1 | **6** | Medio | Su confidencialidad es alta por impacto legal y financiero, pero su disponibilidad admite ventanas más amplias. | 🟣 |
| ACT-16 | Redes LAN/Wi-Fi | Infraestructura LAN cableada (switches/cableado) | 2 | 2 | 3 | **7** | Alto | Es la columna vertebral de comunicaciones internas y su fallo desconecta simultáneamente áreas críticas. | 🟣 |
| ACT-17 | Redes LAN/Wi-Fi | Red inalámbrica corporativa (Wi-Fi staff) | 2 | 2 | 2 | **6** | Medio | Brinda movilidad operativa de apoyo pero existen puntos cableados alternativos para tareas esenciales. | 🟣 |
| ACT-18 | Redes LAN/Wi-Fi | Red inalámbrica de invitados (aislada propuesta) | 1 | 1 | 2 | **4** | Bajo | No transporta datos institucionales y permanece aislada, por lo que su impacto operativo es mínimo. | 🟣 |
| ACT-19 | Redes LAN/Wi-Fi | Perímetro firewall / router de borde (propuesto) | 2 | 3 | 3 | **8** | Alto | Filtra todo el tráfico externo e interno y su alteración o caída expone o aísla los servicios web. | 🟣 |
| ACT-20 | Dispositivos móviles | Tablets y terminales portátiles clínicas (~20 ficticias) | 2 | 2 | 2 | **6** | Medio | Agilizan rondas clínicas pero presentan riesgo moderado de extravío y pueden suplirse con PCs fijas. | 🟣 |
| ACT-21 | Nube | Almacenamiento de respaldos fuera de sitio (propuesto) | 3 | 3 | 2 | **8** | Alto | Protege la última línea de recuperación ante ransomware, por lo que exige cifrado e integridad estrictos. | 🟣 |

*Cobertura de las 9 categorías:* Equipos (`ACT-01`–`03`), Servidores (`ACT-04`–`06`), Bases de datos (`ACT-07`–`09`), Aplicaciones web (`ACT-10`–`11`), Sistemas de autenticación (`ACT-12`), Información sensible (`ACT-13`–`15`), Redes LAN/Wi-Fi (`ACT-16`–`19`), Dispositivos móviles (`ACT-20`) y Nube (`ACT-21`).

#### 1.5 Diagrama general del entorno tecnológico (estado inicial conceptual)

El diagrama inicial completo (con controles existentes, controles que **NO existen** y leyenda de procedencia) está en [evidencias/03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) y su versión editable Draw.io en [evidencias/03_diagrama_general_entorno_inicial.drawio](../evidencias/03_diagrama_general_entorno_inicial.drawio). *(**Modelo académico, no representa la red real.**)*

```mermaid
flowchart TB
    subgraph EXT["Zona Externa (🟣)"]
        INET["Internet / Enlace ISP simulado"]
        MSP_REF["Servicios Externos MSP / Nube"]
    end
    subgraph PERIM["Perímetro Propuesto (⚪)"]
        FW["Firewall Perimetral / NGFW"]
    end
    subgraph DMZ["Zona DMZ Simulada (🟣)"]
        RPROXY["Proxy Inverso / TLS"]
        WEB["Servidor Web (Portal de citas)"]
    end
    subgraph SRV["Zona de Servidores Internos (🟣)"]
        APP["Servidor HIS"]
        AUTH["IAM / Autenticación"]
        DB["Base de Datos Clínica y Apoyo"]
        LOG["Logs y Respaldos"]
    end
    subgraph LAN["Red LAN Segmentada (🟢🟣)"]
        SW["Switch Core / VLANs"]
        ASIST["Área Asistencial"]
        DIAG["Diagnóstico y Apoyo"]
        ADMIN["Área Administrativa y TI"]
    end
    subgraph WIFI["Red Inalámbrica Propuesta (🟣/⚪)"]
        APC["AP Corporativo (WPA2/WPA3)"]
        APG["AP Invitados (aislado)"]
    end

    INET <--> FW
    MSP_REF <--> FW
    FW <--> RPROXY
    RPROXY <--> WEB
    WEB <--> APP
    FW <--> SW
    SW <--> APP
    SW <--> AUTH
    SW <--> DB
    SW <--> LOG
    APP <--> AUTH
    APP <--> DB
    SW <--> ASIST
    SW <--> DIAG
    SW <--> ADMIN
    SW <--> APC
    FW -.-> APG
```

---

### 2.2 Actividad 2 — Análisis de fundamentos, modelos y estándares de seguridad informática

#### 2.1 Aplicación de los 8 conceptos fundamentales a Hospital General "HG-Durán" *(⚪ Juicio del analista)*

| Concepto | Aplicación y ejemplo concreto en "HG-Durán" |
| --- | --- |
| **Confidencialidad** | Un recepcionista de Admisión solo visualiza datos básicos para asignar citas; **no puede abrir el diagnóstico médico ni los resultados de laboratorio** (`ACT-13`, `ACT-14`) de un paciente, cumpliendo el secreto profesional y la LOPDP. |
| **Integridad** | Cuando un médico registra una **prescripción o alergia medicamentosa** en la base de datos clínica (`ACT-07`), el sistema valida formato, rango y firma de sesión para impedir alteraciones accidentales o cambios sin autorización que puedan causar errores en Farmacia (`ACT-08`). |
| **Disponibilidad** | Durante un pico de atención en **Emergencia**, el personal asistencial necesita consultar el módulo HIS (`ACT-04`) y los resultados urgentes (`ACT-14`) las **24 horas**; ante una caída eléctrica o lógica, operan UPS y respaldos locales verificados más protocolo manual transitorio. |
| **Autenticación** | Antes de ingresar al panel administrativo (`ACT-11`) o al servidor HIS (`ACT-04`), cada profesional se identifica con **credencial individual** gestionada en el IAM (`ACT-12`) —eliminando contraseñas compartidas entre turnos— y **segundo factor (MFA)** para accesos privilegiados o externos. |
| **Autorización** | Mediante control basado en roles (**RBAC**), el rol *Enfermería* registra signos vitales y administración de medicamentos, el rol *Laboratorio* carga resultados (`ACT-08`) y únicamente *Administrador TI* gestiona parámetros del servidor (`ACT-04`), aplicando mínimo privilegio. |
| **Trazabilidad** | Si un historial clínico (`ACT-13`) es consultado fuera del horario habitual de atención, los registros centralizados (`ACT-06`) conservan **quién accedió, qué registro consultó, desde qué equipo y en qué hora exacta (sincronizada con NTP)** para auditoría. |
| **No repudio** | Cuando un médico firma la **emisión de una orden quirúrgica o receta controlada** con su cuenta individual autenticada y registrada en logs protegidos contra alteración (`ACT-06`, `ACT-12`), no puede negar posteriormente haber realizado esa acción. |
| **Continuidad de servicios** | Si un ataque de *ransomware* afecta estaciones de Consulta Externa (`ACT-01`), los **respaldos aislados/offline 3-2-1 (`ACT-21`)** y el plan de contingencia permiten priorizar la recuperación de Emergencia y Farmacia mientras se atiende temporalmente con formularios de respaldo. |

#### 2.2 Relación con estándares y marcos de referencia (números verificados)

| Estándar / Marco | Elementos exactos aplicables | Relación concreta con "HG-Durán" | Origen |
| --- | --- | --- | :-: |
| **ISO/IEC 27001:2022** *(Cláusulas 4–10)* | **Cl. 4** Contexto de la organización · **Cl. 5** Liderazgo · **Cl. 6** Planificación · **Cl. 7** Apoyo · **Cl. 8** Operación · **Cl. 9** Evaluación del desempeño · **Cl. 10** Mejora | Estructuran el SGSI hospitalario: alcance e interesados (Cl. 4), comité y OSI según EGSI 3.0 (Cl. 5), evaluación y tratamiento de los 12 riesgos (Cl. 6), capacitación y recursos (Cl. 7), operación de controles (Cl. 8), auditorías e indicadores (Cl. 9) y acciones correctivas (Cl. 10). | 🟢 |
| **ISO/IEC 27002:2022** *(Controles verificados)* | **Org.:** `5.15`, `5.17`, `5.18` · **Personas:** `6.3` · **Físicos:** `7.2`, `7.7`, `7.11` · **Tecnológicos:** `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`, `8.26`, `8.28` | Aportan salvaguardas concretas para accesos/credenciales (`5.15`, `5.17`, `5.18`, `8.2`, `8.5`), concienciación (`6.3`), cuarto técnico y escritorio limpio (`7.2`, `7.7`, `7.11`), endpoints, malware, parches, configuración, respaldos y logs (`8.1`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`), redes/cifrado (`8.20`, `8.22`, `8.24`) y seguridad web/código seguro (`8.26`, `8.28`). | 🟢 |
| **NIST CSF 2.0 (2024)** *(Función y subcategoría)* | **GV:** `GV.RM-01`, `GV.RM-02`, `GV.RM-03` · **ID:** `ID.RA-01`, `ID.RA-03`, `ID.RA-04`, `ID.RA-05`, `ID.RA-06` · **PR:** `PR.AA-01`, `PR.AA-03`, `PR.AA-05`, `PR.AA-06`, `PR.AT-01`, `PR.DS-01`, `PR.DS-02`, `PR.DS-11`, `PR.PS-01`, `PR.PS-02`, `PR.PS-04`, `PR.PS-06`, `PR.IR-01`, `PR.IR-02`, `PR.IR-03` · **DE:** `DE.CM-01`, `DE.CM-03`, `DE.CM-09` · **RC:** `RC.RP-01`, `RC.RP-03`, `RC.RP-05` | Alinea gobernanza de riesgos (GV), identificación de amenazas/impactos (ID), protección técnica/física (PR), monitoreo continuo de red/usuarios/runtime (DE) y ejecución/verificación de recuperación (RC). | 🟢 |
| **CIS Controls v8 — IG1** *(Higiene esencial)* | `3.3`, `3.6`, `4.1`, `4.3`, `4.6`, `4.7`, `5.1`, `5.2`, `5.3`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`, `7.1`, `7.2`, `8.2`, `10.1`, `10.2`, `11.1`, `11.2`, `11.3`, `11.4`, `12.1`, `14.2` | Línea base pragmática y de bajo costo para un hospital público: listas de acceso, cifrado en endpoints, hardening, bloqueo automático, cuentas únicas, baja de inactivas, MFA administrativo/externo/remoto, gestión de vulnerabilidades, logs, antimalware, respaldos aislados, firmware al día y concienciación contra ingeniería social. *(Nota: salvaguardas como `12.2` arquitectura de red y `16.1` desarrollo seguro corresponden a **IG2**, no a IG1.)* | 🟢 |
| **EGSI 3.0 (MINTEL, 2024) y LOPDP (2021)** | Acuerdo Ministerial `MINTEL-MINTEL-2024-0003` · LOPDP art. 25 y disposiciones de datos de salud | Obligan a un SGSI alineado con ISO/IEC 27001/27002:2022, rol de OSI y comité de seguridad en el sector público ecuatoriano, además de secreto profesional y seguridad reforzada sobre datos sensibles de salud. | 🟢 |

#### 2.3 Diez medidas de seguridad física y lógica adecuadas al presupuesto *(⚪ Juicio del analista)*

Dado el contexto de un **hospital público** con presupuesto limitado, se priorizan medidas de **alto impacto y bajo costo incremental** (aprovechando funciones nativas del SO, infraestructura existente y herramientas de código abierto como Wazuh, BitLocker/dm-crypt, MFA gratuito por app TOTP y políticas internas):

| # | Medida | Tipo | Aplicación ajustada al presupuesto | Costo relativo |
| :-: | --- | --- | --- | :-: |
| 1 | **Control de acceso físico y bitácora** (`7.2` / `PR.AA-06`) | Física | Cerradura con control de llaves restringido al OSI/TI y **bitácora física/digital de ingresos** (escalable luego a lector de tarjeta). | Bajo |
| 2 | **Protección eléctrica y ambiental básica** (`7.11` / `PR.IR-02`) | Física | Mantenimiento de **UPS existentes**, guayas/candados físicos en PCs de áreas públicas y control periódico de temperatura del cuarto técnico. | Bajo–Medio |
| 3 | **Bloqueo automático y escritorio limpio** (`7.7` / `4.3` / `PR.AA-06`) | Física y Lógica | Configurar por GPO bloqueo de pantalla a los 5 min en PCs clínicas y 2 min en tablets, más carteles de política de escritorio limpio. | Muy bajo |
| 4 | **Cuentas únicas, bajas oportunas y MFA** (`5.17`, `5.18`, `8.5` / `5.2`, `5.3`, `6.2`, `6.3`, `6.5`) | Lógica | Eliminar cuentas compartidas, revisar cuentas inactivas (45 días) y activar **MFA gratuito (TOTP)** en cuentas administrativas y accesos externos. | Muy bajo |
| 5 | **Copias de seguridad 3-2-1 con copia aislada** (`8.13` / `11.1–11.4` / `PR.DS-11`) | Lógica | Automatizar respaldo diario de BD (`ACT-07`, `ACT-08`) con copia local + **disco externo rotativo offline cifrado** + réplica cifrada externa y prueba trimestral de restauración. | Bajo–Medio |
| 6 | **Antimalware actualizado y gestión de parches** (`8.7`, `8.8` / `7.1`, `7.2`, `10.1`, `10.2`) | Lógica | Estandarizar protección antimalware nativa/administrada con firmas automáticas y ventana mensual fija de parches críticos de SO y navegadores. | Bajo |
| 7 | **Hardening básico y retiro de cuentas por defecto** (`8.9` / `4.1`, `4.7` / `PR.PS-01`) | Lógica | Desactivar servicios innecesarios, cambiar claves de fábrica en switches/APs y mantener un checklist anual de configuración base. | Muy bajo |
| 8 | **Segmentación lógica de LAN y Wi-Fi** (`8.20`, `8.22` / `12.1` / `PR.IR-01`) | Lógica | Reutilizar switches/APs administrables para separar VLAN asistencial, administrativa, servidores y **SSID de invitados aislado** con WPA2/WPA3 y sin WPS. | Bajo |
| 9 | **Cifrado en tránsito y en dispositivos móviles** (`8.24`, `8.1` / `3.6` / `PR.DS-01`, `PR.DS-02`) | Lógica | Certificados TLS gratuitos/institucionales (HTTPS) en portal web y **cifrado nativo de disco** (BitLocker/FileVault/dm-crypt) en las ~20 tablets y equipos portátiles. | Muy bajo |
| 10 | **Registro centralizado de eventos y concienciación** (`8.15`, `6.3` / `8.2`, `14.2` / `PR.PS-04`) | Lógica y Org. | Centralizar logs críticos con **solución open source (p. ej., Wazuh/rsyslog)** + charlas semestrales breves sobre *phishing* e ingeniería social. | Bajo |

#### 2.4 Tabla relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Control (ISO 27002 / CIS IG1) → NIST CSF 2.0 → Origen

La versión en CSV está en [evidencias/tabla-relacional-controles.csv](../evidencias/tabla-relacional-controles.csv).

| ID | Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002:2022 / CIS v8 IG1) | NIST CSF 2.0 | Origen |
| --- | --- | --- | --- | --- | --- | --- | :-: |
| REL-01 | `ACT-07` BD clínica | Ataques a BD (SQLi / extracción) | Consultas no parametrizadas y privilegios excesivos | Compromiso masivo de datos sensibles (LOPDP) | ISO `8.28`, `8.24`, `5.15` · CIS IG1 `3.3` *(IG2: `16.1`)* | `PR.DS-01`, `PR.AA-05`, `PR.PS-06` | ⚪ |
| REL-02 | `ACT-13` / `ACT-07` Historiales y BD | Malware (*ransomware*) | Falta de parches y respaldos no aislados | Parálisis asistencial y pérdida/secuestro de registros | ISO `8.7`, `8.13` · CIS IG1 `10.1`, `10.2`, `11.2`, `11.3`, `11.4` | `PR.DS-11`, `PR.PS-02`, `RC.RP-03` | ⚪ |
| REL-03 | `ACT-12` IAM | Phishing y robo de credenciales | Claves débiles/compartidas y ausencia de MFA | Suplantación y acceso indebido a módulos críticos | ISO `5.17`, `8.5`, `6.3` · CIS IG1 `5.2`, `6.3`, `6.5`, `14.2` | `PR.AA-01`, `PR.AA-03`, `PR.AT-01` | ⚪ |
| REL-04 | `ACT-10` Portal web y citas | Ataques a servicios web | Validación insuficiente y configuración TLS débil | Alteración de turnos, robo de sesiones o caída web | ISO `8.26`, `8.28`, `8.24` · CIS IG1 `4.1`, `4.6`, `6.3` | `PR.DS-02`, `PR.PS-01`, `PR.PS-06` | ⚪ |
| REL-05 | `ACT-04` Servidor HIS | Fallas de configuración / parches | Servicios innecesarios y cuentas por defecto | Ejecución remota de código o caída hospitalaria | ISO `8.8`, `8.9` · CIS IG1 `4.1`, `4.7`, `7.1`, `7.2` | `PR.PS-01`, `PR.PS-02`, `ID.RA-01` | ⚪ |
| REL-06 | `ACT-16` Red LAN | Acceso no autorizado / movimiento lateral | Falta de segmentación VLAN y puertos sin control | Propagación lateral de malware entre áreas | ISO `8.20`, `8.22` · CIS IG1 `12.1` *(IG2: `12.2`)* | `PR.IR-01`, `DE.CM-01` | ⚪ |
| REL-07 | `ACT-17` Wi-Fi corporativo | Interceptación inalámbrica | Clave compartida básica, WPS activo, sin aislamiento | Escucha de tráfico o intrusión a la LAN | ISO `8.20`, `8.22`, `8.24` · CIS IG1 `12.1`, `4.7` *(IG2: `12.2`)* | `PR.IR-01`, `PR.DS-02` | ⚪ |
| REL-08 | `ACT-01` Estaciones clínicas | Accesos no autorizados / error humano | Sesiones abiertas sin bloqueo en zonas transitadas | Exposición o alteración de datos de pacientes | ISO `7.7`, `5.15`, `8.1` · CIS IG1 `4.3`, `3.3` | `PR.AA-05`, `PR.AA-06` | ⚪ |
| REL-09 | `ACT-04`/`07`/`12` Cuarto técnico | Pérdida / daño físico o ambiental | Acceso físico sin bitácora ni monitoreo de UPS/clima | Daño de hardware o caída prolongada | ISO `7.2`, `7.11` · CIS IG1 `11.1` | `PR.AA-06`, `PR.IR-02`, `PR.IR-03` | ⚪ |
| REL-10 | `ACT-20` Tablets clínicas | Pérdida o robo de equipo | Sin cifrado de disco ni gestión remota | Fuga de datos de salud fuera del hospital | ISO `8.1`, `8.24` · CIS IG1 `3.6`, `4.3` | `PR.DS-01`, `PR.AA-03` | ⚪ |
| REL-11 | `ACT-06` Logs y respaldos | Pérdida de trazabilidad | Logs dispersos sin centralización ni integridad | Imposibilidad de auditar o investigar incidentes | ISO `8.15`, `8.13` · CIS IG1 `8.2`, `11.3` | `PR.PS-04`, `DE.CM-03`, `DE.CM-09` | ⚪ |
| REL-12 | `ACT-09` BD admin y usuarios | Abuso de privilegios / ing. social | Cuentas inactivas no revocadas tras rotación | Acceso persistente o fuga institucional | ISO `5.18`, `8.2` · CIS IG1 `5.1`, `5.3`, `6.1`, `6.2` | `PR.AA-01`, `PR.AA-05` | ⚪ |

#### 2.5 Justificación de controles prioritarios (riesgos críticos y altos de impacto 5) *(⚪ Juicio del analista)*

| Riesgo | Control elegido | Por qué este control y no una alternativa más costosa | Costo / Esfuerzo | Brecha exacta que cierra |
| --- | --- | --- | :-: | --- |
| **`R-01` — Ransomware en BD e historiales (NR = 20, 🔴 Crítico)** | **Respaldo offline/inmutable 3-2-1 (`8.13` / `11.4`) + antimalware y parches (`8.7`, `10.1–10.2`)** | Garantiza recuperación real sin pagar rescate. Un **SOC 24/7 o XDR comercial** cuesta varias veces más en licencias y analistas dedicados, y sin respaldo aislado tampoco evita la pérdida si un ataque alcanza la red. | Bajo–Medio / Medio | Cierra la ausencia de copia offline/inmutable verificada (`ACT-21`) y la exposición por endpoints sin protección actualizada. |
| **`R-02` — Phishing contra IAM (NR = 20, 🔴 Crítico)** | **MFA TOTP (`8.5` / `6.3`, `6.5`) + capacitación breve antiphishing (`6.3` / `14.2`)** | Bloquea el uso de credenciales robadas incluso si un usuario cae en un engaño. Comprar una plataforma comercial avanzada de *email sandboxing/SOAR* implica alto costo recurrente sin detener accesos si no existe MFA. | Muy bajo / Bajo | Cierra la brecha crítica de autenticación solo con usuario y contraseña (`ACT-12`). |
| **`R-03` — Robo de credenciales en IAM/HIS (NR = 16, 🔴 Crítico)** | **Eliminación de cuentas compartidas, contraseñas únicas y bloqueo (`5.17` / `5.1–5.3`) + MFA** | Ataca la causa raíz directamente usando capacidades nativas del directorio sin adquirir nuevo hardware. Un sistema **SSO/PAM empresarial** completo sería desproporcionado en presupuesto y mantenimiento antes de ordenar el inventario básico de cuentas. | Muy bajo / Bajo–Medio | Cierra el uso de claves débiles/compartidas entre turnos y cuentas huérfanas tras rotación. |
| **`R-04` — Ataques al portal web de citas (NR = 16, 🔴 Crítico)** | **Validación de entradas, hardening y TLS vigente (`8.26`, `8.28`, `8.24` / `4.1`, `4.6`)** | Corrige la vulnerabilidad en el origen (código/configuración). Instalar un **WAF hardware dedicado** sin corregir el código añade gasto de capital y operación mientras mantiene fallas lógicas subyacentes en la aplicación. | Bajo / Medio | Cierra la falta de validación server-side, configuraciones inseguras y ausencia de capa defensiva en `ACT-10`. |
| **`R-05` — Ataques a la base de datos clínica (NR = 15, 🟠 Alto)** | **Mínimo privilegio RBAC (`5.15`, `8.2` / `3.3`) + consultas preparadas (`8.28`) + auditoría básica (`8.15` / `8.2`)** | Mitiga directamente inyección SQL y sobreexposición de tablas usando funciones nativas del motor de BD. Una solución comercial de **Database Activity Monitoring (DAM)** es mucho más costosa y compleja para una primera etapa de madurez IG1. | Bajo / Medio | Cierra privilegios excesivos sobre `ACT-07`, consultas no parametrizadas y falta de trazabilidad SQL. |
| **`R-06` — Accesos no autorizados en PCs/historiales (NR = 15, 🟠 Alto)** | **Bloqueo automático de sesión (`7.7` / `4.3`) + revisión trimestral de permisos (`5.18` / `6.2`)** | Se despliega de inmediato mediante políticas de grupo (GPO) sin inversión en licencias. Implementar **tarjetas inteligentes/biometría en cada una de las ~90 PCs clínicas** requeriría alta inversión de hardware y mantenimiento físico. | Muy bajo / Bajo | Cierra el riesgo de sesiones desbloqueadas en áreas transitadas y permisos obsoletos sin revocar. |

---

### 2.3 Actividad 3 — Gestión del riesgo, amenazas y vulnerabilidades

#### 3.1 Amenazas internas y externas aplicadas a "HG-Durán" *(⚪ Juicio del analista)*

| # | Amenaza | Tipo | Aplicación concreta al escenario hospitalario |
| :-: | --- | --- | --- |
| 1 | **Malware (*ransomware*)** | Externa / Mixta | Cifrado de la base de datos clínica (`ACT-07`) o estaciones asistenciales (`ACT-01`), paralizando atención en Consulta Externa y Emergencia. |
| 2 | **Phishing** | Externa | Correos fraudulentos simulando comunicaciones del MSP o soporte TI para capturar credenciales del IAM (`ACT-12`). |
| 3 | **Accesos no autorizados** | Interna / Externa | Consulta indebida de historiales clínicos (`ACT-13`) en PCs dejadas desbloqueadas en áreas de tránsito o con permisos no revocados. |
| 4 | **Pérdida de información** | Interna / Accidental | Extravío de tablets clínicas (`ACT-20`) sin cifrar o fallos en copias locales manuales sin prueba de restauración (`ACT-06`). |
| 5 | **Robo de credenciales** | Externa / Interna | Compromiso de cuentas compartidas entre turnos o contraseñas débiles reutilizadas en HIS (`ACT-04`) e IAM (`ACT-12`). |
| 6 | **Ingeniería social** | Externa | Suplantación telefónica hacia mesa de ayuda para restablecer claves o solicitar listados administrativos (`ACT-09`, `ACT-15`). |
| 7 | **Errores humanos** | Interna | Digitación equivocada de prescripciones/stock en Farmacia (`ACT-08`), borrado accidental o envío de informes al destinatario erróneo. |
| 8 | **Malas configuraciones** | Interna | Servicios innecesarios activos, cuentas por defecto sin cambiar o permisos excesivos en servidores (`ACT-04`, `ACT-07`). |
| 9 | **Ataques web y a bases de datos** | Externa / Interna | Explotación de formularios del portal de citas (`ACT-10`, p. ej., XSS) o inyección SQL / extracción masiva sobre `ACT-07`. |
| 10 | **Interceptación Wi-Fi** | Externa / Interna | Escucha pasiva o intrusión desde áreas de espera sobre red inalámbrica con clave compartida y WPS habilitado (`ACT-17`). |
| 11 | **Indisponibilidad externa / propagación LAN** | Externa / Mixta | Caída del único enlace ISP/nube (`ACT-05`, `ACT-21`) o movimiento lateral en LAN plana sin VLAN (`ACT-16`). |

#### 3.2 Caracterización de perfiles de posibles atacantes *(⚪ Juicio del analista)*

| Perfil | Motivación principal | Capacidad técnica | Vector típico en "HG-Durán" |
| --- | --- | --- | --- |
| **Interno negligente** | Sin intención maliciosa (descuido o sobrecarga en turnos). | Baja | Sesiones abiertas, errores de carga, abrir adjuntos de *phishing*. |
| **Interno malintencionado** | Beneficio personal, resentimiento o curiosidad indebida. | Baja–Media | Abuso de privilegios, consulta o fuga de historiales clínicos (`ACT-13`). |
| **Externo** | Acceso no autorizado o extracción puntual de información. | Media–Alta | Servicios web expuestos (`ACT-10`), *phishing* dirigido, intrusión Wi-Fi. |
| **Ciberdelincuente** | Extorsión económica (*ransomware*) o venta de datos de salud. | Alta | Malware, robo de credenciales (`ACT-12`), ataques a BD (`ACT-07`). |
| **Bot automatizado** | Búsqueda masiva de vulnerabilidades conocidas y fuerza bruta. | Media (automatizada) | Escaneo automatizado del portal de citas e intentos de login. |
| **Competidor desleal** | Ventaja informativa o reputacional (escenario analítico). | Baja–Media | Ingeniería social sobre procesos administrativos o contractuales (`ACT-15`). |
| **Oportunista** | Aprovechar fallas evidentes o descuidos ocasionales. | Baja–Media | Equipos desbloqueados, claves por defecto, Wi-Fi de espera sin aislamiento. |

#### 3.3 Matriz de riesgos 5×5

**Criterio de valoración *(⚪ Juicio del analista)*:**  
- **Probabilidad (P):** `1` Muy baja · `2` Baja · `3` Media · `4` Alta · `5` Muy alta.  
- **Impacto (I):** `1` Insignificante · `2` Menor · `3` Moderado · `4` Mayor · `5` Catastrófico.  
- **Clasificación según Nivel (`NR = P × I`):** **🔴 Crítico `16–25`** · **🟠 Alto `10–15`** · **🟡 Moderado `5–9`** · **🟢 Bajo `1–4`**.

La versión tabular exportable está en [evidencias/matriz-riesgos.csv](../evidencias/matriz-riesgos.csv).

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Clasificación | Tratamiento | Plazo | Origen |
| --- | --- | --- | --- | :-: | :-: | :-: | --- | --- | --- | :-: |
| `R-01` | `ACT-07` / `ACT-13` | Malware (*ransomware*) | Sin copia offline/fuera del sitio ni EDR | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** respaldos 3-2-1 aislados, EDR/antimalware y parches | 0–30 días | ⚪ |
| `R-02` | `ACT-12` | Phishing | Ausencia de MFA y baja concienciación | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** habilitar MFA (TOTP) y capacitación antiphishing | 0–30 días | ⚪ |
| `R-03` | `ACT-12` / `ACT-04` | Robo de credenciales | Claves débiles/compartidas entre turnos | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** cuentas únicas, claves robustas y bloqueo de intentos | 0–30 días | ⚪ |
| `R-04` | `ACT-10` | Ataques a servicios web | Validación insuficiente, sin WAF y cabeceras débiles | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** validación server-side, hardening TLS y revisión OWASP | 0–30 días | ⚪ |
| `R-05` | `ACT-07` | Ataques a bases de datos | Consultas no parametrizadas y privilegios excesivos | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** mínimo privilegio RBAC, consultas preparadas y auditoría | 1–3 meses | ⚪ |
| `R-06` | `ACT-13` / `ACT-01` | Accesos no autorizados | Sesiones desbloqueadas y permisos obsoletos | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** bloqueo automático GPO y revisión trimestral de cuentas | 0–30 días | ⚪ |
| `R-07` | `ACT-04` / `ACT-07` | Fallas de configuración | Servicios innecesarios y valores por defecto | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** línea base de hardening, control de cambios y parches | 1–3 meses | ⚪ |
| `R-08` | `ACT-17` | Interceptación Wi-Fi | Clave compartida, WPS activo y sin aislamiento | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** WPA2/WPA3 y red invitados · **Evitar:** desactivar WPS | 1–3 meses | ⚪ |
| `R-09` | `ACT-20` / `ACT-06` | Pérdida de información | Tablets sin cifrado y respaldos sin prueba | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** cifrado nativo de disco y pruebas trimestrales | 1–3 meses | ⚪ |
| `R-10` | `ACT-16` | Propagación lateral LAN | Red LAN plana sin VLAN ni control de puertos | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** segmentación VLAN, ACL y puertos libres apagados | 3–6 meses | ⚪ |
| `R-11` | `ACT-09` / `ACT-15` | Ingeniería social | Sin verificación de identidad en soporte | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** protocolo de verificación y capacitación continua | 3–6 meses | ⚪ |
| `R-12` | `ACT-01` / `ACT-08` | Errores humanos | Falta de validaciones y sobrecarga operativa | 4 | 2 | **8** | 🟡 Moderado | **Mitigar:** validaciones de interfaz y doble verificación | 3–6 meses | ⚪ |
| `R-13` | `ACT-05` / `ACT-21` | Indisponibilidad externa | Dependencia de un solo proveedor sin SLA | 2 | 4 | **8** | 🟡 Moderado | **Transferir:** SLA contractual ISP/nube y soporte garantizado | 3–6 meses | ⚪ |
| `R-14` | `ACT-18` | Saturación Wi-Fi invitados | Ancho de banda compartido en sala de espera | 2 | 2 | **4** | 🟢 Bajo | **Aceptar:** riesgo residual tolerable manteniendo aislamiento LAN | 3–6 meses | ⚪ |

#### 3.4 Mapa de calor 5×5 (ubicación de los 14 IDs) *(⚪ Juicio del analista)*

| Probabilidad ↓ \ Impacto → | `I = 1` (Insignif.) | `I = 2` (Menor) | `I = 3` (Moderado) | `I = 4` (Mayor) | `I = 5` (Catastrófico) |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`P = 5` (Muy alta)** | `5` (🟡) | `10` (🟠) | `15` (🟠) | `20` (🔴) | `25` (🔴) |
| **`P = 4` (Alta)** | `4` (🟢) | `8` (🟡) **`R-12`** | `12` (🟠) **`R-07`** | `16` (🔴) **`R-03`, `R-04`** | `20` (🔴) **`R-01`, `R-02`** |
| **`P = 3` (Media)** | `3` (🟢) | `6` (🟡) | `9` (🟡) **`R-11`** | `12` (🟠) **`R-08`, `R-09`, `R-10`** | `15` (🟠) **`R-05`, `R-06`** |
| **`P = 2` (Baja)** | `2` (🟢) | `4` (🟢) **`R-14`** | `6` (🟡) | `8` (🟡) **`R-13`** | `10` (🟠) |
| **`P = 1` (Muy baja)** | `1` (🟢) | `2` (🟢) | `3` (🟢) | `4` (🟢) | `5` (🟡) |

*Distribución verificada:* **🔴 Crítico (`16–25`):** `4` riesgos (`R-01`–`R-04`, **28,6%**) · **🟠 Alto (`10–15`):** `6` riesgos (`R-05`–`R-10`, **42,9%**) · **🟡 Moderado (`5–9`):** `3` riesgos (`R-11`–`R-13`, **21,4%**) · **🟢 Bajo (`1–4`):** `1` riesgo (`R-14`, **7,1%**).

#### 3.5 Priorización justificada y hoja de ruta por horizontes *(⚪ Juicio del analista)*

**Criterios de priorización aplicados:**
1. **Nivel de riesgo (`NR = P × I`):** prioridad primaria a valores `16–25` (🔴 Crítico) y `15` (🟠 Alto de impacto catastrófico).
2. **Impacto en la operación asistencial y cumplimiento legal:** riesgos capaces de interrumpir Emergencia/Farmacia o exponer datos sensibles de salud (LOPDP).
3. **Costo / esfuerzo de implementación (*quick wins*):** priorizar primero medidas nativas o de bajo costo con reducción inmediata de exposición antes de inversiones estructurales.

| Horizonte | Riesgos atendidos | Justificación de secuenciación | Tipo de control predominante |
| --- | --- | --- | --- |
| **`0–30 días`** *(Acción inmediata)* | `R-01` (20), `R-02` (20), `R-03` (16), `R-04` (16), **`R-06` (15)** | Agrupa los **4 riesgos críticos** más `R-06` (impacto catastrófico en LOPDP, pero cierre inmediato con GPO a **costo muy bajo**). Detiene *ransomware*, robo de cuentas y exposición web básica sin grandes compras. | Preventivo, Correctivo y Monitoreo |
| **`1–3 meses`** *(Fortalecimiento técnico)* | `R-05` (15), `R-07` (12), `R-08` (12), `R-09` (12) | Requieren cambios controlados en motor de BD/código (`R-05`), líneas base de hardening (`R-07`), reconfiguración Wi-Fi/WPA2-WPA3 y retiro de WPS (`R-08`), más cifrado de tablets y prueba de restauración (`R-09`). | Preventivo y Correctivo |
| **`3–6 meses`** *(Estructural y gobernanza)* | `R-10` (12), `R-11` (9), `R-12` (8), `R-13` (8), `R-14` (4) | La segmentación VLAN/ACL (`R-10`) exige ventanas planificadas para no interrumpir áreas 24/7; `R-11` y `R-12` fortalecen cultura/procesos; `R-13` se **transfiere** vía SLA en renovación contractual; `R-14` se **acepta** bajo aislamiento. | Preventivo, Transferencia y Aceptación |

---

## 3. Resultados

A partir del desarrollo documental de las Actividades 1, 2 y 3 se obtuvieron los siguientes resultados concretos:

- **Caracterización y activos (Actividad 1):** Se consolidó el perfil anonimizado del **Hospital General "HG-Durán"**, un inventario de **21 activos** en las 9 categorías exigidas por la guía clasificados en escala **CID 1–3** (**4 Críticos [19,0%]**, **11 Altos [52,4%]**, **5 Medios [23,8%]** y **1 Bajo [4,8%]**), un diagrama arquitectónico conceptual de referencia y el registro de procedencia de datos (`05_registro_procedencia_datos.md`). Por columna `Origen del dato`: **6 mixtos (🟢🟣)** y **15 generados (🟣)**; las valoraciones CID/criticidad corresponden a **⚪ juicio del analista**.
- **Fundamentos y estándares (Actividad 2):** Se aplicaron los 8 principios con ejemplos concretos del hospital, se vinculó el caso con **ISO/IEC 27001:2022 (Cl. 4–10), ISO/IEC 27002:2022 (20 controles verificados), NIST CSF 2.0 (funciones GV/ID/PR/DE/RC), CIS Controls v8 IG1 (25 salvaguardas), EGSI 3.0 y LOPDP**, se definieron 10 medidas físicas y lógicas adecuadas al presupuesto público, se elaboró la tabla relacional de **12 mapeos** y se incluyó la **justificación de controles prioritarios** para los 6 riesgos críticos.
- **Gestión de riesgos (Actividad 3):** Se analizaron amenazas internas/externas y los **7 perfiles de atacantes**, construyendo una matriz **5×5** con **14 riesgos** (`R-01`–`R-14`) y su mapa de calor: **4 Críticos (`16–25`, 28,6%)**, **6 Altos (`10–15`, 42,9%)**, **3 Moderados (`5–9`, 21,4%)** y **1 Bajo (`1–4`, 7,1%)**, distribuidos en horizontes `0–30 días` (5), `1–3 meses` (4) y `3–6 meses` (5).
- **Insumos directos para próximas entregas:** `R-04` (web) alimentará la **Entrega 02**; `R-05` y `R-01` (bases de datos/respaldos) guiarán la **Entrega 03**; y `R-08` y `R-10` (LAN/Wi-Fi) más monitoreo se abordarán en la **Entrega 04**.

---

## 4. Conclusiones

1. La anonimización del caso **Hospital General "HG-Durán"** junto con la convención de etiquetas (🟢, 🟣, 🟢🟣, ⚪) permitió trabajar un escenario realista de salud de segundo nivel con rigor ético, legal y total transparencia sobre el origen de cada dato.
2. En el inventario levantado (escala CID 1–3), **4 de los 21 activos (19,0%) alcanzaron el puntaje máximo de criticidad (9/9)** —servidor HIS, base de datos clínica, IAM e historiales clínicos— y **11 activos (52,4%) resultaron de criticidad Alta**, sumando 71,4% de activos prioritarios por su sensibilidad legal y rol asistencial.
3. La alineación entre **ISO/IEC 27001/27002:2022**, **NIST CSF 2.0**, **EGSI 3.0** y **LOPDP** evidencia que la seguridad en el sector salud ecuatoriano exige combinar gobernanza normativa, controles físicos/lógicos, segmentación y resiliencia operativa.
4. La matriz de riesgos 5×5 identificó **14 riesgos**, de los cuales **4 son Críticos (`16–25`)** y **6 son Altos (`10–15`)**, priorizando en el horizonte `0–30 días` la defensa frente a *ransomware*, *phishing*, robo de credenciales, ataques web y accesos no autorizados en sesiones clínicas.

---

## 5. Bibliografía (Norma APA 7.ª Edición)

Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial N.° 459 (Quinto Suplemento), 26 de mayo de 2021. *(Nota: se incluye como excepción normativa justificada por ser la ley nacional vigente rectora en materia de datos sensibles de salud.)*

Center for Internet Security. (2021). *CIS Critical Security Controls version 8*. https://www.cisecurity.org/controls/v8 *(Nota: se referencia como base técnica vigente de higiene esencial IG1 junto con su actualización menor v8.1.)*

European Union Agency for Cybersecurity. (2023). *ENISA threat landscape: Health sector*. https://www.enisa.europa.eu/publications/enisa-threat-landscape-health-sector

International Organization for Standardization, & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization, & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652

Ministerio de Salud Pública del Ecuador. (s. f.). *Portal institucional: Información y servicios del Hospital General Dr. Enrique Ortega Moreira (Durán)*. https://www.salud.gob.ec/

Ministerio de Telecomunicaciones y de la Sociedad de la Información. (2024). *Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003: Esquema Gubernamental de Seguridad de la Información (EGSI) versión 3.0*. Registro Oficial N.° 509 (Tercer Suplemento), 1 de marzo de 2024. https://www.gob.ec/

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

---

## 6. Anexos

| Anexo | Archivo | Contenido |
| --- | --- | --- |
| **Anexo A** | [evidencias/03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) y [03_diagrama_general_entorno_inicial.drawio](../evidencias/03_diagrama_general_entorno_inicial.drawio) | Diagrama general inicial del entorno tecnológico (Mermaid + Draw.io editable), controles existentes vs. inexistentes y leyenda 🟢/🟣 (Actividad 1.5). |
| **Anexo B** | [evidencias/inventario-activos-cia.csv](../evidencias/inventario-activos-cia.csv) | Inventario completo de 21 activos de información clasificados por CIA y etiquetados (Actividades 1.3 y 1.4). |
| **Anexo C** | [evidencias/tabla-relacional-controles.csv](../evidencias/tabla-relacional-controles.csv) | Tabla relacional de 12 registros: activo, amenaza, vulnerabilidad, impacto, control y estándar (Actividad 2.4). |
| **Anexo D** | [evidencias/matriz-riesgos.csv](../evidencias/matriz-riesgos.csv) | Matriz básica de 12 riesgos con P×I, perfil de atacante, prioridad y tratamiento (Actividades 3.3 y 3.4). |
| **Anexo E** | [evidencias/05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) | Registro de procedencia de datos: tabla de datos públicos (🟢), tabla de datos generados (🟣) y reglas de generación. |
| **Anexo F** | `[Capturas al exportar a formato Word/PDF UEA]` | Espacio reservado para insertar capturas de diagramas renderizados y tablas si se compila en plantilla oficial UEA. |
