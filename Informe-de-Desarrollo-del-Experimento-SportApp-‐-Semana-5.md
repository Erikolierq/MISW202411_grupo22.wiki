# Informe de Desarrollo del Experimento SportApp - Semana 5

A Continuación se realiza un informe detallado de la planificación, implementación, pruebas y evaluación del experimento SportApp. Se abordan los aspectos técnicos y organizativos del proyecto, enfocándonos en la validación de la disponibilidad y estrategias de recuperación ante fallas.

## 1. Planificación y Diseño

### Establecimiento del Equipo de Trabajo

Para garantizar un proceso de desarrollo cohesivo y eficiente, se adoptaron los siguientes pasos:

#### Evaluación de Competencias
Un análisis detallado de las habilidades del equipo permitió identificar las fortalezas individuales, esenciales para el éxito del proyecto.

##### Asignación de Roles
Los roles y responsabilidades fueron asignados para proporcionar cobertura completa de todas las áreas críticas del proyecto:

| Integrante | Tareas realizadas | Esfuerzo (Horas) |
|------------|-------------------|------------------|
| Eduardo Benito (Apoyo: Camilo Peña, Erik Olier) | Desarrollo de microservicio Monitoreo Deportivo en Flask | 10 |
| Irina Sinning (Apoyo: Camilo Peña, Erik Olier) | Implementación de cola de mensajería con Amazon Simple Queue Service (SQS) | 10|
| Erik Olier (Apoyo: Eduardo Benito, Irina Sinning) | Diseño y ejecución de casos de prueba, documentación y análisis de resultados | 5 |
| Camilo Peña (Apoyo: Eduardo Benito, Erik Olier) | Integración con AWS API Gateway | 5 |

##### Establecimiento de Comunicaciones
Se implementaron canales de comunicación y herramientas de seguimiento para una colaboración efectiva:

- Slack para comunicaciones diarias y coordinación instantánea.
- Grupos de WhatsApp para coordinación de tareas urgentes.
- Seguimiento de tareas a través del Backlog para asegurar el cumplimiento de los objetivos establecidos.

### Definición de la Arquitectura del Sistema

Se realizaron sesiones de trabajo enfocadas en:

#### Diseño Conceptual
Creación de representaciones visuales de la arquitectura, detallando microservicios y conectores:

- **Modelos Visuales**:
  - [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EaIVFFKQBzhPrVqn9V7jFykBjR1FHwx55zLXhxFVdV7MPg?e=1MIOgT)
  - [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EY7pfR6nvBtIrFKgwzZJMvABvPiaj4h-NMso7JD3k8H7VA?e=b7fBPj)
  - [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EfgJQkcikrVBtAIxe6ci_d4BQRKVxe3DSoz9yVE8QFD7kg?e=tAEUMh)
  - [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EdYlMD7sJxVGu0WaIRajFDwBo4luq2VE4YRRq3R83jxqOQ?e=q4U16d)

- **Documentación Técnica**: Se elaboraron especificaciones detalladas para cada componente y su interacción.
- **Selección Tecnológica**: Se escogieron los protocolos y herramientas más adecuados, como AWS API Gateway y Celery.

## 2. Desarrollo del Backend

### Configuración del Entorno de Desarrollo
Se configuró el ambiente de desarrollo estableciendo:

- **Entorno Virtual Python**: Aislamiento de dependencias mediante entornos virtuales.
- **Herramientas de Desarrollo**: Instalación de Visual Studio Code, Flask y SQLAlchemy.

### Implementación de Microservicios
Se procedió con la implementación de los siguientes servicios:

- **Monitoreo Deportivo**: Desarrollo de API REST para la ingesta de datos utilizando Flask.
- **Análisis de Datos**: Creación de algoritmos para el procesamiento en tiempo real.
- **Generación de Alertas**: Integración de un sistema de notificaciones para alertas de salud.

## 3. Configuración de Conectores

### API Gateway
Configuramos AWS API Gateway para gestionar las solicitudes, implementando:

