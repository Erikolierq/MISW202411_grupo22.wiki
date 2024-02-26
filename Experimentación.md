# Experimentación

## Tabla de Contenido
- [Información General](#información-general)
- [Hipótesis de Diseño asociada al experimento](#hipótesis-de-diseño-asociada-al-experimento)
- [Análisis de los Resultados Obtenidos](#análisis-de-los-resultados-obtenidos)
- [Evidencias](#evidencias)

## Información General

|**Título del experimento**| **Validación de Disponibilidad y Estrategias de Recuperación ante Fallas en el Sistema de Monitoreo de Entrenamiento de SportApp**|
|------------------------|---------------------------|
| Propósito del experimento  | Evaluar la capacidad de SportApp para monitorear eficazmente a los usuarios durante las sesiones de entrenamiento, garantizando una alta disponibilidad y un rendimiento óptimo incluso durante picos de alta demanda. El sistema debe ser capaz de manejar fallos de manera transparente, asegurando la entrega de alertas críticas de manera oportuna una vez se reestablezca el servicio. |
| Resultados Obtenidos | Los resultados obtenidos de estas pruebas indican que SportApp puede manejar efectivamente las tareas críticas relacionadas con el monitoreo de entrenamiento, la generación de alertas y la actualización de situaciones de riesgo.​|
| Esfuerzo total invertido | 34 horas hombre distribuidas a lo largo de una semana.|


## Hipótesis de Diseño asociada al experimento

| Punto de sensibilidad |Capacidad de respuesta del sistema bajo cargas de trabajo elevadas y respuesta del sistema ante fallas. | 
|------------------------|---------------------------|
| Historia de arquitectura asociada |HU003 - Monitoreo en entrenamiento para detectar situaciones médicas de riesgo de forma continua (7x24x365).  |
| Nivel de incertidumbre |Medio, debido a variables desconocidas en la carga de trabajo real y el comportamiento en escenarios de alta concurrencia. |

## Análisis de los Resultados Obtenidos
* Si fue confirmada la hipótesis. ​

* Mediante el uso de Celery, este funciona como cola de mensajes entre el componente de ejercicio y el componente de alertas, esta cola recibe las peticiones que provienen de nuestro componente de ejercicio y utilizando la función de delay nos permite programar tareas asíncronas, se define una cantidad de agentes que van a realizar el proceso, lo que ocasiona que se reciban peticiones y se cree una cola de tareas, cuando un agente se encuentra disponible toma esta tarea para ejecutarla, de esta manera si uno de los componentes deja de funcionar, esta deja el mensaje en espera hasta que el componente se encuentre disponible nuevamente. Se hizo uso de la librería celery debido a que se identico que sus caracteristicas mas importantes son la escalabilidad, eficiencia, orden de transacciones, tolerancia a fallos y soporta altos picos de carga, esto cumplia con el ejercicio planteado.


## Evidencias

  - [**Código implementado - Enlace aquí** ](https://github.com/Erikolierq/MISW202411_grupo22/tree/main/SportApp/flaskr)
