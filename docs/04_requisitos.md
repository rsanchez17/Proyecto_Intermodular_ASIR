# Requisitos y trazabilidad (RA1.4)

## 1.4.1. Requisitos funcionales (RF)

| ID | Requisito | Descripción teórica | Prioridad |
|---|---|---|---|
| RF-001 | Seguimiento de autobuses | Consultar de forma actualizada la posición general de los autobuses urbanos en servicio en Talavera de la Reina | Alta |
| RF-002 | Consulta de paradas y llegadas | Ver las líneas, paradas y una estimación orientativa del tiempo de llegada de los autobuses | Alta |
| RF-003 | Control de retrasos | Identificar cuándo un autobús lleva retraso para aplicar compensaciones o viajes gratuitos según las normas establecidas | Alta |
| RF-004 | Incentivos por uso frecuente | Llevar un control de viajes acumulados para ofrecer ventajas, descuentos o recompensas a los usuarios | Media |
| RF-005 | Gestión básica del servicio | Administrar la información principal de líneas, paradas, avisos de retraso y reglas de incentivos | Media |

## 1.4.2. Requisitos no funcionales (RNF)

* **RNF-001 — Rapidez de consulta:** La información mostrada al usuario debe cargarse con agilidad para que sea útil en el día a día.
* **RNF-002 — Adaptación a pantallas:** El acceso debe verse bien y ser cómodo tanto en el móvil como en ordenador.
* **RNF-003 — Continuidad y copias de seguridad:** El sistema debe mantenerse disponible y contar con copias de seguridad periódicas por prevención.
* **RNF-004 — Facilidad de mantenimiento:** La organización de la información y los registros debe permitir revisar y corregir incidencias con facilidad.

## 1.4.3. Requisitos de negocio (RN)

* **RN-001 — Confianza del usuario:** Ofrecer información clara y transparente para reducir la incertidumbre al esperar el autobús.
* **RN-002 — Uso del transporte público:** Promover que más ciudadanos utilicen el autobús urbano de forma habitual mediante recompensas y compensaciones.
* **RN-003 — Protección de datos:** Respetar la privacidad y la normativa vigente de protección de datos al gestionar información de uso e incentivos.

## 1.4.4. Requisitos por módulos del ciclo ASIR

* **ASGBD (Administración de Sistemas Gestores de Bases de Datos):** Organizar y almacenar de forma ordenada los datos del proyecto (líneas, paradas, registros de ubicación/retrasos y acumulación de viajes/incentivos), asegurando su integridad y realización de copias de seguridad.
* **ASO (Administración de Sistemas Operativos):** Gestionar los equipos o entornos donde se alojan los servicios, controlando usuarios, permisos, organización de archivos y tareas básicas de mantenimiento y respaldo.
* **IAW (Implantación de Aplicaciones Web):** Disponer de una interfaz web accesible para consultar la información del servicio y los incentivos de forma clara y estructurada.
* **Servicios de Red e Internet:** Garantizar la comunicación entre los usuarios, los servicios y la red de forma correcta, ordenada y accesible.
* **Seguridad y Alta Disponibilidad:** Proteger la información frente a accesos no autorizados o pérdidas de datos y procurar que el servicio siga disponible ante posibles fallos.

## 1.4.5. Matriz de trazabilidad de requisitos

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
|---|---|---|---|---|---|---|---|---|
| RF-001 | Seguimiento de autobuses | Funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RF-002 | Consulta de paradas y llegadas | Funcional | ✓ | - | ✓ | ✓ | - | Planificado |
| RF-003 | Control de retrasos | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RF-004 | Incentivos por uso frecuente | Funcional | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-005 | Gestión básica del servicio | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RNF-001 | Rapidez de consulta | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RNF-002 | Adaptación a pantallas | No funcional | - | - | ✓ | - | - | Planificado |
| RNF-003 | Continuidad y copias de seguridad | No funcional | ✓ | ✓ | - | ✓ | ✓ | Planificado |
| RNF-004 | Facilidad de mantenimiento | No funcional | - | ✓ | ✓ | - | ✓ | Planificado |
| RN-001 | Confianza del usuario | Negocio | ✓ | - | ✓ | ✓ | - | Planificado |
| RN-002 | Uso del transporte público | Negocio | ✓ | - | ✓ | - | - | Planificado |
| RN-003 | Protección de datos | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
