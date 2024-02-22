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
| Eduardo Benito (Apoyo: Camilo Peña, Erik Olier) | Desarrollo de microservicio Monitoreo Deportivo en Flask | 8 |
| Irina Sinning (Apoyo: Camilo Peña, Erik Olier) | Implementación de cola de mensajería con Amazon Simple Queue Service (SQS) | 4 |
| Erik Olier (Apoyo: Eduardo Benito, Irina Sinning) | Diseño y ejecución de casos de prueba, documentación y análisis de resultados | 4 |
| Camilo Peña (Apoyo: Eduardo Benito, Erik Olier) | Integración con AWS API Gateway | 4 |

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
- **Selección Tecnológica**: Se escogieron los protocolos y herramientas más adecuados, como AWS API Gateway y Amazon SQS.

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
Implementamos Amazon SQS para manejar comunicaciones asincrónicas, estableciendo:

- **Políticas de Cola**: Definición de tiempos de visibilidad y reintentos.
- **Manejo de Errores**: Estrategias para el procesamiento de mensajes fallidos.

## 4. Infraestructura y Despliegue

### Preparación de la Infraestructura de AWS
Nos encargamos de preparar el entorno de AWS considerando:

- **Selección de Servicios**: Utilización de EC2 y Lambda para el hosting de nuestros microservicios, optimizando la gestión de recursos y la escalabilidad.
- **Configuración de Seguridad**: Ajuste de grupos de seguridad y políticas de IAM para controlar el acceso y garantizar la integridad de la plataforma.

### Despliegue de la Aplicación
Implementamos una cadena de integración y despliegue continuos (CI/CD) mediante:

- **Automatización de Despliegues**: Configuración de pipelines utilizando herramientas como Jenkins y AWS CodePipeline, lo que permite una entrega rápida y confiable.
- **Validación de Despliegue**: Verificación automática de la salud de la aplicación tras cada despliegue, asegurando la disponibilidad ininterrumpida del servicio.

## 5. Pruebas

### Desarrollo de Pruebas
Desarrollamos un conjunto completo de pruebas para garantizar la fiabilidad:

- **Casos de Prueba**: Definición de pruebas de integración y estrés para validar todos los flujos de trabajo y la robustez del sistema.
- **Herramientas de Pruebas**: Uso de Postman para pruebas de API y JMeter para la simulación de carga, asegurando que el sistema responda eficientemente bajo condiciones de uso intensivo.

### Monitoreo y Análisis de Resultados
Se estableció un sistema de monitoreo con:

- **AWS CloudWatch**: Configuración para el seguimiento en tiempo real de métricas y registros, permitiendo una respuesta rápida ante cualquier anomalía.
- **Análisis de Rendimiento**: Evaluación de la capacidad del sistema bajo condiciones de estrés, asegurando que se cumplan los niveles de servicio acordados.

## 6. Evaluación de Resultados

### Análisis de Datos Recogidos
Procesamos y analizamos los datos recopilados para:

- **Evaluación de Rendimiento**: Comparación de resultados con los objetivos preestablecidos, identificando áreas de mejora y confirmación de la eficacia de las estrategias implementadas.
- **Verificación de Hipótesis**: Confirmación de la robustez y la capacidad de recuperación del sistema frente a escenarios adversos.

## 7. Documentación y Retroalimentación

### Documentación del Proceso
Nos aseguramos de documentar meticulosamente:

- **Procedimientos Técnicos**: Registro detallado de cada paso técnico llevado a cabo durante el experimento.
- **Resultados del Experimento**: Consolidación de los resultados obtenidos y lecciones aprendidas, para su referencia en futuros proyectos.

### Retroalimentación y Ajustes
Basándonos en la retroalimentación y análisis, procedimos a:

- **Revisión de Arquitectura**: Ajustes en la estructura del sistema para mejorar su rendimiento y eficacia operativa.
- **Optimización de Servicios**: Mejoras en los microservicios y conectores para optimizar la operatividad y la experiencia del usuario final.