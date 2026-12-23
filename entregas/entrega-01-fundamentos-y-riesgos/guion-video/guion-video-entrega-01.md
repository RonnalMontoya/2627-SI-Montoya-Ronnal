# Guion Cronometrado de Video — Entrega 01: Fundamentos y Riesgos

> **Duración objetivo:** `08:30 – 09:30` minutos *(avance parcial incremental; el video final consolidado de la Entrega 04 será de 10–15 minutos según la guía).*  
> **Apoyo visual:** [presentacion/presentacion-entrega-01.md](../presentacion/presentacion-entrega-01.md)  
> **Tono:** Claro, técnico, conciso y ético.

| Bloque | Tiempo | Diapositiva | Tema |
| --- | --- | --- | --- |
| 1 | `00:00 – 00:45` | 1 | Saludo y presentación |
| 2 | `00:45 – 01:35` | 2 y 3 | Alcance ético, etiquetas y agenda |
| 3 | `01:35 – 02:55` | 4 | Contexto de Hospital General "HG-Durán" |
| 4 | `02:55 – 04:15` | 5 y 6 | Activos CIA y diagrama conceptual |
| 5 | `04:15 – 05:35` | 7 y 8 | Principios, estándares y marco legal |
| 6 | `05:35 – 06:35` | 9 | Controles físicos, lógicos y tabla relacional |
| 7 | `06:35 – 08:15` | 10 y 11 | Amenazas, atacantes y matriz de riesgos |
| 8 | `08:15 – 09:15` | 12 | Conclusiones y siguientes entregas |

---

## Guion Detallado

### `[00:00 – 00:45]` Bloque 1 — Portada *(Diapositiva 1)*
- **En pantalla:** Diapositiva 1 (Portada).
- **Narración:**
  > "Hola, soy Ronnal Montoya, estudiante de la carrera de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. En este video presento la Entrega 01 de la Guía de Prácticas #01 de la asignatura Seguridad Informática, correspondiente a los fundamentos, activos de información y gestión del riesgo aplicados al caso anonimizado **Hospital General HG-Durán**, modelado a partir de información pública del Hospital General Dr. Enrique Ortega Moreira de Durán."

### `[00:45 – 01:35]` Bloque 2 — Ética, etiquetas y agenda *(Diapositivas 2 y 3)*
- **En pantalla:** Diapositiva 2 y cambio a Diapositiva 3 al minuto `01:20`.
- **Narración:**
  > "Antes de entrar en materia, aclaro que esta entrega es estrictamente documental. No se han ejecutado escaneos ni pruebas sobre sistemas reales, ni se incluyen contraseñas, datos personales, información reservada o diagramas internos de la institución.
  >
  > Para mantener total trazabilidad sobre el origen de la información, utilizamos cuatro etiquetas: verde para datos públicos verificados; morado para elementos generados ficticios; verde y morado para datos mixtos; y blanco para el juicio del analista. En este avance cubriremos tres secciones: caracterización y activos, fundamentos y estándares, y gestión de riesgos."

### `[01:35 – 02:55]` Bloque 3 — Contexto organizacional *(Diapositiva 4)*
- **En pantalla:** Diapositiva 4 (Contexto general).
- **Narración:**
  > "En la Sección 1 caracterizamos el entorno. Como datos públicos verificados, el hospital de referencia es un establecimiento público de segundo nivel del Ministerio de Salud Pública, ubicado en el cantón Durán, provincia del Guayas, proyectado para cerca de 500 000 habitantes y diseñado con aproximadamente 120 camas.
  >
  > Sus áreas principales incluyen Consulta Externa, Emergencia, Hospitalización, Centro Quirúrgico y Gineco-Obstétrico, Laboratorio, Imagenología, Farmacia y Rehabilitación. Sobre esa base real modelamos un escenario académico con alrededor de 420 usuarios internos hipotéticos y sistemas ficticios como el sistema hospitalario HIS, un portal de citas, intranet administrativa y un servidor central de autenticación IAM."

### `[02:55 – 04:15]` Bloque 4 — Activos CIA y diagrama conceptual *(Diapositivas 5 y 6)*
- **En pantalla:** Diapositiva 5 y cambio a Diapositiva 6 al minuto `03:35`.
- **Narración:**
  > "Identificamos 21 activos distribuidos en las nueve categorías que pide la guía y los clasificamos según confidencialidad, integridad y disponibilidad en escala de uno a tres. Con un total de tres a nueve puntos, cuatro activos —el 19%— alcanzaron criticidad máxima de nueve sobre nueve: el servidor HIS, la base de datos clínica, el sistema de autenticación IAM y los historiales clínicos; once resultaron altos, cinco medios y uno bajo. Además, documentamos la procedencia de datos públicos y generados en nuestro registro de trazabilidad.
  >
  > En el diagrama conceptual —totalmente ficticio— se observa una separación por zonas: acceso externo filtrado por un firewall perimetral propuesto, una zona DMZ para el servidor web de citas, una zona interna de servidores, la red LAN segmentada por áreas y la separación entre Wi-Fi corporativo y de invitados."

