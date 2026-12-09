# BOOKLY — Roadmap de producto y desarrollo

**Versión:** 0.1  
**Estado:** propuesta

## Etapa 1 — Definición funcional

Estado: completada como primera versión.

- PRD.
- Nueve módulos funcionales.
- Decisiones transversales.
- Modelo Freemium.
- Alcance MVP.

## Etapa 2 — Arquitectura y diseño técnico

Estado: en progreso.

1.  Auditoría de módulos y decisiones transversales.
2.  Arquitectura general.
3.  Modelo conceptual de datos.
4.  Modelo lógico de datos.
5.  Arquitectura backend.
6.  Arquitectura frontend.
7.  Infraestructura, seguridad y despliegue.
8.  Plan de desarrollo por funcionalidades.

## Etapa 3 — Preparación del entorno

- Crear repositorio.
- Crear solución .NET.
- Crear aplicación Next.js.
- Configurar PostgreSQL con Docker.
- Configurar EF Core y Npgsql.
- Configurar migraciones.
- Configurar pruebas.
- Documentar convenciones.
- Configurar integración continua.

## Etapa 4 — Desarrollo vertical por funcionalidades

Cada funcionalidad se desarrollará con este ciclo:

1.  Entender el requisito.
2.  Investigar los conceptos necesarios.
3.  Diseñar el comportamiento.
4.  Diseñar o actualizar entidades.
5.  Crear migración EF Core.
6.  Implementar backend.
7.  Implementar frontend.
8.  Probar integración.
9.  Revisar seguridad y calidad.
10. Documentar lo aprendido.

## Orden de implementación propuesto

1.  Registro, verificación y autenticación.
2.  Creación de negocio y sucursal.
3.  Membresías, empleados y permisos.
4.  Servicios y horarios.
5.  Página pública y plantillas.
6.  Disponibilidad y reservas.
7.  Calendario administrativo.
8.  Notificaciones.
9.  Suscripciones y pagos.
10. Reportes.
11. Administración de plataforma.
12. Preparación de producción.

El orden podrá ajustarse por dependencias técnicas.

## Etapa 5 — Validación y lanzamiento

- Pruebas integrales.
- Pruebas de aislamiento multi-tenant.
- Pruebas de concurrencia.
- Seguridad.
- Rendimiento.
- Backups y recuperación.
- Monitorización.
- Piloto con negocios reales.
- Correcciones antes del lanzamiento público.

## Metodología de aprendizaje

No se estudiará toda la tecnología antes de empezar.

Cada funcionalidad será una unidad de aprendizaje. Se investigará
únicamente lo necesario para entender y resolver el problema real,
aplicándolo inmediatamente en Bookly.

El objetivo es terminar con un producto funcional y con comprensión real
de su arquitectura y código.
