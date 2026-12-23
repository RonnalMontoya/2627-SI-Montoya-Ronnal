# Registro de Procedencia de Datos — Entrega 01 (Sección 1)

> **Caso de estudio (anonimizado):** Hospital General "HG-Durán" *(referencia pública: Hospital General Dr. Enrique Ortega Moreira de Durán — MSP Ecuador)*  
> **Propósito:** Garantizar trazabilidad metodológica y ética diferenciando con claridad los datos públicos verificados (🟢), los datos ficticios generados (🟣) y los elementos mixtos (🟢🟣), dejando constancia explícita de que las valoraciones CID y criticidades corresponden a **⚪ Juicio del analista**.

---

## Tabla 1 — Datos Públicos Verificados (🟢)

| ID | Dato registrado | Categoría | Fuente pública oficial | Fecha de consulta | Observación |
| --- | --- | --- | --- | --- | --- |
| DP-01 | Establecimiento público de salud perteneciente al Ministerio de Salud Pública (MSP) del Ecuador | Identidad institucional | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) | 2026-12-22 | Referencia únicamente contextual; en el informe se anonimiza como **Hospital General "HG-Durán"**. |
| DP-02 | Clasificación como establecimiento de **segundo nivel de atención** | Perfil operativo | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) | 2026-12-22 | Define el nivel de complejidad clínica modelado en el caso. |
| DP-03 | Ubicación en el cantón Durán, provincia del Guayas (km 2,5 vía Durán-Tambo) | Ubicación general | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) | 2026-12-22 | No incluye planos ni coordenadas internas. |
| DP-04 | Población beneficiada proyectada cercana a **500 000 habitantes** de Durán y cantones vecinos | Dimensión de servicio | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) | 2026-12-22 | Justifica la criticidad de disponibilidad en servicios esenciales. |
| DP-05 | Diseño e infraestructura contemplando aproximadamente **120 camas** de hospitalización | Capacidad asistencial | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) | 2026-12-22 | Referencia de escala para estimar volumen de equipos y usuarios hipotéticos. |
| DP-06 | Cartera general de servicios: Consulta Externa (especialidades), Emergencia, Centro Quirúrgico y Gineco-Obstétrico, Hospitalización, Laboratorio Clínico, Imagenología (rayos X/ecografía), Medicina Transfusional, Endoscopía, Farmacia institucional y Rehabilitación | Áreas funcionales | Ministerio de Salud Pública del Ecuador (`salud.gob.ec`) y Gobernación del Guayas (`goberguayas.gob.ec`) | 2026-12-22 | Se usa como base para nombrar áreas en el contexto (1.2) y en activos mixtos (🟢🟣). |
| DP-07 | Los datos relativos a la salud son **datos sensibles** sujetos a secreto profesional y medidas reforzadas de seguridad | Marco legal Ecuador | Asamblea Nacional del Ecuador — LOPDP (Registro Oficial N.° 459, 2021) | 2026-12-22 | Respalda la valoración `C = 3` en registros clínicos y diagnósticos. |
| DP-08 | Obligatoriedad del **EGSI 3.0** alineado con ISO/IEC 27001:2022 e ISO/IEC 27002:2022 para instituciones públicas ecuatorianas | Marco normativo público | MINTEL — Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003 (`gob.ec`, 2024) | 2026-12-22 | Sustenta el enfoque de gobernanza (OSI, comité y gestión de riesgos). |

---

## Tabla 2 — Datos Generados / Ficticios (🟣)

