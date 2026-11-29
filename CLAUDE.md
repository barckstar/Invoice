# CLAUDE.md — Invoice

API REST en **C# / .NET 8** para gestión de facturas con reconocimiento de documentos vía Azure Form Recognizer.

## Stack

| Capa | Tecnología |
|------|------------|
| Framework | ASP.NET Core (.NET 8) |
| Arquitectura | Clean Architecture (Domain / Application / Infrastructure / Api) |
| ORM | Dapper + SQLite (`Microsoft.Data.Sqlite`) |
| Auth | JWT Bearer (`JwtBearer` + `System.IdentityModel`) |
| OCR | Azure AI Form Recognizer 4.1 |
| Hashing | BCrypt.Net-Next |
| Logging | Serilog.AspNetCore |
| Docs | Swagger (Swashbuckle 6.6) |
| Deploy | Docker (Linux container) |

## Comandos

```bash
dotnet restore
dotnet run --project invoice.csproj      # localhost con Swagger en /swagger
dotnet build
dotnet publish -c Release
docker build -t invoice .
```

Config de desarrollo en `appsettings.Development.json`. Secrets en User Secrets (`UserSecretsId: 15404d26-c152-4d04-9654-b6adca1ebf35`).

## Estructura

```
Invoice/
├── Api/
│   ├── Controllers/
│   │   ├── AuthController.cs          ← login/register usuarios
│   │   ├── AdminAuthController.cs     ← auth admin
│   │   ├── InvoiceController.cs       ← CRUD facturas + upload + OCR
│   │   └── ReviewController.cs        ← revisión/aprobación de facturas
│   └── Middlewares/
├── Domain/
│   ├── Entities/                      ← modelos de dominio
│   └── ValueObjects/
├── Application/
│   ├── DTOs/                          ← contratos de entrada/salida
│   ├── Interfaces/                    ← abstracciones de servicios
│   └── Services/                      ← lógica de negocio
├── Infrastructure/
│   ├── Data/                          ← DbContext / conexión SQLite
│   ├── External/                      ← cliente Azure Form Recognizer
│   ├── Repositories/                  ← implementaciones Dapper
│   ├── Security/                      ← JWT helpers
│   └── Storage/                       ← almacenamiento de archivos
├── Shared/
│   ├── Constants/
│   └── Helpers/
├── Storage/Invoices/                  ← archivos de facturas subidas
├── Program.cs                         ← entry point, DI registration
├── invoice.csproj                     ← .NET 8, targets net8.0
└── Dockerfile
```

## Arquitectura — reglas SOLID

- **Controllers** solo reciben/devuelven DTOs y llaman Services — sin lógica de negocio
- **Services** (Application) implementan las interfaces, contienen la lógica
- **Repositories** (Infrastructure) manejan Dapper — sin SQL en Services
- **Domain** no depende de ninguna otra capa
- Inyección por interfaz siempre — nunca instanciar Infrastructure directamente en Application

## Notas importantes

- Base de datos: **SQLite** (archivo local) — ideal para desarrollo, revisar si escala a producción
- OCR: Azure Form Recognizer — requiere `AzureFormRecognizerEndpoint` y `AzureFormRecognizerKey` en secrets/env
- JWT: configurar `JwtSettings:Secret`, `JwtSettings:Issuer`, `JwtSettings:Audience` en secrets
- Storage físico de facturas: `Storage/Invoices/` (no versionado si los archivos son grandes)
- `Invoice.http` → archivo de pruebas HTTP para VS Code REST Client
