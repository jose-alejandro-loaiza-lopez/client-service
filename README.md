# Client Service

[**English**](README.md) | [Español](README.es.md)

> Spring Boot microservice for customer management with CRUD, pagination, regions and image upload.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

## Overview

A Spring Boot microservice that manages customers and their regions. It provides a REST API with pagination, validation, image upload and static file serving, backed by PostgreSQL and JPA. The project is a fork used for academic backend practice.

## Features

- Full CRUD for customers.
- Paginated listing with a page size of four records.
- Region catalog for customer assignment.
- Customer image upload and deletion.
- Bean validation with field-level error responses.
- Static serving of uploaded images.
- PostgreSQL persistence and Docker Compose support.

## Tech Stack

- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Docker

## API

Base URL: `/api/v1/cliente-service`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/clientes` | List all customers |
| GET | `/clientes/page/{page}` | Paginated list |
| GET | `/clientes/{id}` | Get a customer by ID |
| POST | `/clientes` | Create a customer |
| PUT | `/clientes/{id}` | Update a customer |
| DELETE | `/clientes/{id}` | Delete a customer |
| POST | `/clientes/upload` | Upload a customer image |
| GET | `/uploads/img/{file}` | Serve an uploaded image |
| GET | `/clientes/regiones` | List regions |

## Getting Started

### Requirements

- Java 21
- Maven
- PostgreSQL or Docker

### Run locally

```bash
./mvnw spring-boot:run
```

### Run with Docker Compose

```bash
docker compose up --build
```

### Tests

```bash
./mvnw test
```

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