### `[04:15 – 05:35]` Bloque 5 — Principios y estándares *(Diapositivas 7 y 8)*
- **En pantalla:** Diapositiva 7 y cambio a Diapositiva 8 al minuto `04:55`.
- **Narración:**
  > "En la Sección 2 aterrizamos ocho conceptos esenciales al entorno hospitalario: confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios. En salud, garantizar que una prescripción no se altere y que el sistema esté disponible en Emergencia es tan crítico como evitar fugas de información.
  >
  > Para respaldar la propuesta nos alineamos con normas actualizadas: ISO/IEC 27001 y 27002 versión 2022, el Marco de Ciberseguridad NIST CSF 2.0, el Esquema Gubernamental de Seguridad de la Información EGSI 3.0 emitido por el MINTEL en 2024 para el sector público ecuatoriano, y la Ley Orgánica de Protección de Datos Personales, que clasifica los datos de salud como datos sensibles."

### `[05:35 – 06:35]` Bloque 6 — Controles y tabla relacional *(Diapositiva 9)*
- **En pantalla:** Diapositiva 9 (Controles y tabla relacional).
- **Narración:**
  > "A partir de estos marcos propusimos controles físicos y lógicos: acceso restringido al cuarto técnico, respaldo eléctrico UPS y climatización; además de copias de seguridad 3-2-1, antivirus o EDR, actualizaciones, contraseñas robustas con MFA, segmentación VLAN, cifrado y registro centralizado de eventos. Todo quedó documentado en una tabla relacional de doce entradas que conecta cada activo con su amenaza, vulnerabilidad, impacto, control recomendado y estándar asociado."

### `[06:35 – 08:15]` Bloque 7 — Amenazas, atacantes y matriz de riesgos *(Diapositivas 10 y 11)*
- **En pantalla:** Diapositiva 10 y cambio a Diapositiva 11 al minuto `07:10`.
- **Narración:**
  > "En la Sección 3 evaluamos doce amenazas —las once base de la guía más la indisponibilidad operativa— y caracterizamos siete perfiles de atacantes, desde usuarios internos negligentes o malintencionados hasta ciberdelincuentes y bots automatizados.
  >
  > Con la matriz probabilidad por impacto cinco por cinco y su mapa de calor obtuvimos catorce riesgos: cuatro críticos entre dieciséis y veinticinco puntos —ransomware y phishing con veinte, robo de credenciales y ataques web con dieciséis—; seis altos entre diez y quince puntos; tres moderados entre cinco y nueve; y uno bajo. Los priorizamos en tres horizontes: cero a treinta días para los críticos y accesos no autorizados de bajo costo, uno a tres meses para fortalecimiento técnico, y tres a seis meses para segmentación VLAN, cultura, transferencia por SLA y aceptación del riesgo residual de Wi-Fi invitados."

### `[08:15 – 09:15]` Bloque 8 — Conclusiones y cierre *(Diapositiva 12)*
- **En pantalla:** Diapositiva 12 (Conclusiones y próximos pasos).
- **Narración:**
  > "En conclusión, esta primera entrega nos deja una línea base ética, trazable y alineada con estándares internacionales y normativa ecuatoriana. El análisis demuestra que más del setenta por ciento de los activos tiene criticidad alta o crítica —cuatro de ellos con puntaje máximo— y que cuatro riesgos críticos más seis altos requieren un plan escalonado desde cero a treinta días.
  >
  > Estos hallazgos alimentarán directamente las siguientes fases incrementales: seguridad en aplicaciones web en la Entrega 02, seguridad en bases de datos en la Entrega 03, y redes LAN, inalámbricas, análisis de tráfico y propuesta integral final en la Entrega 04. Muchas gracias."

---

## Recomendaciones para Grabación
- Verificar que el diagrama Mermaid esté exportado como imagen clara (PNG/SVG) antes de grabar la Diapositiva 6.
- Mantener ritmo pausado (~130 palabras por minuto) y mostrar brevemente los archivos CSV si el docente solicita evidencia de la matriz.
- Subir el video con permisos de acceso habilitados (`Cualquiera con el enlace puede ver`) si se adjunta enlace en Moodle.
