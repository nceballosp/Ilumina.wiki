# Sección 1 - Generalidades del Proyecto
## 1.1 Descripción del problema y solución software
El proceso de calcular, enviar, gestionar y evaluar presupuestos para la escuela de ciencias e ingeniería es un proceso muy manual, que involucra que nuestra cliente, que es la persona que hace todo este presupuesto, gestione varios archivos de Excel para calcular los presupuestos de cada centro de costo, luego enviar la información del presupuesto a cada uno de los centros por correo, redactando cada correo a mano, dándole seguimiento a la respuesta de los centros en caso de necesitarse una reevaluación de los gastos. La idea es hacer un software que no solo junte todas estas actividades en una sola aplicación, sino también que las automatice, permitiéndole a nuestra cliente reducir su carga de trabajo y utilizar una sola aplicación para calcular y/o reevaluar los presupuestos y enviar los correos.

## 1.2 Personas y roles del proyecto
| Integrantes               | Correo                  | Rol                   |
|---------------------------|-------------------------|-----------------------|
| Natalia Ceballos Posada   | nceballosp@eafit.edu.co | Scrum Master/Tester   |
| Eduardo Piñeros Manjarres | eapinerosm@eafit.edu.co | Programador/Tester    |
| Juan José Vásquez Gomez   | jjvasquezg@eafit.edu.co | Programador/UX        |
| Sara Zuluaga Trujillo     | szuluagat@eafit.edu.co  | Diseño de Producto/UX |
| Santiago Álvarez Peña     | salvarezp4@eafit.edu.co | Arquitecto/Diseño     |

## 1.3 Público objetivo y contexto
Nuestro público objetivo son contadores que buscan reducir su carga de trabajo manual, muchas veces estos cálculos son realizados en hojas de Excel, solución la cual es muy efectiva pero puede representar varios problemas al momento de trabajar en equipo o automatizar los procesos de una manera efectiva, nuestro software busca solucionar estos problemas ofreciendo una plataforma que reúna estos procesos en una sola aplicación y también ofrezca una forma de automatizar dichos procesos. En este caso estamos haciendo esta aplicación específicamente para los siguientes usuarios que se encargan de hacer el presupuesto de la escuela de ciencias aplicadas e ingenierías de la universidad EAFIT:

- **Contadores:** Nuestra cliente que busca reducir su carga de trabajo para calcular presupuestos para cada centro de costos, para ello utiliza Excel, archivos se deberían poder importar dentro de nuestro sistema.
- **Líder centro de costos:** Reciben los presupuestos calculados para su centro de costos enviados por nuestra cliente, ellos en su área están encargados de decidir si hay que reevaluar su presupuesto.
- **Auxiliar:** Ayudan a nuestra cliente a ajustar los presupuestos de manera que todos los saldos se mantengan en positivo.
- **Administrador:** Este usuario está encargado de gestionar el resto de usuarios así como sus accesos y permisos dentro de la aplicación.

## 1.4 Descripción del proceso de interacción
- **Contador:** El contador, en este caso nuestra cliente, sube los archivos de Excel con los datos extraídos de Sipres, luego la aplicación realiza los cálculos de los presupuestos para cada centro de costos, y se le muestra a nuestra cliente en una tabla que puede editar para ajustar los presupuestos manualmente en caso de necesitarlo, luego se le mostrará una interfaz para enviar los correos a cada centro de costo. Luego tendrá otra interfaz que le permita revisar si algún centro de costo ha propuesto alguna modificación.
- **Líder centro de costos:** Adjuntado en el correo se encontrará un link para permitir que visualicen el presupuesto y propongan modificaciones.
- **Auxiliar:** Tienen acceso a la vista con los presupuestos calculados para poder ayudar a nuestra cliente en caso de necesitar modificaciones manuales.
- **Administrador:** Tiene acceso a toda la aplicación y una interfaz que le permita gestionar los usuarios y sus permisos.

