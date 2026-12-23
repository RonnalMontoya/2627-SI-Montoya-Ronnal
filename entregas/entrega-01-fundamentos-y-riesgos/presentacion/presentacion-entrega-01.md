# Presentación de Apoyo — Entrega 01: Fundamentos y Riesgos

> **Caso anonimizado:** Hospital General "HG-Durán" *(referencia pública: Hospital General Dr. Enrique Ortega Moreira de Durán — MSP Ecuador)*  
> **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica  
> **Uso:** Estructura lista para trasladar a PowerPoint / Canva / Google Slides (`12 diapositivas`).

---

## Diapositiva 1 — Portada
- **Título:** Entrega 01: Fundamentos, Activos y Gestión del Riesgo
- **Subtítulo:** Caso anonimizado: Hospital General "HG-Durán"
- **Datos:** Seguridad Informática (`UEA-L-UFPTI-015`) · Guía de Prácticas #01 · Montoya Ronnal · Periodo `[Por completar]`
- **Visual sugerido:** Fondo institucional UEA / paleta salud-ciberseguridad (azul oscuro, verde azulado, blanco).
- **Nota del expositor:** Presentar brevemente que esta entrega cubre las Secciones 1, 2 y 3 de forma estrictamente documental.

## Diapositiva 2 — Alcance Ético y Convención de Etiquetas
- **Puntos clave:**
  - Entrega **100% documental** (sin escaneos, sin pruebas activas, sin datos personales ni contraseñas).
  - No incluye diagramas internos ni información reservada real.
  - **Etiquetas de trazabilidad:**
    - 🟢 Público verificado (fuentes oficiales MSP/normativa)
    - 🟣 Generado (elementos ficticios/simulados)
    - 🟢🟣 Mixto (área real + modelado académico)
    - ⚪ Juicio del analista (valoraciones, riesgos y controles)
- **Visual sugerido:** 4 tarjetas con el icono de color y ejemplo corto de una línea.

## Diapositiva 3 — Agenda de la Entrega 01
- **Bloques:**
  1. Caracterización del entorno y activos (Sección 1)
  2. Fundamentos, estándares y controles (Sección 2)
  3. Amenazas, atacantes y matriz de riesgos (Sección 3)
  4. Resultados, conclusiones y próximos pasos
- **Visual sugerido:** Línea horizontal de 4 pasos numerados.

## Diapositiva 4 — Contexto General de "HG-Durán" (1.1–1.2)
- **Puntos clave:**
  - 🟢 Hospital público de segundo nivel de atención (MSP), cantón Durán, Guayas.
  - 🟢 Cobertura proyectada ~500 000 habitantes; diseño de ~120 camas.
  - 🟢🟣 Áreas clave: Consulta Externa, Emergencia, Hospitalización, Centro Quirúrgico/Gineco-Obstétrico, Laboratorio, Imagenología, Farmacia, Rehabilitación y Gestión Administrativa/TI.
  - 🟣 Escenario modelado: ~420 usuarios internos hipotéticos, sistemas HIS/portal web/IAM/BD y conectividad segmentada de referencia.
- **Visual sugerido:** Tabla resumida + ícono de mapa referencial (sin plano interno).

## Diapositiva 5 — Inventario y Clasificación de Activos CID (1.3–1.4)
- **Puntos clave:**
  - **21 activos** en las **9 categorías** de la guía (escala **CID 1–3**, total `3–9`).
  - Distribución por criticidad (⚪): **4 Críticos (19,0%)**, **11 Altos (52,4%)**, **5 Medios (23,8%)** y **1 Bajo (4,8%)**.
  - Activos Críticos (`9/9`): `ACT-04` Servidor HIS, `ACT-07` BD Clínica, `ACT-12` IAM y `ACT-13` Historiales clínicos.
  - Por `Origen del dato`: **6 🟢🟣** · **15 🟣** (datos públicos verificados registrados en `05_registro_procedencia_datos.md`).
- **Visual sugerido:** Gráfico de barras con la distribución `4 / 11 / 5 / 1`.
- **Fuente:** `evidencias/inventario-activos-cia.csv` y `evidencias/05_registro_procedencia_datos.md`.

## Diapositiva 6 — Diagrama Conceptual del Entorno Tecnológico (1.5)
- **Puntos clave:**
  - **Externa (🟣):** Internet / enlace ISP simulado y servicios externos MSP.
  - **Perímetro (⚪):** Firewall / NGFW propuesto.
  - **DMZ (🟣):** Proxy inverso / TLS y servidor web de citas.
  - **Interna (🟣 / 🟢🟣):** Servidores (HIS, IAM, BD, Logs/Backups) + LAN segmentada por áreas + Wi-Fi corporativo e invitados aislados.
- **Visual sugerido:** Render del diagrama Mermaid de `evidencias/diagrama-entorno-tecnologico.md` con aviso visible *"Arquitectura conceptual ficticia"*.

## Diapositiva 7 — Fundamentos de Seguridad Aplicados (2.1)
- **Puntos clave (8 principios):**
  - Confidencialidad · Integridad · Disponibilidad
  - Autenticación · Autorización · Trazabilidad · No repudio · Continuidad de servicios