- **Rutas y Métodos**: Definición precisa de la interfaz de la API.
- **Políticas de Seguridad**: Configuración de políticas para proteger el acceso a la API.

### Cola de Mensajería
Cola de Mensajería con Celery
Para manejar comunicaciones asincrónicas y procesamiento de tareas en segundo plano, hemos adoptado Celery, un sistema de colas de tareas distribuido robusto y flexible, que se integra perfectamente con nuestra aplicación Flask y el backend de Python. La configuración con Celery nos permite:

Configuración del Broker: Utilizamos Redis como nuestro broker de mensajes, configurando Celery para gestionar la comunicación entre nuestra aplicación y las tareas en segundo plano. Esto nos permite una gestión eficiente de la ejecución de tareas asincrónicas.

Tareas Asincrónicas: Desarrollamos tareas específicas, como crear_ejercicio, crear_alerta, y actualizar_situacion, que se ejecutan de manera asincrónica para no bloquear el flujo principal de la aplicación. Celery permite la ejecución y gestión de estas tareas de forma eficiente y escalable.

Políticas de Retries: Configuramos Celery para manejar automáticamente los reintentos de tareas fallidas, estableciendo políticas de reintento que incluyen retrasos exponenciales entre intentos. Esto asegura que, ante fallos temporales, las tareas se reintenten de manera inteligente, mejorando la robustez del sistema.

Manejo de Errores y Resultados: Implementamos mecanismos de monitoreo y registro de tareas para capturar y analizar errores, utilizando las funcionalidades de registro de Celery y los backends de resultados (como RabbitMQ, Redis, o bases de datos) para almacenar los estados de las tareas. Esto nos permite un seguimiento detallado del éxito o fallo de las operaciones asincrónicas y facilita la depuración y el análisis post-mortem.

Escalabilidad y Distribución de Tareas: Celery nos permite escalar horizontalmente nuestra capacidad de procesamiento de tareas, añadiendo más workers según sea necesario. Esto es crucial para manejar picos de carga y asegurar la alta disponibilidad y respuesta rápida del sistema.


Para configurar Celery de manera resumida en un proyecto Flask, sigue estos pasos:

### Instalar Celery y Redis:

Asegúrate de tener Celery y Redis instalados en tu entorno. Puedes instalar Celery con pip:

```bash
pip install celery
pip install redis

Asegúrate de estar dentro de la carpeta del proyecto sportapp para ejecutar comandos de Celery. 
```bash
celery -A flaskr.tareas.celery_app worker --loglevel=info 

## 4. Infraestructura y Despliegue

**Aplicación Flask**: La aplicación Flask se ejecuta en el entorno de desarrollo local, generalmente accesible a través de localhost en un puerto específico (por defecto, el puerto 5000 para Flask).

Base de Datos: Para el desarrollo local, se utiliza SQAlchemy para simplificar la gestión de bases de datos ejecutándolos localmente. 

## 5. Pruebas

### Desarrollo de Pruebas
Desarrollamos un conjunto completo de pruebas para garantizar la fiabilidad:

- **Casos de Prueba**: Definición de pruebas de integración y estrés para validar todos los flujos de trabajo y la robustez del sistema.
- **Herramientas de Pruebas**: Uso de Postman para pruebas de API y herramienta para la simulación de carga, asegurando que el sistema responda eficientemente bajo condiciones de uso intensivo.

### Monitoreo y Análisis de Resultados
Se estableció un sistema de monitoreo con flower:
Se estableció un sistema de monitoreo con Flower para supervisar y administrar las tareas asincrónicas manejadas por Celery dentro del entorno de desarrollo local. Flower es una herramienta de monitorización basada en web para Celery que ofrece una interfaz gráfica intuitiva para observar y gestionar las tareas en tiempo real. Con Flower, se puede visualizar el estado de las tareas, los resultados, los tiempos de inicio y finalización, y los trabajadores disponibles o en uso.

Configuración y Uso de Flower
Para integrar Flower en el sistema, se realizó la siguiente configuración:

