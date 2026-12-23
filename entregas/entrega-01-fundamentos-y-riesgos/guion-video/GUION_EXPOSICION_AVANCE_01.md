# Guion de exposición — Avance 01

> **Presentación:** [DIAPOSITIVAS_AVANCE_01.pdf](../presentacion/DIAPOSITIVAS_AVANCE_01.pdf) (10 láminas)  
> **Duración total:** 5:49 minutos, a unas 130 palabras por minuto (759 palabras habladas)  
> **Riesgo prioritario que se explica:** `R-01`, *ransomware* (nivel 20, crítico)

## Resumen de tiempos

| Lámina | Tema | Inicio | Fin | Duración |
| :-: | --- | :-: | :-: | :-: |
| 1 | Portada y objetivo | 00:00 | 00:35 | 35 s |
| 2 | El caso: datos públicos y generados | 00:35 | 01:10 | 35 s |
| 3 | Hallazgos principales | 01:10 | 01:45 | 35 s |
| 4 | Activos críticos | 01:45 | 02:19 | 34 s |
| 5 | Arquitectura inicial | 02:19 | 02:56 | 37 s |
| 6 | Estándares | 02:56 | 03:32 | 36 s |
| 7 | Riesgo prioritario | 03:32 | 04:09 | 37 s |
| 8 | Mapa de calor | 04:09 | 04:42 | 33 s |
| 9 | Tratamiento | 04:42 | 05:17 | 35 s |
| 10 | Conclusiones | 05:17 | 05:49 | 32 s |

---

## Lámina 1 — Portada y objetivo (00:00 – 00:35)

**En pantalla:** portada con el título, el nombre del hospital y tus datos.

**Texto que debes decir:**

> Buenos días. Soy Ronnal Montoya, estudiante de Ingeniería en Tecnologías de la Información de la Universidad Estatal Amazónica. En este video presento el primer avance de Seguridad Informática sobre fundamentos, activos y gestión del riesgo, aplicado al Hospital General Doctor Enrique Ortega Moreira de Durán. Voy a explicar el caso, lo que encontré en el escenario modelado, el riesgo que considero más urgente y cómo propongo tratarlo. Es un trabajo documental, sin pruebas sobre sistemas reales.

## Lámina 2 — El caso: datos públicos y generados (00:35 – 01:10)

**En pantalla:** tabla "Contexto: qué es público y qué es generado". Recorre las cuatro filas de arriba hacia abajo y termina en el aviso.

**Texto que debes decir:**

> El caso es un hospital público de segundo nivel del Ministerio de Salud Pública, en la vía Durán-Tambo. Según fuentes oficiales, tiene ciento veinte camas, cuidados intensivos, diálisis y emergencia, y beneficia a cerca de quinientas mil personas. Esos datos, en verde, son públicos. Los equipos, la red y los controles, en morado, son ficticios. Cuando se combinan ambos, la etiqueta es mixta, y mis valoraciones son juicio del analista. Nada interno describe la situación real.

## Lámina 3 — Hallazgos principales (01:10 – 01:45)

**En pantalla:** las tres tarjetas de hallazgos. Señálalas de izquierda a derecha.

**Texto que debes decir:**

> Estos son los tres hallazgos principales del escenario. Primero, quince de los veintiún activos, es decir el setenta y uno coma cuatro por ciento, son de criticidad alta o crítica. Segundo, de catorce riesgos evaluados, cuatro son críticos: ransomware, phishing, robo de credenciales y ataques al portal web. Y tercero, faltan nueve controles, entre ellos la autenticación multifactor, la segmentación de la red y un respaldo aislado. Son brechas básicas que conviene cerrar cuanto antes.

## Lámina 4 — Activos críticos (01:45 – 02:19)

**En pantalla:** resumen de criticidad y tabla de los cuatro activos con puntaje 9.

**Texto que debes decir:**

> Clasifiqué veintiún activos en nueve categorías, valorando confidencialidad, integridad y disponibilidad de uno a tres. Cuatro son críticos, once altos, cinco medios y uno bajo. Los críticos, con nueve puntos, son el servidor del sistema hospitalario, la base de datos clínica, el directorio de usuarios y los historiales de pacientes. Sin ellos la atención se interrumpe, y manejan datos de salud, que la ley considera sensibles. Por eso la protección empieza por estos cuatro.

