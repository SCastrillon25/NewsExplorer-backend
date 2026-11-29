# NewsExplorer — Backend

## Descripción del proyecto

NewsExplorer es una aplicación web Full Stack que permite buscar noticias de actualidad, registrar usuarios, iniciar sesión y guardar artículos de interés en una colección personal.

Este repositorio contiene el backend de NewsExplorer, desarrollado mediante una API REST que gestiona la autenticación de usuarios, la autorización y la persistencia de información en MongoDB.

## Enlaces del proyecto

- **Nombre de la aplicación:** NewsExplorer.
- **URL de aplicacion NewsExplorer:** https://www.news-explorer.chickenkiller.com/saved-news
- **API del backend:** https://api-news-explorer.chickenkiller.com
- **Repositorio frontend:** https://github.com/SCastrillon25/NewsExplorer-frontend
- **Repositorio backend:** https://github.com/SCastrillon25/NewsExplorer-backend

## Tecnologías utilizadas

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Bcrypt.js
- Celebrate y Joi
- Winston y Express-Winston
- Dotenv
- CORS
- ESLint
- Google Cloud Platform
- Nginx
- PM2
- HTTPS

## Funcionalidades

- Registro de nuevos usuarios.
- Inicio de sesión mediante correo electrónico y contraseña.
- Autenticación y autorización mediante JWT.
- Cifrado de contraseñas mediante bcrypt.
- Almacenamiento y consulta de artículos guardados.
- Eliminación de artículos por parte de su propietario.
- Validación de solicitudes HTTP.
- Manejo centralizado de errores.
- Registro de solicitudes y errores del servidor.
- Persistencia de información mediante MongoDB.

## Endpoints de la API

| Método | Ruta | Descripción | Autenticación |
|---|---|---|---|
| POST | /signup | Registrar un usuario | No |
| POST | /signin | Iniciar sesión | No |
| GET | /articles | Consultar artículos guardados | Sí |
| POST | /articles | Guardar un artículo | Sí |
| DELETE | /articles/:id | Eliminar un artículo | Sí |

## Instalación local

Clonar el repositorio:

    git clone https://github.com/SCastrillon25/NewsExplorer-backend.git

Acceder al directorio del proyecto:

    cd NewsExplorer-backend

Instalar las dependencias:

    npm install

## Variables de entorno

Crear un archivo `.env` en el directorio raíz del proyecto con las siguientes variables:

    PORT=3000
    MONGO_URL=mongodb://localhost:27017/NewsExplorer
    JWT_SECRET=your_secret_key
    NODE_ENV=development

El archivo `.env` no debe incluirse en el repositorio, debido a que contiene información confidencial.

## Ejecución del proyecto

Modo de desarrollo:

    npm run dev

Modo de producción:

    npm start

## Arquitectura y despliegue

El backend se encuentra desplegado en una máquina virtual de Google Cloud Platform con Ubuntu Server.

La infraestructura está compuesta por:

- **Nginx:** servidor web y proxy inverso.
- **HTTPS:** comunicación cifrada entre el frontend y el backend.
- **PM2:** administración y ejecución persistente del proceso Node.js.
- **Express.js:** procesamiento de solicitudes HTTP.
- **MongoDB:** almacenamiento de usuarios y artículos en el servidor.

El frontend se comunica con la API REST mediante solicitudes HTTPS, mientras que el backend establece una conexión local con MongoDB.

## Seguridad

- Autenticación mediante tokens JWT.
- Almacenamiento de contraseñas mediante hashing con bcrypt.
- Protección de rutas privadas.
- Validación de datos de entrada.
- Control de acceso a recursos según el usuario autenticado.
- Configuración de CORS.
- Comunicación mediante HTTPS.
- Protección de credenciales mediante variables de entorno.

## Autor

**Sebastián Castrillón Osorio**

Proyecto final del programa de Desarrollo Web Full Stack de TripleTen.

GitHub: https://github.com/SCastrillon25