## 1.5 Glosario de términos
- **Centro de costos:** Unidad administrativa o académica de la universidad a la que se asigna un presupuesto independiente para la gestión de sus recursos.
- **Presupuesto:** Estimación de ingresos y gastos para un periodo determinado (generalmente un año), asignada a un centro de costos.
- **Sipres:** Plataforma de la universidad donde se descargan y se suben los datos de los presupuestos.
- **IPC (Índice de Precios al Consumidor):** Indicador económico utilizado para calcular incrementos presupuestales según inflación proyectada.
- **Ejecución presupuestal:** Grado en que un centro de costos ha utilizado los recursos asignados, expresado en valores y porcentajes.
- **Cuenta negativa:** Situación en la que una cuenta presupuestal presenta un saldo menor a cero, requiriendo ajuste o saneamiento.
- **Saneamiento presupuestal:** Proceso de ajustar las cuentas negativas para que presenten saldo positivo, generalmente transfiriendo recursos desde otras cuentas.
- **Automatización:** Proceso de realizar tareas de manera automática mediante el software, reduciendo intervención manual.

# Sección 2 - Determinación de Necesidades
## 2.1 Requisitos funcionales
- RF01: El sistema debe automatizar la descarga y consolidación de datos de Sipres, para crear la base presupuestal del próximo año
- RF02: El sistema debe generar automáticamente un archivo de presupuesto por cada centro de costos para reducir errores manuales y ahorrar tiempo.
- RF03: El sistema debe enviar correos automáticamente a los coordinadores de cada centro con su presupuesto adjunto y otros datos relevantes.
- RF04: El sistema debe permitir gestionar respuestas o solicitudes para reevaluar ciertos presupuestos dentro de la misma aplicación para darle seguimiento de forma organizada.
- RF05: El sistema debe crear archivos personalizados para cada auxiliar, para facilitar su trabajo.
- RF06: El sistema debe permitir descargar el reporte acumulado de ejecución de Sipres y filtrar los valores negativos, para poder generar saneamientos rápidamente.
- RF07: El sistema debe automatizar el envío de correos con las cuentas en negativo para facilitar el proceso de saneamiento.
- RF08: El sistema debe mostrar un dashboard de análisis presupuestal por centro de costos, para tener claridad sobre ejecución, margen, rentabilidad y cuentas no ejecutadas.
- RF09: El sistema debe permitir el acceso a al presupuesto de cada líder de centro de costos desde un portal o correo automático, para revisarlo sin depender de múltiples archivos adjuntos.
- RF10: El sistema debe permitir a los lideres de centros de costos enviar comentarios o solicitudes de modificación directamente desde la aplicación, para no tener que responder correos individuales.
- RF11:El sistema debe mostrar un resumen visual (dashboard) de la ejecución presupuestal para cada centro de costo, para darle seguimiento a la ejecución de recursos.
- RF12: El sistema debe enviar alertas o notificaciones a los auxiliares sobre presupuestos pendientes o solicitudes de modificación, para darle seguimiento rápidamente.
- RF13: El sistema debe mostrar los reportes de ejecución y cuentas negativas de los centros que gestiono, para coordinar con los líderes acciones de saneamiento.
- RF14: El sistema debe permitir a los administradores gestionar usuarios del sistema (crear, editar, eliminar roles), para controlar el acceso a la plataforma.
- RF15: El sistema debe permitir configurar los parámetros de cálculo presupuestal (IPC, licencias, fórmulas, etc.), para que el sistema esté alineado con las necesidades del año.

## 2.2 Exploración de antecedentes

### Cuadro Comparativo: *Ilumina* vs. Competencia