Instalación: Flower se instaló como parte del entorno virtual de Python del proyecto, utilizando el gestor de paquetes pip mediante el comando pip install flower.

Ejecución: Se lanzó Flower desde la línea de comandos con el comando flower -A nombre_del_proyecto.celery --port=5555, especificando la aplicación Celery y el puerto en el cual Flower debería estar disponible. Esto permitió que Flower se ejecutara en el fondo y se pudiera acceder a él a través de un navegador web en http://localhost:5555.

Monitorización: A través de la interfaz de Flower, el equipo pudo monitorear las colas de tareas, revisar el estado de las tareas individuales (por ejemplo, si se completaron con éxito, fallaron o están pendientes), y obtener información detallada sobre los trabajadores de Celery, incluyendo su estado y las tareas que estaban procesando.


## 6. Evaluación de Resultados

### Análisis de Datos Recogidos
* Si fue confirmada la hipótesis. ​
* Mediante el uso de Celery, este funciona como cola de mensajes entre el componente de ejercicio y el componente de alertas, esta cola recibe las peticiones que provienen de nuestro componente de ejercicio y utilizando la función de delay nos permite programar tareas asíncronas, se define una cantidad de agentes que van a realizar el proceso, lo que ocasiona que se reciban peticiones y se cree una cola de tareas, cuando un agente se encuentra disponible toma esta tarea para ejecutarla, de esta manera si uno de los componentes deja de funcionar, esta deja el mensaje en espera hasta que el componente se encuentre disponible nuevamente. Se hizo uso de la librería celery debido a que se identico que sus caracteristicas mas importantes son la escalabilidad, eficiencia, orden de transacciones, tolerancia a fallos y soporta altos picos de carga, esto cumplia con el ejercicio planteado.

## 7. Documentación y Retroalimentación

En el desarrollo del experimento de SportApp, se evaluó la disponibilidad y las estrategias de recuperación ante fallas, empleando una arquitectura basada en microservicios, con Celery para la gestión de tareas asincrónicas y Flask para la creación de la API RESTful. Este experimento tenía como objetivo comprobar la capacidad del sistema para manejar cargas de trabajo elevadas y recuperarse de manera eficiente de posibles fallas, asegurando una experiencia de usuario continua y segura.

Procedimientos Técnicos Implementados
El equipo configuró inicialmente el entorno de desarrollo local, instalando dependencias clave como Flask, Celery y SQLAlchemy. Se utilizó Flask para crear endpoints API RESTful que facilitaran la interacción con el sistema de monitoreo deportivo. Por otro lado, Celery, con Redis como broker, se encargó de gestionar las tareas asincrónicas relacionadas con la creación de ejercicios, alertas y actualización de situaciones de riesgo.

Se implementaron modelos utilizando SQLAlchemy para definir la estructura de la base de datos, incluidas las entidades Ejercicio, Situacion, y Alerta, así como una relación muchos a muchos para asociar ejercicios con situaciones. Además, se definieron esquemas Marshmallow para la serialización y deserialización de objetos de la base de datos para su transmisión a través de la API.

Resultados del Experimento
El sistema demostró ser capaz de manejar de manera eficiente un flujo alto de datos en tiempo real, procesando tareas asincrónicas sin afectar el rendimiento general. La implementación de Celery para la gestión de tareas asincrónicas aseguró la realización de operaciones críticas fuera del flujo de solicitud y respuesta HTTP, mejorando la escalabilidad y disponibilidad del sistema.

Retroalimentación y Ajustes Propuestos
Durante el experimento, se identificaron varias áreas para ajustes y mejoras. Una de ellas fue la implementación de mecanismos de paginación y filtrado para las consultas de API, mejorando así la eficiencia y escalabilidad del sistema.

El experimento fue fundamental para validar la arquitectura y tecnologías elegidas para SportApp. Los resultados confirmaron que el diseño seleccionado cumple con los requisitos de disponibilidad y recuperación ante fallas, mientras que las lecciones aprendidas y la retroalimentación proporcionan una base sólida para futuras iteraciones y mejoras del sistema.