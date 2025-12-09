## Introducción

Este documento explica paso a paso cómo desplegar un proyecto con:

Base de datos en Railway

Servidor backend en Render

Aplicación frontend en Netlify

El objetivo es dejar una guía clara y replicable para cualquier persona que consulte el repositorio.

## Estructura del proyecto

La estructura típica del proyecto sería la siguiente:

/frontend
    package.json
    src/
    dist/ (se genera al hacer npm run build)

/backend
    package.json
    src/
    index.js (o main.js)
    .env (no se sube)

/database
    scripts.sql (opcional)

## Requisitos previos
### 1. Tener Git instalado

Verificar con:

git --version

### 2. Tener Node.js instalado

Verificar:

node -v
npm -v

### 3. Tener cuentas en:

https://railway.app

https://render.com

https://netlify.com

https://github.com

## Deploy de la Base de Datos en Railway
### 1. Crear un nuevo proyecto

Ingresar a Railway: https://railway.app

Clic en New Project

Seleccionar Create a PostgreSQL Database (o MySQL si tu backend lo requiere)

### 2. Obtener las credenciales

Dentro del servicio creado entrar a la pestaña:

→ Connect


Ahí encontrarás:

DATABASE_URL

PGHOST

PGUSER

PGPASSWORD

PGDATABASE

PGPORT

Guarda estos datos, los necesitarás en el backend.

### 3. Ejecutar scripts opcionales

En caso de tener un archivo SQL:

Abrir Railway → PostgreSQL → Data

Clic en Query

Pegar tu script SQL

Ejecutar

## Deploy del Backend en Render
### 1. Subir backend a GitHub

En la raíz del backend:

git init
git add .
git commit -m "Backend listo para deploy"
git branch -M main
git remote add origin https://github.com/usuario/backend.git
git push -u origin main

### 2. Crear el servicio en Render

Ingresar a: https://render.com

Clic en New

Seleccionar Web Service

Elegir tu repositorio del backend

### 3. Configurar el servicio
#### Runtime
Node

#### Build Command
npm install

#### Start Command
npm start


(asegúrate de tener un script "start" en package.json)

### 4. Agregar variables de entorno

Ir a Environment → Add Environment Variable y agregar:

DATABASE_URL=postgresql://...
PORT=10000 (o el que uses)
JWT_SECRET=loquesea


Render automáticamente asignará un puerto, tu backend debe usar:

const PORT = process.env.PORT || 3000;

### 5. Hacer deploy

Render construirá e iniciará el backend.
Te dará una URL pública similar a:

https://tu-backend.onrender.com

## Deploy del Frontend en Netlify
### 1. Subir frontend a GitHub

En la carpeta /frontend:

git init
git add .
git commit -m "Frontend listo para deploy"
git branch -M main
git remote add origin https://github.com/usuario/frontend.git
git push -u origin main

### 2. Deploy en Netlify

Ingresar a https://app.netlify.com

Clic en Add new site

Seleccionar Import from Git

Elegir GitHub

Elegir tu repositorio del frontend

### 3. Configurar el build
#### Build command
npm run build

#### Publish directory
dist

### 4. Variables de entorno del frontend

Ir a Site settings → Environment variables:

Ejemplo:

VITE_API_URL=https://tu-backend.onrender.com

### 5. Deploy final

Netlify compilará y entregará el frontend con una URL como:

https://tusitio.netlify.app

## Variables de entorno
Backend (Render)
DATABASE_URL=postgresql://....
PORT=10000
JWT_SECRET=tu_clave_secreta

Frontend (Netlify)
VITE_API_URL=https://backend.onrender.com

## Comandos útiles
### Backend
npm install
npm run dev
npm start

### Frontend
npm install
npm run dev
npm run build

### Git
git status
git add .
git commit -m "mensaje"
git push

## Solución de errores comunes
### Error: “src refspec main does not match any”

Tu branch se llama master. Cámbialo con:

git branch -M main

### Error: 403 al hacer push

Tienes remoto incorrecto.
Reemplázalo con:

git remote remove origin
git remote add origin https://github.com/usuario/repositorio.git

### Render: “Port not specified”

El backend no está usando el puerto asignado.
En tu código usa:

const PORT = process.env.PORT || 3000;
app.listen(PORT)

### Netlify: “Command npm run build failed”

Faltan dependencias o tu configuración de Vite no encuentra variables.

### Railway: “Connection refused”

Falta agregar tu DATABASE_URL en Render.
