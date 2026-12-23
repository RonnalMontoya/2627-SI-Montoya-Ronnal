# Diagrama General del Entorno Tecnológico Inicial — Hospital General Dr. Enrique Ortega Moreira de Durán (1.5)

> **Aviso obligatorio:** **Modelo académico, no representa la red real.**  
> Este diagrama ilustra un estado inicial conceptual y ficticio para la Actividad 1.5 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`). **No contiene direcciones IP reales, nombres de servidores reales, contraseñas ni planos internos** del Hospital General Dr. Enrique Ortega Moreira de Durán.

- **Imagen (PNG):** [03_diagrama_general_entorno_inicial.png](03_diagrama_general_entorno_inicial.png)
- **Versión editable Draw.io:** [03_diagrama_general_entorno_inicial.drawio](03_diagrama_general_entorno_inicial.drawio) *(abrir en Draw.io Desktop, `app.diagrams.net` o la extensión Draw.io de VS Code).*

---

## Leyenda de Procedencia y Estado de Controles

| Símbolo / Color | Significado |
| --- | --- |
| 🟢 **Público verificado** | Nombres de áreas y servicios confirmados en fuentes oficiales del MSP (`salud.gob.ec`). |
| 🟣 **Generado** | Toda la red interna: equipos, servidores, sistemas, cantidades y controles (existentes o inexistentes). |
| 🟢🟣 **Mixto** | Área o servicio real con equipamiento y usuarios generados. |
| **Caja verde (`EXISTE`)** | Control existente supuesto en el escenario inicial (requiere fortalecimiento). |
| **Caja roja punteada (`NO EXISTE`)** | Control de seguridad **inexistente** en la línea base inicial (brecha identificada para Fases 2–8). |

---

## Diagrama General Inicial (Mermaid)

```mermaid
flowchart TB
    TITLE["Hospital General Dr. Enrique Ortega Moreira de Durán — Entorno Inicial<br/>Modelo académico, no representa la red real"]
    LEY["LEYENDA DE PROCEDENCIA<br/>🟢 Público verificado: nombres de áreas y servicios<br/>🟣 Generado: red, equipos, sistemas y controles<br/>🟢🟣 Mixto: área real con equipamiento generado<br/>Verde: control existente · Rojo punteado: NO existe"]

    subgraph EXT["SALIDA A INTERNET Y USUARIOS EXTERNOS (🟣 Generado)"]
        CIT["Pacientes / Ciudadanos<br/>(Acceso externo variable)"]
        INET(("Internet / Enlace ISP<br/>(Salida simulada 🟣)"))
    end

    subgraph PERIM["PERÍMETRO DE BORDE (🟣 Generado)"]
        FW["ACT-19: Router de borde / Firewall básico<br/>[EXISTE: NAT y filtrado básico]"]
        NOWAF["[NO EXISTE] WAF / IPS avanzado<br/>(Brecha 🟣)"]
    end

    subgraph WEBZ["APLICACIONES WEB (🟣 Generado)"]
        WEB_PORTAL["ACT-10: Portal web y citas<br/>[EXISTE: HTTPS básico]"]
        WEB_ADMIN["ACT-11: Panel admin / Intranet<br/>(Acceso interno)"]
    end

    subgraph SRVZ["SERVIDORES Y AUTENTICACIÓN (🟣 Generado)"]
        SRV_WEB["ACT-05: Servidor Web<br/>(DMZ conceptual)"]
        SRV_HIS["ACT-04: Servidor HIS<br/>(Aplicaciones clínicas)"]
        IAM["ACT-12: Directorio / IAM<br/>[EXISTE: Usuario + clave]"]
        NOMFA["[NO EXISTE] MFA<br/>(Brecha 🟣)"]
        SRV_LOG["ACT-06: Servidor de registros y respaldos<br/>[EXISTE: Copia local manual]<br/>Sin SIEM ni logs centralizados (🟣)"]
    end

    subgraph DBZ["BASES DE DATOS (🟣 Generado)"]
        DB_CLIN[("ACT-07: BD Clínica e Historias<br/>(ACT-13 datos LOPDP)")]
        DB_FARM[("ACT-08: BD Farmacia y Lab<br/>(ACT-14 resultados)")]
        DB_ADM[("ACT-09: BD Admin y Usuarios<br/>(ACT-15 nómina ficticia)")]
        NOBKP["ACT-21: Respaldo offline 3-2-1 / Nube<br/>[NO EXISTE — Solo copia local manual 🟣]"]
        NOENC["[NO EXISTE] Cifrado en reposo generalizado<br/>(Brecha 🟣)"]
    end

    subgraph LANZ["RED LAN INTERNA — SIN SEGMENTACIÓN VLAN (🟣 Generado)"]
        SW["ACT-16: Switches LAN cableados<br/>[EXISTE: Conectividad básica]"]
        NOVLAN["[NO EXISTE] Segmentación VLAN / ACL / Port Security<br/>(Brecha 🟣)"]
    end

    subgraph WIFIZ["RED INALÁMBRICA Wi-Fi (🟣 Generado)"]
        AP["ACT-17: Puntos de Acceso Wi-Fi Staff<br/>[EXISTE: Contraseña compartida básica]"]
        NOWIFI["ACT-18: Wi-Fi Invitados aislado / WPA3<br/>[NO EXISTE — Brecha 🟣]"]
    end

    subgraph USERS["USUARIOS Y ÁREAS — ~420 usuarios ficticios (🟢🟣 Mixto)"]
        U_ASIST["Área Asistencial (🟢🟣)<br/>Consulta Externa, Emergencia,<br/>Hospitalización, Centro Quirúrgico,<br/>Gineco-Obstetricia, UCI y Diálisis<br/>ACT-01: ~90 PCs | ACT-20: ~20 tablets"]
        U_DIAG["Diagnóstico y Apoyo (🟢🟣)<br/>Laboratorio, Imagenología,<br/>Medicina Transfusional, Endoscopía,<br/>Farmacia y Rehabilitación<br/>ACT-03: ~15 estaciones"]
        U_ADMIN["Administrativa y TI (🟣)<br/>Admisión, Estadística, Talento Humano,<br/>Bodega y Soporte TI<br/>ACT-02: ~45 PCs"]
    end

    subgraph CTRL_EXIST["CONTROLES EXISTENTES INICIALES (Supuestos 🟣)"]
        C_AV["Antivirus básico en parte de PCs<br/>(Sin EDR centralizado)"]
        C_FIS["Acceso físico básico a cuarto técnico<br/>(Llave/puerta — sin biometría ni bitácora)"]
        C_BKP["Copia local manual periódica<br/>(Sin prueba de restauración)"]
    end

    subgraph CTRL_MISS["CONTROLES QUE NO EXISTEN AÚN (Brechas 🟣)"]
        M_EDR["[NO EXISTE] EDR centralizado"]
        M_MDM["[NO EXISTE] MDM en tablets/móviles"]
    end

    TITLE ~~~ LEY ~~~ EXT
    CIT <--> INET
    INET <--> FW
    FW -.-> NOWAF
    FW <--> SRV_WEB
    SRV_WEB --> WEB_PORTAL
    FW <--> SW
    SW <--> WEB_ADMIN
    SW <--> SRV_HIS
    SW <--> IAM
    IAM -.-> NOMFA
    SRV_WEB <--> SRV_HIS
    SRV_HIS <--> IAM
    SRV_HIS <--> DB_CLIN
    SRV_HIS <--> DB_FARM
    WEB_ADMIN <--> DB_ADM
    DB_CLIN -.-> NOBKP
    DB_CLIN -.-> NOENC
    SW -.-> NOVLAN
    SW <--> AP
    AP -.-> NOWIFI
    SW <--> U_ASIST
    SW <--> U_DIAG
    SW <--> U_ADMIN
    AP <--> U_ASIST
    SRV_HIS --> SRV_LOG
    CTRL_EXIST ~~~ LANZ
    CTRL_MISS ~~~ LANZ

    classDef exist fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    classDef gen fill:#f3e5f5,stroke:#6a1b9a,stroke-width:1.5px,color:#4a148c
    classDef mix fill:#e0f2f1,stroke:#00695c,stroke-width:2px,color:#004d40
    classDef miss fill:#ffebee,stroke:#c62828,stroke-width:2px,stroke-dasharray: 5 5,color:#b71c1c
    classDef titleBox fill:#263238,stroke:#263238,color:#ffffff,font-weight:bold

    class TITLE titleBox
    class FW,WEB_PORTAL,IAM,SW,AP,SRV_LOG,C_AV,C_FIS,C_BKP exist
    class CIT,INET,SRV_WEB,SRV_HIS,WEB_ADMIN,DB_CLIN,DB_FARM,DB_ADM gen
    class U_ASIST,U_DIAG,U_ADMIN mix
    class NOWAF,NOMFA,NOBKP,NOENC,NOVLAN,NOWIFI,M_EDR,M_MDM miss