- **Mensaje central:** En salud, una falla de integridad o disponibilidad puede afectar directamente la atención clínica del paciente.
- **Visual sugerido:** Cuadrícula 2×4 con icono y frase de 6–8 palabras por principio.

## Diapositiva 8 — Estándares y Marco Normativo (2.2)
- **Puntos clave:**
  - **ISO/IEC 27001:2022:** Cláusulas 4–10 (SGSI basado en riesgos).
  - **ISO/IEC 27002:2022:** 20 controles verificados (`5.15–8.28`).
  - **NIST CSF 2.0 (2024):** Subcategorías en `GV`, `ID`, `PR`, `DE` y `RC`.
  - **CIS Controls v8 IG1:** 25 salvaguardas esenciales de bajo costo *(nota: `12.2` y `16.1` son IG2)*.
  - **EGSI 3.0 (MINTEL, 2024) y LOPDP (2021):** Marco público y protección de datos sensibles de salud en Ecuador.
- **Visual sugerido:** Diagrama de capas (Legal Ecuador → Estándar público → Normas/Marcos internacionales).

## Diapositiva 9 — Controles Físicos, Lógicos y Tabla Relacional (2.3–2.4)
- **Puntos clave:**
  - **Físicos:** Acceso biométrico/tarjeta a cuarto técnico, bitácora, UPS, climatización, protección de equipos.
  - **Lógicos:** Copias 3-2-1, EDR/antivirus, parches, contraseñas/MFA, políticas de usuarios, logs centralizados, VLANs, cifrado.
  - **12 relaciones** mapeadas (`Activo → Amenaza → Vulnerabilidad → Impacto → Control → Estándar`).
- **Visual sugerido:** Dos columnas (Físicos / Lógicos) + recorte legible de 3 filas clave (`REL-01`, `REL-02`, `REL-09`).
- **Fuente:** `evidencias/tabla-relacional-controles.csv`.

## Diapositiva 10 — Amenazas y Perfiles de Atacantes (3.1–3.2)
- **Puntos clave:**
  - **12 amenazas evaluadas:** las 11 base de la guía (malware, phishing, accesos no autorizados, pérdida de info, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques web, ataques a BD, interceptación Wi-Fi) + indisponibilidad operativa.
  - **7 perfiles caracterizados:** usuario interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **Visual sugerido:** Nube/lista estructurada a la izquierda (amenazas) y tabla compacta a la derecha (perfiles).

## Diapositiva 11 — Matriz y Mapa de Calor 5×5 (3.3–3.4)
- **Puntos clave:**
  - Escala `NR = P × I`: **🔴 Crítico (`16–25`)** · **🟠 Alto (`10–15`)** · **🟡 Moderado (`5–9`)** · **🟢 Bajo (`1–4`)**.
  - **14 riesgos evaluados (⚪):**
    - **🔴 Críticos (4):** `R-01` Ransomware (20), `R-02` Phishing (20), `R-03` Robo de credenciales (16), `R-04` Ataques web (16).
    - **🟠 Altos (6):** `R-05` BD/SQLi (15), `R-06` Accesos no autorizados (15), `R-07` Config. (12), `R-08` Wi-Fi (12), `R-09` Pérdida (12), `R-10` LAN plana (12).
    - **🟡 Moderados (3):** `R-11` Ing. social (9), `R-12` Errores humanos (8), `R-13` Indisp. externa — *Transferir* (8).
    - **🟢 Bajo (1):** `R-14` Saturación Wi-Fi invitados — *Aceptar* (4).
  - **Horizontes:** `0–30 días` (`R-01`–`R-04`, `R-06`) · `1–3 meses` (`R-05`, `R-07`–`R-09`) · `3–6 meses` (`R-10`–`R-14`).
- **Visual sugerido:** Mapa de calor 5×5 con ubicación exacta de `R-01` a `R-14`.
- **Fuente:** `evidencias/matriz-riesgos.csv`.

## Diapositiva 12 — Conclusiones y Próximos Pasos
- **Conclusiones clave:**
  - Caso realista y éticamente anonimizado con trazabilidad total por etiquetas.
  - 4/21 activos críticos (`9/9`) y 11/21 altos (71,4% prioritarios), junto con **4 riesgos críticos (`16–25`) y 6 altos (`10–15`)**.
  - Controles alineados con ISO 2022, NIST CSF 2.0, CIS v8 IG1, EGSI 3.0 y LOPDP.
- **Hoja de ruta siguiente:**
  - **Entrega 02:** Seguridad en sistemas web (`R-04`, OWASP).
  - **Entrega 03:** Seguridad en bases de datos (`R-05`, `R-01`, mínimo privilegio, SQLi).
  - **Entrega 04:** Redes LAN/Wi-Fi (`R-08`, `R-10`), tráfico, propuesta integral y video final (10–15 min).
- **Visual sugerido:** Línea de tiempo incremental de las 4 entregas con Entrega 01 marcada como completada.
