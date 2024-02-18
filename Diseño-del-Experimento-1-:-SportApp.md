# Diseño del Experimento 1 : SportApp 

## Tabla de Contenido
1. [Información del Experimento](#información-del-experimento)
2. [Hipótesis de diseño](#hipótesis-de-diseño)
3. [Estilos de Arquitectura asociados al experimento](#estilos-de-arquitectura-asociados-al-experimento)
4. [Tácticas de Arquitectura asociadas al experimento](#tácticas-de-arquitectura-asociadas-al-experimento)
5. [Listado de componentes (Microservicios) involucrados en el experimento](#listado-de-componentes-microservicios-involucrados-en-el-experimento)
6. [Listado de conectores involucrados en el experimento](#listado-de-conectores-involucrados-en-el-experimento)
7. [Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento)](#tecnología-asociada-con-el-experimento-desarrollo-infraestructura-almacenamiento)
8. [Distribución de actividades por integrante](#distribución-de-actividades-por-integrante)


## Información del Experimento 
- **Título  del experimento:** Validación de Disponibilidad y Estrategias de Recuperación ante Fallas en el Sistema de Monitoreo de Entrenamiento de SportApp
- **Propósito del experimento:** Evaluar la capacidad de SportApp para monitorear eficazmente a los usuarios durante las sesiones de entrenamiento, garantizando una alta disponibilidad y un rendimiento óptimo incluso durante picos de alta demanda. El sistema debe ser capaz de manejar fallos de manera transparente, asegurando la entrega de alertas críticas de manera oportuna una vez se reestablezca el servicio.
- **Resultados esperados:** Confirmar que el sistema puede manejar un flujo alto de datos en tiempo real, asegurando la disponibilidad, la respuesta rápida a situaciones de riesgo médico, un monitoreo constante del componente cuando el deportista esté entrenando y enmascarar la falla si un componente llega a fallar sin afectar la experiencia del usuario.
- **Recursos requeridos:** Desarrollaremos el backend con Python y Flask, probaremos las APIs con Postman y desplegaremos en AWS EC2 o Heroku, según la necesidad de escalabilidad o simplicidad. Usaremos Visual Studio Code para la edición de código y SQLAlchemy para la gestión de bases de datos.
- **Elementos de arquitectura involucrados:** Para la HU003 "Monitoreo de Entrenamiento", se despliega una estructura de microservicios, cuya función primordial es la ingesta y el procesamiento de datos de actividad física recabados de los usuarios. Este procesamiento está orientado a la identificación y análisis de situaciones de riesgo, con el objetivo de emitir alertas pertinentes en caso de ser requeridas. Se incorpora una API Gateway, que optimiza la comunicación, el seguimiento y el monitoreo en tiempo real de la actividad física. Un sistema de alertas avanzado tiene la responsabilidad de proporcionar notificaciones instantáneas a los usuarios ante la detección de riesgos potenciales, permitiendo una interacción efectiva y oportuna.​
​
Los elementos mencionados anteriormente se representan en las vistas de concurrencia, despliegue y arquitectura funcional del sistema, mientras que la vista de información destaca los datos que se transmiten desde los componentes. Los aspectos críticos de sensibilidad del sistema incluyen la constante operatividad (24/7/365), vital para el monitoreo ininterrumpido y eficiente de la salud durante las sesiones de entrenamiento. 
- **Esfuerzo estimado:** Se estima que el experimento requerirá un esfuerzo de 20 horas-hombre, las cuales se distribuirán a lo largo de una semana.

## Hipótesis de diseño
- **Punto de sensibilidad:** Capacidad de respuesta del sistema bajo cargas de trabajo elevadas.​
Respuesta del sistema ante fallas.
- **Historia de arquitectura asociada:** HU003 - Monitoreo en entrenamiento. ​Como usuario deportista, cuando estoy realizando un ejercicio dado que el sistema opera normalmente quiero ser monitoreado para detectar una situación médica de riesgo. Esto debe suceder 7x24x365
- **Nivel de incertidumbre:** Medio, debido a variables desconocidas en la carga de trabajo real y el comportamiento del sistema en escenarios de alta concurrencia.

## Estilos de Arquitectura asociados al experimento
| Estilos de Arquitectura asociados | Análisis (Atributos de calidad que favorece y desfavorece) |
| --------------------------------- | -------- |
| Orientado a eventos | Favorece la disponibilidad al haber una cola de mensajería y la escalabilidad​. Desfavorece al aumentar la complejidad de la implementación y puede verse afectada la velocidad de la respuesta debido a la naturaleza distribuida del manejo de eventos. |
| Orientado a microservicios | Favorece el modularidad y la independencia; puede desfavorecer la latencia por la comunicación entre servicios, dada la importancia de las respuestas en tiempo real para la funcionalidad de monitoreo de entrenamiento. |

## Tácticas de Arquitectura asociadas al experimento

| Tácticas de Arquitectura asociadas | Descripción |
| ---------------------------------- | ----------- |
| Monitoreo                          | Verifica el estado de salud del componente entrenamiento mediante "Ping-Echo", detectando fallas a partir de las respuestas de este componente o la ausencia de estas.​ |
| Comunicación asincrónica           | En caso de que el componente no sea capaz de responder, las peticiones se envían a la cola de mensajería y esta en el momento que el componente se encuentra en servicio se encarga de enviar las peticiones correspondientes. |


## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
| Monitoreo Deportivo | Recibir datos de los dispositivos de los usuarios | API                    |
| Análisis de datos | Procesar los datos del usuario en tiempo real | Servicio de datos                    |
| Generar alerta | Alertar al deportista en caso de que se detecte un problema de salud durante su entrenamiento                                        | Mensajería Push para dispositivos                    |
## Listado de conectores involucrados en el experimento


| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|---------------------|
| API Gateway | Manejar eficientemente las solicitudes a los microservicios, asegurando baja latencia                                         | AWS API Gateway |
| Cola de mensajería | Los suscriptores reciben los mensajes y reaccionan a ellos, si los suscriptores no están disponibles, el mensaje es entregado tan pronto como lo estén nuevamente. | Amazon Simple Queue Service (SQS) |


## Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento)

| Tecnología | Justificación |
|------------|---------------|
| Lenguajes de programación | Python: En la ejecución de nuestro experimento, emplearemos Python como lenguaje de programación debido a su eficiencia en el desarrollo de microservicios y su robusta capacidad para manejar solicitudes concurrentes. |
| Plataforma de despliegue | AWS EC2, Lambda: Desplegaremos nuestra solución en AWS, utilizando EC2 y Lambda para aprovechar una infraestructura gestionada y escalable, esencial para el procesamiento en tiempo real. |
| Bases de datos | SQLAlchemy: Gestionar las interacciones con la base de datos. |
| Herramientas de análisis | Se utilizarán servicios de AWS, ejemplo: AWS CloudWatch: Para el monitoreo y alertas en tiempo real del sistema. |
| Librerías | Se seleccionarán aquellas que mejor se integren con Flask y el ecosistema de AWS.  |
| Frameworks de desarrollo | Flask para crear aplicaciones web rápidas y escalables |


## Distribución de actividades por integrante


| Integrante | Tareas a realizar | Esfuerzo Estimado |
|------------|-------------------|-------------------|
| - Eduardo Benito​
- Apoyo Camilo Peña​
- APoyo 2 Erik Olier | Desarrollo de microservicio Monitoreo Deportivo en Flask | 8                  |
| - Irina Sinning​
- Apoyo Camilo Peña​
- Apoyo 2 Erik Olier | Implementación de cola de mensajería con Amazon Simple Queue Service (SQS) | 4                  |
| - Erik Olier ​
- Apoyo Eduardo Benito​
- Apoyo 2 Irina Sinning | Diseño y ejecución de casos de prueba, documentación y análisis de resultados | 4                  |
| - Camilo Peña ​
- Apoyo Eduardo Benito ​
- Apoyo 2 Erik Olier           | Integración con AWS API Gateway | 4                  |