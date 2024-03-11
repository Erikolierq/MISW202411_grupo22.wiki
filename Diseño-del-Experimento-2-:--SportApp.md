# Diseño del Experimento 2 : SportApp 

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
- **Título  del experimento:** Validación de seguridad, integridad y confidencialidad para el aplicativo SportAPP Frente a Amenazas y Accesos No Autorizados​
- **Propósito del experimento:** Evaluar la capacidad para SportAPP de mantener confidencialidad e integridad de la información dentro de la plataforma, incluso frente a intentos de acceso no autorizado y manipulación.
- **Resultados esperados:** Se espera que los datos de entrenamiento y sesiones deportivas se mantengan íntegros y accesibles solo para entidades autorizadas, incluso bajo condiciones simuladas de intento de acceso no autorizado.
- **Recursos requeridos:** Servidores de prueba, copias de seguridad de datos de entrenamiento, herramientas de simulación de ataques, herramientas de auditoría y monitorización de acceso.
- **Elementos de arquitectura involucrados:** Para el experimento relacionado con la HU001 "Datos de entrenamiento sin manipulación", y la HU009 "Protección de datos de sesión deportiva", se desplegará una arquitectura segura y resiliente compuesta por microservicios especializados en la gestión de datos de entrenamiento. Este conjunto de servicios tiene la misión crítica de asegurar que los datos capturados durante las sesiones deportivas sean almacenados y procesados sin alteraciones no autorizadas.​ Incorporamos una API Gateway robusta que no solo simplifica el enrutamiento y la autenticación sino que también fortalece la protección contra accesos no autorizados. El servicio de almacenamiento de datos se implementa con mecanismos de cifrado y auditoría, garantizando la integridad y confidencialidad de la información de cada usuario. Un sistema avanzado de gestión de permisos asegura que solo los usuarios, instructores y médicos autorizados puedan acceder a los datos pertinentes, siguiendo un modelo de control de acceso basado en roles.​
​Estos componentes y conectores críticos se visualizan dentro de las vistas de seguridad, despliegue, concurrencia, vista funcional y de concurrencia de nuestro modelo. Los puntos de sensibilidad que examinamos incluyen la inmutabilidad de los datos durante su ciclo de vida y la capacidad del sistema para resistir y recuperarse de intentos de intrusión, manteniendo la disponibilidad constante (24/7/365) esencial para la fidelidad de los registros de entrenamiento.​

​

Este enfoque arquitectónico se someterá a pruebas en el experimento para validar no solo su funcionamiento bajo condiciones normales sino también su resistencia frente a escenarios adversos simulados, asegurando que el sistema funcione con una confiabilidad del 100%.​
- **Esfuerzo estimado:** Se estima que el experimento requerirá un esfuerzo de 40 horas-hombre, las cuales se distribuirán a lo largo de una semana.​

## Hipótesis de diseño
- **Punto de sensibilidad:** Capacidad del sistema de proteger la información​, capacidad del sistema de detectar intentos de fraude al ingresar​ y capacidad del sistema para verificar la integridad de la información
- **Historia de arquitectura asociada:** HU-001: Datos de entrenamiento sin manipulación​ y HU-009: Protección de datos de sesión deportiva
- **Nivel de incertidumbre:** Medio, ya que las tecnologías y prácticas a emplear son estándares de la industria, pero el entorno de ataque es impredecible y siempre evolucionando.

