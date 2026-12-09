# MÓDULO 06 — Calendario y gestión de reservas

**Versión:** 0.1  
**Estado:** consolidación de decisiones funcionales

## 1. Objetivo

Proporcionar un calendario centralizado para que los negocios
administren las reservas públicas y manuales de todas sus sucursales
autorizadas.

## 2. Calendario

Vistas iniciales:

- Día.
- Semana.
- Mes.

Filtros:

- Sucursal.
- Profesional.
- Servicio.
- Estado de reserva.

Los empleados podrán consultar desde un calendario unificado las
sucursales a las que estén asignados, respetando los permisos.

## 3. Origen de reservas

El sistema admitirá:

- Reservas realizadas desde la página pública.
- Reservas creadas manualmente por personal autorizado.

Ambos flujos utilizarán el mismo motor de disponibilidad y las mismas
reglas de negocio.

## 4. Selección de profesional

El cliente podrá elegir un profesional concreto o cualquier profesional
disponible.

El backend comprobará que el profesional:

- Está asignado a la sucursal.
- Puede realizar el servicio.
- Tiene horario disponible.
- No tiene otra reserva solapada.
- No está ausente ni bloqueado.

## 5. Estados de reserva

Estados operativos propuestos:

- `PendingPayment`: esperando pago anticipado.
- `Confirmed`: confirmada.
- `InProgress`: en curso.
- `Completed`: completada.
- `NoShow`: cliente no asistió.
- `Cancelled`: cancelada.
- `Expired`: expiró antes de confirmarse.

El estado de pago será independiente.

## 6. Creación y confirmación

Para reservas sin pago anticipado:

1.  Validar disponibilidad.
2.  Crear la reserva.
3.  Confirmar la reserva.
4.  Registrar historial.
5.  Generar notificaciones.

Para reservas con pago anticipado:

1.  Validar disponibilidad.
2.  Retener temporalmente el horario.
3.  Crear reserva `PendingPayment`.
4.  Iniciar pago.
5.  Verificar el pago con el proveedor.
6.  Confirmar la reserva cuando el pago sea válido.
7.  Liberar el horario si la retención expira y no existe pago
    confirmado.

La retención de cinco minutos es una propuesta inicial y debe validarse
antes de producción.

## 7. Cancelación y reprogramación

El sistema permitirá cancelar y reprogramar reservas según los permisos
y políticas del negocio.

Se conservará el historial de cambios.

Al reprogramar:

- Se comprobará la nueva disponibilidad.
- Se actualizará el horario.
- Se invalidarán recordatorios anteriores.
- Se programarán los nuevos recordatorios.
- Se notificará a los afectados.

La cancelación no generará automáticamente un reembolso. Se aplicará la
política de reembolso del negocio.

## 8. Zona horaria

- Cada sucursal tendrá zona horaria IANA.
- Los instantes se almacenarán en UTC.
- El calendario mostrará horas locales según la sucursal.
- Las reservas futuras conservarán la hora local acordada cuando se
  cambie la zona horaria, recalculando UTC.
- Los registros históricos no se modificarán.

## 9. Prevención de duplicados

El backend validará disponibilidad dentro de una operación segura.

La base de datos deberá proteger contra dos solicitudes concurrentes que
intenten reservar el mismo profesional y período.

Se evaluarán restricciones de exclusión de PostgreSQL y otras
estrategias de concurrencia.

## 10. Historial

Cada reserva conservará:

- Creación.
- Cambios de fecha.
- Cambios de profesional.
- Cambios de estado.
- Cancelación.
- Operaciones relevantes.
- Usuario o proceso que realizó el cambio.

## 11. Criterios de aceptación

- Existen vistas día, semana y mes.
- Hay filtros por sucursal y profesional.
- Se visualizan reservas públicas y manuales.
- Se pueden confirmar, cancelar y reprogramar según permisos.
- Se conserva el historial.
- Se evitan duplicados y solapamientos.
- El calendario respeta zonas horarias.
- Las reservas y pagos tienen estados independientes.
- Se notifican cambios relevantes.

## 12. Pendientes

- Políticas configurables de cancelación.
- Antelación mínima/máxima.
- Reglas de no-show.
- Duración exacta de retenciones.
- Reglas de reservas recurrentes.
- Reservas grupales y capacidad.
- Reglas de edición por rol.
