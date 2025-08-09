# Sección 1 - Generalidades del Proyecto
## 1.1 Descripción del problema y solución software
El proceso de calcular, enviar, gestionar y evaluar presupuestos para la escuela de ciencias e ingeniería es un proceso muy manual, que involucra que nuestra cliente Kelly gestione varios archivos de Excel para calcular los presupuestos de cada centro de costo, luego enviar la información del presupuesto a cada uno de los centros por correo, redactando cada correo a mano, dándole seguimiento a la respuesta de los centros en caso de necesitarse una reevaluación de los gastos. La idea es hacer un software que no solo junte todas estas actividades en una sola aplicación, sino también que las automatice, permitiéndole a Kelly reducir su carga de trabajo y utilizar una sola aplicación para calcular y/o reevaluar los presupuestos y enviar los correos.

## 1.2 Personas y roles del proyecto
| Integrantes               | Correo                  | Rol                   |
|---------------------------|-------------------------|-----------------------|
| Natalia Ceballos Posada   | nceballosp@eafit.edu.co | Scrum Master/Tester   |
| Eduardo Piñeros Manjarres | eapinerosm@eafit.edu.co | Programador/Tester    |
| Juan José Vásquez Gomez   | jjvasquezg@eafit.edu.co | Programador/UX        |
| Sara Zuluaga Trujillo     | szuluagat@eafit.edu.co  | Diseño de Producto/UX |
| Santiago Álvarez Peña     | salvarezp4@eafit.edu.co | Arquitecto/Diseño     |

## 1.3 Público objetivo y contexto
Nuestro público objetivo son contadores que buscan reducir su carga de trabajo manual, muchas veces estos cálculos son realizados en hojas de Excel, solución la cual es muy efectiva pero puede representar varios problemas al momento de trabajar en equipo o automatizar los procesos de una manera efectiva, nuestro software busca solucionar estos problemas ofreciendo una plataforma que reúna estos procesos en una sola aplicación y también ofrezca una forma de automatizar dichos procesos.

## 1.4 Descripción del proceso de interacción
Nuestro cliente empieza por calcular los presupuestos para cada centro de gastos de la escuela de ciencias e ingeniería, para esto utiliza una plataforma que le provee la universidad llamada Sipres, la cual le exporta a Excel los datos que necesita para poder calcular los presupuestos, luego de que tiene el presupuesto planeado para cada centro de gasto necesita escribir correos manualmente para informar a cada centro de gasto su presupuesto planeado para el siguiente periodo, luego tiene que estar pendiente de la respuesta a los correos en caso de que los centros de gasto expresen una necesidad de reevaluar el presupuesto, lo cual significa hacer modificaciones en distintos gastos para ajustar las cuentas.

## 1.5 Glosario de términos

# Sección 2 - Determinación de Necesidades
## 2.1 Requisitos funcionales
## 2.2 Exploración de antecedentes

### 📊 Cuadro Comparativo: *Ilumina* vs. Competencia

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

### 🏆 Valor diferencial de *Ilumina*

- Pensada **por y para el entorno académico-administrativo**.
- Facilita la **transición digital desde Excel**, sin complejidad innecesaria.
- Ofrece **visibilidad financiera clara** mediante dashboards diseñados con feedback directo de la contadora.
- Escalable, segura, y **sin dependencia de plataformas externas**.


# Sección 3 - User Story Mapping y Backlog del Producto
## 3.1 Story mapping
## 3.2 Backlog
## 3.2 Sprint 1 planning

# Sección 4 - Diseño de la Arquitectura
## 4.1 Alcance
## 4.2 Dimensiones del sistema y requisitos no funcionales
## 4.3 Modelado del dominio
## 4.4 Descripción de los componentes
## 4.5 Diagrama de componentes del sistema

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

## 5.2 Prueba de prototipo
Nuestra cliente aceptó la propuesta incial de diseño de la interfaz presentada. Lo único que se resaltó, es que faltó el botón para que ella pueda subir archivos. Una funcionalidad que expandiremos en los proximos spints. 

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
- Durante la reunión no se presentó ningun tipo de problema.  
  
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
- Durante la reunión no se presentó ningun tipo de problema. El equipo se encuentra conforme con el trabajo que hemos estado haciendo y como lo hemos estado haciendo, también el equipo se encuentra contento con el proyecto.  
  
**Asunto**
- Se explicaron de manera más detallada los procesos involucrados en el problema, también se le expuso a nuestra clienta de una manera más organizada y estructurada una posible solución. Luego de esto pasamos a dividir obligaciones con respecto a la wiki del proyecto y comenzar con esta.  
  
**Evidencia**
    
![second-meeting](https://github.com/user-attachments/assets/e7689fc3-ecf2-46a4-8602-1bff714aad82)
