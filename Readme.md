# 📚 Descripción

Este proyecto consiste en el desarrollo de una **API REST profesional** utilizando **Node.js** y **Express**, implementando mecanismos modernos de seguridad como:

- 🔐 Autenticación mediante JSON Web Token (JWT).
- 🔑 Encriptación de contraseñas con bcrypt.
- 👥 Manejo de roles y permisos.
- 🛡️ Middleware para protección de rutas.
- 📖 Documentación interactiva con Swagger y colección Postman.
- ☁️ Publicación del código fuente en GitHub.

La API administra un listado de estudiantes almacenados en un **Array de JavaScript (sin base de datos)**, permitiendo realizar operaciones CRUD.

# 🛠 Tecnologías utilizadas

- Node.js
- Express
- JWT (jsonwebtoken)
- bcrypt
- dotenv
- Swagger UI Express
- Swagger JSDoc
- Postman
- Git
- GitHub

---

# 📁 Estructura del proyecto

```
api-alumnos/
│
├── controllers/
│     alumnos.controller.js
│     auth.controller.js
│
├── middleware/
│     auth.middleware.js
│     role.middleware.js
│
├── routes/
│     alumnos.routes.js
│     auth.routes.js
│
│
├── app.js
├── server.js
├── package.json
├── .env
├── .gitignore
└── README.md