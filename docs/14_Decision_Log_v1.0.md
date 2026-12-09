# BOOKLY — Registro de decisiones

**Versión:** 1.0  
**Fecha de compilación:** 2 de diciembre de 2026

## Decisiones confirmadas por el usuario

| Área                 | Decisión                                                                      |
|----------------------|-------------------------------------------------------------------------------|
| Producto             | SaaS multi-tenant de reservas y citas                                         |
| Cuenta               | Nombre, teléfono, correo y contraseña obligatorios                            |
| Negocio              | Nombre comercial, categoría, país, zona horaria y moneda principal            |
| Verificación         | La prueba empieza después de verificar el correo                              |
| Multi-negocio        | Un propietario puede administrar varios negocios                              |
| Contraseña           | Más de 8 caracteres, mayúscula, minúscula y carácter especial                 |
| Enlaces              | Verificación y recuperación válidos por 10 minutos                            |
| Sucursales           | Múltiples sucursales desde el inicio                                          |
| Contacto             | Teléfono y correo propios por sucursal                                        |
| Horarios             | Diferentes por día; 24 horas y horarios nocturnos permitidos                  |
| Copia                | Se puede copiar configuración de otra sucursal                                |
| Calendario           | Empleados consultan sucursales asignadas desde calendario unificado           |
| Monedas              | DOP y USD inicialmente                                                        |
| Límites sucursales   | Free 1, Pro 5, Business 15                                                    |
| Zona horaria         | Conservar hora local de reservas futuras, recalcular UTC; históricos intactos |
| Empleados            | Pueden trabajar en varios negocios con una cuenta                             |
| Vacaciones           | Se permiten solicitudes                                                       |
| Datos de clientes    | Empleados ven solo información necesaria                                      |
| Perfil público       | No habrá perfil público independiente del empleado                            |
| Desplazamientos      | No se configurarán tiempos de desplazamiento entre sucursales                 |
| Roles                | Propietario, Administrador, Gerente, Recepcionista, Profesional               |
| Roles personalizados | Sí                                                                            |
| Alcance por sucursal | Sí                                                                            |
| Combinar roles       | Sí                                                                            |
| Horarios laborales   | Cambios solicitados por empleados requieren aprobación administrativa         |
| Página pública       | Plantillas prediseñadas y editables                                           |
| Reservas             | Sin cuenta obligatoria; cuenta opcional después                               |
| Profesional          | Cliente puede elegir uno específico o cualquier profesional disponible        |
| Pagos                | Modalidades presenciales, depósito y pago completo propuestas para MVP        |

## Decisiones propuestas por el asistente que requieren aprobación

1.  Una suscripción Free por cuenta propietaria.
2.  Una única prueba Pro de 14 días por cuenta.
3.  Límites de empleados: Free 3, Pro 25, Business 100.
4.  Empleados inactivos no consumen plazas.
5.  Retención de horario de cinco minutos para pagos anticipados.
6.  Recordatorio predeterminado 24 horas antes.
7.  Conservación de notificaciones internas durante 12 meses.
8.  Política de tres reintentos de cobro durante siete días.
9.  Uso de PostgreSQL con restricciones de exclusión para prevenir
    solapamientos.
10. Arquitectura de monolito modular.
11. Base de datos compartida con aislamiento por BusinessId.
12. SignalR y Transactional Outbox.

## Decisiones técnicas seleccionadas para la propuesta

- ASP.NET Core Web API.
- C#.
- EF Core Code First.
- PostgreSQL.
- Npgsql.
- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- Docker.
- SignalR.
- Background Worker.

## Pendientes importantes

- Matriz completa de permisos.
- Campos definitivos del catálogo.
- Reglas completas de disponibilidad.
- Política de cancelación y no-show.
- Precios Pro y Business.
- Proveedores de pagos y correo.
- Requisitos fiscales y legales.
- Hosting y almacenamiento.
- Autenticación y sesiones.
- Modelo lógico de base de datos.
- Seguridad multi-tenant y pruebas de aislamiento.
