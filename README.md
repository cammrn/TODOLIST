## Documentación de Deploy: Railway, Render y Netlify
1. Deploy de Base de Datos en Railway (PostgreSQL)
1. Crear la base de datos

Entrar a https://railway.app

Crear una cuenta o iniciar sesión

Seleccionar "New Project"

Elegir "PostgreSQL"

2. Obtener la URL de conexión

Entrar al servicio PostgreSQL creado

Ir a "Connect"

Copiar la variable "DATABASE_URL" con el siguiente formato:

postgresql://USER:PASSWORD@HOST:PORT/DATABASE


Esa será la variable que se usará en el backend.

3. Crear tablas (opcional)

Si se necesitan tablas iniciales:

Entrar al servicio PostgreSQL

Ir a "Query"

Ejecutar el SQL necesario:

Ejemplo:

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT,
  email TEXT UNIQUE,
  created_at TIMESTAMP DEFAULT now()
);

2. Deploy del Backend en Render
1. Requisitos del backend

El proyecto debe:

Usar la variable de entorno DATABASE_URL para conectarse a PostgreSQL.

Usar la variable de entorno PORT que Render asigna automáticamente.

Estar subido a un repositorio en GitHub.

Ejemplo en Node.js:

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log("Servidor funcionando"));


Ejemplo de conexión:

const { Pool } = require("pg");
const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: { rejectUnauthorized: false }
});

2. Subir el backend a GitHub

Dentro del proyecto:

git init
git add .
git commit -m "deploy backend"
git branch -M main
git remote add origin https://github.com/USUARIO/NOMBRE_REPO.git
git push -u origin main

3. Crear proyecto en Render

Entrar a https://render.com

Seleccionar "New Web Service"

Conectar el repositorio de GitHub del backend

Configurar los siguientes campos:

Branch: main

Build Command: depende del proyecto (ej. npm install, pip install -r requirements.txt)

Start Command: depende del proyecto (ej. npm start, gunicorn app:app)

4. Configurar variables de entorno

En Render → Environment → Add Environment Variable:

DATABASE_URL = <URL de Railway>


Agregar también cualquier otra variable usada por el backend.

5. Realizar el deploy

Presionar "Deploy Web Service" y esperar que Render compile y lance el servidor.

6. Obtener la URL pública del backend

Render mostrará una URL como:

https://nombre-backend.onrender.com


Esta será usada por el frontend.

3. Deploy del Frontend en Netlify
1. Preparar el frontend para producción

Asegurarse de que la URL del backend se use mediante variables de entorno.

Ejemplo en Vite:

const API_URL = import.meta.env.VITE_API_URL;


Comando de build:

npm run build


Esto genera una carpeta llamada "dist".

2. Subir el frontend a GitHub

Desde el proyecto:

git init
git add .
git commit -m "deploy frontend"
git branch -M main
git remote add origin https://github.com/USUARIO/FRONTEND_REPO.git
git push -u origin main

3. Crear sitio en Netlify

Entrar a https://app.netlify.com

Seleccionar "Add new site"

Seleccionar "Import from Git"

Elegir el repositorio del frontend

Configurar:

Build command: npm run build

Publish directory: dist

4. Variables de entorno del frontend

En Netlify → Site Settings → Environment variables:

Agregar:

VITE_API_URL = https://nombre-backend.onrender.com

5. Deploy final

Netlify realizará el build y publicará tu sitio en una URL como:

https://nombre-frontend.netlify.app

4. Resumen Final

Se crea la base de datos en Railway y se obtiene la DATABASE_URL.

Se configura el backend para usar DATABASE_URL y PORT.

Se sube el backend a Render y se configura con la DATABASE_URL.

Render genera la URL pública del backend.

Se sube el frontend a Netlify y se agrega la variable VITE_API_URL apuntando al backend de Render.

Netlify genera el sitio público final.