```

---

## Resumen de Controles Existentes vs. Inexistentes

| Control | Estado inicial | Activo(s) relacionado(s) | Origen / Etiqueta |
| --- | --- | --- | :-: |
| Router de borde / NAT y filtrado básico | **Existe** *(básico)* | `ACT-19` | 🟣 |
| HTTPS básico en portal web | **Existe** *(sin WAF)* | `ACT-10`, `ACT-05` | 🟣 |
| Autenticación usuario + contraseña | **Existe** *(sin MFA)* | `ACT-12` | 🟣 |
| Antivirus básico local en estaciones | **Existe** *(parcial, sin EDR)* | `ACT-01`, `ACT-02`, `ACT-03` | 🟣 |
| Acceso físico con llave a cuarto técnico | **Existe** *(sin biometría/bitácora)* | `ACT-04`, `ACT-07`, `ACT-12` | 🟣 |
| Copia de seguridad local manual | **Existe** *(sin prueba ni copia externa)* | `ACT-06`, `ACT-07`, `ACT-08`, `ACT-09` | 🟣 |
| Segmentación VLAN / ACL / Port Security | **NO existe** | `ACT-16` | 🟣 |
| Wi-Fi de invitados aislado / WPA3 | **NO existe** | `ACT-17`, `ACT-18` | 🟣 |
| Autenticación multifactor (MFA) | **NO existe** | `ACT-12`, `ACT-04`, `ACT-11` | 🟣 |
| WAF / IPS avanzado | **NO existe** | `ACT-10`, `ACT-19` | 🟣 |
| SIEM / registro centralizado de eventos | **NO existe** | `ACT-06` *(sin centralización)* | 🟣 |
| EDR centralizado | **NO existe** | `ACT-01`–`ACT-04` | 🟣 |
| Respaldos offline/inmutables 3-2-1 / nube | **NO existe** | `ACT-21` *(propuesto)* | 🟣 |
| Cifrado en reposo generalizado | **NO existe** | `ACT-07`–`ACT-09`, `ACT-20` | 🟣 |
| Gestión remota de móviles (MDM) | **NO existe** | `ACT-20` | 🟣 |

*Recordatorio final:* **modelo académico, no representa la red real.**
