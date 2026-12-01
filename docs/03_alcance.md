# Definición del alcance

## 1.3.1. Alcance funcional

### Incluido en el alcance

* Consulta de la ubicación aproximada en tiempo real de los autobuses urbanos en servicio en Talavera de la Reina.
* Visualización de líneas, paradas y tiempos estimados de llegada (ETA) a las paradas o ubicaciones seleccionadas.
* Detección y registro de retrasos sobre la hora prevista para aplicar compensaciones o viajes gratuitos según las reglas definidas.
* Sistema de incentivos, descuentos o recompensas por acumulación de viajes y uso recurrente.
* Panel o interfaz de consulta para usuarios y gestión básica de incidencias/parámetros del servicio.

### Excluido del alcance inicial

* Compra/validación física de billetes en tornos o canceladoras hardware reales en autobuses físicos de la ciudad.
* Integración directa con sistemas propietarios cerrados de terceros sin acceso oficial o acuerdos formales.
* Gestión contable o de nóminas completa de la empresa operadora.

## 1.3.2. Alcance técnico

* **Documentación y publicación:** Markdown, MkDocs, GitHub Actions (CI/CD) y GitHub Pages.
* **Arquitectura de servicios ASIR:** separación de roles para base de datos, servicios de red/acceso, alojamiento web/aplicación y medidas de seguridad y disponibilidad.
* **Datos y lógica del sistema:** modelado de líneas, paradas, posiciones/telemetría, cálculo de tiempos estimados y reglas de incentivos por retrasos y recurrencia.

## 1.3.3. Alcance temporal

* **Fase 1 — Caracterización, contexto, alcance y requisitos (RA1):** definición del reto, contexto/DAFO, alcance y requisitos/trazabilidad, junto con la base documental en GitHub Pages.
* **Fase 2 — Diseño de arquitectura y red/sistemas:** diseño de topología, servicios, bases de datos, seguridad y flujo de datos.
* **Fase 3 — Despliegue, pruebas y automatización:** implantación de servicios, pruebas funcionales y de carga/disponibilidad, y validación de reglas de incentivos.
* **Fase 4 — Documentación final y defensa:** revisión integral de la memoria técnica y preparación de la defensa del proyecto intermodular.

## 1.3.4. Alcance de recursos

* **Recursos humanos:** estudiante/equipo de 2.º de ASIR encargado del análisis, diseño, despliegue, pruebas, seguridad y documentación.
* **Recursos técnicos y económicos:** equipos de trabajo habituales, software libre/educativo y servicios en la nube o entornos de virtualización sin coste adicional elevado (priorizando opciones gratuitas o de capa gratuita/educativa).

## 1.3.5. Elección y justificación de plataforma de virtualización

Entre las opciones habituales (**GNS3**, **AWS** y **Docker**), se selecciona **Docker** como plataforma principal de contenedores para el despliegue y pruebas de servicios de aplicación, base de datos y web (complementado, si se requiere simulación de red avanzada o pruebas en nube, con **GNS3** o **AWS**):

* **Por qué Docker frente a GNS3:** GNS3 es excelente para simular routers, switches y topologías de red complejas, pero resulta más pesado para desplegar servicios de aplicación, bases de datos y entornos web ligeros y reproducibles. Docker permite levantar y replicar servicios de forma rápida y limpia.
* **Por qué Docker frente a AWS:** AWS ofrece infraestructura cloud escalable, pero implica gestión de cuentas, costes o límites de capa gratuita y mayor complejidad inicial para pruebas locales rápidas. Docker permite trabajar de forma ágil, controlada y reproducible sin depender de facturación cloud.
