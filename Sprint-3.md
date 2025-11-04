# 1. Sección 1 - Plan de Negocios
## 1.1 Riesgos y Contingencias
- Principalmente podría ser la dificultad al escalar el proyecto, ya que en este momento es un servicio con funcionalidades bastante específicas. Por lo que, un reto que nos podría frenar, es esa dificultad o ver que hay que cambiar gran parte del proyecto para lograr esa escalabilidad y crecimiento que queremos. 

- Dependencia de datos de Sipres, si el sistema Sipres cambia su estructura o formato de exportación, podría afectar la consolidación automática de datos.

- Ya que hay muchos centros de costos y cuentas, a la hora de generar el presupuesto se puede saturar el servidor.

- Resistencia al cambio, puede que los usuarios sigan prefiriendo hacer todo el proceso en Excel.


## 1.2 Conclusión y Viabilidad
- Como explicamos en el sprint pasado, la manera en la que establecimos el presupuesto y tenemos pensado la escalabilidad de este, podremos notar un ingreso positivo en el proyecto en el primer año. Además, al integrar otras escuelas de la universidad, se notará un crecimiento exponencial. Lo cual nos demuestra que el proyecto sí es viable para los próximos años. 

- El desarrollo se basa en tecnologías accesibles y ampliamente soportadas. Las funcionalidades son técnicamente implementables con integraciones existentes, lo que lo hace viable técnicamente.

- La automatización reduce significativamente la carga de trabajo de las personas que hacen presupuestos, lo que implica ahorro de tiempo, reducción de errores y mejora en la eficiencia operativa, lo que lo hace efectivo económicamente.

- El sistema responde directamente a las necesidades, como, automatizar cálculos, consolidar información y facilitar el seguimiento. La interfaz es intuitiva para contadores y otros usuarios acostumbrados a Excel, lo que la hace viable operativamente.


# 2. Sección 2 - Resultados Pruebas de Usabilidad
## 2.1 Protocolo
Las pruebas de usabilidad se realizaron conforme a lo planeado en el sprint 2, aplicando las cuatro tareas principales para validar la experiencia del usuario en las funcionalidades clave del sistema de presupuestos:

1. Generar presupuesto.
2. Filtrar y exportar presupuesto a Excel.
3. Visualizar presupuesto de los centros de cada coordinador.
4. Revisar cuentas negativas.

Cada tarea se ejecutó siguiendo los pasos definidos en el escenario, viendo al usuario y midiendo tiempos y errores.

Se intento que todas las tareas se aplicaran tal como fueron redactadas, lo que permitió obtener resultados comparables y consistentes entre los distintos usuarios.

**Se pudieron hacer las pruebas a 3 usuarios:**

| Rol | Perfil    | Experiencia | 
|-----------|-----------|-------------|
| Contador  |   Líder de proceso     |    Experiencia en Excel    |
| Coordinador |   Reesponsable centro |    Baja experiencia tecnica    |

## 2.2 Resultado 

| **Tarea**                | **Tiempo promedio** | **Errores detectados** | **Tasa de éxito** | **Satisfacción** | **Observaciones** |
|--------------------------|---------------------|------------------------|-------------------|------------------|-------------------|
| **T1:** Generar presupuesto. | 40s | -  | 100% | 90% | Se observa que seria mejor cambiar algunos textos de la pagina, como el de Ingrese IPC y el de Limpiar filtro para que sean mas claros |
| **T2:** Filtrar y exportar presupuesto a Excel. | 60s | -  | 90% | 80% | A veces no fue claro como aplicar el filtro |
| **T3:**  Visualizar presupuesto de los centros de cada coordinador. | 10s | - | 100% | 100% | Es claro como hacer esta tarea |
| **T4:**  Revisar cuentas negativas | 10s | - | 100% | 100% | Esta tarea también es clara. |

**Análisis de los resultados**
- Todas las tareas se completaron en los tiempos establecidos en las hipótesis (menos de 2 minutos).
- Al menos el 80% de los usuarios completaron exitosamente las tareas, lo que demuestra que las funciones principales del sistema son comprensibles.