| ID | Dato generado | Dónde se usa | Razón de plausibilidad académica |
| --- | --- | --- | --- |
| DG-01 | Nombre anonimizado **Hospital General "HG-Durán"** | Secciones 1.1–1.2 y todo el repositorio | Cumple la guía (nombre ficticio) evitando suplantar o exponer a una institución real. |
| DG-02 | **~420 usuarios internos hipotéticos** (médicos, enfermería, diagnóstico, farmacia, administrativos y TI) | Sección 1.2 | Proporción plausible para un hospital general de segundo nivel de ~120 camas operando en varios turnos asistenciales y administrativos. |
| DG-03 | **~90 PCs clínicas** (`ACT-01`), **~45 PCs administrativas** (`ACT-02`) y **~15 estaciones de diagnóstico/imagenología** (`ACT-03`) | Secciones 1.3–1.4 | Coherente con la cartera de servicios (consultorios externos, estaciones de enfermería, admisión, farmacia, laboratorio y rayos X). |
| DG-04 | **~20 tablets / terminales portátiles clínicas** (`ACT-20`) | Secciones 1.3–1.4 | Escala realista para rondas de enfermería, triage y registro ágil en hospitalización/emergencia de 120 camas. |
| DG-05 | Nombres lógicos de sistemas y servidores: **HIS** (`ACT-04`), **portal web de citas** (`ACT-05`, `ACT-10`), **intranet administrativa** (`ACT-11`), **servidor de logs/respaldos** (`ACT-06`), **IAM centralizado** (`ACT-12`) | Secciones 1.2–1.5 | Representan la arquitectura funcional estándar de un hospital moderno de segundo nivel sin afirmar qué software real utiliza el MSP en esa sede. |
| DG-06 | Bases de datos separadas por dominio lógico: **clínica** (`ACT-07`), **farmacia/inventario/laboratorio** (`ACT-08`) y **administrativa/usuarios** (`ACT-09`) | Secciones 1.3–1.4 | Facilita modelar control de acceso granular, mínimo privilegio y separación de criticidades en la Entrega 03. |
| DG-07 | Conectividad conceptual: **LAN cableada segmentada** (`ACT-16`), **Wi-Fi staff** (`ACT-17`), **Wi-Fi invitados aislado** (`ACT-18`), **firewall perimetral / DMZ** (`ACT-19`) y **respaldos externos en la nube** (`ACT-21`) | Secciones 1.2–1.5 | Responde a buenas prácticas hospitalarias (ISO/IEC 27002:2022 y NIST CSF 2.0) y sirve como base de referencia académica para la Entrega 04. |
| DG-08 | Datos administrativos simulados: **registros de nómina y documentación contractual** (`ACT-15`) | Secciones 1.3–1.4 | Todo hospital público gestiona información administrativa interna; no incluye cifras, contratos ni personas reales. |
| DG-09 | Escala de valoración **CID (1–3)**, **Total (3–9)**, criticidades (`Crítico / Alto / Medio / Bajo`) y justificaciones breves | Sección 1.4 | Etiquetadas como **⚪ Juicio del analista** para distinguirlas de los hechos públicos y de los activos modelados. |

---

## Reglas de Generación y Control Ético

1. **Verificación previa de datos públicos:** Solo se marcan como 🟢 los hechos generales consultables en portales oficiales o normativa vigente; nunca se asume ni infiere configuración técnica interna a partir de noticias.
2. **Anonimización estricta:** La organización se nombra siempre como **Hospital General "HG-Durán"** en el cuerpo del análisis, mencionando el establecimiento de referencia únicamente en la ficha metodológica y registro de procedencia.
3. **Prohibición de información sensible o real reservada:** Queda estrictamente prohibido generar, copiar o solicitar contraseñas, tokens, claves API, nombres de pacientes/funcionarios, cédulas, historias clínicas reales, direcciones IP públicas/internas reales, nombres reales de servidores o planos internos del hospital.
4. **Criterio de plausibilidad proporcional:** Toda cantidad ficticia (usuarios, estaciones, tablets, servidores) se deriva de forma aproximada de la escala pública de referencia (~120 camas y cartera de segundo nivel), explicitando que es un estimado académico.
5. **Trazabilidad obligatoria en tablas:** Cada fila del inventario de activos declara su `Origen del dato` con exactamente una de tres etiquetas (`🟢`, `🟣` o `🟢🟣`), mientras que los puntajes CID, totales, criticidades y justificaciones se documentan como `⚪ Juicio del analista`.
6. **Cero pruebas activas:** Ningún dato de este registro proviene de escaneos, consultas DNS/WHOIS activas, inspección de tráfico ni acceso a portales privados o internos.
7. **Consistencia incremental:** Los mismos IDs (`ACT-01` a `ACT-21`) y etiquetas deben reutilizarse sin alteraciones contradictorias en las Entregas 02 (Seguridad Web), 03 (Bases de Datos) y 04 (Redes LAN/Wi-Fi y Propuesta Final).
