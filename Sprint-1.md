# 1. Sección 1 - Resumen ejecutivo
## 1.1 Descripción del Negocio
* _Claridad y concisión en la descripción del negocio._
* _¿Se comprende la propuesta de valor?_
* _¿Está claro el problema que resuelve el negocio?_

## 1.2 Fundadores/Equipo de Gestión
* _Experiencia relevante del equipo._
* _Coherencia y complementariedad de habilidades_

## 1.3 Productos/Servicios
* _Innovación y diferenciación de los productos/servicios._
* _¿Están alineados con las necesidades del mercado_
* _objetivo?_

## 1.4 Mercado Objetivo
* _Identificación clara del mercado objetivo_
* _Análisis de fortalezas y debilidades comparativas._

## 1.5 Competencia
* _Claridad y realismo de los objetivos establecidos._
* _Coherencia entre los objetivos a corto y largo plazo_

## 1.6 Objetivos a Corto y Largo Plazo
* _Claridad y realismo de los objetivos establecidos._
* _Coherencia entre los objetivos a corto y largo plazo._


# 2. Sección 2 - Descripción del Negocio
## 2.1 Historia y Antecedentes
* _Relevancia de la historia para entender el negocio._
* _Destacar los hitos importantes en el desarrollo del negocio._

## 2.2 Mision y Vision
* _Claridad con la propuesta de valor._
* _Dirección para el negocio a largo plazo._

## 2.3 Valores
* _Coherencia entre los valores declarados y la operativa del negocio._
* _¿Se reflejan los valores en la cultura empresarial?_


# 3. Sección 3 - Análisis del Mercado
## 3.1 Investigación de Mercado
* _Profundidad y amplitud de la investigación._
* _¿Se muestran fuentes fiables y actualizadas?_

## 3.2 Segmentación del Mercado 
* _Claridad en la segmentación del mercado._
* _Se identifican segmentos específicos y sus necesidades?_

## 3.3 Clientes Objetivo 
* _Comprensión profunda de los clientes objetivo._
* _¿Se muestran insights relevantes sobre sus comportamientos y preferencias?_

## 3.4 Análisis de Competencia
* _Complejidad y detalle del análisis de competencia._
* _¿Se identifican puntos fuertes y débiles de los competidores?_

# 4. Sección 4 - Producto o Servicio
## 4.1 Descripción del Producto/Servicio
* _Claridad en la descripción de características y funcionalidades._
* _¿Se destacan los beneficios clave para el cliente?_

## 4.2 Propuesta de Valor
* _Claridad en la propuesta de valor única._
* _¿Se muestra cómo el producto/servicio resuelve el problema del cliente?_

## 4.3 Ciclo de la Vida del Producto
* _Comprensión del ciclo de vida del producto / servicio._
* _¿Se proponen estrategias para cada etapa del ciclo de vida?_

# 5. Sección 5 - Implementación 
## 5.1 Cronograma
* _Realismo y detalle del cronograma._
* _¿Se identifican hitos clave y se asignan plazos realistas?_

## 5.2 Hitos Clave
* _Importancia y coherencia de los hitos establecidos._
* _¿Son medibles y alcanzables?_

## 5.3 Recursos Necesarios
* _Identificación clara de recursos necesarios._
* _¿Se justifica adecuadamente cada recurso?_


# 6. Sección 6 - Desarrollo Sprint 1
## 6.1 Cumplimiento Funcional
* _¿Las historias de usuario planeadas para el Sprint 1 fueron implementadas correctamente en el MVP1?_

## 6.2 Gestión Técnico del Desarrollo
* _Se usaron adecuadamente las herramientas de desarrollo como git?_
* _¿El repositorio contiene todo el código correspondiente al MVP 1?_


# 7. Sección 7 - Casos de Prueba
## 7.1 Casos de Pruebas
* _Las historias de usuario (HU) del Sprint 1 tienen criterios de aceptación y CP funcional asociados en la herramienta de gestión de proyectos._
* _Los CP se insertan asociados a las historias de usuario y a sus criterios de aceptación._
* _Los criterios de aceptación se redactan de forma similar al siguiente ejemplo:“Dada la situación xxxx, cuándo se produce el xxxx acontecimiento debe pasar xxxxx”._

## 7.2 Ejecución de Pruebas y Errores
* _¿Hay alguna evidencia de que los casos de prueba diseñados se hayan ejecutado?_
* _Hay reporte de errores? Los errores deben verse reflejados como bugs en la herramienta de gestión de proyectos en caso de encontrar alguno al ejecutar los casos de prueba, cuya ejecución debe estar igualmente documentada_

## 7.3 Conexión HU-CP-Errores
* _¿Se evidencia conexión lógica entre historia de usuario, caso de prueba y reporte de error?_
* _*Los casos de prueba deben de estar asociados a los requisitos, y no probar cualquier cosa solo por probar_


# 8. Sección 8 - Calidad del Software
## 8.1 Estándar de Nombramiento
* _El proyecto sigue un estándar oficial del lenguaje/framework/comunidad?_
* _¿Se documentó en la Wiki el estándar seguido y su justificación?_

### Control de Versiones
- Los commits deben ser claros sobre que cambios se hicieron.

### Estándares de Código
#### Modelos 
- Los nombres de las clases deben ir en singular

#### Vistas
- Usar `class-based views`
- Usar el ORM de Django y `QuerySet`
- Poner solo CRUD en las vistas, evitar poner mucha lógica de negocio(usar `utils.py`)

#### Templates
- Extender del template `base.html`
- Evitar hacer consultas a la base de datos

#### Rutas
- No poner logica en las rutas.

#### Variables y Clases
- Usar nombres claros para las variables.
- Las variables y clases deben estar en ingles.
- Usar `PascalCase` para las clases.
- Usar `snake_case` para las variables.
- Usar Mayusculas para las constantes


### Estructura del Proyecto
- Seguir la estructura recomendada de Django

## 8.2 Análisis Estático de Código
* _¿Se utiliza al menos una herramienta de análisis estático correctamente integrada al flujo de trabajo y configurada por el equipo?_
* _¿Se documentó en la Wiki la configuración usada para la(s) herramienta(s) y su justificación?_

