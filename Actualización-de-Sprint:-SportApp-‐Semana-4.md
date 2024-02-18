# Actualización de Sprint: SportApp ‐Semana 4- SportApp

## Objetivos del Sprint

Este sprint se centra en el diseño de la arquitectura para solucionar una historia de usuario crítica para SportApp, garantizando alta disponibilidad y un servicio eficiente a nuestros usuarios.

## Paso 1: Selección de Historias de Arquitectura

Seleccionamos una historia de usuario fundamental que requiere foco en la disponibilidad, detección y enmascaramiento de fallas:

- **Historia de Usuario 003 (Monitoreo en entrenamiento)**

Consulte los siguientes enlaces para más información:
- [Selección de Historias de Arquitectura relacionadas con Disponibilidad](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Selecci%C3%B3n-de-Historias-de-Arquitectura-Relacionadas-con-Disponibilidad)
- [Backlog de Arquitectura - Enlace a Project - Semana 3](https://github.com/users/Erikolierq/projects/2)

## Paso 2: Diseño de la Arquitectura

### Modelado de Arquitectura

Desarrollamos modelos de arquitectura utilizando microservicios, para soportar las operaciones críticas de SportApp.

### Vistas de Arquitectura 

#### **Vistas de Arquitectura (Actualizadas Semana 4)**
- [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EaIVFFKQBzhPrVqn9V7jFykBjR1FHwx55zLXhxFVdV7MPg?e=1MIOgT)
- [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EY7pfR6nvBtIrFKgwzZJMvABvPiaj4h-NMso7JD3k8H7VA?e=b7fBPj)
- [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EfgJQkcikrVBtAIxe6ci_d4BQRKVxe3DSoz9yVE8QFD7kg?e=tAEUMh)
- [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EdYlMD7sJxVGu0WaIRajFDwBo4luq2VE4YRRq3R83jxqOQ?e=q4U16d)

Para visualizar la información adicional y modelos consulte:
- [**Diseño de Comunicación Asíncrona -Cuaderno de Trabajo semana 4**](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
- [Diseño de Arquitectura del Proyecto: SportApp - Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:-SportApp)
- [Diseño de Comunicación Asíncrona - Pagina Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Comunicaci%C3%B3n-As%C3%ADncrona:-SportApp)

#### **Vistas de Arquitectura (Previas Semana 3)**
- [Vista Funcional (Estilo Microservicios)](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EYeRDM8X3k1Fqtap4vOM9cMBf-cpqBYvoKOZs1bMyFzvHQ?e=zIJZrC)
- [Vista de Despliegue](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/ETbJEu16qfFIgVaRLJDhviQBepXYOHCP0Zg5kuMfvKJ3Lg?e=z8HW1V)
- [Vista de Información](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/EcshQX3NRQxLnxePhrm-NBkBRvfS-l9k4hlkmceWCtbqnQ?e=yWDSv6)
- [Vista de Concurrencia](https://uniandes-my.sharepoint.com/:i:/g/personal/i_sinning_uniandes_edu_co/Ed8lZPK8AHtKrbACOtWChwkBWeGxLOOSKwwcP-Q1aFH8WQ?e=DqzwMt)

Para visualizar la información adicional y modelos consulte:
- [Diseño de Arquitectura Disponibilidad - Cuaderno de Trabajo Semana 3](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/ES9EXkqrxotJtk5lrbx1p38BqsDWht59iyNp3ieND5_q2w?e=RLdaAB)
- [Diseño de Arquitectura del Proyecto: SportApp - Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:-SportApp)
- [Arquitectura de Lanzamiento del Sprint - Semana 3 - Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Arquitectura-de-Lanzamiento-del-Sprint-%E2%80%90-Semana-3)



## Paso 3: Aplicación de Tácticas de Arquitectura

Aplicaremos tácticas enfocadas en mejorar la disponibilidad del sistema. Esto incluirá la implementación de patrones de diseño especializados en la detección y enmascaramiento de fallos, para asegurar una operación continua y eficaz del sistema incluso en situaciones adversas.


  - [**Aplicación de tácticas de arquitectura - Diseño de Comunicación Asíncrona -Cuaderno de Trabajo semana 4** ](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EQSc2hilMj9AhggKncvNH2oBjnqnJLAr5iMMYb8WAw-4jg?e=JevX02)
  - [**Aplicación de tácticas de arquitectura -Diseño de Comunicación Asíncrona - Pagina Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Comunicaci%C3%B3n-As%C3%ADncrona:-SportApp)

## Paso 4: Diseño de Experimento

Para probar la solidez de nuestras decisiones arquitectónicas, diseñaremos un experimento. Este se centrará en simular situaciones de enmascaramiento de fallos y realizar pruebas de fallos controladas. Nuestro objetivo es evaluar la capacidad del sistema para gestionar y recuperarse de estos fallos sin afectar la experiencia del usuario.

- [**Diseño del Experimento 1** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-del-Experimento-1-:-SportApp)
  - [**Diseño del Experimento 1 - Cuaderno de trabajo semana 4** ](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EUS7jTREHRdDh3aEhnkxoDMBZEE1rK64xBJBtyWz4TnxUw?e=H1ln6E)
  - [**Diseño del Experimento 1 - Pagina Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-del-Experimento-1-:-SportApp)

## Paso 5: Propuesta de Construcción del Experimento

Procederemos a desarrollar y ejecutar las pruebas del experimento diseñado, con el fin de recoger datos específicos para identificar áreas de mejora en la gestión de de la disponibilidad del sistema.


## Paso 6: Propuesta de Análisis de Resultados

Tras recoger los datos experimentales, analizaremos los resultados para verificar si se cumplen los requisitos de calidad establecidos. Este análisis nos permitirá identificar necesidades de ajustes en la arquitectura y optimizarla basándonos en los hallazgos. 

## Aspectos Importantes de Desarrollo
- Implementación en Python/Flask.
- Presupuesto y equipo definidos para diseño y desarrollo.
- Periodo de 8 semanas.


## Enlaces del Proyecto SportApp

- [Resumen general SportApp](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Resumen-de-Proyecto-SportApp)
- [Proyecto SportApp Total](https://uniandes-my.sharepoint.com/:b:/g/personal/i_sinning_uniandes_edu_co/ESBqdYwdthRBgrUWL0SlFrQB56ur90MvCnUr_rl-6dXJQw?e=H1d2jx) [Consulte Aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/i_sinning_uniandes_edu_co/ESBqdYwdthRBgrUWL0SlFrQB56ur90MvCnUr_rl-6dXJQw?e=H1d2jx)
- [Enlace Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki)
- [Enlace Readme](https://github.com/Erikolierq/MISW202411_grupo22/blob/main/README.md)
- [**Diseño de Arquitectura del Proyecto: SportApp - Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Dise%C3%B1o-de-Arquitectura-del-Proyecto:-SportApp)
- [**Arquitectura de Lanzamiento del Sprint - Semana 3 - Wiki** ](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Arquitectura-de-Lanzamiento-del-Sprint-%E2%80%90-Semana-3)
- [Backlog de Arquitectura - Enlace a Project ](https://github.com/users/Erikolierq/projects/2)