## Estilos de Arquitectura asociados al experimento
| Estilos de Arquitectura asociados | Análisis (Atributos de calidad que favorece y desfavorece) |
| --------------------------------- | -------- |
|Orientado a eventos​ | Este estilo de arquitectura promueve la modulación y la escalabilidad, aspectos fundamentales para un sistema robusto de seguridad en SportApp. Permite que los componentes de software reaccionen a eventos de seguridad de manera desacoplada, lo cual es clave para la ejecución rápida y precisa de protocolos de seguridad y para escalar automáticamente en respuesta a actividades sospechosas o ataques. Sin embargo, su naturaleza distribuida podría introducir retos en la consistencia del estado, ya que la comunicación basada en eventos debe ser manejada cuidadosamente para evitar la pérdida o duplicación de eventos importantes relacionados con la seguridad. |
|Orientado a microservicios | La arquitectura orientada a microservicios es ideal para SportApp, ya que mejora la modularidad y la independencia de los servicios. Facilita la actualización y el mantenimiento de los aspectos de seguridad de manera independiente sin afectar a otros servicios. No obstante, este estilo puede introducir latencia adicional debido a la comunicación entre los servicios, que debe ser mínima para las funciones críticas de seguridad como la autenticación y la autorización. Es crucial garantizar respuestas en tiempo real durante el monitoreo de las sesiones de entrenamiento, ya que cualquier retraso en la detección o la respuesta a un incidente de seguridad podría tener consecuencias significativas para la integridad de los datos del usuario.|
|Rápida propagación de alertas de seguridad |Un sistema capaz de propagar rápidamente las alertas de seguridad es esencial para una respuesta efectiva a incidentes. Este aspecto de la arquitectura de software favorece la capacidad de reacción inmediata ante posibles brechas de seguridad. En la arquitectura orientada a eventos, este atributo se refuerza mediante la naturaleza desacoplada y reactiva de los componentes que pueden responder a eventos de seguridad en tiempo real. |


## Tácticas de Arquitectura asociadas al experimento

| Tácticas de Arquitectura asociadas | Descripción |
| ---------------------------------- | ----------- |
|Certificado de seguridad  |Certifica que el usuario que está ingresando no lo está haciendo a través de fraude para acceder a la información personal de la cuenta. ​Implementaremos controles para asegurar que los usuarios solo puedan acceder a los datos que su rol les permite.  |
|Autorizador  |En caso de acceder a la información de un microservicio, primero se debe validar que quien acceda si tiene autorización de ingresar y ver dicha información.​ Emplearemos métodos de autenticación multifactor para asegurar que solo los usuarios autorizados accedan a la aplicación |
|API Gateway  |La API Gateway actuará como un filtro de seguridad, analizando todas las solicitudes entrantes y aplicando políticas de seguridad antes de que lleguen a los microservicios. En el contexto del experimento, será crítico verificar que la API Gateway esté configurada para detectar y rechazar cualquier solicitud maliciosa o mal formada, asegurando que solo las solicitudes autenticadas y autorizadas lleguen a los servicios internos. |
|Cola de mensajes|La cola de mensajes garantiza la entrega confiable y ordenada de notificaciones de seguridad a los usuarios. El comportamiento deseado durante el experimento será verificar que las notificaciones de seguridad sean enviadas inmediatamente tras la detección de una amenaza, y que haya un mecanismo de reintento para asegurar que ningún usuario se quede sin recibir una alerta crítica. |

## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
|Autenticación |El microservicio de autenticación será el guardián principal en nuestro experimento. Se encargará de validar las credenciales de los usuarios mediante procesos de autenticación de dos factores y proporcionará tokens de seguridad JWT para las sesiones. Esperamos que este servicio impida cualquier intento de acceso no autorizado y garantice que los datos del usuario permanezcan seguros y privados. |OAuth2, JWT  |
|Usuario​ |El microservicio de Usuario tendrá la responsabilidad de gestionar los perfiles y preferencias de los usuarios. En el experimento, asegurará que los datos del usuario solo se modifiquen a través de operaciones autenticadas y autorizadas, preservando la integridad y la confidencialidad de los perfiles de usuario. |Python, Flask, SQLAlchemy |
|API Gateway |El API Gateway funcionará como un canal centralizado para el manejo y la distribución de solicitudes a los servicios correspondientes. Es fundamental para proteger contra ataques como el DDoS y asegurar la autenticidad de las solicitudes entrantes y salientes. | Python, Flask|
|Ejercicio y Entrenamiento |Habrá dos microservicios dedicados a Ejercicio: uno para gestionar los ejercicios de los usuarios y otro específicamente para manejar los entrenamientos. Estos servicios validarán la integridad de los datos de entrenamiento y ejercicios recibidos, asegurándose de que las métricas de rendimiento no sean manipuladas y reflejen con precisión el desempeño del usuario. | Python, Flask, SQLAlchemy |
|Cola de Mensajes  |La Cola de Mensajes servirá como un sistema de comunicación entre microservicios que permite la transmisión asincrónica de información, crucial para la consistencia y fiabilidad en la ejecución de tareas relacionadas con la seguridad. | Python, Flask, Celery o AWS Qeue. |
| Plataforma de mensajería |Esta plataforma enviará alertas de seguridad y notificaciones de confirmación a los usuarios para informarles sobre eventos de seguridad relevantes, como intentos de acceso sospechosos o confirmaciones de cambios de perfil. | Mailjet , mensajeria push por correo electronico|


## Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|---------------------|
| API Gateway | El API Gateway se encargará de manejar todas las solicitudes entrantes a la plataforma SportApp, asegurando una autenticación y autorización robustas en cada punto de acceso. La gestión eficiente de las solicitudes por parte del Gateway será crucial para minimizar la latencia y proporcionar una experiencia de usuario fluida y segura.| AWS o Azure API Gateway​|
| Cola de mensajería​ |Las colas de mensajería son fundamentales para asegurar que las comunicaciones entre servicios sean resilientes y consistentes. En nuestro experimento, estas colas deben garantizar que todos los mensajes de datos críticos se entreguen de manera confiable y en orden, incluso bajo condiciones de alta carga, lo que es vital para mantener la integridad de los datos en la plataforma. |Amazon Simple Queue Service (SQS) o ​Azure Queue Service  |
| Plataforma de mensajería  |La plataforma de mensajería desempeñará un papel clave en la comunicación de alertas de seguridad y notificaciones críticas a los usuarios. Esperamos que esta plataforma sea capaz de distribuir mensajes de manera oportuna y segura, utilizando la autenticación adecuada y los canales de comunicación cifrados para proteger la confidencialidad y la integridad del mensaje. | Mailjet|

## Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento)

| Tecnología | Justificación |
|------------|---------------|
| Lenguajes de programación | Utilizaremos **Python** por su simplicidad y poderosas librerías para back-end y **JavaScript** por su eficacia en front-end. |
| Plataforma de despliegue | Elegimos **Azure** por su escalabilidad, herramientas de seguridad integradas y opciones de servicios gestionados. |
| Bases de datos |**SQLAlchemy** se utilizará por su capacidad de abstracción ORM que facilita la interacción segura con la base de datos.  |
| Herramientas de análisis | Implementaremos **Postman** para pruebas de API y monitoreo y nos apoyaremos en herramientas analíticas nativas de **Azure**, herramientas para analisis dinámico y estático de seguridad para aplicaciones  |
| Librerías |Seleccionaremos librerías que proporcionen integración fluida con **Flask**, asegurando compatibilidad y rendimiento.  |
| Frameworks de desarrollo | **Angular** se usará para construir una interfaz de usuario dinámica y **Flask** para establecer un servidor de aplicaciones robusto y ágil.  |


## Distribución de Actividades por Integrante

| Integrante      | Tareas a Realizar                                                                               | Esfuerzo Estimado |
|-----------------|-------------------------------------------------------------------------------------------------|-------------------|
| Eduardo Benito  | Liderará el desarrollo backend y la implementación de microservicios seguros.                    | 8                 |
| Apoyo Camilo Peña |                                                                                                 |                   |
| Apoyo 2 Juan Bermudez |                                                                                               |                   |
| Juan Bermudez   | Se enfocará en el desarrollo frontend asegurando la implementación de las medidas de seguridad en el cliente. | 8 |
| Apoyo Camilo Peña |                                                                                                 |                   |
| Apoyo 2 Eduardo Benito |                                                                                               |                   |
| Erik Olier      | Configurará y administrará la infraestructura en Azure y liderará pruebas y resultados en el análisis de seguridad. | 8 |
| Apoyo Irina Sinning |                                                                                                |                   |
| Apoyo 2 Juan Bermudez |                                                                                                |                   |
| Camilo Peña     | Configurar la plataforma de mensajería, crucial para las notificaciones de seguridad.           | 8                 |
| Apoyo Eric Olier |                                                                                                 |                   |
| Apoyo 2 Irina Sinnig |                                                                                                 |                   |
| Irina Sinning   | Asistirá en la configuración de la cola de mensajes y la integración de sistemas de mensajería. | 8                 |
| Apoyo Eduardo Benito |                                                                                                 |                   |
| Apoyo 2 Erik Olier |                                                                                                  |                   |
