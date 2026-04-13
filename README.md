# Proyecto Curso Mobile Multiplataforma

## Modulo 3 - Implementacion

Objetivo del modulo:
- Almacenar configuraciones localmente.
- Almacenar datos en base de datos.
- Mantener el estado de la aplicacion usando Redux.

### Backend Express + Base de datos
- API en `backend/server.js`.
- Base de datos SQLite en memoria (creacion y seed automatico desde `backend/db.js`).
- Endpoints:
  - `GET /health`
  - `GET /api/courses?search=<texto>&level=<nivel>`
  - `GET /api/courses/:id`

Ejecutar backend:
```bash
npm run start:api
```

### App NativeScript Angular
Checklist de entrega:
- [x] Busqueda con formulario (caja de texto + boton) y filtrado real por querystring en backend.
- [x] Configuracion persistente de URL de API/ngrok desde Settings usando AppSettings.
- [x] Service Angular (`CourseApiService`) para todas las solicitudes HTTP.
- [x] Settings con lectura/escritura persistente de nombre de usuario.
- [x] Pantalla para editar nombre de usuario (persistente con AppSettings).
- [x] Icono para guardar como favorito en listado de busqueda.
- [x] Seccion Favoritos con listado de cursos marcados.
- [x] Boton "Leer ahora" en favoritos que despacha action Redux.
- [x] Pantalla principal con listado reactivo de "Leer ahora" usando `store.select(...)`.

### Nota de configuracion
En la app, abre **Settings** y configura la URL del backend (local o ngrok) antes de buscar.
