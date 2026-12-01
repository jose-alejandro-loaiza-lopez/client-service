# Client Service

[**English**](README.md) | **Español**

> Microservicio Spring Boot para gestionar clientes con CRUD, paginación, regiones y carga de imágenes.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

## Descripción

Microservicio Spring Boot para administrar clientes y sus regiones. Expone una API REST con paginación, validación, carga de imágenes y servido de archivos estáticos, usando PostgreSQL y JPA. El repositorio es un fork utilizado para práctica académica de backend.

## Características

- CRUD completo de clientes.
- Listado paginado con cuatro registros por página.
- Catálogo de regiones para asignar a cada cliente.
- Carga y eliminación de la imagen del cliente.
- Validación con respuestas de error por campo.
- Servido estático de las imágenes cargadas.
- Persistencia en PostgreSQL y soporte con Docker Compose.

## Stack

- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Docker

## API

Base URL: `/api/v1/cliente-service`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/clientes` | Listar todos los clientes |
| GET | `/clientes/page/{page}` | Listado paginado |
| GET | `/clientes/{id}` | Obtener un cliente por ID |
| POST | `/clientes` | Crear un cliente |
| PUT | `/clientes/{id}` | Actualizar un cliente |
| DELETE | `/clientes/{id}` | Eliminar un cliente |
| POST | `/clientes/upload` | Subir la imagen de un cliente |
| GET | `/uploads/img/{file}` | Servir una imagen cargada |
| GET | `/clientes/regiones` | Listar regiones |

## Ejecución

### Requisitos

- Java 21
- Maven
- PostgreSQL o Docker

### Ejecutar localmente

```bash
./mvnw spring-boot:run
```

### Ejecutar con Docker Compose

```bash
docker compose up --build
```

### Pruebas

```bash
./mvnw test
```

## Autor

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- Universidad: Universidad Central del Valle del Cauca (UCEVA)

## Licencia

Este proyecto se comparte con fines académicos y de portafolio. No incluye un archivo de licencia por el momento.