# 3. Sección 3 - Manual de Usuario
## 3.1 Guía
### Manual para usuario Principal (Contador):
1. El usuario del contador debería estar creado previamente, ya que este debe ser un superuser para poder hacer uso de todas las paginas de la aplicación y hacer sus respectivos cambios en la pagina del admin.

<img width="1842" alt="image" src="https://github.com/user-attachments/assets/35791d08-3a23-4d29-893a-75325957d31a" />

------------------

2. Ya que el usuario ya debe estar en la base de datos, se inicia sesión con sus credenciales, en este caso el usuario principal se va a llamar "Contador".

<img width="1782" alt="image" src="https://github.com/user-attachments/assets/d494b2f7-6f30-48e2-be54-6c9ec029bc6f" />

----------------

3. Al entrar el barra de navegacion se debe poder ver las siguientes paginas:

<img width="1813" alt="image" src="https://github.com/user-attachments/assets/e7699813-35f4-4cd1-be8a-987d099e586a" />

---------------

4. **Cargar:** Acá es donde se van a cargar los archivos descargados de Sipres, se deben cargar los archivos que se tengan de los años pasados, mínimo de los últimos 4 años para que el presupuesto se pueda generar correctamente. Asegúrate de cargar un archivo con extensión .xlsx y en el campo "año", agregar el año correspondiente al archivo que se va a cargar. Al hundir enviar, la aplicación puede tardar en cargar el archivo, pero se debe esperar a que aparezca el mensaje de aprobación.

<img width="1797" alt="image" src="https://github.com/user-attachments/assets/381fb14e-6fdc-41f9-a303-4a2f4f43167d" />

------------

5. **Presupuesto:** Después de cargar los archivos se puede generar el presupuesto, en esta pagina debes ingresar el IPC del año y hundir el botón de "Generar". Después de hacer esto, puedes exportar el presupuesto, ver el reporte de cuentas en negativo o guardar la tabla generada para realizar los ajustes necesarios.

<img width="1807" alt="image" src="https://github.com/user-attachments/assets/632898b1-4973-427f-817d-3ea01ed05f06" />

-----------

Además, se puede usar la barra de filtro  para visualizar la información que se quiera. Cuando tengas el filtro que quieres hunde enter, y para limpiar el filtro y volver a la tabla completa hunde el botón de "Limpiar".

<img width="1716" alt="image" src="https://github.com/user-attachments/assets/6f5b553a-4ecd-41e4-8422-7d3d33d29c74" />

------------

Así se debe ver la pagina de Reporte Cuentas Negativas 

<img width="1782" alt="image" src="https://github.com/user-attachments/assets/e823c660-5574-4b81-bab2-bf955cfc46c0" />

--------------

6. **Ajuste:** En la pagina de ajuste se pueden ver los ajustes que pongan las auxiliares, se pueden guardar los cambios, exportar la tabla a Excel, filtrar y modificar las columnas de Ajuste y Justificación como las auxiliares consideren.

<img width="1827" alt="image" src="https://github.com/user-attachments/assets/f36c59d8-8367-46c8-95cb-79a41689b67a" />

--------------

7. **Comentarios:** Esta pagina muestra los comentarios y solicitudes que hacen todos los coordinadores, el contador puede marcarlo como Pendiente, En Progreso y Resuelto.

<img width="1828" alt="image" src="https://github.com/user-attachments/assets/44ca8860-aed1-4161-a68d-48d1378b88d2" />

-----------------------

8: **Admin:** En esta pagina se puede ver toda la información de la aplicación, el contador debe asignarle los centros que le pertenecen a cada coordinador.

Se debe iniciar sesión nuevamente con las credenciales del contador.

<img width="538" alt="image" src="https://github.com/user-attachments/assets/56e11af3-607c-46b6-95ed-15f2d25f962b" />

---------------------

