# Proyecto Licorería

Sistema de gestión full stack para una licorería. Cubre el ciclo completo de
operación: inventario, compras, ventas, reportes y control de acceso por roles.

**Demo →** [proyecto-licoreria.vercel.app](https://proyecto-licoreria.vercel.app)

---

## Problema de negocio

Una licorería necesita registrar entradas y salidas de producto, controlar stock,
gestionar clientes y proveedores, y dar acceso diferenciado a administradores,
vendedores y personal de bodega — sin depender de hojas de cálculo.

---

## Arquitectura

```
┌─────────────────────┐        REST (JSON)       ┌──────────────────────┐
│   React + Vite      │  ──────────────────────▶  │  Node.js + Express   │
│   Tailwind CSS      │  ◀──────────────────────  │  puerto 3000         │
│   puerto 5173       │                           └──────────┬───────────┘
└─────────────────────┘                                      │
                                                   ┌─────────▼───────────┐
                                                   │      MariaDB         │
                                                   └─────────────────────┘
```

El frontend es una SPA que consume la API REST vía `fetch` usando la variable
`VITE_API_URL`. El backend expone rutas por módulo (`/productos`, `/ventas`, etc.)
y conecta a MariaDB vía `mysql2`.

---

## Stack

| Capa | Tecnología |
|------|-----------|
| Frontend | React 18 · Vite · Tailwind CSS · Recharts |
| Backend | Node.js · Express |
| Base de datos | MariaDB |
| Auth | Login básico: validación email/password en BD · Sin hash ni token (ver Roadmap) |
| Deploy frontend | Vercel — `VITE_API_URL` configurada en el dashboard de Vercel |
| Deploy backend | Solo local (`localhost:3000`) |

---

## Módulos

| Módulo | Descripción |
|--------|-------------|
| Productos | CRUD completo con control de stock |
| Clientes | CRUD completo |
| Proveedores | CRUD completo |
| Empleados | CRUD completo |
| Ventas | Crear con carrito, editar estado, ver detalle |
| Compras | Crear con carrito, editar estado, ver detalle |
| Dashboard | Tarjetas de resumen y alertas de stock bajo |
| Reportes | 4 gráficas analíticas con Recharts |
| Login | Autenticación con roles: admin, vendedor, bodega |

---

## Autenticación (estado actual)

El login valida email y contraseña contra la tabla `usuarios` vía consulta SQL
directa. No hay token ni sesión persistente — el objeto de usuario vive en React
state y se pierde al recargar la página. Las rutas del backend no tienen
middleware de protección. Ver Roadmap para las mejoras planeadas.

---

## Variables de entorno

Crea `backend/.env` con tus credenciales:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
DB_NAME=licoreria
PORT=3000
```

El frontend necesita `frontend/.env.local` (o variable en Vercel):

```env
VITE_API_URL=http://localhost:3000
```

---

## Instalación y ejecución local

### Requisitos
- Node.js 18+
- MariaDB corriendo localmente

### 1. Base de datos

```bash
mysql -u root -p < bd/licoreria_COMPLETO.sql
```

### 2. Backend

```bash
cd backend
npm install
# Crear .env con las credenciales (ver sección Variables de entorno)
node index.js   # corre en http://localhost:3000
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev     # corre en http://localhost:5173
```

---

## Usuarios de prueba

| Rol | Email | Contraseña |
|-----|-------|-----------|
| Admin | admin@licoreria.com | 1234 |
| Vendedor | vendedor@licoreria.com | 1234 |
| Bodega | bodega@licoreria.com | 1234 |

---

## Estado actual

- Frontend deployado en Vercel.
- Backend corre en entorno local (ver sección de instalación).

## Roadmap

- [ ] Hashear contraseñas con bcrypt
- [ ] Agregar JWT y middleware de protección en rutas del backend
- [ ] Persistir sesión (localStorage o refresh token)
- [ ] Validación de inputs en el frontend (Zod / React Hook Form)
- [ ] Tests de integración en rutas de ventas y compras
- [ ] Deploy del backend en servicio cloud

---

## Autor

**Juan Fernando Martinez Aguirre**  
Tecnología en Desarrollo de Software · Medellín, Colombia  
[github.com/martinezaguirrejuan](https://github.com/martinezaguirrejuan)
