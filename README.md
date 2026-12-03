<div align="center">

# 📚 BDMangas

**Catálogo web de mangas con listado y ficha de detalle.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-B4CA65?style=flat-square&logo=ejs&logoColor=black)

</div>

Aplicación web de solo lectura para mostrar un catálogo de mangas guardado en **MongoDB**. La página principal lista los títulos y cada nombre abre una ficha con autor, género, precio y disponibilidad.

## ✨ Características

- Listado de mangas en una tabla responsive con Bootstrap 4.
- Enlace al detalle de cada manga por su nombre.
- Ficha con autor, género, precio y disponibilidad.
- Color verde para mangas disponibles y rojo para no disponibles.
- Efectos de hover en las filas.
- Redirección automática de `/` a `/mangas`.

## 🧱 Stack

- **Node.js** + **Express 4**
- **MongoDB** + **Mongoose**
- **EJS** + **Bootstrap 4**
- **Google Fonts** (Roboto)

## 🔐 Rutas

| Método | Ruta | Descripción |
| :-- | :-- | :-- |
| `GET` | `/` | Redirige a `/mangas`. |
| `GET` | `/mangas` | Lista todos los mangas. |
| `GET` | `/mangas/:nombre` | Muestra la ficha del manga o un `404`. |

## 🗄️ Modelo

| Campo | Tipo | Notas |
| :-- | :-- | :-- |
| `_id` | Number | Identificador manual y obligatorio. |
| `NomManga` | String | Nombre del manga. |
| `Autor` | String | Autor. |
| `Genero` | String | Género. |
| `Precio` | Number | Precio. |
| `Disponibilidad` | String | `Disponible` u otro estado. |

## 🚀 Instalación

```bash
git clone https://github.com/elias12vr/BDMangas.git
cd BDMangas
npm install
node index.js
```

Abre `http://localhost:3000`. La app espera MongoDB en `mongodb://localhost:27017/TiendadeMangas`.

## 🌱 Cargar datos de ejemplo

La aplicación no incluye formulario de alta, así que inserta documentos directamente en MongoDB:

```bash
mongosh TiendadeMangas
```

```js
db.mangas.insertMany([
  {
    _id: 1,
    NomManga: "Death Note",
    Autor: "Tsugumi Ohba",
    Genero: "Misterio",
    Precio: 120,
    Disponibilidad: "Disponible"
  },
  {
    _id: 2,
    NomManga: "One Piece",
    Autor: "Eiichiro Oda",
    Genero: "Aventura",
    Precio: 95,
    Disponibilidad: "Agotado"
  }
]);
```

## 📁 Estructura

```text
.
├── config/
│   └── db.js
├── controllers/
│   └── mangaController.js
├── models/
│   └── Manga.js
├── views/
│   ├── mangas.ejs
│   └── detalleManga.ejs
├── index.js
└── package.json
```

## 📝 Notas

- Es un visor: no tiene rutas para crear, editar ni eliminar. Para gestionar el catálogo usa `mongosh`, [APIMANGAS](https://github.com/elias12vr/APIMANGAS) o [ProyectoCRUD](https://github.com/elias12vr/ProyectoCRUD).
- El `_id` es numérico y lo debes proporcionar tú al insertar.
- No hay autenticación.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
