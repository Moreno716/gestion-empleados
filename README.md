# Gestion de Empleados (Full Stack)

Sistema de gestion de empleados compuesto por:

- `gestion-empleados-backend`: API REST con Spring Boot + MySQL
- `gestion-empleados-frontend`: cliente web con Angular

Este repositorio organiza un flujo CRUD completo para empleados: alta, consulta, actualizacion, detalle y eliminacion.

## Vision general

El frontend consume los endpoints del backend para operar sobre la tabla `empleados` en MySQL.

Flujo principal:

1. Usuario interactua con la interfaz Angular.
2. Angular envia peticiones HTTP a la API REST.
3. Spring Boot aplica logica de negocio y persiste con JPA.
4. MySQL guarda/recupera informacion.
5. El backend responde JSON y Angular actualiza la vista.

## Arquitectura

```text
Angular (4200)  <----HTTP JSON---->  Spring Boot (8080)  <----JPA---->  MySQL
```

## Modulos del proyecto

### Backend (`gestion-empleados-backend`)

- API REST versionada en `/api/v1`
- Entidad principal: `Empleado`
- Persistencia con `JpaRepository`
- Manejo de no encontrados con `404`
- CORS habilitado para `http://localhost:4200`

Documentacion detallada:

- Ver `gestion-empleados-backend/README.md`

### Frontend (`gestion-empleados-frontend`)

- Aplicacion Angular con componentes standalone
- Rutas para listado, registro, actualizacion y detalle
- Servicio HTTP para consumir la API de empleados
- Confirmaciones y alertas con SweetAlert2

Documentacion detallada:

- Ver `gestion-empleados-frontend/README.md`

## Requisitos generales

- Java 17
- Maven 3.9+
- Node.js 18+
- npm 9+
- MySQL 8+

## Puesta en marcha rapida

## 1) Base de datos

Crear base:

```sql
CREATE DATABASE control_empleados;
```

Configurar credenciales en:

- `gestion-empleados-backend/src/main/resources/application.properties`

## 2) Iniciar backend

```bash
cd gestion-empleados-backend
mvn spring-boot:run
```

Disponible en:

- `http://localhost:8080`

## 3) Iniciar frontend

En otra terminal:

```bash
cd gestion-empleados-frontend
npm install
npm start
```

Disponible en:

- `http://localhost:4200`

## API principal

Base URL:

- `http://localhost:8080/api/v1/empleados`

Endpoints:

- `GET /api/v1/empleados`
- `POST /api/v1/empleados`
- `GET /api/v1/empleados/{id}`
- `PUT /api/v1/empleados/{id}`
- `DELETE /api/v1/empleados/{id}`

## Casos de uso soportados

- Registrar empleados nuevos
- Listar empleados existentes
- Ver detalle individual
- Actualizar datos de un empleado
- Eliminar empleados con confirmacion

## Estructura de carpetas

```text
gestion-empleados/
|- gestion-empleados-backend/
|  |- src/main/java/com/lta/gestionempleados/
|  |- src/main/resources/application.properties
|  |- pom.xml
|- gestion-empleados-frontend/
|  |- src/app/
|  |- package.json
|  |- angular.json
```

## Recomendaciones para evolucion futura

- Externalizar configuraciones por entorno (dev/test/prod).
- Agregar autenticacion/autorizacion si se expone en red.
- Incorporar validaciones mas robustas en backend y frontend.
- Aumentar cobertura de pruebas unitarias e integracion.
- Considerar Docker para estandarizar el despliegue local.

## Notas

- El proyecto esta orientado a aprendizaje y base para extender funcionalidades de RRHH.
- Si cambian puertos/hosts, actualizar CORS en backend y URL base en frontend.
