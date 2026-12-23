---
marp: true
theme: default
size: 16:9
paginate: true
header: 'UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entrega 01'
footer: 'Hospital General "HG-Durán" — Modelo académico, no representa la red real'
style: |
  section {
    font-family: 'Segoe UI', Arial, sans-serif;
    font-size: 23px;
    padding: 46px 60px 56px 60px;
    background: #f8fafc;
    color: #1e293b;
  }
  section.lead {
    background: linear-gradient(135deg, #0f2942 0%, #0f5257 100%);
    color: #f8fafc;
    justify-content: center;
  }
  section.lead h1 {
    color: #ffffff;
    font-size: 42px;
    margin-bottom: 12px;
    border: none;
  }
  section.lead h2 {
    color: #a7f3d0;
    font-size: 24px;
    font-weight: 500;
  }
  section.lead p {
    color: #e2e8f0;
    font-size: 19px;
  }
  h1 {
    color: #0f2942;
    font-size: 32px;
    border-bottom: 3px solid #0d9488;
    padding-bottom: 6px;
    margin-top: 0;
  }
  table {
    font-size: 17px;
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
  }
  th {
    background: #0f2942;
    color: #ffffff;
    padding: 7px 10px;
    text-align: left;
  }
  td {
    padding: 6px 10px;
    border-bottom: 1px solid #cbd5e1;
  }
  tr:nth-child(even) td {
    background: #f1f5f9;
  }
  .note {
    background: #fffbeb;
    border-left: 5px solid #d97706;
    padding: 10px 14px;
    font-size: 17px;
    margin-top: 14px;
  }
  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 14px;
  }
  .card {
    background: #ffffff;
    border: 1px solid #cbd5e1;
    border-top: 4px solid #0d9488;
    border-radius: 8px;
    padding: 12px 14px;
    font-size: 17px;
  }
  .card.red { border-top-color: #dc2626; background: #fef2f2; }
  .card.green { border-top-color: #16a34a; background: #f0fdf4; }
  .card.purple { border-top-color: #7e22ce; background: #faf5ff; }
  .big {
    font-size: 38px;
    font-weight: 700;
    color: #0f2942;
    line-height: 1.1;
  }
  .hm td, .hm th { text-align: center; font-size: 16px; padding: 8px; }
  .c-crit { background: #fee2e2 !important; color: #991b1b; font-weight: 700; }
  .c-high { background: #ffedd5 !important; color: #9a3412; font-weight: 700; }
  .c-mod  { background: #fef9c3 !important; color: #854d0e; font-weight: 600; }
  .c-low  { background: #dcfce7 !important; color: #166534; }
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Fundamentos, Activos y Gestión del Riesgo

## Entrega 01 — Caso anonimizado: Hospital General "HG-Durán"

**Universidad Estatal Amazónica (UEA)** · Seguridad Informática (`UEA-L-UFPTI-015`)  
Guía de Prácticas #01 · Secciones 1, 2 y 3 · **100% documental**

Montoya Ronnal · Periodo `[Por completar]` · 22 de diciembre de 2026

<!-- Saludo breve, indicar alcance: Secciones 1, 2 y 3 de forma estrictamente documental. -->

---

# 1. Contexto y Trazabilidad de Datos

**Hospital General "HG-Durán"** *(modelo académico basado en datos públicos del Hospital General Dr. Enrique Ortega Moreira de Durán — MSP Ecuador).*

| Etiqueta | Qué datos incluye en este estudio |
| --- | --- |
| 🟢 **Público verificado** | Establecimiento público MSP de 2.° nivel en Durán, Guayas; ~500 000 hab.; ~120 camas; cartera de servicios (`salud.gob.ec`, `gob.ec`). |
| 🟣 **Generado (ficticio)** | Nombre anonimizado, ~420 usuarios internos, ~170 equipos/tablets, servidores, HIS, portal de citas, IAM, VLANs y supuestos de red. |
| 🟢🟣 **Mixto** | Áreas asistenciales reales vinculadas a activos tecnológicos modelados. |
| ⚪ **Juicio del analista** | Puntajes CID, niveles de riesgo, brechas, priorización y controles. |

<div class="note">
<strong>Aviso obligatorio:</strong> Esta entrega es 100% documental (sin escaneos, contraseñas ni datos personales) y <strong>no representa la red real</strong> de la institución.
</div>

<!-- Explicar qué datos provienen de fuentes oficiales y cuáles fueron generados para el ejercicio académico. -->

---

# 2. Hallazgos Principales del Diagnóstico

<div class="grid">
  <div class="card">
    <div class="big">71,4%</div>
    <strong>15 de 21 activos</strong> son Críticos (4) o Altos (11) en escala CID 1–3.
  </div>
  <div class="card red">
    <div class="big">9 brechas</div>
    Controles que <strong>NO existen</strong> aún: MFA, VLAN, WAF, SIEM, EDR y 3-2-1.
  </div>
  <div class="card purple">
    <div class="big">10 riesgos</div>
    <strong>4 Críticos</strong> (16–25) y <strong>6 Altos</strong> (10–15) de 14 evaluados.
  </div>
</div>

- La mayor exposición combina **datos sensibles de salud** (LOPDP) con necesidad de **disponibilidad 24/7** en Emergencia y Farmacia.
- Existen **6 controles básicos iniciales** (NAT, HTTPS, antivirus parcial, llave física, usuario/clave y copia local), insuficientes frente a *ransomware* y *phishing*.

<!-- Idea central: el riesgo se concentra en pocos activos críticos con brechas básicas de bajo costo de cierre. -->

---

# 3. Activos de Información y Clasificación CID (1–3)

**21 activos en 9 categorías** (`1` Bajo · `2` Medio · `3` Alto/Crítico — **Total `3–9`**) · `6 🟢🟣` · `15 🟣`

| ID | Categoría | Activo (referencia) | C | I | D | Total | Criticidad | Origen |
| --- | --- | --- | :-: | :-: | :-: | :-: | --- | :-: |
| `ACT-04` | Servidores | Servidor de aplicaciones (HIS) | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-07` | Bases de datos | BD clínica e historias médicas | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| `ACT-12` | Autenticación | Directorio centralizado / IAM | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-13` | Info. sensible | Historiales y datos de salud | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |

**Distribución total (⚪):** **4 Críticos (`9`)** · **11 Altos (`7–8`)** · **5 Medios (`5–6`)** · **1 Bajo (`4`)** *(detalle completo en `inventario-activos-cia.csv`).*

<!-- Destacar los 4 activos de puntaje máximo 9/9 y la cobertura de las 9 categorías. -->

---

# 4. Arquitectura Inicial Conceptual (1.5)

*Modelo académico, no representa la red real* — Editable en `evidencias/03_diagrama_general_entorno_inicial.drawio`

<div class="grid">
  <div class="card green">
    <strong>✅ Controles existentes (6)</strong><br/>
    • Router/NAT básico (<code>ACT-19</code>)<br/>
    • HTTPS básico (<code>ACT-10</code>)<br/>
    • Login usuario/clave (<code>ACT-12</code>)<br/>
    • Antivirus local parcial<br/>
    • Llave física cuarto técnico<br/>
    • Copia local manual
  </div>
  <div class="card purple">
    <strong>🏥 Capas lógicas (🟣 / 🟢🟣)</strong><br/>
    • Internet → Perímetro → DMZ web<br/>
    • Servidores: HIS, Web, IAM<br/>
    • BD: Clínica, Farmacia/Lab, Admin<br/>
    • LAN plana + Wi-Fi staff<br/>
    • ~420 usuarios en 3 macro-áreas
  </div>
  <div class="card red">
    <strong>❌ NO existen aún (brechas ⚪)</strong><br/>
    • Segmentación VLAN / ACL<br/>
    • Wi-Fi invitados / WPA3<br/>
    • MFA y WAF/IPS avanzado<br/>
    • SIEM / Logs centralizados<br/>
    • EDR y MDM en tablets<br/>
    • Respaldo 3-2-1 y cifrado reposo
  </div>
</div>

<!-- Señalar claramente el flujo lógico y la diferencia visual entre controles existentes y brechas. -->

---

# 5. Estándares Verificados y Controles de Bajo Costo

| Marco / Norma | Alcance verificado en el caso | Rol principal |
| --- | --- | --- |
| **ISO/IEC 27001:2022** | Cláusulas **4–10** | Estructura y mejora del SGSI |
| **ISO/IEC 27002:2022** | **20 controles** (`5.15`–`8.28`) | Catálogo físico, lógico y organizacional |
| **NIST CSF 2.0 (2024)** | `GV`, `ID`, `PR`, `DE`, `RC` | Gobernanza, protección y recuperación |
| **CIS Controls v8.1 IG1** | **25 salvaguardas IG1** *(no `12.2`/`16.1`)* | Higiene esencial de bajo costo |
| **EGSI 3.0 / Regl. LOPDP** | Acuerdo `2024-0003` / Decreto `904` | Cumplimiento público y datos de salud |

**Enfoque presupuestario:** **10 medidas** nativas y *open source* (GPO, MFA TOTP, disco offline 3-2-1, parches, VLAN en equipos actuales, BitLocker/dm-crypt y Wazuh).

<!-- Aclarar que cada número de control fue verificado y que CIS 12.2 y 16.1 corresponden a IG2. -->

---

# 6. Matriz de Riesgos 5×5 (Principales Entradas)

**14 riesgos (`R-01`–`R-14`)** · Umbral `NR = P × I`: 🔴 `16–25` · 🟠 `10–15` · 🟡 `5–9` · 🟢 `1–4`

| ID | Activo | Amenaza | P | I | NR | Nivel | Tratamiento | Plazo |
| --- | --- | --- | :-: | :-: | :-: | --- | --- | --- |
| `R-01` | `ACT-07/13` | Ransomware | 4 | 5 | **20** | 🔴 Crítico | Mitigar: 3-2-1 + EDR | 0–30 d |
| `R-02` | `ACT-12` | Phishing | 4 | 5 | **20** | 🔴 Crítico | Mitigar: MFA + charla | 0–30 d |
| `R-03` | `ACT-12/04` | Robo credenciales | 4 | 4 | **16** | 🔴 Crítico | Mitigar: claves únicas | 0–30 d |
| `R-04` | `ACT-10` | Ataques web | 4 | 4 | **16** | 🔴 Crítico | Mitigar: TLS + OWASP | 0–30 d |
| `R-05` | `ACT-07` | Ataques a BD | 3 | 5 | **15** | 🟠 Alto | Mitigar: RBAC + SQLi | 1–3 m |
| `R-06` | `ACT-13/01` | Acceso no autorizado | 3 | 5 | **15** | 🟠 Alto | Mitigar: bloqueo GPO | 0–30 d |

*Completan la matriz: `R-07`–`R-10` (🟠 12), `R-11`–`R-13` (🟡 8–9, incl. Transferir SLA) y `R-14` (🟢 4, Aceptar).*

<!-- Indicar que los 14 riesgos cubren las 11 amenazas base y los 7 perfiles de atacantes de la guía. -->

---

# 7. Mapa de Calor 5×5 (Ubicación de IDs)

<table class="hm">
  <thead>
    <tr><th>P ↓ \ I →</th><th>I = 1</th><th>I = 2</th><th>I = 3</th><th>I = 4</th><th>I = 5</th></tr>
  </thead>
  <tbody>
    <tr><th>P = 5</th><td class="c-mod">5</td><td class="c-high">10</td><td class="c-high">15</td><td class="c-crit">20</td><td class="c-crit">25</td></tr>
    <tr><th>P = 4</th><td class="c-low">4</td><td class="c-mod">8 · R-12</td><td class="c-high">12 · R-07</td><td class="c-crit">16 · R-03, R-04</td><td class="c-crit">20 · R-01, R-02</td></tr>
    <tr><th>P = 3</th><td class="c-low">3</td><td class="c-mod">6</td><td class="c-mod">9 · R-11</td><td class="c-high">12 · R-08, R-09, R-10</td><td class="c-high">15 · R-05, R-06</td></tr>
    <tr><th>P = 2</th><td class="c-low">2</td><td class="c-low">4 · R-14</td><td class="c-mod">6</td><td class="c-mod">8 · R-13</td><td class="c-high">10</td></tr>
    <tr><th>P = 1</th><td class="c-low">1</td><td class="c-low">2</td><td class="c-low">3</td><td class="c-low">4</td><td class="c-low">5</td></tr>
  </tbody>
</table>

**Totales (⚪):** **4 Críticos** (28,6%) · **6 Altos** (42,9%) · **3 Moderados** (21,4%) · **1 Bajo** (7,1%).

<!-- Mostrar concentración de riesgo en el cuadrante superior derecho (P≥3, I≥4). -->

---

# 8. Plan de Tratamiento por Horizontes

Criterios: **nivel (`NR`)**, **impacto asistencial / LOPDP** y **costo / esfuerzo**.

| Horizonte | Riesgos | Acción clave | Estrategia |
| --- | --- | --- | --- |
| **0–30 días** | `R-01`, `R-02`, `R-03`, `R-04`, `R-06` *(5)* | Copia offline 3-2-1, MFA TOTP, cuentas únicas, validación/TLS web y bloqueo GPO. | **Mitigar** *(alto impacto, bajo costo)* |
| **1–3 meses** | `R-05`, `R-07`, `R-08`, `R-09` *(4)* | RBAC/consultas preparadas en BD, hardening, WPA2/WPA3 sin WPS y cifrado móvil. | **Mitigar** + **Evitar** *(WPS)* |
| **3–6 meses** | `R-10`, `R-11`, `R-12`, `R-13`, `R-14` *(5)* | Segmentación VLAN/ACL, cultura/doble chequeo, SLA ISP/nube y Wi-Fi invitados aislado. | **Mitigar**, **Transferir** y **Aceptar** |

<!-- Explicar por qué R-06 entra en 0–30 días (quick win GPO) y por qué R-10 va en 3–6 meses (ventanas sin corte 24/7). -->

---

# 9. Conclusiones y Siguientes Entregas

1. **Trazabilidad ética:** **Hospital General "HG-Durán"** separa hechos públicos (`🟢`), supuestos ficticios (`🟣`) y valoraciones (`⚪`), sin exponer información real.
2. **Prioridad clara:** **4 activos críticos (`9/9`)** y **4 riesgos críticos (`16–25`)** concentran el esfuerzo inmediato de `0–30 días`.
3. **Viabilidad presupuestaria:** **ISO 2022, NIST CSF 2.0, CIS v8.1 IG1, EGSI 3.0 y Regl. LOPDP** permiten cerrar brechas con medidas nativas y *open source*.

| Siguiente etapa | Enfoque incremental | Riesgos base |
| --- | --- | --- |
| **Entrega 02** | Seguridad en sistemas web (OWASP) | `R-04` |
| **Entrega 03** | Seguridad en bases de datos (privilegios / SQLi) | `R-05`, `R-01` |
| **Entrega 04** | Redes LAN/Wi-Fi, tráfico, propuesta y video final (10–15 min) | `R-08`, `R-10` |

<!-- Cierre breve invitando a revisar los anexos en evidencias/ y anunciando Entrega 02. -->
