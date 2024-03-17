# Informe de Desarrollo del Experimento SportApp - Semana 8

Este informe proporciona un análisis detallado del progreso y los resultados del experimento SportApp centrado en la seguridad, la confidencialidad y la integridad de los datos durante la octava semana.


### Definición de la Arquitectura del Sistema

#### Diseño Conceptual
Creación de representaciones visuales de la arquitectura, detallando microservicios y conectores:

- **Modelos Visuales**:
   - [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EbEIKB2FTIdJp800MPssOz4BAkm_TRC88jD8nlID6aCWEA?e=Y5l4mf)
   - [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EQNd8gcQ0w9Aqpjo4TzkWYYBefPz5gV1o9xWfdyP4Jw5hg?e=1RPtnw)
   - [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EX-QIlp0zvFDrGa-WWV15RQBBl6VRd-G9RkYSezTteeZfQ?e=4xFvoP)
   - [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EZHvfCWzjwxJoi2JTbQF-y4BIdu2D8HK0sCoxK9FU_zMQA?e=2hV0nF)

- **Documentación Técnica**: Se elaboraron especificaciones detalladas para cada componente y su interacción.
- **Selección Tecnológica**: Se escogieron los protocolos y herramientas más adecuados, como Azure API Gateway y Celery, python flask entre otros.

## Resumen del Experimento

El experimento "Validación de seguridad, integridad y confidencialidad para el aplicativo SportAPP Frente a Amenazas y Accesos No Autorizados" tiene como objetivo principal evaluar la capacidad de la plataforma SportApp para proteger la información crítica de los usuarios y asegurar que los datos de entrenamiento y sesiones deportivas se mantengan íntegros y accesibles únicamente para entidades autorizadas, incluso bajo condiciones de ataques simulados y acceso no autorizado.

## Actividades Realizadas

### Implementación de Microservicios

#### Microservicio de Autenticación: 
- Desarrollo del sistema de autenticación utilizando tokens JWT para asegurar que solo los usuarios con credenciales válidas puedan acceder a la plataforma. 
- Implementación de la autenticación de dos factores para proporcionar una capa adicional de seguridad.
- Pruebas unitarias y de integración para validar la funcionalidad y la seguridad del servicio de autenticación.

#### Microservicio de Usuario

- Creación del servicio para gestionar la información de perfil de los usuarios, incluyendo la actualización de datos personales y preferencias.
- Desarrollo de mecanismos de autorización basados en roles para restringir el acceso a la información del usuario según el nivel de permisos.
- Implementación de pruebas para verificar la integridad de los datos y la correcta aplicación de las políticas de seguridad.

#### Microservicio de Ejercicio y Entrenamiento

- Diseño del servicio para registrar y almacenar datos de entrenamiento y ejercicios de los usuarios.
- Validación de la integridad de los datos recibidos para prevenir manipulaciones no autorizadas.
- Pruebas de carga para evaluar la capacidad del servicio para manejar grandes volúmenes de datos sin comprometer la seguridad o el rendimiento.

### Configuración de Conectores

#### API Gateway

- Configuración de la API Gateway para gestionar y dirigir las solicitudes entrantes a los microservicios correspondientes.
- Establecimiento de políticas de seguridad en la API Gateway para filtrar solicitudes maliciosas y garantizar que solo las solicitudes autenticadas y autorizadas sean procesadas.
- Monitoreo y registro de la actividad de la API Gateway para detectar y responder rápidamente a posibles amenazas.

#### Cola de Mensajería

- Implementación de una cola de mensajes utilizando Celery y Redis para manejar la comunicación asincrónica entre los microservicios.
- Configuración de mecanismos de reintento y manejo de errores para asegurar la entrega confiable de mensajes críticos.
- Integración de la cola de mensajes con el sistema de alertas de seguridad para notificar a los usuarios sobre eventos relevantes de manera oportuna.
- **Configuración del Broker:** Utilizamos Redis como nuestro broker de mensajes, configurando Celery para gestionar la comunicación entre nuestra aplicación y las tareas en segundo plano.

- **Tareas Asincrónicas:** Hemos desarrollado tareas específicas, como `send_message`, `send_security_alert`, `send_training_confirmation`, `send_verification_email`, y `send_password_reset_email`, que se ejecutan de manera asincrónica para no bloquear el flujo principal de la aplicación.

