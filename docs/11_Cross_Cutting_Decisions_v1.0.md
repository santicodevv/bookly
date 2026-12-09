# BOOKLY — Decisiones transversales

**Versión:** 1.0  
**Estado:** consolidación; algunas reglas son recomendaciones técnicas
pendientes de aprobación

## 1. Multi-tenancy

- Bookly será una plataforma multi-tenant.
- Un negocio tendrá datos aislados.
- Cada entidad de negocio deberá estar asociada a su contexto.
- El backend determinará y validará el contexto del negocio.
- Los filtros de EF Core serán una defensa adicional, no el único
  control de seguridad.
- Se evaluará PostgreSQL Row-Level Security como defensa en profundidad.

## 2. Identidad y relaciones

- Usuario: identidad global.
- Negocio: organización que contrata Bookly.
- Membresía: relación del usuario con un negocio.
- Perfil de empleado: datos laborales dentro de un negocio.
- Cliente: registro comercial dentro de un negocio.

Una persona podrá ser propietaria de un negocio, empleada de otro y
cliente de otro.

Los datos de clientes no se compartirán automáticamente entre negocios.

## 3. Empleados en varios negocios

Decisión confirmada: un empleado podrá trabajar en varios negocios con
una cuenta.

Propuesta técnica: mantener un registro global de compromisos del
profesional para detectar solapamientos sin revelar a un negocio los
detalles de las reservas de otro.

Esta regla requiere análisis de privacidad y modelo de datos.

## 4. Roles y permisos

- Roles iniciales: Propietario, Administrador, Gerente, Recepcionista y
  Profesional.
- Roles personalizados.
- Roles combinables.
- Alcance por sucursal.
- Autorización validada en backend.
- Permisos efectivos según membresía, roles y sucursales autorizadas.

## 5. Sucursales y horarios

- Teléfono y correo independientes por sucursal.
- Horarios distintos por día.
- Operación 24 horas permitida.
- Horarios que cruzan medianoche permitidos.
- Copiar configuración de sucursal.
- Calendario unificado para sucursales asignadas.
- No se implementan tiempos de desplazamiento entre sucursales.

## 6. Monedas

- DOP y USD inicialmente.
- Moneda principal por negocio.
- Posibilidad de sobrescribir por sucursal.
- No sumar monedas distintas sin conversión explícita.
- Guardar moneda original en transacciones y snapshots.

## 7. Zona horaria

- Zona horaria IANA por sucursal.
- Instantes almacenados en UTC.
- Presentación en hora local de sucursal.
- Al cambiar zona horaria, conservar hora local acordada para reservas
  futuras, recalcular UTC y notificar cuando corresponda.
- Históricos no se modifican.

## 8. Página pública

- Página automática por negocio.
- Plantillas prediseñadas y editables.
- Contenido separado de la presentación.
- Reservas sin cuenta obligatoria.
- Cuenta opcional posterior.
- Cliente puede elegir profesional o cualquier profesional disponible.

## 9. Reservas y disponibilidad

- Un único motor central de disponibilidad.
- Se usa desde página pública, calendario y administración.
- Validación definitiva en backend.
- Evitar solapamientos concurrentes.
- Estado de reserva separado del estado de pago.
- Se evaluarán restricciones de PostgreSQL para impedir dobles reservas.

## 10. Pagos

- Suscripciones de Bookly separadas de cobros de negocios.
- Proveedor mediante adaptadores.
- Webhooks verificados.
- Idempotencia.
- No almacenar PAN completo ni CVV.
- No confiar en la respuesta del navegador para confirmar pagos.
- Reembolsos autorizados y registrados.
- Los pagos de reservas se liquidarán directamente al negocio mediante
  su proveedor conectado; el modelo exacto dependerá del proveedor y de
  sus requisitos contractuales.

## 11. Notificaciones

- Centro interno persistente.
- Email en MVP.
- SignalR para tiempo real.
- Transactional Outbox.
- Worker asíncrono.
- Idempotencia.
- WhatsApp y push futuros.

## 12. Reportes

- Separación por negocio y permisos.
- Monedas separadas.
- Ingresos basados en pagos confirmados y reembolsos.
- MRR/ARR exclusivos de facturación de Bookly.
- No incluir pagos de clientes como ingresos de la plataforma.

## 13. Suscripciones y límites

| Plan     | Sucursales | Empleados activos |
|----------|-----------:|------------------:|
| Free     |          1 |                 3 |
| Pro      |          5 |                25 |
| Business |         15 |               100 |

Los límites de empleados cuentan personas únicas por negocio, no
asignaciones por sucursal.

## 14. Puntos que requieren aprobación o validación

- Una suscripción Free por cuenta propietaria.
- Una sola prueba Pro por cuenta.
- Conflictos de agenda entre negocios sin filtrar datos.
- Estrategia exacta de Row-Level Security.
- Retención de cinco minutos para pago anticipado.
- Proveedor y modelo de liquidación de pagos.
- Política fiscal y legal de República Dominicana.
