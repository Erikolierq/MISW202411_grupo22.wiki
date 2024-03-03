# Lanzamiento de Sprint 2 Seguridad ‐ SportApp

## Especificación de requisitos de calidad  

- [**Lanzamiento Sprint 2 - Cuaderno de Trabajo semana 6**](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EfCfJSEV9lVPi0985lDW1WkBXAb5EqzMpaihh9a2xM9t8w?e=Obk66m)

En el contexto del proyecto del curso, se identifican dos tipos de usuarios que pueden representar amenazas para el sistema a diseñar:
### 1. Identificación de Usuarios como Amenazas al Sistema

|          | Usuario 1 | Usuario 2 |
|----------|-----------|-----------|
|          |   Deportista        | Desarrollador |

- **Deportista**: Este usuario puede representar una amenaza si se ve involucrado en prácticas como la suplantación de identidad para acceder a información privada de otros deportistas o modificar datos de rendimiento para obtener ventajas injustas.
- **Desarrollador**: Aunque no es común, un desarrollador malintencionado podría ser una amenaza al sistema al introducir intencionalmente vulnerabilidades o backdoors en el código, comprometiendo la seguridad y la integridad de los datos del sistema.


### 2. Situaciones de Vulnerabilidad de Seguridad para Cada Usuario utilizando como guía los modelos de ataque (STRIDE)

#### Usuario 1:

| Suplantación |   Un tercero suplanta al deportista con el fin de ingresar en su cuenta y tener  acceso a su información plan de pago, etc.​|
|---------------|-----------|
| Alteración    | Este usuario podría modificar los datos de rendimiento deportivo para aparentar mejoras y así obtener beneficios o reconocimientos no merecidos dentro de la plataforma.​          |
| Repudio       |  Tras alterar información o realizar una acción indebida en la plataforma, el Deportista podría negar cualquier implicación debido a la falta de trazabilidad y sistemas de auditoría efectivos.         |
| Divulgar Información |Compartir información personal, tal como nombre, fecha de nacimiento, estatura, peso, etc. A personas no autorizadas.    |
| Denegación de Servicio |El Deportista, en un acto de frustración o represalia, podría encontrar y explotar una vulnerabilidad que le permita inutilizar la aplicación, por ejemplo, inundando el sistema con solicitudes de servicio.   |
| Elevación de privilegios |Mediante el uso de exploits o errores de configuración, el Deportista podría obtener privilegios de administrador para acceder y potencialmente alterar datos críticos de la aplicación. |

#### Usuario 2:

| Suplantación |  El Desarrollador podría abusar de su acceso para suplantar a un usuario administrativo y realizar acciones no autorizadas que podrían comprometer la integridad del sistema.​|
|---------------|-----------|
| Alteración    | Con acceso a la base de código, el Desarrollador podría insertar código malicioso o backdoors que le permitan manipular los datos o el comportamiento del sistema.​          |
| Repudio       |  Sin controles de auditoría robustos, el Desarrollador podría negar haber realizado cambios no autorizados o haber introducido vulnerabilidades en el sistema.         |
| Divulgar Información | Podría, ya sea por negligencia o malicia, exponer datos confidenciales del sistema, como claves API o secretos de la base de datos, que podrían ser explotados por atacantes.   |
| Denegación de Servicio | El Desarrollador, con conocimiento interno del sistema, podría orquestar un ataque de denegación de servicio, saboteando la infraestructura clave para interrumpir el servicio.  |
| Elevación de privilegios |Este usuario podría aprovechar su conocimiento del sistema para elevar sus privilegios más allá de los asignados, otorgándose un acceso inadecuado a funcionalidades y datos restringidos. |

### 3. Construcción de Historias de Arquitectura basadas en Modelos de Ataque

A partir de los modelos de ataque elaborados en el punto 2, se han construido 12 historias de arquitectura siguiendo el formato visto en el curso. 

