# Actualización de Sprint: SportApp - Semana 7

## Objetivos del Sprint 2

En este sprint, nos enfocamos en diseñar la arquitectura para abordar una historia de arquitectura crítica para SportApp, asegurando la seguridad, específicamente la confidencialidad y la integridad de los datos.

## Paso 1: Selección de Historias de Arquitectura

Hemos seleccionado las siguientes historias de arquitectura relacionadas con la seguridad, la confidencialidad y la integridad:

### Historias de Usuario Detalladas

| Identificador | HU001 |
| --- | --- |
| Nombre | Protección de datos de entrenamiento |
| Descripción | Como deportista, deseo que la información de mis entrenamientos se guarde de manera segura para mantener mi progreso correctamente. Esto debe suceder el 100% de las veces. |
| Criterios de aceptación | - Los datos de entrenamiento deben almacenarse en una base de datos segura y encriptada. <br> - Solo los usuarios autorizados, como deportistas, instructores o médicos, pueden modificar los datos de entrenamiento. <br> - Se debe implementar un sistema de registro de cambios para rastrear cualquier modificación en los datos de entrenamiento. |

| Identificador | HU009 |
| --- | --- |
| Nombre | Protección de datos de sesión deportiva |
| Descripción | Como usuario deportista, deseo que la información de las sesiones deportivas que realizo esté accesible solo para mí, instructores, médicos o personas autorizadas para que mi información esté segura y no se filtre mi estado de salud. Esto debe suceder el 100% de las veces. |
| Criterios de aceptación | - Solo los usuarios autorizados pueden acceder a la información de las sesiones deportivas. <br> - Se debe implementar un sistema de autenticación y autorización robusto para garantizar que solo los usuarios autorizados puedan acceder a la información. <br> - Se deben establecer medidas de seguridad para proteger la información de las sesiones deportivas contra accesos no autorizados o filtraciones. |

Consulte los siguientes enlaces para más información:
- [Selección de Historias de Arquitectura Relacionadas con Seguridad](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Selecci%C3%B3n-de-Historias-de-Arquitectura-Relacionadas-con-Seguridad)
- [Backlog de Arquitectura - Enlace a Project](https://github.com/users/Erikolierq/projects/2)

## Paso 2: Diseño de la Arquitectura

### Modelado de Arquitectura

Desarrollamos modelos de arquitectura utilizando microservicios para soportar las operaciones críticas de SportApp.

### Vistas de Arquitectura

#### Vistas de Arquitectura (Actualizadas Semana 7)
- [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EbEIKB2FTIdJp800MPssOz4BAkm_TRC88jD8nlID6aCWEA?e=Y5l4mf)
- [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EQNd8gcQ0w9Aqpjo4TzkWYYBefPz5gV1o9xWfdyP4Jw5hg?e=1RPtnw)
- [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EX-QIlp0zvFDrGa-WWV15RQBBl6VRd-G9RkYSezTteeZfQ?e=4xFvoP)
- [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EZHvfCWzjwxJoi2JTbQF-y4BIdu2D8HK0sCoxK9FU_zMQA?e=2hV0nF)

Para visualizar la información adicional y modelos consulte:
- [Diseño de Arquitectura del Proyecto: SportApp - Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:-SportApp)


## Paso 3: Aplicación de Tácticas de Arquitectura

Aplicaremos tácticas enfocadas en mejorar la seguridad del sistema. Esto incluirá la implementación de modelos de certificados de seguridad y autorizadores para asegurar una operación continua y eficaz del sistema incluso en situaciones adversas de intentos de infiltración.

#### Nuevas Incorporaciones en la Arquitectura

- **Servicio Autorizador y Certificador**: Estos nuevos servicios son clave para fortalecer la autenticación y autorización, mejorando así la confidencialidad y la integridad de la información.

Para mas información consulte los siguientes enlaces: 

- [Tácticas de arquitectura para favorecer la confidencialidad y la integridad en Microservicios - Cuaderno de Trabajo semana 7](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EVspFU4kWVFJmeNBNPPAexgB3qCknNYh5C4zC0dKX01nZQ?e=aBcHuL)
- [Tácticas de arquitectura para favorecer la confidencialidad y la integridad en Microservicios - Página Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/T%C3%A1cticas-de-arquitectura-para-favorecer-la-confidencialidad-y-la-integridad-en-arquitecturas-basadas-en-Microservicios)

## Paso 4: Diseño de Experimento

Para probar la solidez de nuestras decisiones arquitectónicas, diseñamos un experimento centrado en simular situaciones de intento de suplantación y alertas no identificadas, entre otros. Nuestro objetivo es evaluar la capacidad del sistema para gestionar y recuperarse de estas amenazas de seguridad sin afectar la experiencia del usuario.

- [**Diseño del Experimento 2** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-del-Experimento-2-:--SportApp)
  - [**Diseño del Experimento 2 - Cuaderno de Trabajo Semana 7** ](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EdlvRAQnKNpJn0MMnIYw1VEBQARrBw3U0N-8-1l7QcQeTA?e=QfPbRv)
  - [**Diseño del Experimento 2 - Pagina Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-del-Experimento-2-:--SportApp)

## Paso 5: Propuesta de Construcción del Experimento

Procederemos a desarrollar y ejecutar las pruebas del experimento diseñado, con el fin de recoger datos específicos para identificar áreas de mejora en la gestión de la seguridad del sistema.

## Paso 6: Propuesta de Análisis de Resultados

Tras recoger los datos experimentales, analizaremos los resultados para verificar si se cumplen los requisitos de calidad establecidos. Este análisis nos permitirá identificar necesidades de ajustes en la arquitectura y optimizarla basándonos en los hallazgos.

## Aspectos Importantes de Desarrollo
- Implementación en Python/Flask.
- Presupuesto y equipo definidos para diseño y desarrollo.
- Periodo de 2 semanas.

## Enlaces del Proyecto SportApp

- [Resumen general SportApp](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Resumen-de-Proyecto-SportApp)
- [Proyecto SportApp Total](https://uniandes-my.sharepoint.com/:b:/g/personal/i_sinning_uniandes_edu_co/ESBqdYwdthRBgrUWL0SlFrQB56ur90MvCnUr_rl-6dXJQw?e=H1d2jx)
- [Enlace Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki)
- [Enlace Readme](https://github.com/Erikolierq/MISW202411_grupo22/blob/main/README.md)
- [Diseño de Arquitectura del Proyecto: SportApp - Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:-SportApp)
- [Backlog de Arquitectura - Enlace a Project](https://github.com/users/Erikolierq/projects/2)

