# Manual de Instalación y Configuración

Este manual proporciona instrucciones detalladas para la instalación y configuración del ambiente de desarrollo para el proyecto. Siga cuidadosamente cada paso para asegurar una configuración correcta.

## Paso 1: Alistamiento del ambiente de desarrollo

Para preparar su ambiente de desarrollo, siga el [tutorial de alistamiento](https://misovirtual.virtual.uniandes.edu.co/codelabs/tutorial-alistamiento/index.html#2) proporcionado por la Universidad de los Andes.

## Paso 2: Configurar backend

### Descargar Python

1. Abra el siguiente enlace: [https://www.python.org/downloads/release/python-396/](https://www.python.org/downloads/release/python-396/).
2. Haga clic en el instalador de acuerdo con su sistema operativo.
3. Si le aparece un mensaje de confirmación, haga clic en *Descargar* para continuar y espere mientras se descarga el instalador.

### Instalar Python

1. Abra el instalador.
2. Seleccione la opción *Add Python 3.9 to PATH* y haga clic en la opción *Install Now*. Espere mientras termina de instalarse.
3. Finalice haciendo clic en el botón *Close*.

### Configurar Python en Visual Studio Code

1. Haga clic en la opción *Extensions* ubicada en el menú izquierdo.
2. Escriba la palabra *python* en la barra de búsqueda y haga clic en el botón *Install* de la primera opción en el listado. Espere un momento mientras termina de instalarse.
3. Oprima las teclas `Ctrl+Shift+P` para abrir la paleta de comandos y escriba la palabra *python*.
4. Seleccione la opción *Python: Create Terminal* para activar la extensión.
5. Verifique la versión de pip ejecutando el siguiente comando en la terminal de Visual Studio Code. `pip` es el sistema de administración de librerías de python por defecto.
   ```bash
   py -m pip --version 
6. (Opcional) Actualice la versión de pip ejecutando el siguiente comando.
   ```bash
   py -m pip install --upgrade pip

   
### Configurar entornos virtuales

Antes de realizar este paso, es necesario clonar el backend del proyecto base disponible en el [repositorio](https://github.com/Erikolierq/MISW202411_grupo22.git) y abrirlo en Visual Studio Code.

#### Instale el entorno virtual.
* `py -m pip install --user virtualenv`

#### Cree el entorno virtual.
* `py -m venv venv`

#### Active el entorno virtual.
* `.\venv\Scripts\activate`

Si le aparece un error, abra PowerShell como usuario administrador y ejecute el siguiente comando. Confirme con la tecla O:
`Set-ExecutionPolicy Unrestricted`

### Instalar librerías
Las librerías necesarias para ejecutar el proyecto base se encuentran en el archivo requirements.txt ubicado en la raíz del proyecto.

Ejecute el siguiente comando en la terminal para instalarlas.

* `py -m pip install -r requirements.txt`

### Ejecutar la aplicación

Antes de ejecutar la aplicación, asegúrate de activar el ambiente virtual en el directorio de la carpeta o directorio **SportApp-2** con los comandos previamente explicados. Para activarlo, utiliza el comando .\\venv\\Scripts\\activate en este directorio. Una vez activado, ejecuta el siguiente comando para correr el backend de la aplicación.

* `flask run`



## Paso 3: Configurar frontend

### Descargar Node.js

Para descargar Node.js, realice los siguientes pasos:

1. Abra el siguiente enlace: [https://nodejs.org/download/release/v16.14.2/](https://nodejs.org/download/release/v16.14.2/).
2. Haga clic en el instalador de acuerdo con su sistema operativo y características del computador.
3. Si le aparece un mensaje de confirmación, haga clic en *Descargar* para continuar y espere mientras se descarga el instalador.

### Instalar Node.js

Para instalar Node.js, realice los siguientes pasos:

1. Abra el instalador y haga clic en *Next*.
2. Acepte los términos de la licencia y haga clic en *Next*.
3. Seleccione el directorio de instalación y haga clic en *Next*.
4. Seleccione las opciones de configuración personalizada y/o haga clic en *Next*.
5. (Opcional) Seleccione si desea instalar automáticamente las herramientas para módulos nativos y/o haga clic en *Next*.
6. Por último, haga clic en *Install*. Espere mientras termina.

Verifique la instalación de Node.js ejecutando en la terminal el comando `node -v`. Si no reconoce el comando, reinicie el equipo y vuelva a intentarlo.

### Instalar Angular CLI

Antes de realizar este paso del tutorial, es necesario clonar el frontend del proyecto base disponible en el [repositorio](https://github.com/Erikolierq/MISW202411_grupo22.git) y abrirlo en Visual Studio Code.

Para instalar Angular CLI, realice los siguientes pasos:

Ejecute el siguiente comando desde la terminal para instalar las dependencias del proyecto.
* `npm install --force`

Ejecute el siguiente comando para instalar Angular CLI.

* `npm install -g @angular/cli@15.0.3`

Ejecutar la aplicación

Navega al directorio **SportApp-3** y luego navega a **sportapp-frontend**. Asegúrate de estar en el directorio de **sportapp-frontend** antes de ejecutar el frontend de la aplicación. Una vez en el directorio correcto, ejecuta el siguiente comando para iniciar el frontend:

* `ng serve`