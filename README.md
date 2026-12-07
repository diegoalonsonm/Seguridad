<p align="right"><a href="#english">English</a> · <a href="#español">Español</a></p>

# Seguridad API

<a id="english"></a>

## English

A .NET 8 REST API for **user registration and JWT authentication with roles**, backed by SQL Server through stored procedures. The solution follows a **layered architecture** where each layer depends only on interfaces defined in a shared abstractions project, and it ships with **two GitHub Actions pipelines** that deploy the API to **Azure App Service** and the database schema to **Azure SQL Database**.

> Note: this is a learning project from 2025. Passwords are stored and compared as the value the client sends in `passwordHash`, and the password-reset endpoint is public. It is not meant for production use.

### Architecture

```mermaid
flowchart LR
    C["Client"] -- "HTTPS + Bearer JWT" --> API["API<br/>controllers, JWT bearer,<br/>claims middleware, Swagger"]
    API --> BW["BW<br/>business workflows"]
    BW --> BC["BC<br/>credential check,<br/>JWT generation"]
    BC --> DA["DA<br/>Dapper repositories"]
    BW --> DA
    DA -- "stored procedures" --> DB[("SQL Server /<br/>Azure SQL")]
    ABS["Abstracciones<br/>interfaces, models, entities"]
    API -.-> ABS
    BW -.-> ABS
    BC -.-> ABS
    DA -.-> ABS
```

| Project | Responsibility |
| --- | --- |
| `API` | ASP.NET Core controllers, JWT bearer configuration, Swagger (development), composition root |
| `BW` (Business Workflow) | Orchestrates user and authentication operations |
| `BC` (Business Component) | Credential verification and JWT creation (HMAC-SHA256) with role claims |
| `DA` (Data Access) | Dapper repositories that call SQL Server stored procedures |
| `Abstracciones` | Interfaces and DTOs/entities shared by all layers |
| `Helpers` | Object conversion and mapping helpers |
| `BD` | SQL Server database project (tables and stored procedures), built as a DACPAC |

Authorization comes from the `Autorizacion.*` NuGet packages, hosted on GitHub Packages, which provide the claims middleware (`app.AutorizacionClaims()`).

### Endpoints

| Method and route | Access | Description |
| --- | --- | --- |
| `POST /api/Usuario/RegistrarUsuario` | Public | Creates a user and assigns profile `2` (in `agregarUsuario`, inside a transaction). Returns the new user's GUID. |
| `POST /api/Usuario/ObtenerUsuario` | JWT + role `2` | Returns a user's data by email |
| `POST /api/Autenticacion/login` | Public | Verifies credentials and returns `{ accessToken, validacionExitosa }` |
| `POST /api/Autenticacion/ResetearPassword` | Public | Resets the password for a given email |

The JWT is signed with HMAC-SHA256 and carries the `usuario` and `correo` claims plus one `role` claim per profile. Issuer, audience, signing key and lifetime (minutes) are read from the `Token` section of configuration. Configuration is loaded from `appsettings.json`, **user secrets** and **environment variables**.

### Database

The `BD` project defines three tables, `Usuario`, `Perfil` and `UsuarioPerfil`, and four stored procedures, `agregarUsuario`, `ObtenerUsuario`, `ObtenerPerfilesPorUsuario` and `ResetearPassword`. `Usuario.correo` has a unique constraint.

### CI/CD (GitHub Actions)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| [`deployApi.yml`](.github/workflows/deployApi.yml) | Push to `master` (except `BD/**`), or manual | Generates a `NuGet.config` with GitHub Packages credentials from a secret, restores and builds the projects, publishes the API, uploads it as an artifact, and deploys it to **Azure App Service** with a publish profile |
| [`deployBD.yml`](.github/workflows/deployBD.yml) | Push to `master` touching `BD/**`, or manual | On Windows, builds the database project into a **DACPAC** with MSBuild and publishes it to **Azure SQL Database** with `BlockOnPossibleDataLoss=true` |

Both workflows use the minimum `contents: read` permission and GitHub environments to separate build and deploy.

### Run locally

Requirements: .NET 8 SDK, SQL Server, and access to the GitHub Packages feed for the `Autorizacion.*` packages.

```bash
git clone https://github.com/diegoalonsonm/Seguridad.git
cd Seguridad
# Set ConnectionStrings:Seguridad and Token:key with user secrets (never commit real values)
dotnet user-secrets set "ConnectionStrings:Seguridad" "<connection string>" --project API
dotnet user-secrets set "Token:key" "<signing key of at least 32 characters>" --project API
dotnet build Seguridad.sln
dotnet run --project API
```

Swagger UI is available at `/swagger` in development.

### License

<!-- TODO(Diego): no LICENSE file in the repo. Add one or remove this section. -->

---

<a id="español"></a>

## Español

API REST en .NET 8 para **registro de usuarios y autenticación con JWT y roles**, sobre SQL Server mediante procedimientos almacenados. La solución usa una **arquitectura por capas** en la que cada capa depende solo de interfaces definidas en un proyecto compartido de abstracciones, e incluye **dos pipelines de GitHub Actions** que despliegan la API en **Azure App Service** y el esquema de base de datos en **Azure SQL Database**.