Al entrar al panel de administración se puede observar toda la información de los centros, de las cuentas y más. Esta información se extrae de los archivos de Sipres. Como se ve en la siguiente foto existen dos tipos de usuarios, Coordinadores y Auxiliares, te debes dirigir a la parte de Usuarios y asignar cada usuario al grupo que pertenece. De esta forma vas a darle permisos a los usuarios y van a poder acceder a solo lo que ellos necesitan de la aplicación.

<img width="1828" alt="image" src="https://github.com/user-attachments/assets/93d4724f-3dc9-4d99-98b8-edd14a8fc4e4" />

------------

<img width="1467" alt="image" src="https://github.com/user-attachments/assets/8bb91110-6715-4f2a-8426-5c97227a6f0f" />

------------------

En este caso vamos a editar los usuarios "Coordinador" y "Auxiliar", hunde el nombre del usuario donde esta azul y edita donde dice Grupos. Selecciona el tipo de grupo que es y arrástralo hacia la cuadricula que dice "Grupos escogidos"

<img width="1416" alt="image" src="https://github.com/user-attachments/assets/3579de94-0bfb-4683-a77e-c938e6b460ab" />

(Seria así para la auxiliar)

<img width="1441" alt="image" src="https://github.com/user-attachments/assets/6f2ed2d1-caa4-440c-9e45-66af150a6b9b" />

(Y así para el coordinador)

Ve al fondo y guarda los cambios

<img width="601" alt="image" src="https://github.com/user-attachments/assets/e3bb971e-f722-4e1a-a10e-a633e0b4934a" />

-----------------------------------

Ahora dirigirte a la tabla de centros de costos, y a cada centro de costos le asignas un coordinador, hundes el código del centro para editarlo.

<img width="1494" alt="image" src="https://github.com/user-attachments/assets/b53e408d-ddad-4e6d-a8a3-2d9ebc8476f2" />

<img width="1162" alt="image" src="https://github.com/user-attachments/assets/d851154e-5b1e-4d59-9476-7e59bcd5e826" />

Ve al fondo y guarda los cambios

<img width="601" alt="image" src="https://github.com/user-attachments/assets/e3bb971e-f722-4e1a-a10e-a633e0b4934a" />

-------------------

En el portal se va a ver la información de los centros de los coordinadores.
 

### Manual Para Coordinador
1. Como coordinador debes crearte una cuenta, en la pagina de Registrar

<img width="1816" alt="image" src="https://github.com/user-attachments/assets/50c5da7e-e351-4921-b884-17e0c9afdd1c" />

--------------

2. Despues debes iniciar sesion con la cuanta que acabas de crear, en este caso vamos a usar el usuario "Coordinador"

<img width="1776" alt="image" src="https://github.com/user-attachments/assets/a333105f-1fa5-42bd-87ee-d3df8a1e51fd" />

---------------

3. Ya que el contador te asigno tus costos te puedes dirigir a la pagina de Portal y ver el presupuesto de tus centros. (A este usuario se le asignaron los centros de Consultorio Matemático y Núcleo de Matemáticas)

<img width="1796" alt="image" src="https://github.com/user-attachments/assets/059572dc-f841-4ca4-8589-66466b2f247b" />

-----------------------------

A esta tabla se le pueden hacer filtros, guardar cambios y exportar a Excel

<img width="1787" alt="image" src="https://github.com/user-attachments/assets/50cec356-ae58-4117-b5ca-ce9071171f25" />

-------

Además, el coordinador puede hacer comentarios sobre el presupuesto para que el contador resuelva mas adelante.

<img width="788" alt="image" src="https://github.com/user-attachments/assets/cd3db084-0189-4008-a144-69d9a4969baa" />

-------------------

Finalmente, como coordinador puedes visualizar un dashboard con la información de tus centros, hunde el botón de "Dashboard" y podrás ver un resumen.


<img width="1821" alt="image" src="https://github.com/user-attachments/assets/bec8cdf5-5785-4a5f-abf2-63ef8cbf91c3" />

