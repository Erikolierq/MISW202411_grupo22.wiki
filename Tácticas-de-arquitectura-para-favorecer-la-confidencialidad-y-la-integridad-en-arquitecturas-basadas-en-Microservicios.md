# Tácticas de arquitectura para favorecer la confidencialidad y la integridad en arquitecturas basadas en Microservicios

Hemos modificado los modelos de la arquitectura del proyecto del curso, incorporando tácticas de seguridad para favorecer la confidencialidad y la integridad de la solución. Las modificaciones se realizaron en las siguientes vistas:

## Vista funcional

* [Diagrama Vista funcional](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EbEIKB2FTIdJp800MPssOz4BAkm_TRC88jD8nlID6aCWEA?e=Y5l4mf)

### Tácticas de arquitectura utilizadas para favorecer la seguridad

- Implementamos [tácticas específicas] para reforzar la seguridad en la vista funcional.

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

- Elegimos estas tácticas basándonos en [razones específicas], considerando las necesidades de seguridad de la vista funcional.

## Vista de despliegue

* [Diagrama Vista Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EQNd8gcQ0w9Aqpjo4TzkWYYBefPz5gV1o9xWfdyP4Jw5hg?e=1RPtnw)

### Tácticas de arquitectura utilizadas para favorecer la seguridad

* Autorizador: Este componente centraliza la autenticación y autorización, garantizando el acceso exclusivo a los clientes verificados a los servicios y operaciones. Tal centralización minimiza la posibilidad de errores y refuerza la seguridad al concentrar la gestión del control de acceso.
* **Certificador**: Encargado de la administración de certificados y tokens de seguridad, este servicio refuerza la identidad y la seguridad en la comunicación entre servicios. 
* **API Gateway**: Funciona como el punto de entrada único para todas las solicitudes externas, lo que permite una aplicación uniforme de políticas de seguridad, incluyendo autenticación, autorización, defensa contra ataques, limitación de tasas y auditoría, simplificando así la seguridad en el perímetro de la red.
* **Mensajería Asíncrona**: La arquitectura sugiere el uso de colas de mensajes o un bus de eventos para la comunicación entre servicios, facilitando el desacoplamiento y la escalabilidad. La seguridad se ve reforzada mediante el cifrado de los mensajes y la validación de su integridad, protegiendo contra manipulaciones y repudiaciones.
* **Microservicios**: Este enfoque divide la aplicación en servicios independientes y autónomos que se comunican mediante API, lo que facilita la implementación de controles de seguridad específicos y la gestión independiente de actualizaciones y despliegues. Esta fragmentación contribuye a una mayor seguridad general y a una gestión más eficiente.



### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
* Concentrar estas funciones de seguridad es fundamental para mantener una política de acceso consistente y reducir la superficie de ataque.
* La emisión y manejo de certificados digitales son críticos para afirmar la identidad de servicios y usuarios, poniendo la seguridad de la comunicación como una prioridad en la arquitectura.
* Al asegurar el punto de entrada con un API Gateway, se facilita la gestión de la seguridad y se potencia la postura de seguridad general al reducir la complejidad operativa.
* Integridad y confiabilidad de la comunicación, debido a que La adopción de mensajería asíncrona incrementa la resiliencia del sistema y, combinada con prácticas de seguridad adecuadas, fortalece la protección frente a potenciales ataques y fallos.
* La estructura basada en microservicios promueve la independencia funcional, lo que permite una gestión más ágil del ciclo de vida del desarrollo y una respuesta más rápida a amenazas de seguridad.


## Vista de Información

* [Diagrama Vista Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EX-QIlp0zvFDrGa-WWV15RQBBl6VRd-G9RkYSezTteeZfQ?e=4xFvoP)


### Tácticas de arquitectura utilizadas para favorecer la seguridad

- Adoptamos [tácticas específicas] para asegurar la confidencialidad e integridad de la información.

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

- La selección de estas tácticas se basó en [razones específicas], enfocándonos en la protección de los datos en la vista de información.

## Vista de concurrencia

* [Diagrama Vista concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EZHvfCWzjwxJoi2JTbQF-y4BIdu2D8HK0sCoxK9FU_zMQA?e=2hV0nF)

### Tácticas de arquitectura utilizadas para favorecer la seguridad

- Incorporamos [tácticas específicas] para fortalecer la seguridad en la vista de concurrencia.

### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

- Optamos por estas tácticas considerando [razones específicas], con el objetivo de garantizar la seguridad en entornos concurrentes.
