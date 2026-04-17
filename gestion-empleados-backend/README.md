# Gestion de Empleados Backend

API REST desarrollada con Spring Boot para administrar empleados. Expone operaciones CRUD y persiste datos en MySQL mediante Spring Data JPA.

## Objetivo

Centralizar la logica de negocio y persistencia de empleados, ofreciendo endpoints HTTP consumidos por el frontend Angular.

## Stack tecnologico

- Java 17
- Spring Boot 3.3.2
- Spring Web
- Spring Data JPA
- MySQL
- Maven

## Requisitos

- JDK 17
- Maven 3.9+ (o usar `mvnw`)
- MySQL en ejecucion

## Configuracion de base de datos

La aplicacion usa estas propiedades en `src/main/resources/application.properties`:

- `spring.datasource.url=jdbc:mysql://localhost/control_empleados`
- `spring.datasource.username=root`
- `spring.datasource.password=root`
- `spring.jpa.hibernate.ddl-auto=update`

Antes de iniciar, asegure que exista la base:

```sql
CREATE DATABASE control_empleados;
```

> Si usas otras credenciales/puerto/host, ajusta `application.properties`.

## Instalacion y ejecucion

Desde la carpeta `gestion-empleados-backend`:

```bash
mvn spring-boot:run
```

Alternativa:

```bash
mvn clean package
java -jar target/gestion-empleados-backend-0.0.1-SNAPSHOT.jar
```

API disponible en:

- `http://localhost:8080`

## Endpoints REST

Base URL:

- `/api/v1/empleados`

Operaciones:

- `GET /api/v1/empleados`: lista todos los empleados
- `POST /api/v1/empleados`: registra un nuevo empleado
- `GET /api/v1/empleados/{id}`: obtiene un empleado por ID
- `PUT /api/v1/empleados/{id}`: actualiza nombre, apellido y email
- `DELETE /api/v1/empleados/{id}`: elimina un empleado

## Modelo de datos

Entidad `Empleado`:

- `id` (Long, autoincremental)
- `nombre` (varchar 60, obligatorio)
- `apellido` (varchar 60, obligatorio)
- `email` (varchar 60, obligatorio, unico)

Tabla:

- `empleados`

## Estructura principal

```text
src/main/java/com/lta/gestionempleados/
|- controller/EmpleadoController.java
|- model/Empleado.java
|- repository/EmpleadoRepository.java
|- exception/ResourceNotFoundException.java
|- GestionEmpleadosBackendApplication.java
```

## CORS

El controlador permite origen:

- `http://localhost:4200`

Si el frontend cambia de puerto o dominio, actualizar `@CrossOrigin` en `EmpleadoController`.

## Manejo de errores

- Para IDs inexistentes, se lanza `ResourceNotFoundException` con estado HTTP `404 Not Found`.

## Pruebas

Ejecutar pruebas:

```bash
mvn test
```

Actualmente el proyecto tiene dependencia de testing, pero conviene ampliar cobertura con pruebas de controlador y repositorio.
