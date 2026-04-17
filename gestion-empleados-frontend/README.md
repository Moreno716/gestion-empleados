# Gestion de Empleados Frontend

Aplicacion web desarrollada con Angular 17 para gestionar empleados (crear, listar, editar, ver detalle y eliminar). Este frontend consume una API REST del backend Spring Boot.

## Objetivo

Proveer una interfaz simple para operar el modulo de empleados desde navegador, con navegacion por rutas y comunicacion HTTP hacia el backend.

## Stack tecnologico

- Angular 17 (standalone components)
- TypeScript
- Angular Router
- Angular HttpClient
- SweetAlert2 para mensajes y confirmaciones

## Requisitos

- Node.js 18+ recomendado
- npm 9+ recomendado
- Backend ejecutandose en `http://localhost:8080`

## Instalacion y ejecucion

1. Instalar dependencias:

```bash
npm install
```

2. Ejecutar en desarrollo:

```bash
npm start
```

3. Abrir en navegador:

- `http://localhost:4200`

## Scripts disponibles

- `npm start`: levanta el servidor de desarrollo (`ng serve`)
- `npm run build`: compila para produccion
- `npm run watch`: compila en modo desarrollo con watch
- `npm test`: ejecuta pruebas unitarias con Karma/Jasmine

## Estructura principal

```text
src/app/
|- empleado.ts                         # modelo de datos del empleado
|- empleado.service.ts                 # cliente HTTP de la API REST
|- app.routes.ts                       # definicion de rutas
|- lista-empleados/                    # listado y eliminacion
|- registrar-empleado/                 # alta de empleado
|- actualizar-empleado/                # edicion de empleado
|- empleado-detalles/                  # vista detalle
```

## Rutas de la aplicacion

- `/empleados`: lista principal de empleados
- `/registrar-empleado`: formulario de alta
- `/actualizar-empleado/:id`: formulario de edicion
- `/empleado-detalles/:id`: detalle de un empleado
- `/`: redirige a `/empleados`

## Integracion con backend

El servicio `EmpleadoService` usa como base:

- `http://localhost:8080/api/v1/empleados`

Operaciones consumidas:

- `GET /api/v1/empleados`
- `POST /api/v1/empleados`
- `GET /api/v1/empleados/{id}`
- `PUT /api/v1/empleados/{id}`
- `DELETE /api/v1/empleados/{id}`

## Consideraciones de mantenimiento

- Si cambia el host/puerto del backend, actualizar `baseURL` en `src/app/empleado.service.ts`.
- Se recomienda mover URLs y configuraciones por entorno a `environment.ts` y `environment.prod.ts`.
- Actualmente hay manejo basico de errores en componentes; se puede centralizar con interceptores HTTP para mejorar trazabilidad.

## Build para produccion

```bash
npm run build
```

El artefacto se genera en:

- `dist/gestion-empleados-frontend`

## Autor

Proyecto de practica para gestion de empleados con Angular + Spring Boot.
