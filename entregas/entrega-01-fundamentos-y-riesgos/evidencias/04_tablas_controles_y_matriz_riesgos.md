# Tablas de controles y matriz de riesgos — Hospital General Dr. Enrique Ortega Moreira de Durán

> **Modelo académico, no representa la red real.** Los datos internos son ficticios y no describen la situación real del hospital. En `Origen`, 🟣 indica un escenario generado. Las valoraciones (probabilidad, impacto, nivel, tratamiento, plazo y prioridad) son ⚪ juicio del analista.

Contenido relacionado: [informe, Secciones 4.2 y 4.3](../documento/INFORME_AVANCE_01.md) · [inventario de activos](inventario-activos-cia.csv) · [tabla en CSV](tabla-relacional-controles.csv) · [matriz en CSV](matriz-riesgos.csv)

---

## 1. Tabla relacional de controles (2.4)

`ISO` corresponde a ISO/IEC 27002:2022 y `CIS` a CIS Controls v8.1 IG1.

| ID | Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002 / CIS) | NIST CSF 2.0 | Origen |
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

### 1.1 Justificación de controles prioritarios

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

## 2. Amenazas internas y externas (3.1)

| # | Amenaza | Tipo | Aplicación al Hospital de Durán |
| :-: | --- | --- | --- |
| 1 | Malware (*ransomware*) | Externa/Mixta | Cifrado de la BD clínica (`ACT-07`) o de las PCs (`ACT-01`), con parálisis de la atención. |
| 2 | Phishing | Externa | Suplantación del MSP o de soporte para robar credenciales (`ACT-12`). |
| 3 | Accesos no autorizados | Interna/Externa | Consulta indebida en sesiones abiertas o con permisos no revocados. |
| 4 | Pérdida de información | Interna/Accidental | Extravío de tablets sin cifrar (`ACT-20`) o copias no verificadas. |
| 5 | Robo de credenciales | Externa/Interna | Compromiso de claves compartidas entre turnos (`ACT-04`, `ACT-12`). |
| 6 | Ingeniería social | Externa | Llamada suplantando a un usuario para restablecer claves o extraer listados (`ACT-15`). |
| 7 | Errores humanos | Interna | Fallos de digitación en Farmacia (`ACT-08`) o borrado accidental. |
| 8 | Malas configuraciones | Interna | Servicios innecesarios y valores por defecto en servidores. |
| 9 | Ataques web y a bases de datos | Externa/Interna | Explotación del portal (`ACT-10`, XSS o sesiones) o SQLi en `ACT-07`. |
| 10 | Interceptación Wi-Fi | Externa/Interna | Escucha o intrusión en `ACT-17` (clave compartida o WPS activo). |
| 11 | Indisponibilidad externa / LAN plana | Externa/Mixta | Caída del proveedor de internet (`ACT-05`, `ACT-21`) o movimiento lateral en `ACT-16`. |

## 3. Perfiles de atacantes (3.2)

| Perfil | Motivación | Capacidad | Vector típico |
| --- | --- | --- | --- |
| Interno negligente | Sin intención maliciosa | Baja | Sesiones abiertas, errores, adjuntos de *phishing*. |
| Interno malintencionado | Beneficio o resentimiento | Baja–Media | Abuso de privilegios y fuga de historiales (`ACT-13`). |
| Externo | Acceso o extracción puntual | Media–Alta | Portal web (`ACT-10`), *phishing* dirigido, Wi-Fi. |
| Ciberdelincuente | Extorsión o venta de datos | Alta | *Ransomware*, robo de credenciales, ataques a BD. |
| Bot automatizado | Explotación masiva | Media (automatizada) | Escaneo del portal y fuerza bruta en el inicio de sesión. |
| Competidor desleal | Ventaja informativa | Baja–Media | Ingeniería social sobre datos administrativos. |
| Oportunista | Aprovechar descuidos | Baja–Media | Equipos desbloqueados, claves por defecto, Wi-Fi. |

