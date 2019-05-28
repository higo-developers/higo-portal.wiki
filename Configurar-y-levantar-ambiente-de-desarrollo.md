## Pre-requisitos:
* [node.js](https://nodejs.org/es/) (versión 8.14.0 o superior)
* [npm](https://www.npmjs.com/) (versión 6.4.1 o superior)
* [Git](https://git-scm.com/)
* [Visual Studio Code](https://code.visualstudio.com/) (o cualquier otro editor de código)

Para verificar la correcta instalación de **node** y **npm**, abrir una terminal y correr la siguiente linea de comandos: `node -v && npm -v`.

### Clonar proyecto de GitHub
Abrir una terminal y posicionarse en el directorio en el cual clonaremos el proyecto.

Correr el comando: `git clone https://github.com/higo-developers/higo-portal.git`.

Una vez clonado el proyecto, se deberá contar con una estructura como la siguiente:

```
.
├── package.json
├── package-lock.json
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
├── README.md
└── src
    ├── components
    │   ├── App.css
    │   ├── App.js
    │   └── App.test.js
    ├── custom.css
    ├── index.css
    ├── index.js
    └── serviceWorker.js
```
De ser así, significa que todo se ha descargado correctamente.

### Levantar proyecto

Iniciar **Visual Studio Code** desde el directorio descargado anteriormente.

Abrir una terminal o desplegar la terminal integrada del editor (`CTRL + SHIFT + P` > `Toggle Integrated Terminal`).

Ejecutar el comando `npm install`, el cual creará la carpeta **node_modules** y allí se descargarán todas las dependencias necesarias declaradas en el archivo **package.json**.

Una vez descargadas las dependencias, ejecutar el comando `npm run start`.

Se abrirá un navegador web con dirección **http://localhost:3000/**.