<img width="1765" alt="image" src="https://github.com/user-attachments/assets/e2048508-c833-47d3-bc08-4a0164770e21" />

El dashboard es interactivo, se pueden esconder o mostrar las cuentas que quieras.

-------------

# 4. Sección 4 - Despliegue de la Aplicación

## 4.1 Despliegue

La aplicación **Ilumina** fue desplegada de forma **manual** en una instancia **EC2** (Ubuntu) de **Amazon Web Services (AWS)**.  
El proceso de despliegue se realizó mediante la **contenedorización completa de la aplicación Django usando Docker**, lo que permite mantener un entorno aislado, portable y reproducible en cualquier servidor compatible.

El flujo de despliegue fue el siguiente:

1. **Construcción del contenedor Docker** en la máquina local:
   - Se creó un `Dockerfile` basado en `python:3.11-slim`.
   - Se copiaron los archivos del proyecto y se instalaron las dependencias listadas en `requirements.txt`.
   - Se definió el comando de ejecución principal con:
     ```bash
     CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
     ```

2. **Despliegue manual en EC2**:
   - Se instaló Docker en la instancia mediante `apt install docker.io`.
   - Se clonó el repositorio del proyecto desde GitHub.
   - Se construyó la imagen directamente en el servidor con:
     ```bash
     sudo docker build -t ilumina-app .
     ```
   - Finalmente, se ejecutó el contenedor con:
     ```bash
     sudo docker run -d -p 8000:8000 --restart=always ilumina-app
     ```

El proceso de despliegue es **manual**, sin integración con pipelines CI/CD (como GitHub Actions o Jenkins).  
Aun así, es **mantenible y reproducible** gracias al uso de Docker, ya que todo el entorno de ejecución (dependencias, servidor, librerías y configuraciones) está definido en la imagen.

**Seguridad y resiliencia:**
- El contenedor se ejecuta con el flag `--restart=always`, garantizando que se reinicie automáticamente si la instancia o el servicio Docker se reinician.
- El puerto expuesto (8000) se encuentra abierto únicamente para tráfico HTTP entrante en el *Security Group* de AWS.
- No se manejan credenciales sensibles en el código fuente (por ahora no se usan variables de entorno críticas).

**Escalabilidad:**
- Actualmente el despliegue es monolítico, pero gracias a Docker se puede escalar fácilmente a múltiples contenedores o servicios con Docker Compose o Kubernetes en etapas posteriores.
- En la siguiente fase se planea integrar **PostgreSQL en contenedor** y una capa de automatización con **CI/CD**, lo que aumentará la escalabilidad y mantenibilidad.

---

## 4.2 Accesibilidad

La aplicación es **accesible públicamente desde Internet** a través de la **dirección IP pública de la instancia EC2** y el puerto `8000`.

Ejemplo de acceso:
```
http://34.198.169.223:8000
```

El servidor Django está configurado para aceptar peticiones desde la IP pública de la instancia mediante la directiva:
```python
ALLOWED_HOSTS = ['34.198.169.223', 'localhost', '127.0.0.1']
```

Durante etapas de desarrollo y pruebas, se permite también el valor comodín:
```python
ALLOWED_HOSTS = ['*']
```

> En el futuro, cuando se configure un dominio y Nginx, el acceso se realizará por los puertos estándar (80/443) con certificados SSL emitidos mediante Let’s Encrypt.

---

## 4.3 Documentación

La documentación del proceso de despliegue es **completa, clara y replicable**.  
En ella se especifican:

- Dependencias necesarias del sistema (`Docker`, `docker.io`).
- Estructura del proyecto y configuración del `Dockerfile`.
- Comandos utilizados para construir y ejecutar la imagen.
- Configuración de seguridad en el grupo de seguridad de AWS (apertura del puerto 8000).
- Procedimiento para verificar el funcionamiento del contenedor (`docker ps`, `docker logs`, `curl http://localhost:8000`).
- Manejo del parámetro `ALLOWED_HOSTS` en Django para permitir acceso externo.
- Uso del flag `--restart=always` para asegurar disponibilidad continua.

