# MÓDULO 07 — Sistema de notificaciones

**Versión:** 0.1  
**Estado:** definición funcional

## 1. Objetivo

Implementar un sistema centralizado que informe a clientes, empleados,
propietarios, administradores y gerentes sobre acontecimientos
importantes.

## 2. Canales

### MVP

- Notificaciones internas.
- Correo electrónico.

### Futuras versiones

- WhatsApp.
- Notificaciones push.
- SMS.

## 3. Centro de notificaciones

Características:

- Indicador de no leídas.
- Lista de notificaciones recientes.
- Historial.
- Marcar una notificación como leída.
- Marcar todas como leídas.
- Acceso al elemento relacionado.
- Paginación.
- Orden por fecha.
- Aislamiento por usuario, negocio y permisos.

Las notificaciones persistirán aunque el usuario esté desconectado.

## 4. Actualización en tiempo real

SignalR actualizará las notificaciones de usuarios conectados.

La persistencia estará en PostgreSQL; SignalR no será responsable de
conservarlas.

Al recuperar una conexión, el cliente sincronizará las notificaciones
pendientes.

## 5. Eventos principales

| Evento                          | Destinatarios                              |
|---------------------------------|--------------------------------------------|
| Reserva creada                  | Cliente, profesional y personal autorizado |
| Reserva cancelada               | Cliente, profesional y personal autorizado |
| Reserva reprogramada            | Cliente, profesional y personal autorizado |
| Recordatorio                    | Cliente                                    |
| Vacaciones solicitadas          | Responsable de aprobación                  |
| Vacaciones aprobadas/rechazadas | Empleado                                   |
| Cambio de horario solicitado    | Responsable de aprobación                  |
| Cambio aprobado/rechazado       | Empleado                                   |
| Invitación enviada              | Empleado invitado                          |
| Invitación aceptada             | Propietario o administrador autorizado     |

Los destinatarios dependerán de roles, permisos y sucursales.

## 6. Confirmaciones de reservas

El correo de confirmación incluirá, cuando corresponda:

- Código de reserva.
- Negocio.
- Sucursal.
- Servicio.
- Fecha y hora.
- Profesional.
- Precio y moneda.
- Enlace seguro para consultar la reserva.

## 7. Recordatorios

Configuración predeterminada propuesta:

- Recordatorio principal: 24 horas antes.
- Canal inicial: email.
- Zona horaria: sucursal.
- Reservas canceladas: sin recordatorio.
- Reservas reprogramadas: invalidar el recordatorio anterior y programar
  uno nuevo.

Si la reserva se crea con menos de 24 horas de anticipación, no se
enviará el recordatorio de 24 horas.

No se enviarán recordatorios duplicados.

## 8. Preferencias

Cada usuario tendrá preferencias individuales para notificaciones
opcionales.

Las preferencias no podrán desactivar avisos esenciales de seguridad ni
comunicaciones transaccionales obligatorias cuando deban enviarse.

## 9. Plantillas

Plantillas centralizadas con:

- Logotipo de Bookly.
- Identidad visual del negocio cuando aplique.
- Título y mensaje.
- Variables dinámicas.
- Botones de acción.
- Información de contacto.
- Pie de página.

Las variables se escaparán correctamente para evitar contenido
malicioso.

Idioma inicial: español.

## 10. Procesamiento y fallos

Los correos se enviarán en segundo plano.

Se registrarán intentos y resultados.

Política inicial propuesta de reintentos:

- Inmediato.
- 1 minuto.
- 5 minutos.
- 15 minutos.

Los errores permanentes no se repetirán indefinidamente.

Una falla del proveedor de correo no invalidará una reserva.

## 11. Transactional Outbox

El evento de notificación se registrará en la misma transacción que la
operación de negocio que lo origina.

Un proceso en segundo plano leerá el Outbox y procesará los eventos.

Se usarán claves de idempotencia para evitar duplicados.

## 12. Conservación

Las notificaciones internas se conservarán durante 12 meses. La
auditoría tendrá una política de conservación independiente.

## 13. Seguridad

- Cada usuario solo accede a sus notificaciones autorizadas.
- Se respeta el aislamiento multi-tenant.
- No se exponen datos privados innecesarios.
- Los enlaces administrativos requieren autorización.
- Las credenciales de proveedores se protegen.
- Los webhooks se validan.
- Se aplican límites contra abuso.

## 14. Criterios de aceptación

- Centro interno persistente.
- Indicador de no leídas.
- Actualización en tiempo real.
- Correos de confirmación.
- Recordatorios.
- Cancelaciones y reprogramaciones.
- Solicitudes de empleados.
- Invitaciones.
- Preferencias.
- Plantillas.
- Reintentos.
- Idempotencia.
- Outbox.
- Historial de envíos.

## 15. Fuera del MVP

WhatsApp, push, SMS, campañas promocionales y automatizaciones
personalizadas avanzadas.
