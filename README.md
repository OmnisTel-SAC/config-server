# Config Server

Servidor centralizado de configuración para los microservicios OmnisTel.
Proporciona archivos YAML con configuraciones externalizadas a todos los
microservicios del sistema, permitiendo cambios sin reconstruir imágenes.

## Tecnologías

- Java 17
- Spring Boot 3.x
- Spring Cloud Config Server
- Native profile (classpath)
- Eureka Discovery Client
- OpenAPI / Swagger

## Estructura

```
config-server/
├── src/
│   ├── main/
│   │   ├── java/com/omnistel/configserver/
│   │   │   └── ConfigServerApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       └── config/
│   │           ├── application.yml
│   │           ├── api-gateway.yml
│   │           ├── auth-service.yml
│   │           ├── eureka-server.yml
│   │           ├── notification-service.yml
│   │           └── ticket-service.yml
│   └── test/
│       └── java/.../configserver/
│           └── ConfigServerApplicationTests.java
├── Dockerfile
├── pom.xml
└── .gitignore
```

## Patrones de Diseño

| Patrón | Descripción |
|--------|-------------|
| **Centralized Configuration** | Toda la configuración en un solo lugar, evitando duplicación |
| **Externalized Configuration** | Propiedades fuera del código, modificables sin rebuild |
| **Native Profile** | Configuración desde classpath (archivos YAML locales) |

## Infraestructura

| Componente | Uso |
|------------|-----|
| **Config Server (native)** | Almacena y sirve configuraciones desde el classpath |

## Archivos de Configuración

| Archivo | Descripción |
|---------|-------------|
| `application.yml` | Configuración global compartida por todos los servicios |
| `api-gateway.yml` | Configuración del API Gateway (rutas, rate limiting) |
| `auth-service.yml` | Configuración de auth-service (DB, JWT, Redis) |
| `eureka-server.yml` | Configuración de Eureka Server |
| `notification-service.yml` | Configuración de notification-service (MongoDB, Kafka, correo) |
| `ticket-service.yml` | Configuración de ticket-service (MySQL, MinIO, Kafka, Redis) |

## Puerto

- `8888` (accesible por los microservicios)

## Dependencias

- **Eureka Server** — registro y descubrimiento
