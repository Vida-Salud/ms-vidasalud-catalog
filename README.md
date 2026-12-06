# VidaSalud - Microservicio de Catálogo

Microservicio encargado de administrar el catálogo de servicios médicos, boxes de atención y disponibilidad de cupos de la plataforma **VidaSalud**.

Forma parte de la arquitectura de microservicios del proyecto y es consumido principalmente a través de `ms-vidasalud-bff`.

## Funcionalidades

El microservicio permite administrar tres elementos principales:

- **Servicios médicos:** creación, consulta y actualización de prestaciones.
- **Boxes:** espacios físicos asociados a un servicio médico.
- **Cupos disponibles:** disponibilidad diaria de cada box.

Cuando se crea un nuevo box, el sistema genera automáticamente disponibilidad para los próximos **30 días**, utilizando la capacidad diaria configurada.

## Tecnologías

- Java 21
- Spring Boot 4.0.8
- Spring Web MVC
- Spring Data JPA
- Spring Security
- OAuth2 Resource Server
- Microsoft Entra ID / Azure AD
- Jakarta Validation
- Oracle Database
- Spring Boot Actuator
- Maven
- Docker

> Las imágenes Docker utilizan Eclipse Temurin JDK/JRE 21.

## Arquitectura

El proyecto utiliza una arquitectura por capas:

```text
Controller
    │
    ▼
Service
    │
    ▼
Repository
    │
    ▼
Oracle Database
```

Estructura principal:

```text
src/main/java/cl/duoc/ms_vidasalud_catalog/
├── config/          SecurityConfig, RelojConfig
├── controller/      CatalogController, ManejadorErrores (problem+json)
├── dto/             Requests y respuestas de la API
├── exception/       Errores de negocio → 400 / 404 / 409
├── model/           Servicio, Box, CupoDisponible
├── repository/
└── service/         CatalogService, CatalogServiceImpl
```

## Puerto

El servicio se ejecuta por defecto en:

```text
8091
```

Base URL local:

```text
http://localhost:8091
```

## Seguridad

Todos los endpoints requieren un **JWT válido emitido por Microsoft Entra ID / Azure AD** (salvo `/actuator/health/**`).

El token debe enviarse mediante:

```http
Authorization: Bearer <access_token>
```

Además del BFF, el propio servicio valida los roles (`@PreAuthorize`):

| Operación | Roles |
|---|---|
| Consultar servicios, boxes y cupos | Admin, Operador |
| Crear o modificar servicios, crear boxes y modificar cupos | Admin |

## Variables de entorno

| Variable | Descripción | Valor local por defecto |
|---|---|---|
| `AZURE_TENANT_ID` | Tenant de Microsoft Entra ID | Configuración local |
| `AZURE_CLIENT_ID` | Client ID de la API | Configuración local |
| `AZURE_APP_ID_URI` | Application ID URI | `api://<client-id>` |
| `DB_HOST` | Host de Oracle | `localhost` |
| `DB_PORT` | Puerto de Oracle | `1522` |
| `DB_SERVICE` | Service Name de Oracle | `XEPDB1` |
| `DB_USERNAME` | Usuario Oracle | `vidasalud` |
| `DB_PASSWORD` | Contraseña Oracle | Configuración local |

Para correr desde el IDE, las variables se pueden dejar en un archivo `.env` (no se versiona).

Para ambientes productivos se recomienda definir estas variables externamente y no almacenar credenciales en el repositorio.

## Endpoints

### Servicios médicos

```http
POST /api/v1/catalog/services
GET  /api/v1/catalog/services
GET  /api/v1/catalog/services/{id}
PUT  /api/v1/catalog/services/{id}
```

Ejemplo para crear un servicio:

```json
{
  "nombre": "Consulta Medicina General",
  "descripcion": "Consulta médica general",
  "precio": 25000
}
```

### Boxes

```http
POST /api/v1/catalog/boxes
GET  /api/v1/catalog/boxes
GET  /api/v1/catalog/boxes?servicioId={id}
GET  /api/v1/catalog/boxes/{id}
```

Ejemplo:

```json
{
  "nombre": "Box 01",
  "servicioId": 1,
  "capacidadDiaria": 10
}
```

Al crear un box se inicializan automáticamente sus cupos para los próximos 30 días.

### Cupos

```http
GET /api/v1/catalog/slots
GET /api/v1/catalog/slots?date=2026-09-20
GET /api/v1/catalog/slots?boxId={boxId}&date={fecha}
PUT /api/v1/catalog/slots/{id}
```

Sin `date`, se usan los cupos de hoy. Con `boxId`, solo los de ese box.

Ejemplo para modificar disponibilidad:

```json
{
  "cuposDisponibles": 8
}
```

Los cupos disponibles nunca pueden ser negativos.

## Ejecución local

Desde la raíz del repositorio:

Compilar:

```bash
./mvnw clean package
```

Ejecutar (en Windows, `mvnw.cmd`):

```bash
./mvnw spring-boot:run
```

## Docker

Construir imagen:

```bash
docker build -t vidasalud-catalog .
```

Ejecutar:

```bash
docker run -p 8091:8091 --env-file .env vidasalud-catalog
```

Para levantarlo junto al resto del sistema: `infra/apps` (`docker compose up -d --build catalog`).

En un ambiente real se deben proporcionar también las variables de Oracle y Microsoft Entra ID.

## Base de datos

El servicio utiliza **Oracle Database** mediante Spring Data JPA.

Actualmente Hibernate está configurado con:

```yaml
ddl-auto: update
```

Las principales entidades son:

```text
Servicio
Box
CupoDisponible
```

Relación general:

```text
Servicio
   │
   └── Box
         │
         └── CupoDisponible
```

## Integración con VidaSalud

El flujo esperado es:

```text
Frontend VidaSalud
        │
        ▼
ms-vidasalud-bff
        │
        ▼
ms-vidasalud-catalog
        │
        ▼
Oracle Database
```

El frontend no debería consumir directamente este microservicio; las solicitudes se canalizan a través del BFF.

## Proyecto VidaSalud

Este repositorio forma parte de la solución **VidaSalud**, desarrollada utilizando una arquitectura basada en microservicios, autenticación con Microsoft Entra ID y separación entre frontend, BFF y servicios de dominio.