> Toda la documentación asegura que cualquier miembro del equipo puede replicar el despliegue en una nueva instancia EC2 siguiendo los mismos pasos, sin ambigüedades ni dependencias ocultas.


# 5. Sección 5 - Desarrollo Producto Final
## 5.1 Cumplimiento Funcional

Las Historias de usuario que teníamos para este sprint eran las siguientes:
- HU003: Como contador, quiero enviar correos automáticamente a los coordinadores de cada centro con su presupuesto adjunto y otros datos relevantes para evitar redactar correos manualmente.
- HU004: Como contador, quiero gestionar respuestas o solicitudes para reevaluar ciertos presupuestos dentro de la misma aplicación para darle seguimiento de forma organizada.
- HU005: Como contador, quiero crear archivos personalizados para cada auxiliar, para facilitar su trabajo.
- HU010: Como líder de centro de costos, quiero enviar comentarios o solicitudes de modificación directamente desde la aplicación, para no tener que responder correos individuales.
- HU012: Como auxiliar, quiero recibir alertas o notificaciones sobre presupuestos pendientes o solicitudes de modificación, para darle seguimiento rápidamente
- HU008 Como contador, quiero ver un dashboard de análisis presupuestal por centro de costos, para tener claridad sobre ejecución, margen, rentabilidad y cuentas no ejecutadas.
- HU011: Como líder de centro de costos, quiero ver un resumen visual (dashboard) de la ejecución presupuestal de mi centro, para darle seguimiento a la ejecución de recursos.

Se cumplieron todos los requisitos excepto: HU003, HU005, HU0012. El envío de correos no pudimos completarlo ya que los correos institucionales tienen muchas restricciones para usarlos en este tipo de aplicaciones. Las otras historias de usuario no se pudieron completar por falta de tiempo y de entendimiento de las acciones que realizarían las auxiliares en la aplicación.

[Backlog Sprint 3](https://github.com/users/nceballosp/projects/3/views/10)

## 5.2 Gestión Técnica de Desarrollo
Usamos herramientas de control de versiones y prácticas recomendadas de desarrollo colaborativo.

Se utilizó Git como sistema de control de versiones, trabajamos en distintas ramas lo que permitió separar el desarrollo de nuevas funcionalidades y corrección de errores (develop) antes de integrarse a la rama principal (main).

El equipo trabajó con un repositorio central en GitHub lo que facilitó la colaboración y el seguimiento de cambios históricos.



# 6. Sección 6 - Evidencias de Reuniones

## Primera Reunión  

**Fecha y hora**
- Octubre 26, 2025 de 11:11 AM a 11:45 AM.  
  
**Herramientas o Técnicas**
- Realizamos la reunión por medio de Whatsapp  
  
**Conflictos o Problemas**
- No hubo problemas durante la reunión, todo marchó con total normalidad.
  
**Asunto**
- Durante esta conversación, repartimos nuestro trabajo para el sprint 3, se dividieron las tareas y todo el grupo estuvo de acuerdo con lo seleccionado.
- También se dialogó sobre que seguía con respecto al desarrollo y como se iba a hacer ya que nuestra Clienta no ha vuelto a presentar disponibilidad y se ha ido desarrollando con lo "entendido" en anteriores reuniones.
- También revisamos los comentarios de la anterior entrega para realizar los respectivos ajustes y empezar a desarrollar a partir de esto.
  
**Evidencia**

![first-meeting](https://github.com/user-attachments/assets/0d092634-67ca-4826-9122-5b07f6056d16)

## Justificación

A modo de justificación por las pocas reuniones, todo se debe a la poca disponibilidad tanto del cliente, como del equipo en general durante estas fechas ya que nos encontramos durante cierre de semestre y todo se ha acumulado, es un punto que todos tenemos en cuenta para intentar mejorar en futuros proyectos que tengamos.