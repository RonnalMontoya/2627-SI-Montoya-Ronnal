---
marp: true
theme: default
size: 16:9
paginate: true
header: 'UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entrega 01'
footer: 'Hospital General Dr. Enrique Ortega Moreira de Durán — Modelo académico, no representa la red real'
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
    display: table;
    font-size: 21px;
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
    font-size: 21px;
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
    padding: 16px 18px;
    font-size: 22px;
  }
  .card.red { border-top-color: #dc2626; background: #fef2f2; }
  .card.green { border-top-color: #16a34a; background: #f0fdf4; }
  .card.purple { border-top-color: #7e22ce; background: #faf5ff; }
  .big {
    font-size: 52px;
    font-weight: 700;
    color: #0f2942;
    line-height: 1.1;
  }
  .hm td, .hm th { text-align: center; font-size: 21px; padding: 12px; }
  .c-crit { background: #fee2e2 !important; color: #991b1b; font-weight: 700; }
  .c-high { background: #ffedd5 !important; color: #9a3412; font-weight: 700; }
  .c-mod  { background: #fef9c3 !important; color: #854d0e; font-weight: 600; }
  .c-low  { background: #dcfce7 !important; color: #166534; }
  code { white-space: nowrap; }
  .row { display: flex; gap: 12px; margin-top: 12px; align-items: stretch; }
  .box {
    flex: 1;
    background: #ffffff;
    border: 2px solid #7e22ce;
    border-radius: 8px;
    padding: 12px 14px;
    font-size: 21px;
    text-align: center;
  }
  .box.ok { border-color: #16a34a; background: #f0fdf4; }
  .box.no { border: 2px dashed #dc2626; background: #fef2f2; color: #991b1b; }
  .arrow { align-self: center; font-size: 22px; color: #0d9488; }
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _header: '' -->
<!-- _footer: '' -->

# Fundamentos, Activos y Gestión del Riesgo

## Entrega 01 — Hospital General Dr. Enrique Ortega Moreira de Durán

**Universidad Estatal Amazónica (UEA)** · Ingeniería en Tecnologías de la Información  
Seguridad Informática (`UEA-L-UFPTI-015`) · Guía de Prácticas #01 · Secciones 1, 2 y 3

**Estudiante:** Montoya Zamora Ronnal · **Docente:** Ing. Edwin Gustavo Fernández Sánchez, Mgs.  
Periodo 2026 - 2027 · 31 de diciembre de 2026

<!-- Saludo breve, indicar alcance: Secciones 1, 2 y 3 de forma estrictamente documental. -->

---

# 1. Contexto: qué es público y qué es generado

| Etiqueta | Datos de este estudio |
| --- | --- |
| 🟢 **Público verificado** | Hospital del MSP, segundo nivel, Durán (km 2,5 vía Durán-Tambo); 120 camas; ~500 000 beneficiarios; emergencia, quirófanos, UCI, diálisis, laboratorio y farmacia. |
| 🟣 **Generado (ficticio)** | ~420 usuarios, ~170 equipos, sistemas (HIS, portal de citas, IAM), red, controles existentes y carencias. |
| 🟢🟣 **Mixto** | Áreas reales del hospital con equipamiento ficticio. |
| ⚪ **Juicio del analista** | Valores CID, probabilidad, impacto y prioridad. |

<div class="note">
<strong>Aviso:</strong> los datos internos son ficticios y <strong>no describen la situación real del hospital</strong>. Entrega documental: sin escaneos, contraseñas ni datos personales.
</div>

<!-- Explicar qué datos provienen de fuentes oficiales y cuáles fueron generados para el ejercicio académico. -->

---

# 2. Hallazgos principales del escenario modelado

<div class="grid">
  <div class="card">
    <div class="big">71,4%</div>
    <strong>15 de 21 activos</strong> son críticos (4) o altos (11).
  </div>
  <div class="card red">
    <div class="big">4</div>
    <strong>riesgos críticos</strong> de 14: <em>ransomware</em>, <em>phishing</em>, robo de credenciales y ataques web.
  </div>
  <div class="card purple">
    <div class="big">9</div>
    <strong>controles que no existen:</strong> VLAN, Wi-Fi invitados, MFA, WAF, SIEM, EDR, MDM, cifrado en reposo y respaldo 3-2-1.
  </div>
</div>

<!-- Idea central: el riesgo se concentra en pocos activos críticos con brechas básicas de bajo costo de cierre. -->

---

# 3. Activos críticos según CID (1–3)

**21 activos en 9 categorías:** 4 críticos · 11 altos · 5 medios · 1 bajo

| ID | Categoría | Activo | C | I | D | Total | Criticidad | Origen |
| --- | --- | --- | :-: | :-: | :-: | :-: | --- | :-: |
| `ACT-04` | Servidores | Servidor de aplicaciones (HIS) | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-07` | Bases de datos | BD clínica e historias médicas | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| `ACT-12` | Autenticación | Directorio centralizado / IAM | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-13` | Info. sensible | Historiales y datos de salud | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |

<!-- Destacar los 4 activos de puntaje máximo 9/9 y la cobertura de las 9 categorías. -->

---

# 4. Arquitectura inicial: una red sin segmentar

<div class="row">
  <div class="box">Pacientes e Internet</div>
  <div class="arrow">⇄</div>
  <div class="box ok">Router / firewall básico<br/><code>ACT-19</code></div>
  <div class="arrow">⇄</div>
  <div class="box ok">Portal de citas con HTTPS<br/><code>ACT-05</code> · <code>ACT-10</code></div>
</div>
<div class="row">
  <div class="box ok"><strong>Red LAN única, sin VLAN</strong> · <code>ACT-16</code></div>
</div>
<div class="row">
  <div class="box">Servidores<br/><code>HIS</code> · <code>IAM</code> · registros</div>
  <div class="box">Bases de datos<br/>clínica · farmacia · admin.</div>
  <div class="box">Intranet<br/><code>ACT-11</code></div>
  <div class="box ok">Wi-Fi del personal<br/>clave compartida</div>
</div>
<div class="row">
  <div class="box">~420 usuarios: asistencial · diagnóstico y apoyo · administrativa y TI</div>
</div>
<div class="row">
  <div class="box no"><strong>NO existe:</strong> VLAN · Wi-Fi invitados · MFA · WAF · SIEM · EDR · MDM · cifrado en reposo · respaldo 3-2-1</div>
</div>

<!-- Modelo académico: verde = control existente supuesto; rojo punteado = carencia supuesta. -->

---

# 5. Estándares y marcos de referencia

| Marco / Norma | Alcance en el caso | Para qué se usa |
| --- | --- | --- |
| **ISO/IEC 27001:2022** | Cláusulas **4–10** | Estructurar la gestión de seguridad |
| **ISO/IEC 27002:2022** | **20 controles** | Controles físicos y lógicos |
| **NIST CSF 2.0** | `GV`, `ID`, `PR`, `DE`, `RC` | Gobernar, proteger y recuperar |
| **CIS Controls v8.1 IG1** | **25 salvaguardas** | Higiene esencial de bajo costo |
| **EGSI 3.0 y LOPDP** | Sector público y datos de salud | Cumplimiento en Ecuador |

<div class="note">
<strong>10 medidas</strong> ajustadas al presupuesto: MFA, respaldo 3-2-1, parches, bloqueo de sesión, VLAN en equipos actuales, cifrado y registro de eventos, entre otras.
</div>

<!-- Aclarar que las salvaguardas usadas son IG1; 12.2 y 16.1 son IG2. -->

---

# 6. Matriz de riesgos: las seis entradas principales

**14 riesgos** · `NR = P × I` · 🔴 `16–25` · 🟠 `10–15` · 🟡 `5–9` · 🟢 `1–4`

| ID | Activo | Amenaza | P | I | NR | Nivel | Tratamiento | Plazo |
| --- | --- | --- | :-: | :-: | :-: | --- | --- | --- |
| `R-01` | `ACT-07/13` | Ransomware | 4 | 5 | **20** | 🔴 Crítico | Mitigar: 3-2-1 + EDR | 0–30 d |
| `R-02` | `ACT-12` | Phishing | 4 | 5 | **20** | 🔴 Crítico | Mitigar: MFA + charla | 0–30 d |
| `R-03` | `ACT-12/04` | Robo de credenciales | 4 | 4 | **16** | 🔴 Crítico | Mitigar: claves únicas | 0–30 d |
| `R-04` | `ACT-10` | Ataques web | 4 | 4 | **16** | 🔴 Crítico | Mitigar: TLS + OWASP | 0–30 d |
| `R-05` | `ACT-07` | Ataques a BD | 3 | 5 | **15** | 🟠 Alto | Mitigar: RBAC + SQLi | 1–3 m |
| `R-06` | `ACT-13/01` | Acceso no autorizado | 3 | 5 | **15** | 🟠 Alto | Mitigar: bloqueo GPO | 0–30 d |

<!-- Explicar un riesgo prioritario: ransomware, P=4 (sin EDR ni copia aislada) e I=5 (detiene la atención). -->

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
| **0–30 días** | `R-01`, `R-02`, `R-03`, `R-04`, `R-06` *(5)* | Copia offline 3-2-1, antimalware y parches, MFA TOTP, cuentas únicas, validación/TLS web y bloqueo GPO. | **Mitigar** *(alto impacto, bajo costo)* |
| **1–3 meses** | `R-05`, `R-07`, `R-08`, `R-09` *(4)* | RBAC/consultas preparadas en BD, hardening, WPA2/WPA3 sin WPS y cifrado móvil. | **Mitigar** + **Evitar** *(WPS)* |
| **3–6 meses** | `R-10`, `R-11`, `R-12`, `R-13`, `R-14` *(5)* | Segmentación VLAN/ACL, cultura/doble chequeo, SLA ISP/nube y Wi-Fi invitados aislado. | **Mitigar**, **Transferir** y **Aceptar** |

<!-- Explicar por qué R-06 entra en 0–30 días (quick win GPO) y por qué R-10 va en 3–6 meses (ventanas sin corte 24/7). -->

---

# 9. Conclusiones

1. **Cuatro activos críticos:** el servidor HIS, la base clínica, el directorio de usuarios y los historiales concentran la mayor exposición.
2. **Prioridad inmediata:** los **4 riesgos críticos** y los accesos no autorizados se atienden en `0–30 días`.
3. **Es viable con poco presupuesto:** MFA, copias aisladas y bloqueo de sesión cierran brechas sin grandes compras.

<div class="note">
<strong>Siguiente:</strong> seguridad web (Entrega 02), bases de datos (Entrega 03) y redes, propuesta y video final (Entrega 04).
</div>

<!-- Cierre breve invitando a revisar los anexos en evidencias/ y anunciando Entrega 02. -->