- **Políticas de Retries:** Configuramos Celery para manejar automáticamente los reintentos de tareas fallidas, estableciendo políticas de reintento que incluyen retrasos exponenciales entre intentos.

- **Manejo de Errores y Resultados:** Implementamos mecanismos de monitoreo y registro de tareas para capturar y analizar errores, utilizando las funcionalidades de registro de Celery y los backends de resultados para almacenar los estados de las tareas.

- **Escalabilidad y Distribución de Tareas:** Celery nos permite escalar horizontalmente nuestra capacidad de procesamiento de tareas, añadiendo más workers según sea necesario.


Para configurar Celery de manera resumida en un proyecto Flask, sigue estos pasos:

##### Instalar Celery y Redis:

Asegúrate de tener Celery y Redis instalados en tu entorno. Puedes instalar Celery con pip:

```bash
pip install celery
pip install redis
```
Asegúrate de estar dentro de la carpeta del proyecto sportapp para ejecutar comandos de Celery. 

```bash
celery -A app.tasks.celery worker --loglevel=info 
```

#### **Plataforma de Mensajería (Mailjet):** 
* Configuración de Mailjet para el envío de correos electrónicos relacionados con alertas de seguridad, notificaciones de confirmación y comunicaciones críticas. Se establecieron políticas de seguridad para proteger la confidencialidad de los mensajes y garantizar su entrega oportuna.


## Pruebas de Seguridad

- Realización de pruebas de penetración para identificar y corregir vulnerabilidades en los microservicios y la infraestructura de la plataforma.
- Simulación de ataques de fuerza bruta y SQL injection para evaluar la robustez de los mecanismos de autenticación y validación de entradas.
- Análisis de los resultados de las pruebas y ajustes en la configuración de seguridad para fortalecer la protección de los datos de los usuarios.

## Desafíos y Soluciones

### Gestión de Vulnerabilidades

- Desafío: Identificación de vulnerabilidades de inyección SQL en el microservicio de Usuario.
- Solución: Reforzamiento de la validación de entradas y uso de consultas parametrizadas para mitigar el riesgo de inyección SQL.

### Integración de la Cola de Mensajería

- Desafío: Problemas de rendimiento al procesar un alto volumen de mensajes en la cola de mensajería.
- Solución: Optimización de la configuración de Celery y Redis, y escalado horizontal del número de workers para mejorar la capacidad de procesamiento.


## Documentación

* Documentación del Backend - Experimento de Seguridad SportApp-2: Ve a la página de la wiki: [Documentación del Backend ‐Experimento de Seguridad SportApp‐2](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Documentaci%C3%B3n-del-Backend-%E2%80%90Experimento-de-Seguridad-SportApp%E2%80%902).

* Documentación del Frontend - Experimento de Seguridad SportApp-3: Ve a la página de la wiki: [Documentación del Frontend ‐Experimento de Seguridad SportApp‐3](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Documentaci%C3%B3n-del-Frontend-%E2%80%90Experimento-de-Seguridad-SportApp%E2%80%903).


## Resultados y Conclusiones

- El experimento demostró que el enfoque arquitectónico adoptado es efectivo para proteger la información y garantizar la seguridad, confidencialidad e integridad de los datos en SportApp. utilizando estrategias de arquitectura que favorecen la seguridad, adoptando mecanismos que al final garantizan que se mitiga el riesgo de ataque.
- Se confirmó la hipótesis de que la implementación de microservicios especializados, una API Gateway robusta y una cola de mensajes bien configurada fortalecen la seguridad de la plataforma.
- Se identificaron áreas de mejora, como la necesidad de fortalecer aún más las políticas de seguridad y continuar monitoreando y evaluando la eficacia de las medidas implementadas, adicional se debe implementar una estrategia de seguridad que involucre a los diferentes usuarios para que sus datos o información debe ser de manera personal e intransferible.

## Aplicaciones futuras 
- Continuar con la optimización y el fortalecimiento de las medidas de seguridad en todos los componentes del sistema.
- Desarrollar e implementar estrategias adicionales para la detección y respuesta a incidentes de seguridad.
- Realizar pruebas periódicas y auditorías de seguridad para garantizar la adaptabilidad del sistema a las amenazas emergentes.

