# Diseño de Comunicación Asíncrona: SportApp 

## Tabla de Contenido
1. [Modificación de diseños del cuaderno de trabajo 3 y su actualización a cuaderno de trabajo de semana 4](#1-modificación-de-diseños-del-cuaderno-de-trabajo-3-y-su-actualización-a-cuaderno-de-trabajo-de-semana-4)
2. [Desarrollo de la actividad](#2-desarrollo-de-la-actividad)
   - [Vista Funcional](#vista-funcional-estilo-microservicios)
   - [Vista Despliegue](#vista-despliegue)
   - [Vista de información](#vista-de-información)
   - [Vista de ocurrencia](#vista-de-ocurrencia)

## 1. Modificación de diseños del cuaderno de trabajo 3 y su actualización a cuaderno de trabajo de semana 4
- **Enlace de cuaderno semana 3:** [Cuaderno Semana 3](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/ES9EXkqrxotJtk5lrbx1p38BqsDWht59iyNp3ieND5_q2w?e=RLdaAB)
- **Enlace de cuaderno semana 4:** [Cuaderno Semana 4](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- **Incorporación mecanismos de comunicación asíncrona junto a las tácticas de detección y enmascaramiento de fallas**
  - **Modelos:**
   - [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EaIVFFKQBzhPrVqn9V7jFykBjR1FHwx55zLXhxFVdV7MPg?e=1MIOgT)
   - [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EY7pfR6nvBtIrFKgwzZJMvABvPiaj4h-NMso7JD3k8H7VA?e=b7fBPj)
   - [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EfgJQkcikrVBtAIxe6ci_d4BQRKVxe3DSoz9yVE8QFD7kg?e=tAEUMh)
   - [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EdYlMD7sJxVGu0WaIRajFDwBo4luq2VE4YRRq3R83jxqOQ?e=q4U16d)

## 2. Desarrollo de la actividad
### Vista Funcional Estilo Microservicios
- **Enlace imagen anterior semana 3:** [Imagen Semana 3](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EYeRDM8X3k1Fqtap4vOM9cMBf-cpqBYvoKOZs1bMyFzvHQ?e=zIJZrC)
- **Enlace a la imagen modificada actualizada a la semana 4:** [Imagen Semana 4](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EaIVFFKQBzhPrVqn9V7jFykBjR1FHwx55zLXhxFVdV7MPg?e=1MIOgT)
- **Enlace al cuaderno de trabajo:** [Cuaderno de Trabajo Semana 4](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- **Descripción de Tácticas de arquitectura utilizadas para favorecer la disponibilidad​**
   - Mensajería asíncrona ​
   - Monitoreo
- **Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo​**
   * Se busca con este modelo tener visibilidad en tiempo real de los posibles riesgos de salud de los deportistas durante los entrenamientos y así poder notificarles un mensaje de alerta para mitigar el riesgo. Adicionalmente, se busca con el estilo de microservicios se busca poder realizar despliegue independiente de cada funcionalidad de la app y así buscar aumentar su disponibilidad. También se busca que en todo momento el deportista tengo sus entrenamientos disponibles y al mismo tiempo tener siempre disponible el servicio de alertas de riesgos de salud para cuidar la integridad del deportista. Adicionalmente la cola de mensajería actúa como tolerante a fallas, lo que significa que, si el componente de entrenamiento o el componente de situación de riesgo llegan a fallar, los mensajes se conservaran en cola hasta que los componentes estén disponibles para procesar esta alerta.



### Vista Despliegue
- **Enlace imagen anterior semana 3:** [Imagen Semana 3](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/ETbJEu16qfFIgVaRLJDhviQBepXYOHCP0Zg5kuMfvKJ3Lg?e=z8HW1V)
- **Enlace a la imagen modificada actualizada a la semana 4:** [Imagen Semana 4](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EY7pfR6nvBtIrFKgwzZJMvABvPiaj4h-NMso7JD3k8H7VA?e=XOgG2J)
- **Enlace al cuaderno de trabajo:** [Cuaderno de Trabajo Semana 4](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- **Descripción de Tácticas de arquitectura utilizadas para favorecer la disponibilidad​**
   - Mensajería asíncrona ​
   - Monitoreo
- **Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo​**
  * Los microservicios utilizan una plataforma de mensajería para intercambiar comandos, consultas y eventos de manera asíncrona, lo que reduce el acoplamiento entre ellos. Esto significa que un microservicio puede fallar o estar inactivo sin afectar inmediatamente a los demás.​
  * ​Al aislar las funciones en diferentes microservicios, se reduce el impacto de un fallo en un servicio sobre los demás.​
  * El sistema de mensajería permite que los mensajes que no se puedan procesar de inmediato sean reintentados o puestos en una cola de espera, lo que contribuye a una recuperación automática de errores transitorios.​
  * Un componente de monitorización envía mensajes de control a los microservicios y espera respuestas. Esta táctica permite detectar y actuar sobre fallas potenciales o reales en los microservicios de forma proactiva.

### Vista de información
- **Enlace imagen anterior semana 3:** [Imagen Semana 3](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EcshQX3NRQxLnxePhrm-NBkBRvfS-l9k4hlkmceWCtbqnQ?e=yWDSv6)
- **Enlace a la imagen modificada actualizada a la semana 4:** [Imagen Semana 4](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EfgJQkcikrVBtAIxe6ci_d4BQRKVxe3DSoz9yVE8QFD7kg?e=db5JH0)
- **Enlace al cuaderno de trabajo:** [Cuaderno de Trabajo Semana 4](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- **Descripción de Tácticas de arquitectura utilizadas para favorecer la disponibilidad​**
   - Mensajería asíncrona ​
   - Monitoreo
- **Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo​**
  * La cola de mensajes permite que de manera asíncrona se consuman los servicios, de esta manera si se llega a presentar un problema en alguno de los componentes la cola almacene las peticiones y en el momento en que el componente afectado responda se pueda consumir, ya sea por saturación o por indisponibilidad, lo que en un momento de falla responda de manera efectiva cuando se solvente​
  * ​De esta manera si el deportista durante su entrenamiento está enviando constantemente peticiones sobre su estado de salud y si se llegara a presentar alguna falla en el servicio que da este status, estos mensajes se almacenan en la cola y apenas el servicio responda de manera correcta se pueda dar el status correspondiente.

### Vista de Concurrencia
- **Enlace imagen anterior semana 3:** [Imagen Semana 3](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/Ed8lZPK8AHtKrbACOtWChwkBWeGxLOOSKwwcP-Q1aFH8WQ?e=DqzwMt)
- **Enlace a la imagen modificada actualizada a la semana 4:** [Imagen Semana 4](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EdYlMD7sJxVGu0WaIRajFDwBo4luq2VE4YRRq3R83jxqOQ?e=W2O1pY)
- **Enlace al cuaderno de trabajo:** [Cuaderno de Trabajo Semana 4](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- **Descripción de Tácticas de arquitectura utilizadas para favorecer la disponibilidad​**
   - Mensajería asíncrona ​
   - Monitoreo
- **Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo​**
  * El usuario deportista es monitoreado desde el momento en que empieza a realizar un entrenamiento, este monitoreo recibe datos constantemente para procesarlos y analizar el estado del deportista para que en caso de que detecte una situación médica de riesgo se le notifique instantáneamente al deportista para detener su entrenamiento, es importante que el proceso de entrenamiento se mantenga disponible durante todo el ejercicio y para esto se utiliza una táctica de monitor que constantemente realizará un chequeo de salud a nuestro componente, adicional a esto, nuestra cola de mensajería actúa como tolerante a fallas, lo que significa que si el componente de entrenamiento o el componente de situación de riesgo llegan a fallar, los mensajes se conservaran en cola hasta que los componentes estén disponibles para procesar esta alerta.

### **Comparar las modificaciones realizadas a los diseños en este ejemplo con los modelos del módulo anterior​**

Las principales modificaciones que se realizaron están relacionadas con la aplicación de la táctica de comunicación asíncrona. Con esta táctica lo que se cambio en los modelos fue la inclusión de una cola de mensajería buscando que la información de salud de los deportistas no se pierda en caso de alguna falla. Por tanto, el principal cambio en cada una de las vistas fue la inclusión de esta cola de mensajería y por ejemplo en la vista funcional, los puntos de lectura y escritura de la información de dicha cola de lectura. En la vista de despliegue se adiciono el Queue server para poder utilizar la cola de mensajería. Y tanto en la vista de información y de recurrencia se adiciono entre ejercicio y situación de riesgo la cola de mensajería tolerante a fallas.