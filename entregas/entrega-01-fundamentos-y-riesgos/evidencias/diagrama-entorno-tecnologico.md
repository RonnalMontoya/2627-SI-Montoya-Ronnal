# Diagrama General del Entorno Tecnológico de Referencia — Hospital General "HG-Durán"

> **Nota ética y de alcance (🟣 Generado / 🟢🟣 Mixto):**  
> Este diagrama representa una **arquitectura conceptual y ficticia de referencia académica** elaborada únicamente para la Actividad 1.5 de la Guía de Prácticas #01 (`UEA-L-UFPTI-015`). **No corresponde ni refleja planos, topologías, direcciones IP, equipos ni diagramas internos reales** del Hospital General Dr. Enrique Ortega Moreira de Durán.

## Convención de etiquetas de datos

- 🟢 **Público verificado:** áreas/servicios de carácter público citados en fuentes oficiales del MSP Ecuador.
- 🟣 **Generado:** componentes tecnológicos, zonas de red, controles y servidores ficticios diseñados para el ejercicio académico.
- 🟢🟣 **Mixto:** combinación de área asistencial/administrativa real con carga tecnológica modelada.
- ⚪ **Juicio del analista:** ubicación y selección recomendada de controles de seguridad.

## Diagrama Conceptual (Mermaid)

```mermaid
flowchart TB
    subgraph EXT["Zona Externa (🟣 Generado)"]
        INET["Internet / Enlace ISP<br/>(Proveedor simulado)"]
        MSP_REF["Servicios Externos MSP / Nube<br/>(Referencia conceptual 🟣)"]
    end

    subgraph PERIM["Perímetro de Seguridad Propuesto (⚪ Juicio del analista)"]
        FW["Firewall Perimetral / NGFW<br/>+ VPN de gestión (propuesto)"]
    end

    subgraph DMZ["Zona DMZ Simulada (🟣 Generado)"]
        WEB["Servidor de Aplicación Web<br/>(Portal de citas y consulta)"]
        RPROXY["Proxy Inverso / TLS<br/>(Control propuesto)"]
    end

    subgraph SRV["Zona de Servidores Internos (🟣 Generado)"]
        APP["Servidor de Aplicaciones<br/>(HIS / Gestión clínica ficticio)"]
        AUTH["Servidor de Autenticación<br/>(Directorio / IAM centralizado)"]
        DB["Servidor de Base de Datos<br/>(Historias clínicas, farmacia, lab)"]
        LOG["Servidor de Logs y Respaldos<br/>(SIEM / Backup propuesto)"]
    end

    subgraph LAN["Red LAN Segmentada por Áreas (🟢🟣 Mixto)"]
        SW_CORE["Switch Core / Distribución<br/>(Segmentación lógica propuesta)"]
        ASIST["Área Asistencial<br/>Consulta Externa, Emergencia,<br/>Hospitalización y Centro Quirúrgico"]
        DIAG["Área Diagnóstico y Apoyo<br/>Laboratorio, Imagenología,<br/>Farmacia y Rehabilitación"]
        ADMIN["Área Administrativa y TI<br/>Estadística, Talento Humano,<br/>Facturación/Activos y Soporte TI"]
    end

    subgraph WIFI["Red Inalámbrica Propuesta (🟣 Generado / ⚪)"]
        AP_CORP["Puntos de Acceso Corporativos<br/>(SSID Staff - WPA2/WPA3)"]
        AP_GUEST["Puntos de Acceso Invitados<br/>(SSID Visitantes aislado)"]
        MOV["Dispositivos Móviles / Tablets<br/>(Personal autorizado y visitantes)"]
    end

    INET <--> FW
    MSP_REF <--> FW
    FW <--> RPROXY
    RPROXY <--> WEB
    WEB <--> APP
    FW <--> SW_CORE
    SW_CORE <--> APP
    SW_CORE <--> AUTH
    SW_CORE <--> DB
    SW_CORE <--> LOG
    APP <--> AUTH
    APP <--> DB
    APP -.-> LOG
    AUTH -.-> LOG
    DB -.-> LOG
    SW_CORE <--> ASIST
    SW_CORE <--> DIAG
    SW_CORE <--> ADMIN
    SW_CORE <--> AP_CORP
    FW -.-> AP_GUEST
    AP_CORP <--> MOV
    AP_GUEST -.-> MOV
```

## Leyenda de Componentes Principales

| Componente | Zona | Descripción | Etiqueta |
| --- | --- | --- | --- |
| Internet / Enlace ISP | Externa | Conectividad externa simulada para portal web y servicios autorizados. | 🟣 Generado |
| Servicios Externos MSP / Nube | Externa | Referencia conceptual a interoperabilidad gubernamental/respaldo externo. | 🟣 Generado |
| Firewall Perimetral / NGFW | Perímetro | Control de tráfico entrante/saliente, filtrado y aislamiento de zonas (propuesto). | ⚪ Juicio del analista |
| Proxy Inverso / Servidor Web | DMZ | Publicación controlada del portal de citas e información pública con HTTPS/TLS. | 🟣 Generado |
| Servidor de Aplicaciones | Servidores | Ejecución lógica de módulos clínicos y administrativos simulados (HIS ficticio). | 🟣 Generado |
| Servidor de Autenticación (IAM) | Servidores | Gestión centralizada de identidades, contraseñas y control de acceso por roles. | 🟣 Generado |
| Servidor de Base de Datos | Servidores | Almacenamiento lógico de registros clínicos, farmacia, laboratorio y usuarios. | 🟣 Generado |
| Servidor de Logs y Respaldos | Servidores | Centralización de auditoría, trazabilidad y copias de seguridad (propuesto). | ⚪ Juicio del analista |
| Switch Core y Red LAN | LAN | Interconexión segmentada entre áreas asistenciales, de apoyo y administrativas. | 🟢🟣 Mixto |
| Área Asistencial | LAN | Consulta Externa, Emergencia, Hospitalización y Centro Quirúrgico/Gineco-Obstétrico. | 🟢🟣 Mixto |
| Área Diagnóstico y Apoyo | LAN | Laboratorio Clínico, Imagenología/Rayos X, Farmacia institucional y Rehabilitación. | 🟢🟣 Mixto |
| Área Administrativa y TI | LAN | Gestión documental, estadística, talento humano, bodega y soporte tecnológico. | 🟢🟣 Mixto |
| AP Corporativos y AP Invitados | Inalámbrica | Separación lógica entre dispositivos móviles autorizados y red de visitantes. | 🟣 Generado / ⚪ |