---

## 4. Matriz de riesgos 5×5 (3.3)

### 4.1 Escalas

| Valor | Probabilidad (P) | Impacto (I) |
| :-: | --- | --- |
| 1 | Muy baja: requiere circunstancias excepcionales. | Insignificante: sin efecto apreciable en la atención. |
| 2 | Baja: podría ocurrir, pero rara vez. | Menor: molestia local que se corrige pronto. |
| 3 | Media: requiere una condición adicional (cercanía física o acceso previo). | Moderado: afecta un área o un servidor y es recuperable. |
| 4 | Alta: la debilidad está presente y la amenaza es frecuente o fácil de ejecutar. | Mayor: afecta varias áreas, la red o datos relevantes. |
| 5 | Muy alta: se espera que ocurra de forma repetida o ya está ocurriendo. | Catastrófico: detiene la atención crítica o expone datos de salud de forma masiva. |

**Nivel `NR = P × I`:** **🔴 Crítico `16–25`** · **🟠 Alto `10–15`** · **🟡 Moderado `5–9`** · **🟢 Bajo `1–4`**.

### 4.2 Matriz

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

### 4.3 Justificación de probabilidad e impacto

No existen datos históricos del hospital; los valores se estiman a partir de las carencias supuestas en el escenario y, para *ransomware*, del informe de [ENISA (2023)](https://www.enisa.europa.eu/publications/health-threat-landscape).

| ID | P | Por qué esa probabilidad | I | Por qué ese impacto |
| --- | :-: | --- | :-: | --- |
| `R-01` | 4 | *Ransomware* es frecuente en salud (54 % en el informe de ENISA) y no hay EDR ni copia aislada. | 5 | Detiene la atención y puede perder historias clínicas. |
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

---

## 5. Mapa de calor 5×5

| Probabilidad ↓ \ Impacto → | `I = 1` | `I = 2` | `I = 3` | `I = 4` | `I = 5` |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`P = 5`** | `5` (🟡) | `10` (🟠) | `15` (🟠) | `20` (🔴) | `25` (🔴) |
| **`P = 4`** | `4` (🟢) | `8` (🟡) **`R-12`** | `12` (🟠) **`R-07`** | `16` (🔴) **`R-03`, `R-04`** | `20` (🔴) **`R-01`, `R-02`** |
| **`P = 3`** | `3` (🟢) | `6` (🟡) | `9` (🟡) **`R-11`** | `12` (🟠) **`R-08`, `R-09`, `R-10`** | `15` (🟠) **`R-05`, `R-06`** |
| **`P = 2`** | `2` (🟢) | `4` (🟢) **`R-14`** | `6` (🟡) | `8` (🟡) **`R-13`** | `10` (🟠) |
| **`P = 1`** | `1` (🟢) | `2` (🟢) | `3` (🟢) | `4` (🟢) | `5` (🟡) |

---

## 6. Priorización justificada (3.4)

**Criterios:** (1) nivel `NR`; (2) impacto en la operación asistencial y en la protección de datos (LOPDP); (3) costo y esfuerzo, adelantando las medidas rápidas y baratas.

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

### Hoja de ruta

| Horizonte | Riesgos | Justificación | Estrategia predominante |
| --- | --- | --- | --- |
| **0–30 días** | `R-01`, `R-02`, `R-03`, `R-04`, `R-06` | Los cuatro críticos y `R-06`, de alto impacto y costo muy bajo. | Mitigar |
| **1–3 meses** | `R-05`, `R-07`, `R-08`, `R-09` | Cambios controlados en base de datos y código, hardening, Wi-Fi y cifrado. | Mitigar y Evitar (WPS) |
| **3–6 meses** | `R-10`, `R-11`, `R-12`, `R-13`, `R-14` | Segmentación planificada, procesos, transferencia por SLA y aceptación del riesgo residual. | Mitigar, Transferir y Aceptar |
