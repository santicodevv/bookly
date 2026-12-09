# BOOKLY — Paquete maestro de documentación

**Fecha de compilación:** 2 de diciembre de 2026  
**Estado:** documentación funcional consolidada y diseño técnico
preliminar  
**Producto:** Bookly — SaaS multi-tenant de reservas y citas

## Contenido del paquete

| Archivo                                   | Contenido                             | Versión / estado                            |
|-------------------------------------------|---------------------------------------|---------------------------------------------|
| `01_PRD_Bookly_v0.1.md`                   | Visión, objetivos, alcance y producto | PRD v0.1 validado                           |
| `02_M01_Auth_Accounts.md`                 | Autenticación y cuentas               | Consolidado; versión original no recuperada |
| `03_M02_Businesses_Branches_v0.4.md`      | Negocios y sucursales                 | v0.4                                        |
| `04_M03_Employees_Permissions_v0.4.md`    | Empleados, roles y permisos           | v0.4                                        |
| `05_M04_Catalog_Availability_v0.1.md`     | Catálogo y disponibilidad             | v0.1 reconstruido/consolidado               |
| `06_M05_Public_Booking_Templates_v0.1.md` | Página pública y plantillas           | v0.1 reconstruido/consolidado               |
| `07_M06_Calendar_Bookings_v0.1.md`        | Calendario y reservas                 | v0.1 reconstruido/consolidado               |
| `08_M07_Notifications_v0.1.md`            | Notificaciones                        | v0.1                                        |
| `09_M08_Payments_Monetization_v0.1.md`    | Pagos y monetización                  | v0.1                                        |
| `10_M09_Reports_Analytics_v0.1.md`        | Reportes y estadísticas               | v0.1                                        |
| `11_Cross_Cutting_Decisions_v1.0.md`      | Decisiones transversales              | v1.0                                        |
| `12_Technical_Architecture_v0.1.md`       | Arquitectura técnica                  | Propuesta v0.1                              |
| `13_Roadmap_v0.1.md`                      | Etapas y orden de desarrollo          | Propuesta v0.1                              |
| `14_Decision_Log_v1.0.md`                 | Registro de decisiones y pendientes   | v1.0                                        |

## Nota de fidelidad y versiones

Este paquete consolida las decisiones tomadas durante las conversaciones
de Bookly.

- El PRD v0.1 fue validado por el usuario.
- M02 y M03 aparecen en el historial como versiones v0.4.
- M04–M09 aparecen como versiones v0.1.
- La versión original exacta de M01 no se pudo recuperar.
- Los documentos M01–M06 se reconstruyeron a partir de las decisiones y
  resúmenes recuperados; no se presentan como exportaciones literales de
  los mensajes originales.
- M07–M09 y las decisiones transversales se consolidaron a partir de las
  especificaciones desarrolladas en la conversación.
- Las recomendaciones técnicas que todavía no han sido aprobadas están
  identificadas como **propuestas** o **pendientes de validación**.

Este paquete es una base de trabajo. No implica que el software ya esté
implementado ni que todas las decisiones técnicas estén cerradas.

## Stack técnico acordado/propuesto

- Backend: C# y ASP.NET Core Web API.
- ORM: Entity Framework Core 10, enfoque Code First.
- Base de datos: PostgreSQL.
- Proveedor EF Core: Npgsql compatible con EF Core 10.
- Frontend: Next.js, React, TypeScript y Tailwind CSS.
- Tiempo real: SignalR.
- Procesos en segundo plano: .NET Background Worker.
- Contenedores: Docker.
- Arquitectura inicial: monolito modular.

## Cómo utilizar estos documentos

1.  Mantener este paquete como referencia del producto.
2.  Registrar cualquier cambio nuevo en `14_Decision_Log_v1.0.md`.
3.  Actualizar la versión del módulo afectado cuando cambie una regla.
4.  Antes de programar una funcionalidad, revisar su historia de
    usuario, reglas de negocio y dependencias.
5.  Durante el desarrollo, implementar Code First: entidades y
    configuración en C#, migraciones EF Core y aplicación de migraciones
    sobre PostgreSQL.

## Próxima etapa

Diseñar el modelo de datos conceptual y lógico. Después se implementará
cada funcionalidad de forma vertical, aprendiendo los conceptos
necesarios en el momento en que se necesiten.
