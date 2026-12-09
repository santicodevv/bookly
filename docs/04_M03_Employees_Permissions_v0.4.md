# MÓDULO 03 — Empleados, roles y permisos

**Versión:** 0.4  
**Estado:** decisiones funcionales consolidadas

## 1. Objetivo

Permitir que los negocios incorporen empleados, los asignen a
sucursales, administren sus horarios y controlen el acceso mediante
roles y permisos.

## 2. Identidad y pertenencia

Un empleado podrá trabajar para varios negocios utilizando una misma
cuenta.

Cada relación laboral será independiente y tendrá su propio:

- Negocio.
- Perfil laboral.
- Rol o roles.
- Permisos.
- Sucursales asignadas.
- Servicios habilitados.
- Horarios.
- Estado laboral.

Los datos de un negocio no se compartirán con otro.

## 3. Roles iniciales confirmados

1.  Propietario.
2.  Administrador.
3.  Gerente.
4.  Recepcionista.
5.  Profesional.

Se permitirán roles personalizados.

Se permitirá combinar roles.

Los permisos podrán limitarse por sucursal.

## 4. Modelo de permisos

Se utilizará control de acceso basado en roles (RBAC), con permisos y
alcance.

El permiso efectivo dependerá de:

- Usuario autenticado.
- Membresía en el negocio.
- Roles asignados.
- Permisos concedidos.
- Sucursales dentro del alcance.
- Estado de la membresía.

Cuando se combinen roles, los permisos concedidos se combinarán, siempre
limitados por el alcance autorizado.

El backend será la autoridad para permitir o denegar operaciones.

## 5. Matriz inicial propuesta

La matriz detallada deberá revisarse durante el diseño técnico. Como
orientación:

| Capacidad             | Propietario | Administrador | Gerente        | Recepcionista      | Profesional        |
|-----------------------|-------------|---------------|----------------|--------------------|--------------------|
| Configuración general | Total       | Según permiso | Limitada       | No                 | No                 |
| Sucursales            | Total       | Según permiso | Asignadas      | Consulta           | Asignadas          |
| Empleados             | Total       | Según permiso | Según sucursal | Consulta limitada  | Perfil propio      |
| Servicios             | Total       | Según permiso | Según sucursal | Consulta           | Consulta asignada  |
| Reservas              | Total       | Según permiso | Según sucursal | Gestión autorizada | Gestión autorizada |
| Facturación Bookly    | Total       | Según permiso | No por defecto | No                 | No                 |
| Reportes              | Total       | Según permiso | Según sucursal | Limitados          | Propios básicos    |

El propietario conserva el control administrativo completo del negocio.
Los permisos concretos de cada rol se formalizarán en una matriz de
permisos.

## 6. Sucursales y asignaciones

- Un empleado podrá estar asignado a varias sucursales del mismo
  negocio.
- Podrá consultar las agendas autorizadas en un calendario unificado.
- Los permisos se limitarán por sucursal.
- No se implementarán tiempos de desplazamiento entre sucursales.
- Un empleado podrá pertenecer a diferentes negocios.

## 7. Horarios y solicitudes

Los empleados podrán:

- Consultar sus horarios.
- Solicitar cambios de horario.
- Solicitar vacaciones.
- Solicitar permisos o ausencias.

Las solicitudes de cambio de horario requerirán aprobación de un
propietario o administrador autorizado.

Una solicitud pendiente no modificará la disponibilidad.

Las solicitudes aprobadas actualizarán el calendario de disponibilidad.
Las rechazadas conservarán su historial.

## 8. Privacidad del cliente

Los empleados tendrán acceso únicamente a la información del cliente
necesaria para atender la reserva.

El perfil del empleado no aparecerá como una página pública
independiente.

## 9. Límites por plan

| Plan     | Empleados activos máximos |
|----------|--------------------------:|
| Free     |                         3 |
| Pro      |                        25 |
| Business |                       100 |

Los empleados se cuentan como personas únicas dentro de cada negocio,
aunque estén asignados a varias sucursales.

La propuesta funcional establece que los empleados inactivos conservan
su historial y no consumen plazas activas.

## 10. Reducción de plan

Si un negocio reduce su plan y supera el límite:

- No se eliminarán empleados ni historial.
- Los empleados existentes se conservarán.
- No se podrán realizar nuevas incorporaciones que excedan el límite.
- Se deberá volver al límite permitido para recuperar la capacidad de
  altas.
- Las restricciones no deberán cancelar reservas automáticamente.

## 11. Criterios de aceptación

- Un usuario puede trabajar en varios negocios.
- Cada negocio administra su perfil laboral y permisos.
- Existen los cinco roles iniciales.
- Se pueden crear roles personalizados en planes compatibles.
- Se pueden combinar roles.
- Los permisos tienen alcance por sucursal.
- Se pueden solicitar vacaciones y permisos.
- Los cambios de horario requieren aprobación.
- Los empleados solo acceden a datos necesarios de clientes.
- No existe perfil público independiente de empleado.
- Se aplican los límites por plan.

## 12. Pendientes

- Matriz completa de permisos por acción.
- Canales de notificación para solicitudes y aprobaciones.
- Política de invitaciones y expiración.
- Estados laborales y baja de empleados.
- Tratamiento de conflictos de disponibilidad cuando un profesional
  trabaja en varios negocios.
