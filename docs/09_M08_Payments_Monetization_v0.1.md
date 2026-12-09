# MÓDULO 08 — Pagos y monetización

**Versión:** 0.1  
**Estado:** definición funcional; proveedor de pago pendiente

## 1. Objetivo

Implementar la monetización de Bookly y permitir que los negocios
reciban pagos por sus servicios.

Se separan dos subsistemas:

1.  Suscripciones que los negocios pagan a Bookly.
2.  Pagos que los clientes realizan a los negocios por reservas.

## 2. Planes

| Característica            |      Free |       Pro |      Business |
|---------------------------|----------:|----------:|--------------:|
| Precio                    |    Gratis | Pendiente |     Pendiente |
| Sucursales                |         1 |         5 |            15 |
| Empleados activos         |         3 |        25 |           100 |
| Página pública            |        Sí |        Sí |            Sí |
| Reservas online           |        Sí |        Sí |            Sí |
| Reportes                  |   Básicos | Avanzados | Empresariales |
| Roles personalizados      |        No |        Sí |            Sí |
| Comparación de sucursales |        No |        Sí |            Sí |
| Exportaciones             | Limitadas |        Sí |            Sí |

Los precios Pro y Business quedan pendientes de investigación de mercado
y costes.

## 3. Prueba gratuita

Propuesta consolidada:

- 14 días de Pro.
- Comienza después de verificar correo y crear el primer negocio.
- No requiere tarjeta para iniciar.
- Se notifica con 7, 3 y 1 día de anticipación.
- Al finalizar, el negocio pasa a Free si no contrata.
- No se realiza cobro automático al terminar la prueba.
- Una prueba por cuenta propietaria.

La política de una suscripción Free por cuenta propietaria se considera
recomendación pendiente de validación comercial.

## 4. Facturación de Bookly

Los planes de pago tendrán modalidades mensual y anual.

La modalidad anual ofrecerá un descuento equivalente a dos
mensualidades.

Las suscripciones se renovarán automáticamente, salvo cancelación.

Cada negocio tendrá una suscripción independiente.

## 5. Cambios de plan

### Upgrade

- Se verifica el pago.
- Se actualizan límites.
- Se habilitan funcionalidades.
- El cambio se aplica tras confirmar el pago.
- Se calcula prorrateo cuando corresponda.

### Downgrade

- Se programa al final del período pagado.
- Se conservan datos y recursos.
- No se eliminan empleados ni sucursales.
- No se cancelan reservas automáticamente.
- Se impiden nuevas altas que excedan el límite.

## 6. Cancelaciones y pagos fallidos

La cancelación tendrá efecto al final del período pagado.

En caso de renovación fallida:

- Se notifica al propietario.
- Se permite actualizar el método de pago.
- Se realizarán hasta tres reintentos adicionales durante siete días,
  como política inicial propuesta.
- Se mantiene un período de gracia.
- Si no se paga, se pasa a Free.
- No se eliminan datos.

## 7. Pagos de reservas

Modalidades:

1.  Pagar en el establecimiento.
2.  Pagar un depósito.
3.  Pagar el importe completo.

La configuración podrá realizarse por sucursal y servicio.

## 8. Depósitos

Se permitirá configurar porcentajes entre 10% y 100%.

Ejemplo:

- Servicio: RD\$2,000.
- Depósito: 30%.
- Pago anticipado: RD\$600.
- Saldo pendiente: RD\$1,400.

No se permitirá cobrar más que el importe total.

## 9. Monedas

Monedas iniciales:

- DOP.
- USD.

La moneda será la de la sucursal. No se convertirán automáticamente
importes entre monedas.

Los reportes separarán monedas diferentes.

## 10. Pagos presenciales

Métodos iniciales:

- Efectivo.
- Tarjeta mediante terminal.
- Transferencia bancaria.

El personal autorizado podrá registrar importe, método, referencia y
observación.

Las transferencias podrán quedar pendientes de verificación.

## 11. Estados de pago

- No requerido.
- Pendiente.
- Pendiente de verificación.
- Parcialmente pagado.
- Pagado.
- Fallido.
- Parcialmente reembolsado.
- Reembolsado.

El estado financiero será independiente del estado de reserva.

## 12. Reembolsos

- Podrán ser parciales o completos.
- Requerirán autorización.
- Se registrará motivo, importe y responsable.
- Los pagos online se reembolsarán mediante el proveedor.
- Los reembolsos presenciales se registrarán manualmente.
- No se reembolsará más de lo recibido.
- Cancelar una reserva no implica reembolso automático.

## 13. Comprobantes

Incluirán:

- Identificador de transacción.
- Negocio y sucursal.
- Cliente.
- Reserva relacionada.
- Fecha.
- Importe y moneda.
- Método de pago.
- Estado.

El comprobante no sustituye automáticamente una factura fiscal.

## 14. Proveedores y liquidación

Se utilizará una arquitectura de adaptadores para no acoplar Bookly a un
proveedor.

Requisitos para seleccionar el proveedor inicial:

- Operación con negocios de República Dominicana.
- Soporte de DOP y USD según las condiciones del proveedor.
- Tarjetas compatibles.
- Webhooks.
- Consulta de transacciones.
- Reembolsos.
- Documentación.
- Condiciones comerciales viables.

Los pagos online de reservas se liquidarán directamente a los negocios
mediante la cuenta comercial que conecten con el proveedor. Bookly no
actuará como custodio de los fondos.

El proveedor definitivo aún no ha sido elegido.

## 15. Seguridad financiera

- No almacenar números completos de tarjeta ni CVV.
- Usar páginas de pago seguras o tokenización del proveedor.
- Proteger credenciales.
- Verificar firmas de webhooks.
- Usar idempotencia.
- No confiar solo en la respuesta del navegador.
- Verificar el resultado con el proveedor.
- No eliminar registros financieros.
- Auditar reembolsos.
- Aislar los datos de cada negocio.

## 16. Criterios de aceptación

- Planes Free, Pro y Business.
- Prueba gratuita.
- Suscripciones mensuales y anuales.
- Renovaciones.
- Cambios y cancelaciones.
- Pagos fallidos.
- Historial.
- Pagos online y presenciales.
- Depósitos y pagos completos.
- Pagos parciales.
- Reembolsos.
- Comprobantes.
- Webhooks e idempotencia.
- Separación financiera entre Bookly y los negocios.

## 17. Pendientes

- Precio de Pro y Business.
- Proveedor de suscripciones.
- Proveedor de pagos de reservas.
- Disponibilidad real de DOP/USD por proveedor.
- Comisiones y liquidaciones.
- Requisitos legales y fiscales en República Dominicana.
- Política definitiva de prueba por cuenta.
- Política de reintentos y período de gracia.
