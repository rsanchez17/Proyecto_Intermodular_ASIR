# Requisitos y trazabilidad (RA1.4)

## 1.4.1. Requisitos funcionales (RF)

| ID | Requisito | Descripción | Prioridad |
|---|---|---|---|
| RF-001 | Seguimiento de autobuses en tiempo real | Mostrar la ubicación actualizada de los autobuses urbanos en servicio en Talavera de la Reina | Alta |
| RF-002 | Consulta de líneas, paradas y ETA | Permitir consultar líneas, paradas cercanas y tiempo estimado de llegada (ETA) de cada autobús | Alta |
| RF-003 | Detección y compensación de retrasos | Registrar retrasos respecto a la hora prevista y aplicar viajes gratuitos o compensaciones según las reglas definidas | Alta |
| RF-004 | Sistema de incentivos por recurrencia | Contabilizar viajes realizados y gestionar descuentos o recompensas por uso frecuente | Media |
| RF-005 | Gestión operativa e incidencias | Permitir la administración de líneas, paradas, incidencias y parámetros de incentivos | Media |

## 1.4.2. Requisitos no funcionales (RNF)

* **RNF-001 — Rendimiento y latencia:** La consulta de posiciones, paradas y tiempos estimados debe responder en menos de 2 segundos para ofrecer una experiencia fluida en tiempo real.
* **RNF-002 — Usabilidad y diseño responsive:** La interfaz debe adaptarse correctamente a dispositivos móviles y pantallas de escritorio, con lectura clara en movilidad.
* **RNF-003 — Disponibilidad y copias de seguridad:** Los servicios principales deben mantenerse operativos y contar con copias de seguridad automáticas diarias y mecanismos de recuperación ante fallos.
* **RNF-004 — Mantenibilidad y observabilidad:** Los servicios y registros (logs) deben estar estructurados para facilitar el diagnóstico de incidencias y el mantenimiento.

## 1.4.3. Requisitos de negocio (RN)

* **RN-001 — Confianza y transparencia del servicio:** Mejorar la previsibilidad del transporte urbano ofreciendo información clara y verificable sobre llegadas y retrasos.
* **RN-002 — Fomento del transporte público:** Incentivar el uso recurrente del autobús urbano frente al vehículo particular mediante recompensas y compensaciones claras.
* **RN-003 — Cumplimiento normativo y privacidad:** Tratar los datos de uso e incentivos conforme a la normativa vigente de protección de datos (RGPD/LOPDGDD), minimizando datos personales innecesarios.

## 1.4.4. Requisitos por módulos del ciclo ASIR

* **ASGBD (Administración de Sistemas Gestores de Bases de Datos):** Diseño relacional, administración y optimización de la base de datos para líneas, paradas, posiciones/trayectos, historial de retrasos, usuarios/incentivos y copias de seguridad automatizadas.
* **ASO (Administración de Sistemas Operativos):** Configuración y administración de sistemas operativos servidor (gestión de usuarios, permisos, servicios, automatización mediante scripts/cron y respaldo del sistema).
* **IAW (Implantación de Aplicaciones Web):** Implantación, configuración y despliegue del servidor web/aplicación y de las interfaces de consulta e incentivos accesibles desde navegador y móvil.
* **Servicios de Red e Internet:** Configuración de direccionamiento IP, resolución DNS, encaminamiento, proxy inverso, puertos y protocolos de comunicación entre clientes y servicios.
* **Seguridad y Alta Disponibilidad:** Aplicación de cifrado en tránsito (TLS/HTTPS), control de accesos, cortafuegos, protección de datos personales y medidas de alta disponibilidad y recuperación ante fallos.

## 1.4.5. Matriz de trazabilidad de requisitos

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
|---|---|---|---|---|---|---|---|---|
| RF-001 | Seguimiento de autobuses en tiempo real | Funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RF-002 | Consulta de líneas, paradas y ETA | Funcional | ✓ | - | ✓ | ✓ | - | Planificado |
| RF-003 | Detección y compensación de retrasos | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RF-004 | Sistema de incentivos por recurrencia | Funcional | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-005 | Gestión operativa e incidencias | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RNF-001 | Tiempo de respuesta < 2 segundos | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RNF-002 | Diseño responsive y usabilidad | No funcional | - | - | ✓ | - | - | Planificado |
| RNF-003 | Disponibilidad y backups automáticos | No funcional | ✓ | ✓ | - | ✓ | ✓ | Planificado |
| RNF-004 | Mantenibilidad y registro de logs | No funcional | - | ✓ | ✓ | - | ✓ | Planificado |
| RN-001 | Transparencia y confianza del servicio | Negocio | ✓ | - | ✓ | ✓ | - | Planificado |
| RN-002 | Fomento del transporte público | Negocio | ✓ | - | ✓ | - | - | Planificado |
| RN-003 | Cumplimiento RGPD/LOPDGDD y privacidad | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
