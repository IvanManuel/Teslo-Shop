<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=fff&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Material-UI](https://img.shields.io/badge/Material--UI-0081CB?style=for-the-badge&logo=material-ui&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)

</div>

# Teslo-Shop - Ecommerce

<div align="center">

[![Next.js](https://img.shields.io/badge/next.js-13.2.3-blue)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/typescript-4.9.5-blue)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/mongodb-latest-green)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Ecommerce construida con Next.js, TypeScript y MongoDB**

[Demo](#) • [Características](#características) • [Instalación](#instalación) • [Tecnologías](#tecnologías)

</div>

## Descripción

Teslo-Shop, e-commerce que ofrece una experiencia de compra completa con gestión de usuarios, carrito de compras, procesamiento de pagos con PayPal, panel de administración y más.

### Características Principales

- **Carrito de Compras** - Sistema completo de gestión de productos
- **Autenticación** - Registro y login de usuarios con NextAuth
- **Pagos** - Integración con PayPal para procesamiento seguro
- **Responsive Design** - Optimizado para todos los dispositivos
- **Panel Admin** - Gestión completa de productos, órdenes y usuarios
- **Búsqueda** - Sistema de búsqueda y filtrado de productos
- **Dashboard** - Estadísticas y métricas de ventas
- **Categorías** - Organización por tipo de producto (camisas, pantalones, sudaderas, gorras)
- **Gestión de Inventario** - Control de stock y tallas disponibles
- **Órdenes** - Seguimiento completo de pedidos

## Instalación y Configuración

### Prerrequisitos

- Node.js 16.x o superior
- Docker y Docker Compose
- Git

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/teslo-shop.git
cd teslo-shop
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Configurar la base de datos

Levantar MongoDB con Docker:

```bash
docker-compose up -d
```

> El flag `-d` ejecuta los contenedores en modo **detached** (segundo plano)

**MongoDB URL Local:**
```
mongodb://localhost:27017/teslodb
```

### 4. Configurar variables de entorno

Renombrar el archivo `.env.template` a `.env` y configurar las variables necesarias:

```bash
cp .env.template .env
```

### 5. Poblar la base de datos

Ejecutar el seed para llenar la base de datos con datos de prueba:

```bash
# Iniciar el servidor de desarrollo
npm run dev

# En otra terminal o navegador, llamar a:
curl http://localhost:3000/api/seed
# O visitar: http://localhost:3000/api/seed
```

### 6. Ejecutar el proyecto

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

## Tecnologías Utilizadas

### Frontend
- **Next.js 13** - Framework de React con SSR/SSG
- **TypeScript** - Tipado estático para JavaScript
- **Material-UI (MUI)** - Componentes de interfaz de usuario
- **React Hook Form** - Manejo eficiente de formularios
- **SWR** - Fetching de datos con cache y revalidación
- **Axios** - Cliente HTTP para API calls

### Backend
- **Next.js API Routes** - Backend serverless
- **MongoDB** - Base de datos NoSQL
- **Mongoose** - ODM para MongoDB
- **NextAuth.js** - Autenticación completa
- **JWT** - Tokens de autenticación
- **bcryptjs** - Encriptación de contraseñas

### Integración de Pagos
- **PayPal SDK** - Procesamiento de pagos seguro

### Infraestructura
- **Docker** - Containerización de la base de datos
- **Cloudinary** - Gestión y optimización de imágenes

### Herramientas de Desarrollo
- **ESLint** - Linting de código
- **TypeScript** - Tipado estático