## Lámina 5 — Arquitectura inicial (02:19 – 02:56)

**En pantalla:** diagrama de cajas. Recorre de arriba hacia abajo y termina en el recuadro rojo.

**Texto que debes decir:**

> Este es un modelo académico y no representa la red real. Los pacientes llegan desde internet, a través de un router con firewall básico, hasta el portal de citas. Dentro hay una sola red, sin VLAN, donde conviven los servidores, las bases de datos, la intranet, el Wi-Fi del personal con clave compartida y unos cuatrocientos veinte usuarios. En verde aparecen los controles que supongo existentes y en rojo lo que falta. Sin segmentación, una infección puede extenderse entre áreas.

## Lámina 6 — Estándares (02:56 – 03:32)

**En pantalla:** tabla de estándares y, al final, el recuadro de las diez medidas.

**Texto que debes decir:**

> Para elegir los controles usé marcos reconocidos. La ISO veintisiete mil uno organiza la gestión de seguridad, y la veintisiete mil dos aporta veinte controles. El NIST ordena funciones como gobernar, proteger y recuperar, y los controles CIS del primer grupo priorizan lo esencial. Para Ecuador consideré el Esquema Gubernamental de Seguridad de la Información y la ley de protección de datos. Con ellos definí diez medidas de bajo costo, como autenticación multifactor, respaldos, parches y bloqueo de sesión.

## Lámina 7 — Riesgo prioritario (03:32 – 04:09)

**En pantalla:** matriz de riesgos. Señala solo la fila `R-01`.

**Texto que debes decir:**

> La matriz calcula el nivel multiplicando la probabilidad por el impacto, ambos de uno a cinco. Aquí están las seis entradas principales de los catorce riesgos. El que voy a explicar es el R cero uno: un ransomware contra la base clínica y los historiales. Su probabilidad es cuatro, porque es frecuente en el sector salud y el escenario no tiene protección avanzada en los equipos ni copias aisladas. Su impacto es cinco, porque puede detener la atención y destruir información.

## Lámina 8 — Mapa de calor (04:09 – 04:42)

**En pantalla:** mapa de calor. Señala la celda roja donde está `R-01` (probabilidad 4, impacto 5).

**Texto que debes decir:**

> Con probabilidad cuatro e impacto cinco, el ransomware alcanza un nivel de veinte y queda en la zona crítica del mapa de calor. Comparte ese puntaje, el más alto de la matriz, con el phishing. Lo pongo primero porque puede paralizar de una sola vez toda la atención del hospital. En total hay cuatro riesgos críticos, seis altos, tres moderados y uno bajo. Los críticos son los que deben atenderse de inmediato.

## Lámina 9 — Tratamiento (04:42 – 05:17)

**En pantalla:** plan por horizontes. Muestra las tres filas y detente en la de 0 a 30 días.

**Texto que debes decir:**

> El plan reparte los riesgos en tres plazos: hasta treinta días, de uno a tres meses y de tres a seis meses. El ransomware está en el primero y la decisión es mitigarlo. La medida principal es el respaldo tres, dos, uno: tres copias, en dos medios distintos y una fuera del sitio y aislada, probada cada trimestre. Se suman antimalware y parches. Cuesta mucho menos que un monitoreo permanente y permite recuperarse sin pagar rescate.

## Lámina 10 — Conclusiones (05:17 – 05:49)

**En pantalla:** las tres conclusiones y el recuadro de lo que sigue. Termina mirando a la cámara.

**Texto que debes decir:**

> Para concluir: primero, cuatro activos críticos concentran la mayor exposición. Segundo, la prioridad inmediata son los cuatro riesgos críticos y los accesos no autorizados, empezando por el ransomware. Tercero, es viable con poco presupuesto, mediante autenticación multifactor, copias aisladas y bloqueo de sesión. Los próximos avances tratarán la seguridad web, las bases de datos y las redes. Recuerden que los datos internos presentados son ficticios. Muchas gracias por su atención.




