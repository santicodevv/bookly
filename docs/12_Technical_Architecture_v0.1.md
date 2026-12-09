# BOOKLY — Arquitectura técnica preliminar

**Versión:** 0.1  
**Estado:** propuesta técnica; no es todavía un diseño de implementación
aprobado

## 1. Stack tecnológico

### Backend

- C#.
- ASP.NET Core Web API.
- .NET 10.
- Entity Framework Core 10.
- Npgsql compatible con EF Core 10.

### Base de datos

- PostgreSQL.

### Frontend

- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- App Router.

### Comunicación y procesos

- REST API.
- SignalR.
- .NET Background Worker.
- Transactional Outbox.

### Infraestructura

- Docker.
- Docker Compose para desarrollo local.
- CI/CD y hosting por seleccionar.
- Almacenamiento de archivos por seleccionar.

## 2. Enfoque de base de datos: Code First

Bookly utilizará EF Core Code First.

Flujo:

1.  Diseñar entidades y relaciones.
2.  Crear clases C#.
3.  Configurar entidades y restricciones.
4.  Crear DbContext y DbSet.
5.  Generar migración.
6.  Revisar la migración.
7.  Aplicarla a PostgreSQL.
8.  Probar y validar el esquema.

Comandos habituales:

``` bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

La configuración de EF Core utilizará el proveedor Npgsql y `UseNpgsql`.

No se crearán todas las tablas manualmente desde SQL. Se utilizarán
migraciones versionadas.

## 3. Arquitectura de aplicación

Recomendación: monolito modular.

No comenzar con microservicios. Mantener módulos con responsabilidades
claras y límites internos.

Módulos de dominio:

- Identity.
- Businesses.
- Branches.
- Employees.
- Permissions.
- Catalog.
- Availability.
- Bookings.
- Payments.
- Subscriptions.
- Notifications.
- Reporting.

## 4. Proyectos backend propuestos

``` text
Bookly/
├── src/
│   ├── Bookly.Api/
│   ├── Bookly.Domain/
│   ├── Bookly.Application/
│   ├── Bookly.Infrastructure/
│   └── Bookly.Worker/
├── tests/
│   ├── Bookly.UnitTests/
│   ├── Bookly.IntegrationTests/
│   └── Bookly.ArchitectureTests/
├── docker-compose.yml
├── README.md
└── CLAUDE.md
```

### Responsabilidades

- `Api`: endpoints, middleware, autenticación HTTP, documentación API.
- `Domain`: entidades y reglas de dominio fundamentales.
- `Application`: casos de uso, contratos, validaciones y coordinación.
- `Infrastructure`: EF Core, PostgreSQL, proveedores externos y
  persistencia.
- `Worker`: Outbox, correos, recordatorios y procesos programados.

## 5. Frontend propuesto

``` text
bookly-web/
└── src/
    ├── app/
    │   ├── (public)/
    │   ├── (auth)/
    │   ├── dashboard/
    │   └── platform-admin/
    ├── components/
    ├── features/
    ├── hooks/
    ├── lib/
    ├── services/
    ├── types/
    └── styles/
```

Las páginas públicas y los paneles privados tendrán layouts y controles
separados.

La página pública priorizará SEO y rendimiento. El panel priorizará
productividad y accesibilidad.

## 6. Multi-tenancy

Estrategia inicial propuesta: base de datos compartida y esquema
compartido, con `BusinessId` en las entidades pertenecientes a un
negocio.

Controles:

- Contexto de tenant autenticado.
- Validación de membresía.
- Autorización por negocio y sucursal.
- Filtros globales de EF Core como defensa adicional.
- Consultas explícitas con contexto de negocio.
- Pruebas para detectar accesos cruzados.
- Considerar Row-Level Security de PostgreSQL como defensa adicional.

No confiar únicamente en un `BusinessId` enviado por el frontend.

## 7. Reservas concurrentes

La disponibilidad debe validarse en backend y protegerse contra
carreras.

Investigar y evaluar:

- Transacciones.
- Bloqueos adecuados.
- Restricciones únicas y de exclusión.
- Range Types de PostgreSQL.
- Idempotencia para operaciones de reserva y pago.

La solución final deberá cubrir reservas simultáneas del mismo
profesional, incluso si trabaja en diferentes negocios.

## 8. Fechas y dinero

- Guardar instantes en UTC.
- Guardar zona IANA de sucursal.
- Conservar la hora local acordada cuando cambie zona horaria.
- Utilizar tipos decimales para importes.
- Guardar código de moneda junto al importe.
- No usar float/double para cálculos monetarios.
- Conservar snapshots de precio y servicio en reservas.

## 9. Notificaciones y Outbox

Las operaciones de negocio y eventos Outbox se registrarán en una misma
transacción.

Un Worker procesará los eventos.

SignalR notificará a clientes conectados, pero la base de datos será la
fuente persistente.

## 10. Integraciones de pago

Crear contratos/adaptadores para separar la lógica del proveedor.

Validar webhooks, firmas, idempotencia, reembolsos y estados de
conciliación.

No elegir proveedor hasta validar disponibilidad en República
Dominicana, DOP/USD, comisiones, liquidación y requisitos contractuales.

## 11. Seguridad

- Autenticación segura.
- Autorización en backend.
- Protección de endpoints públicos.
- Rate limiting.
- Validación de DTOs.
- Gestión segura de secretos.
- Protección contra CSRF/XSS/SQL injection según el flujo.
- Auditoría.
- Logs sin secretos ni datos sensibles innecesarios.
- Webhooks verificados.
- Acceso controlado a archivos.

## 12. Pruebas

- Unitarias para reglas de dominio.
- Integración para EF Core/PostgreSQL.
- Pruebas de API.
- Pruebas de autorización.
- Pruebas de aislamiento multi-tenant.
- Pruebas de concurrencia de reservas.
- Pruebas de pagos y webhooks.
- Pruebas end-to-end de flujos completos.

## 13. Decisiones técnicas pendientes

- Mecanismo de autenticación (Identity, cookies, tokens y sesiones).
- Proveedor de correo.
- Proveedor de pagos.
- Hosting y despliegue.
- Almacenamiento de imágenes y documentos.
- Observabilidad y monitorización.
- Estrategia de backups y recuperación.
- Política de migraciones en producción.
- Estrategia de Row-Level Security.
- Librerías de formularios, validación y estado frontend.
