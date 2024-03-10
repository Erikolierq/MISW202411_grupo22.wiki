# Tácticas de arquitectura para favorecer la confidencialidad y la integridad en arquitecturas basadas en Microservicios

Hemos modificado los modelos de la arquitectura del proyecto del curso, incorporando tácticas de seguridad para favorecer la confidencialidad y la integridad de la solución. Las modificaciones se realizaron en las siguientes vistas:

## Vista funcional

* [Diagrama Vista funcional](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EbEIKB2FTIdJp800MPssOz4BAkm_TRC88jD8nlID6aCWEA?e=Y5l4mf)

### Tácticas de arquitectura utilizadas para favorecer la seguridad
* Certificado de seguridad​
* Autorizador​
* API Gateway​
* Cola de mensajes

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

* Con las tácticas de autorizador y certificador de seguridad, buscamos aumentar la protección de la integridad y la confidencialidad de los datos y evitar que el API Getaway no tenga acceso directo a todos los microservicios y evitar ataques. Y el certificador lo que busca es maximizar la seguridad frente a la autenticación de los usuarios.


## Vista de despliegue

* [Diagrama Vista Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EQNd8gcQ0w9Aqpjo4TzkWYYBefPz5gV1o9xWfdyP4Jw5hg?e=1RPtnw)

### Tácticas de arquitectura utilizadas para favorecer la seguridad

* Autorizador: Este componente centraliza la autenticación y autorización, garantizando el acceso exclusivo a los clientes verificados a los servicios y operaciones. Tal centralización minimiza la posibilidad de errores y refuerza la seguridad al concentrar la gestión del control de acceso.
* **Certificado de seguridad**: Encargado de la administración de certificados y tokens de seguridad, este servicio refuerza la identidad y la seguridad en la comunicación entre servicios. 
* **API Gateway**: Funciona como el punto de entrada único para todas las solicitudes externas, lo que permite una aplicación uniforme de políticas de seguridad, incluyendo autenticación, autorización, defensa contra ataques, limitación de tasas y auditoría, simplificando así la seguridad en el perímetro de la red.
* **Cola de mensajes**: La arquitectura sugiere el uso de colas de mensajes o un bus de eventos para la comunicación entre servicios, facilitando el desacoplamiento y la escalabilidad. La seguridad se ve reforzada mediante el cifrado de los mensajes y la validación de su integridad, protegiendo contra manipulaciones y repudiaciones.



### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
* Concentrar estas funciones de seguridad es fundamental para mantener una política de acceso consistente y reducir la superficie de ataque.
* La emisión y manejo de certificados digitales son críticos para afirmar la identidad de servicios y usuarios, poniendo la seguridad de la comunicación como una prioridad en la arquitectura.
* Al asegurar el punto de entrada con un API Gateway, se facilita la gestión de la seguridad y se potencia la postura de seguridad general al reducir la complejidad operativa.
* Integridad y confiabilidad de la comunicación, debido a que La adopción de mensajería asíncrona incrementa la resiliencia del sistema y, combinada con prácticas de seguridad adecuadas, fortalece la protección frente a potenciales ataques y fallos.
* La estructura basada en microservicios promueve la independencia funcional, lo que permite una gestión más ágil del ciclo de vida del desarrollo y una respuesta más rápida a amenazas de seguridad.


## Vista de Información

* [Diagrama Vista Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EX-QIlp0zvFDrGa-WWV15RQBBl6VRd-G9RkYSezTteeZfQ?e=4xFvoP)


### Tácticas de arquitectura utilizadas para favorecer la seguridad
* Autorizador
* Certificador
* API Gateway 
* Cola de Mensajes 

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

* Estas tácticas permiten que la seguridad sobre nuestro sistema está cubierta y se mitigue el riesgo de ataque, de esta manera ponemos asegurar la confidencialidad de los datos y la integridad de los mismos, por esta razón es importante integrar un certificador y un autorizador, adicional que añadimos una capa más al integrar una plataforma de mensajería que nos ayuda a informar a algún usuario sobre el uso indebido de la aplicación y el acceso a su información.


## Vista de concurrencia

* [Diagrama Vista concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EZHvfCWzjwxJoi2JTbQF-y4BIdu2D8HK0sCoxK9FU_zMQA?e=2hV0nF)

### Tácticas de arquitectura utilizadas para favorecer la seguridad
* Certificado de seguridad
* Autorizador
* API Gateway
* Cola de mensajes

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

* Al utilizar estas tácticas fortalecemos la seguridad de nuestro sistema de información, ya que nos proporcionan una protección frente a la integridad y la confidencialidad de los datos, dando inicialmente una autorización para acceder a los recursos y a los datos sensibles, un API Gateway para que no se tenga acceso directo a nuestros microservicios y protegerlo ante ataques y adicional a esto un certificador para autenticar la identidad del usuario que consume el servicios y garantizar una comunicación segura.

