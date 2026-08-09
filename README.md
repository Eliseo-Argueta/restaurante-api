# 🍽️ Restaurante API

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white">
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white">
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black">
  <img src="https://img.shields.io/badge/REST%20API-FF6C37?style=for-the-badge">
</p>

<p align="center">
  <strong>API REST para la gestión de un restaurante.</strong><br>
  <sub>Autenticación · Roles · Mesas · Reservaciones</sub>
</p>

---

## 🛠️ Tecnologías

<p align="center">

`Node.js` · `Express.js` · `JavaScript` · `REST API` · `Swagger` · `CORS` · `dotenv`

</p>

---

## 📂 Estructura del proyecto

```text
🍽️ restaurante-api/
│
├── 📁 src/
│   ├── ⚙️ config/
│   │   ├── db.js
│   │   └── swagger.js
│   │
│   ├── 🎮 controllers/
│   │   ├── auth.controller.js
│   │   ├── mesas.controller.js
│   │   └── reservaciones.controller.js
│   │
│   ├── 🛡️ middlewares/
│   │   ├── auth.middleware.js
│   │   └── role.middleware.js
│   │
│   └── 🛣️ routes/
│       ├── auth.routes.js
│       ├── mesas.routes.js
│       └── reservaciones.routes.js
│
└── 🚀 app.js
```

---

## 🔗 Endpoints

|     🧩 Módulo    | 🔗 Endpoint          |
| :--------------: | :------------------- |
|      🏠 API      | `GET /`              |
| 🔐 Autenticación | `/api/auth`          |
|     🪑 Mesas     | `/api/mesas`         |
| 📅 Reservaciones | `/api/reservaciones` |
| 📚 Documentación | `/api-docs`          |

---

## 📚 Documentación

La API cuenta con **Swagger UI** para consultar y probar la documentación de los servicios disponibles.

<p align="center">

<a href="http://localhost:3000/api-docs">
<img src="https://img.shields.io/badge/🚀%20Abrir%20Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger">
</a>

</p>

**Local:** `http://localhost:3000/api-docs`

---

## 👨‍💻 Autor

<p align="center">

### Mtro. Eliseo de Jesús Argueta Hernández



