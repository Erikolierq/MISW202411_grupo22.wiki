# Documentación del Backend -Experimento de Seguridad SportApp-2

## Visión General
SportApp-2 está diseñado para apoyar el experimento "Validación de seguridad, integridad y confidencialidad para el aplicativo SportAPP frente a amenazas y accesos no autorizados." Este documento proporciona una visión general de la implementación del backend.

## Configuración
- **Archivo Principal**: `__init__.py``run.py`
  - Inicializa y ejecuta la aplicación Flask. Mediante comando `flask run`.
- **Archivo de Configuración**: `config.py`
  - Contiene configuraciones como la clave secreta, URI de la base de datos, URL del broker de Celery y configuraciones del servidor de correo.

## Modelos
- **User**: Representa a los usuarios con atributos como usuario, correo, contraseña, rol, nombre y número de contacto.
- **TrainingSession**: Contiene datos relacionados con las sesiones de entrenamiento.
- **MedicalRecord**: Almacena registros médicos de los deportistas.
- **Instructor**: Representa los perfiles de los instructores.
- **Exercise**: Describe los ejercicios incluidos en los planes de entrenamiento.
- **TrainingPlan**: Representa planes de entrenamiento asociados con los usuarios.
- **Notification**: Almacena notificaciones para ser enviadas a los usuarios.

## Autenticación y Autorización
- **Archivo**: `authentication.py`
  - Maneja la autenticación de usuarios, generación de tokens JWT y protección de rutas basada en roles de usuario.

## Recursos API
- **Archivo**: `resources.py`
  - Define recursos RESTful para gestionar usuarios, sesiones de entrenamiento, registros médicos, instructores, ejercicios y planes de entrenamiento.

## Enrutamiento
- **Archivo**: `routes.py`
  - Establece rutas de la aplicación para registro de usuarios, inicio de sesión, acceso al panel de control y otras funcionalidades.

## Tareas Asíncronas con Celery
- **Archivo**: `tasks.py`
  - Define tareas de Celery para operaciones asíncronas como enviar alertas de correo electrónico y notificaciones.

## Configuración de Logging
- **Archivo**: `logging_config.py`
  - Configura el registro de eventos para rastrear eventos importantes y facilitar la resolución de problemas.

## Seguridad e Integridad
La implementación del backend asegura la seguridad e integridad de los datos de entrenamiento e información de las sesiones, con características como:
- Mecanismos seguros de autenticación y autorización.
- Control de acceso basado en tokens JWT.
- Almacenamiento de datos encriptado.
- Monitoreo en tiempo real y alertas para incidentes de seguridad.


El backend de SportApp-2 es un componente crucial del experimento, proporcionando una plataforma segura y eficiente para gestionar datos de entrenamiento y asegurar la confidencialidad e integridad de la información de los usuarios.