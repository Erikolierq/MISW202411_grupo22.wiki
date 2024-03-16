## Visión General
SportApp-3 es la parte frontend del proyecto SportApp, desarrollado con Angular. Esta documentación cubre los componentes clave y la estructura del proyecto.

## Estructura del Proyecto
- **Directorio Raíz**: `SportApp-3/sportapp-frontend`
- **Directorio de Aplicación**: `src`
  - Contiene los componentes, servicios y modelos de la aplicación.

## Componentes Principales
- **UsuarioLoginComponent**: Maneja el inicio de sesión de los usuarios.
- **UsuarioRegistroComponent**: Permite el registro de nuevos usuarios.
- **InicioComponent**: Componente de la página de inicio, muestra información relevante para el usuario de sus ejercicios y entrenamientos.
- **DetallesEjercicioComponent**: Gestionado para mostrar los detalles de un ejercicio específico (En desarrollo).
- **DetallesPlanEntrenamientoComponent**: Gestionado para mostrar los detalles de un plan de entrenamiento específico (En desarrollo).
- (Otros componentes relacionados con instructores, registros médicos y notificaciones (En desarrollo para la gestión de entrenamientos)).

## Servicios
- **UsuarioService**: Servicio para operaciones relacionadas con usuarios, como login y registro.
- **InicioService**: Servicio para obtener datos para la página de inicio.
- **EjercicioService**: Servicio para obtener detalles de ejercicios.
- (Otros servicios para manejar la lógica de negocio de instructores, planes de entrenamiento, registros médicos y notificaciones (En desarrollo)).

## Modelos
- **Usuario**: Modelo para representar a un usuario.
- **Ejercicio**: Modelo para representar un ejercicio.
- **TrainingPlan**: Modelo para representar un plan de entrenamiento.
- (Otros modelos para representar instructores, registros médicos y notificaciones).

## Navegación y Rutas
- La navegación entre componentes se maneja con el `Router` de Angular.
- Las rutas se definen en el módulo de rutas principal (`app-routing.module.ts`).

## Autenticación y Autorización
- Se utiliza el servicio `JwtHelperService` de `@auth0/angular-jwt` para manejar la autenticación basada en tokens JWT.
- Los roles de usuario se verifican para acceder a ciertas áreas de la aplicación.


## Nota Aclaratoria
Es importante destacar que el frontend de SportApp-3 se encuentra actualmente en desarrollo. La implementación actual es básica y sirve como punto de partida para futuras mejoras y expansiones. Se espera que con el tiempo, se agreguen más características y se optimice la interfaz de usuario para una mejor experiencia del usuario.