> Nota: es un proyecto de aprendizaje de 2025. Las contraseñas se guardan y comparan tal como las envía el cliente en `passwordHash`, y el endpoint de reseteo de contraseña es público. No está pensado para producción.

### Arquitectura

```mermaid
flowchart LR
    C["Cliente"] -- "HTTPS + Bearer JWT" --> API["API<br/>controllers, JWT bearer,<br/>middleware de claims, Swagger"]
    API --> BW["BW<br/>flujos de negocio"]
    BW --> BC["BC<br/>verificación de credenciales,<br/>generación de JWT"]
    BC --> DA["DA<br/>repositorios Dapper"]
    BW --> DA
    DA -- "procedimientos almacenados" --> DB[("SQL Server /<br/>Azure SQL")]
    ABS["Abstracciones<br/>interfaces, modelos, entidades"]
    API -.-> ABS
    BW -.-> ABS
    BC -.-> ABS
    DA -.-> ABS
```

| Proyecto | Responsabilidad |
| --- | --- |
| `API` | Controllers de ASP.NET Core, configuración de JWT bearer, Swagger (desarrollo), composición de dependencias |
| `BW` (Business Workflow) | Orquesta las operaciones de usuarios y autenticación |
| `BC` (Business Component) | Verificación de credenciales y creación del JWT (HMAC-SHA256) con claims de rol |
| `DA` (Data Access) | Repositorios Dapper que llaman procedimientos almacenados de SQL Server |
| `Abstracciones` | Interfaces y DTOs/entidades compartidos por todas las capas |
| `Helpers` | Utilidades de conversión y mapeo de objetos |
| `BD` | Proyecto de base de datos SQL Server (tablas y procedimientos), compilado como DACPAC |

La autorización viene de los paquetes NuGet `Autorizacion.*`, alojados en GitHub Packages, que aportan el middleware de claims (`app.AutorizacionClaims()`).

### Endpoints

| Método y ruta | Acceso | Descripción |
| --- | --- | --- |
| `POST /api/Usuario/RegistrarUsuario` | Público | Crea un usuario y le asigna el perfil `2` (en `agregarUsuario`, dentro de una transacción). Devuelve el GUID del usuario creado. |
| `POST /api/Usuario/ObtenerUsuario` | JWT + rol `2` | Devuelve los datos de un usuario por correo |
| `POST /api/Autenticacion/login` | Público | Verifica credenciales y devuelve `{ accessToken, validacionExitosa }` |
| `POST /api/Autenticacion/ResetearPassword` | Público | Resetea la contraseña de un correo dado |

El JWT se firma con HMAC-SHA256 y lleva los claims `usuario` y `correo`, más un claim `role` por cada perfil. El issuer, el audience, la clave de firma y la vigencia (en minutos) se leen de la sección `Token` de la configuración. La configuración se carga desde `appsettings.json`, **user secrets** y **variables de entorno**.

### Base de datos

El proyecto `BD` define tres tablas, `Usuario`, `Perfil` y `UsuarioPerfil`, y cuatro procedimientos almacenados, `agregarUsuario`, `ObtenerUsuario`, `ObtenerPerfilesPorUsuario` y `ResetearPassword`. `Usuario.correo` tiene una restricción de unicidad.

### CI/CD (GitHub Actions)

| Workflow | Disparador | Qué hace |
| --- | --- | --- |
| [`deployApi.yml`](.github/workflows/deployApi.yml) | Push a `master` (excepto `BD/**`), o manual | Genera un `NuGet.config` con credenciales de GitHub Packages desde un secreto, restaura y compila los proyectos, publica la API, la sube como artefacto y la despliega en **Azure App Service** con un publish profile |
| [`deployBD.yml`](.github/workflows/deployBD.yml) | Push a `master` que toque `BD/**`, o manual | En Windows, compila el proyecto de base de datos a un **DACPAC** con MSBuild y lo publica en **Azure SQL Database** con `BlockOnPossibleDataLoss=true` |

Ambos workflows usan el permiso mínimo `contents: read` y environments de GitHub para separar build y deploy.

### Ejecutar en local

Requisitos: .NET 8 SDK, SQL Server y acceso al feed de GitHub Packages para los paquetes `Autorizacion.*`.

```bash
git clone https://github.com/diegoalonsonm/Seguridad.git
cd Seguridad
# Define ConnectionStrings:Seguridad y Token:key con user secrets (nunca subas valores reales)
dotnet user-secrets set "ConnectionStrings:Seguridad" "<cadena de conexión>" --project API
dotnet user-secrets set "Token:key" "<clave de firma de al menos 32 caracteres>" --project API
dotnet build Seguridad.sln
dotnet run --project API
```

Swagger UI está disponible en `/swagger` en desarrollo.

### Licencia

<!-- TODO(Diego): no hay archivo LICENSE en el repo. Agrega uno o quita esta sección. -->