| Característica / Funcionalidad                | **Ilumina (Nuestra App)**                           | **QuickBooks / Xero / Zoho Books**                  | **Wave**                       | **Excel Tradicional**               |
|-----------------------------------------------|-----------------------------------------------------|------------------------------------------------------|--------------------------------|--------------------------------------|
| **Enfoque**                                    | Gestión financiera interna para universidades       | Contabilidad empresarial general                     | Contabilidad para pequeñas empresas | Hojas de cálculo individuales        |
| **Centralización de documentos**              | ✅ Todo en un solo sistema                          | ⚠️ Limitado (requiere adjuntos o links externos)     | ⚠️ Limitado                    | ❌ Documentos dispersos              |
| **Presupuestos personalizados**               | ✅ Ajustable a necesidades contables específicas     | ✅ Sí, pero con lógica contable estándar              | ⚠️ Básico                     | ⚠️ Manual y propenso a errores       |
| **Dashboards financieros visuales**           | ✅ Personalizados para contabilidad universitaria    | ✅ Avanzados pero genéricos                           | ⚠️ Limitado                    | ❌ No disponible directamente         |
| **Interfaz amigable para contadores**         | ✅ Diseñado para su flujo de trabajo con Excel       | ⚠️ Requiere curva de aprendizaje                      | ✅ Sencilla pero básica        | ✅ Familiar pero poco escalable      |
| **CRUD de datos financieros/documentos**      | ✅ Adaptado a sus procesos internos                 | ⚠️ Estructura fija de entidades contables            | ❌ No configurable             | ✅ Pero sin control ni trazabilidad  |
| **Multiusuario con roles**                    | ✅ Sí, desde el diseño inicial                       | ✅ Sí, pero según plan de pago                         | ⚠️ Limitado                    | ❌ Solo uso individual o compartido  |
| **Automatización / reglas personalizadas**    | ⚙️ En desarrollo para fases futuras                  | ✅ Avanzada (conciliación, reglas de flujo)           | ❌ Muy básica                  | ❌ Completamente manual              |
| **Importación desde Excel / CSV**             | ✅ Planeado para facilitar transición                | ✅ Sí, requiere mapeo de datos                        | ⚠️ Limitado                    | N/A                                 |
| **Costo**                                     | 💰 Bajo (uso institucional o interno)               | 💵 Suscripción mensual por usuario                   | ✅ Gratuito (con límites)      | ✅ Sin costo, pero sin soporte       |
| **Escalabilidad / Personalización**           | ✅ Totalmente adaptable por el equipo de desarrollo  | ⚠️ Limitada al ecosistema del proveedor               | ❌ No configurable             | ❌ Difícil de escalar                |

---

### Valor diferencial de *Ilumina*

- Pensada **por y para el entorno académico-administrativo**.
- Facilita la **transición digital desde Excel**, sin complejidad innecesaria.
- Ofrece **visibilidad financiera clara** mediante dashboards diseñados con feedback directo de la contadora.
- Escalable, segura, y **sin dependencia de plataformas externas**.


# Sección 3 - User Story Mapping y Backlog del Producto
## 3.1 Story mapping
<img width="1741" alt="image" src="https://github.com/user-attachments/assets/c6e5e100-03d2-4dbe-bd6b-5b906f1edb70" />