Código | Nombre | Descripción | Responsable
-- | -- | -- | --
HU001 |Datos de entrenamiento sin manipulación| Como deportista cuando la información de mis entrenamientos quede guardada dado que el sistema opera normalmente quiero que nadie manipule mi información sin autorización para mantener mi progreso correctamente. Esto debe suceder el 100% de las veces. |[Erik Olier](https://github.com/Erikolierq)
HU002 |Datos personales sin manipulación| Como deportista cuando mi información personal quede guardada dado que el sistema opera normalmente quiero que nadie manipule mi información sin autorización para que no comprometa la integridad de mis datos. Esto debe suceder el 100% de las veces. |[Erik Olier](https://github.com/Erikolierq)
HU003 |Comunicación complementaria | Como deportista cuando exista comunicación con una aplicación tercera dado que el sistema opera normalmente quiero que ningún dato se pierda para garantizar la integridad de los datos. Esto debe suceder el 100% de las veces. |[Erik Olier](https://github.com/Erikolierq)
HU004 | Protección contra Spoofing por el Desarrollador |Como Desarrollador, cuando accedo al sistema, dado que la autenticación está en vigor, quiero que se realice una verificación de identidad rigurosa, para asegurar que ningún usuario no autorizado pueda suplantar a un administrador. Esto debe suceder en tiempo real al momento del acceso.|[Irina Sinning](https://github.com/isinning1)
HU005 |Seguridad del Código y Prevención de Tampering por el Desarrollador| Como Desarrollador, cuando subo cambios al código, dado que los cambios son críticos, quiero que se realice una revisión automática de seguridad, para asegurar que no se introduzcan vulnerabilidades. La revisión debe completarse en menos de tres minutos. | [Irina Sinning](https://github.com/isinning1)
HU006 |Protección contra Fugas de Información del Desarrollador |Como Desarrollador, cuando trabajo con datos confidenciales, dado que el sistema tiene controles de acceso basados en roles, quiero que los datos sensibles estén cifrados y sean accesibles solo para roles autorizados, para prevenir fugas de información. Esto debe ser efectivo inmediatamente al almacenar o transmitir datos. | [Irina Sinning](https://github.com/isinning1)
HU007 | Protección de datos financieros del deportista | Como usuario deportista Quiero que al momento de estar realizando una transacción financiera como el pago de mi membresía Premium, debido a que el sistema opera normalmente el 100% de las veces yo sea el único que pueda acceder a dicha información ya que. Para que yo como dueño de los datos sea el único que los conozca. |[Camilo Peña](https://github.com/camilo2307)
HU008 | Guardado de la información financiera deportista | Como usuario deportista de la aplicación Quiero que después de realizar un pago a través de la pasarela de pagos, como la aplicación opera normalmente la información suministrada de dicha transacción sea almacenada de manera segura de tal manera que al momento de requerirla nuevamente solamente yo tenga dicha información, esto debe ocurrir el 100% de las veces Para que si en algún momento llego a realizar otra compra o necesite recibos de mis transacciones pueda acceder a ella de manera segura |[Camilo Peña](https://github.com/camilo2307)
HU009 | Protección de datos de sesión deportiva | Como usuario deportista quiero que la información de las sesiones deportivas (Actividad deportiva) que realizo debido a que la aplicación opera normalmente, el 100% de las veces solamente yo, instructores, médicos o personas autorizadas tengan acceso a dicha información. Para que mi información este segura y no se filtre mi estado de salud |[Camilo Peña](https://github.com/camilo2307)
HU010 |Protección de datos de salud del deportista| Como usuario quiero que mi información de salud como estatura, peso, tipo de sangre, entre otros, no pueda ser recibida por personas sin autorización. |[Eduardo Benito](https://github.com/ebenitoc97) 
HU011 |Guardado de información de salud del deportista | Como usuario deportista de la aplicación Quiero que después de guardar mi información personal de salud en la aplicación, esta sea almacenada de manera segura de tal manera que al momento de requerirla nuevamente solamente yo tenga dicha información, esto debe ocurrir el 100% de las veces Para que siempre que use la aplicación tenga acceso a mi información de salud|[Eduardo Benito](https://github.com/ebenitoc97)
HU012 | Protección en la transmisión de datos de salud a app de terceros | Como usuario quiero que al realizar la transmisión de datos de salud al app de un tercero solo la app autorizada tenga acceso a dicha información el 100% de las veces. Para poder controlar quien tiene acceso a mi información de salud. |[Eduardo Benito](https://github.com/ebenitoc97)


Estas historias están descritas en el siguiente enlace:

  - [**Historias de Arquitectura relacionadas con Seguridad**](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Historias-de-Arquitectura-relacionadas-con-Seguridad)
  - [**Backlog de Arquitectura - Enlace a Project**](https://github.com/users/Erikolierq/projects/2)



### 4. A partir de las historias del Backlog, seleccionen dos historias de arquitectura que a juicio del equipo de trabajo sean de la mayor prioridad

A partir del Backlog de Historias de Arquitectura, el equipo de trabajo ha seleccionado dos historias que considera de mayor prioridad para abordar en el proyecto del curso. 


Código | Nombre | Descripción | Responsable
-- | -- | -- | --
HU001| Datos de entrenamiento sin manipulación (Integridad)| Como deportista cuando la información de mis entrenamientos quede guardada dado que el sistema opera normalmente quiero que nadie manipule mi información sin autorización para mantener mi progreso correctamente. Esto debe suceder el 100% de las veces.|[Grupo 22](https://github.com/users/Erikolierq/projects/2)
HU009| Protección de datos de sesión deportiva (Confidencialidad)| Como usuario deportista quiero que la información de las sesiones deportivas (Actividad deportiva) que realizo debido a que la aplicación opera normalmente, el 100% de las veces solamente yo, instructores, médicos o personas autorizadas tengan acceso a dicha información. Para que mi información este segura y no se filtre mi estado de salud  |[Grupo 22](https://github.com/users/Erikolierq/projects/2)



Estas historias se detallan en el siguiente enlace:

  - [**Selección de Historias de Arquitectura Relacionadas con Seguridad**](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Selecci%C3%B3n-de-Historias-de-Arquitectura-Relacionadas-con-Seguridad)
  - [**Backlog de Arquitectura - Enlace a Project**](https://github.com/users/Erikolierq/projects/2)

### 5. Enlaces del Proyecto Semana 6 
- [Resumen general SportApp](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Resumen-de-Proyecto-SportApp)
- [Proyecto SportApp Total](https://uniandes-my.sharepoint.com/:b:/g/personal/i_sinning_uniandes_edu_co/ESBqdYwdthRBgrUWL0SlFrQB56ur90MvCnUr_rl-6dXJQw?e=H1d2jx) [Consulte Aquí](https://uniandes-my.sharepoint.com/:b:/g/personal/i_sinning_uniandes_edu_co/ESBqdYwdthRBgrUWL0SlFrQB56ur90MvCnUr_rl-6dXJQw?e=H1d2jx)
- [Enlace Wiki](https://github.com/Erikolierq/MISW202411_grupo22/wiki)
 - [**Lanzamiento Sprint 2 Seguridad**](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Lanzamiento-de-Sprint-2-Seguridad-%E2%80%90-SportApp)
   - [**Lanzamiento Sprint 2 - Cuaderno de Trabajo semana 6**](https://uniandes-my.sharepoint.com/:p:/g/personal/i_sinning_uniandes_edu_co/EfCfJSEV9lVPi0985lDW1WkBXAb5EqzMpaihh9a2xM9t8w?e=Obk66m)
   - [**Historias de Arquitectura relacionadas con Seguridad**](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Historias-de-Arquitectura-relacionadas-con-Seguridad)
   - [**Selección de Historias de Arquitectura Relacionadas con Seguridad**](https://github.com/Erikolierq/MISW202411_grupo22/wiki/Selecci%C3%B3n-de-Historias-de-Arquitectura-Relacionadas-con-Seguridad)
- [Enlace Readme](https://github.com/Erikolierq/MISW202411_grupo22/blob/main/README.md)
- [Backlog de Arquitectura - Enlace a Project ](https://github.com/users/Erikolierq/projects/2)