[User Story Mapping](https://docs.google.com/spreadsheets/d/1878aArvhLI_pweJ2R_rwWIpUX14vjD1gjN_NYYu65Y8/edit?usp=sharing)

## 3.2 Backlog
<img width="1282" alt="image" src="https://github.com/user-attachments/assets/317c21dc-4552-4c2b-9305-38a6e9332a4d" />

[Backlog](https://github.com/users/nceballosp/projects/3)

## 3.2 Sprint 1 planning
Para el siguiente sprint la idea es completar las siguientes historias de usuario, como se muestra en el Story Mapping.
- RF01: Como contador, quiero automatizar la descarga y consolidación de datos de Sipres, para crear la base presupuestal del próximo año
- RF02: Como contador, quiero generar automáticamente un archivo de presupuesto por cada centro de costos para reducir errores manuales y ahorrar tiempo.
- RF03: Como contador, quiero enviar correos automáticamente a los coordinadores de cada centro con su presupuesto adjunto y otros datos relevantes para evitar redactar correos manualmente.
- RF14: Como administrador, quiero gestionar usuarios del sistema (crear, editar, eliminar roles), para controlar el acceso a la plataforma.
- RF15: Como administrador, quiero configurar los parámetros de cálculo presupuestal (IPC, licencias, fórmulas, etc.), para que el sistema esté alineado con las necesidades del año.
- RNF01: El sistema debe requerir autenticación de usuario con usuario y contraseña para acceder.

Los criterios de aceptación y las personas asignadas están en el backlog.

# Sección 4 - Diseño de la Arquitectura
## 4.1 Alcance
El producto mínimo viable de Ilumina será una aplicación web que contará con un dashboard en el que nuestro cliente podrá cargar, modificar y visualizar archivos, los cuales serán procesados y automatizados para lograr una solución óptima al problema. Se busca construir una aplicación relativamente pequeña, pero con una arquitectura que le permita escalar fácilmente gracias a tecnologías como Django, React, entre otras, y al enfoque que se le dará al desarrollo.

## 4.2 Dimensiones del sistema y requisitos no funcionales

> **Suposiciones de tamaño** (app pequeña) basadas en el caso de la Escuela de Ciencias e Ingeniería.

### Dimensiones del sistema

- **Usuarios y concurrencia**
  - Usuarios totales estimados: **25–50**  
    - 1 Admin, 1–2 contador (operación), **2–6** Auxiliares, **20–40** Líderes de Centro de Costo.
  - Concurrencia pico: **8–12** usuarios simultáneos (RNF03).
  - Sesiones diarias: **60–120**.

- **Carga de trabajo y peticiones**
  - Promedio de peticiones: **0.3–0.8 RPS** (requests/second).
  - Picos en eventos (importación y envíos): hasta **3 RPS** durante intervalos cortos.
  - Envíos por lote: **20–50 correos** por período (orquestado con tareas asíncronas).

- **Volumen de datos**
  - Centros de costo: **10–30**.
  - Líneas por presupuesto: **50–200** → total por período: **500–6,000** líneas.
  - Tamaño típico de Excel: **5–20 MB** por archivo.
  - Crecimiento anual en BD: **< 500 MB** (histórico de versiones y logs incluidos).

- **Tiempos objetivo**
  - **Respuesta API** (operaciones de lectura/escritura usuales): **p95 < 500 ms**, **p99 < 1 s**.
  - **Render de vistas** en frontend: **p90 < 2 s**.
  - **Cálculo/actualización de presupuestos** tras importación: **< 60 s** para el conjunto del período.
  - **Importación de Excel** (validación + parseo): **< 10 s** para archivos hasta 20 MB.
  - **Envío de presupuestos por correo** (lote completo): **< 5 min** (RNF02), ejecutado en background.

- **Disponibilidad y continuidad**
  - Disponibilidad objetivo: **99.9%** anual (RNF04).
  - **Backups** diarios; **RPO** ≤ 24 h; **RTO** ≤ 4 h.
  - Mantenimientos planificados fuera de horario laboral.

---

### Requisitos no funcionales

- RNF01: El sistema debe requerir autenticación de usuario con usuario y contraseña para acceder.
- RNF02: El sistema debe poder generar y enviar los presupuestos por centro de costo por correo en menos de 5 minutos.
- RNF03: El sistema debe soportar al menos 10 usuarios simultáneos sin degradación del rendimiento.
- RNF04: El sistema debe estar disponible al menos el 99.9% del tiempo
- RNF05: La configuración de fórmulas presupuestales (como el IPC o licencias) debe poder editarse por el administrador desde una interfaz.

## 4.3 Modelado del dominio
![Diagrama de dominio](https://github.com/user-attachments/assets/9430a03d-0ea7-4f80-8ee8-a233a9f6bf69)

## 4.4 Descripción de los componentes

El sistema se compone de varios **módulos** o **componentes** que trabajan de forma independiente pero que se comunican entre sí mediante **interfaces bien definidas** (API REST).

---

### 1. Interfaz de Usuario (Frontend)
- **Función**: Proporcionar a los distintos usuarios (contador, líderes de centro de costo, auxiliares, administrador) una interfaz gráfica para cargar archivos, consultar presupuestos, hacer modificaciones y enviar/revisar notificaciones.
- **Tecnologías**:  
  - **React.js** para la construcción de interfaces de usuario dinámicas y modulares.  
  - **Vite** como *bundler* para optimizar el rendimiento en desarrollo y producción.  
  - **Axios** para la comunicación con la API REST del backend.  
  - **Bootstrap/TailwindCSS** para el diseño responsivo y estandarizado.

---

### 2. API de Gestión de Presupuestos (Backend)
- **Función**: Recibir solicitudes del frontend, procesar los datos importados desde Excel, calcular los presupuestos por centro de costo y administrar su ciclo de vida (creación, edición, historial de versiones, estados).
- **Tecnologías**:  
  - **Django** como framework principal de backend.  
  - **Django REST Framework (DRF)** para la creación de endpoints RESTful.  
  - **Pandas** para manipulación y procesamiento de datos de Excel.

---

### 3. Módulo de Flujo de Trabajo
- **Función**: Gestionar las propuestas de modificación realizadas por los líderes de centro de costo, permitir a los contadores y a los auxiliares revisarlas, y enviar notificaciones automáticas o manuales.
- **Tecnologías**:  
  - **Django + DRF** para la lógica de negocio y la exposición de endpoints.  
  - **Celery** para tareas en segundo plano (envío masivo de correos).  
  - **SMTP o API de correo (SendGrid, Amazon SES)** para el envío de notificaciones por email.

---

### 4. Módulo de Gestión de Usuarios y Roles
- **Función**: Controlar la autenticación (login) y autorización (permisos) de los usuarios. Definir roles como Administrador, Contador, Auxiliar y Líder de Centro de Costo.
- **Tecnologías**:  
  - **Django Authentication System** para gestión de credenciales.  
  - **Django REST Framework SimpleJWT** para autenticación basada en *tokens JWT*.

---

### 5. Módulo de Importación de Datos
- **Función**: Cargar y validar archivos Excel exportados desde Sipres, interpretar su estructura y convertirlos en registros de presupuesto y líneas de presupuesto.
- **Tecnologías**:  
  - **Django** para la lógica de negocio de importación.  
  - **Pandas** para el procesamiento de datos tabulares.  
  - **openpyxl** para la lectura y escritura de archivos Excel.

---

### 6. Base de Datos
- **Función**: Almacenar de forma persistente la información de presupuestos, usuarios, roles, propuestas, notificaciones y registros de importación.
- **Tecnologías**:  
  - **PostgreSQL** como motor de base de datos relacional.  
  - **Django ORM** para el mapeo objeto-relacional.

## 4.5 Diagrama de componentes del sistema
![Diagrama de componentes blanco](https://github.com/user-attachments/assets/b2b12a54-ec20-4fa5-930c-0bb91f7f53a9)

### Justificación del diseño

- **Gestión de Presupuestos (Frontend)**:  
  Componente del lado del cliente encargado de mostrar los presupuestos calculados para cada centro de costo. Permite la edición manual de valores, visualización de estados y envío para aprobación. Está diseñado para interactuar exclusivamente con el **Controlador de Presupuestos** del backend a través de la API REST.

- **Gestión de Propuestas (Frontend)**:  
  Interfaz que utilizan principalmente los líderes de centro de costo para visualizar el presupuesto que se les ha asignado y proponer modificaciones. Permite enviar cambios al backend, donde el **Controlador de Flujo de Trabajo** los procesa y los deja en estado pendiente para revisión.

- **Envío de Notificaciones (Frontend)**:  
  Módulo que facilita la preparación y envío de comunicaciones (generalmente por correo) a los distintos centros de costo. Se conecta al **Controlador de Flujo de Trabajo** en el backend, que orquesta el envío real a través del servicio de correo.

- **Gestión de Usuarios (Frontend)**:  
  Pantalla de administración de usuarios y roles. El administrador puede crear, editar o eliminar usuarios, así como asignarles permisos. Este componente consume servicios del **Controlador de Usuarios**.

---

- **Controlador de Presupuestos (Backend)**:  
  Módulo del servidor que centraliza toda la lógica para crear, calcular, editar y versionar presupuestos. Valida la información recibida desde el frontend y actualiza la base de datos PostgreSQL con los cambios correspondientes.

- **Controlador de Flujo de Trabajo (Backend)**:  
  Gestiona el ciclo de vida de las propuestas de modificación enviadas por los usuarios. Registra solicitudes, las marca como aprobadas o rechazadas y genera notificaciones. También se comunica con el **Servicio de Correo (SMTP/API)** para los envíos masivos o individuales.

- **Controlador de Usuarios (Backend)**:  
  Responsable de la autenticación y autorización de usuarios. Administra roles, permisos y tokens JWT para mantener la seguridad del sistema.

- **Controlador de Importación de Datos (Backend)**:  
  Recibe y procesa los archivos Excel provenientes de Sipres. Valida la estructura y los datos, y transforma la información en registros de presupuestos y líneas en la base de datos. Hace uso de librerías como `pandas` y `openpyxl`.

---

- **Base de Datos (PostgreSQL)**:  
  Sistema de gestión de base de datos relacional que almacena de forma persistente todos los datos críticos del sistema: usuarios, roles, presupuestos, líneas, estados, propuestas y notificaciones. Garantiza integridad, transacciones seguras y consultas eficientes.

- **Servicio de Correo (SMTP/API)**:  
  Componente externo que envía los mensajes generados por el **Controlador de Flujo de Trabajo**. Puede implementarse mediante un servidor SMTP institucional o servicios en la nube como SendGrid o Amazon SES.

- **Fuente de Datos Excel (Sipres)**:  
  Origen de la información inicial para el cálculo de presupuestos. Los archivos exportados desde Sipres son la materia prima que el **Controlador de Importación de Datos** procesa para generar registros en el sistema.


---

#### Cumplimiento de requisitos no funcionales prioritarios

- **Escalabilidad**: Arquitectura desacoplada que permite desplegar el frontend y el backend en servidores separados o en la nube.  
- **Mantenibilidad**: Código organizado por componentes y módulos.  
- **Seguridad**: Autenticación con *JWT* y control de acceso por roles.  
- **Rendimiento**: Procesamiento de archivos y cálculos optimizado con librerías especializadas como *Pandas*.  


# Sección 5 - Diseño de Interfaces 
## 5.1 Prototipo
### Logo y nombre
![Ilumina Logo](https://github.com/user-attachments/assets/5aedb12f-1ca4-4f0c-b757-87ef91aaff5c)

### Mockups iniciales
**Login**  
  
![Login](https://github.com/user-attachments/assets/245bfa41-9faa-4ebd-9c99-68f090682d9c)
***
**Generación de Reportes**  
  
![Report](https://github.com/user-attachments/assets/8c105e81-03c5-43a3-b1ea-d2b974f10b83)
***
**Tablas**  
  
![Tables](https://github.com/user-attachments/assets/86c5178f-20ab-43cd-8565-ccad87db385d)
***
**Dashboard**  
  
![Dashboards](https://github.com/user-attachments/assets/223ded8b-53dd-4c0e-a506-8663a8989a89)

[Mockups](https://miro.com/welcomeonboard/RUUwdWg4bDlqTVArb3ZqVDM4UjVLNStjZkMwZVR4SE1pTUNHb2VqZjhEVVhnOTN4ODZhdlBxSXRkckc5aDkrT21MeFVmNlRwd0p1L01iMHJ5VHI2SUxIbVc5WWVxdlRGdjVOdjNTRS92d3h6RVBhYk1UQzM0SUF1ckR0eW11UWZnbHpza3F6REdEcmNpNEFOMmJXWXBBPT0hdjE=?share_link_id=281301683803)

## 5.2 Prueba de prototipo
Nuestra cliente aceptó la propuesta inicial de diseño de la interfaz presentada. Lo único que se resaltó, es que faltó el botón para que ella pueda subir archivos. Una funcionalidad que expandiremos en los próximos sprints. 

# Sección 6 - Acuerdos con el Cliente y Evidencias de Reuniones
## 6.1 Acuerdos

Para el Sprint 0 se acordó con el cliente presentarle una base de lo que esperamos se convierta Ilumina, le propusimos Tecnologías, Distintas soluciones e incluso una posible reestructuración de algunos procesos para mejorar la eficiencia de estos.
Nuestra cliente acepto y está abierta a escuchar cada una de las sugerencias que le planteemos a lo largo del desarrollo, con tal de que estas cumplan con lo que ella busca.

## 6.2 Reuniones

### Primera Reunión  

**Fecha y hora**
- Julio 30, 2025 de 02:00 PM a 3:00 PM.  
  
**Herramientas o Técnicas**
- Hicimos uso de teams para la creación de la reunión de manera virtual.  
  
**Conflictos o Problemas**
- Durante la reunión no se presentó ningún tipo de problema.  
  
**Asunto**
- Nuestra clienta se encargó de explicarnos más a fondo el problema, luego se discutió entre el equipo como abordar este, también se realizo una pequeña indagación sobre las posibles tecnologías que se pueden usar para llegar a una solución y se comenzó a trabajar en la presentación del sprint 0 para el día 05 de agosto.  
  
**Evidencia**
    
![first-meeting](https://github.com/user-attachments/assets/a0982805-e0d1-43f9-b04f-fdc984306fc4)
***
### Segunda Reunión  

**Fecha y hora**
- Agosto 04, 2025 de 04:30 PM a 5:30 PM.  
  
**Herramientas o Técnicas**
- Hicimos uso de teams para la creación de la reunión de manera virtual.  
  
**Conflictos o Problemas**
- Durante la reunión no se presentó ningún tipo de problema. El equipo se encuentra conforme con el trabajo que hemos estado haciendo y como lo hemos estado haciendo, también el equipo se encuentra contento con el proyecto.  
  
**Asunto**
- Se explicaron de manera más detallada los procesos involucrados en el problema, también se le expuso a nuestra clienta de una manera más organizada y estructurada una posible solución. Luego de esto pasamos a dividir obligaciones con respecto a la wiki del proyecto y comenzar con esta.  
  
**Evidencia**
    
![second-meeting](https://github.com/user-attachments/assets/e7689fc3-ecf2-46a4-8602-1bff714aad82)
