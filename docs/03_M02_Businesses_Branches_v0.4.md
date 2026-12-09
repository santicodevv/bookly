# MÓDULO 02 — Negocios y sucursales

**Versión:** 0.4  
**Estado:** decisiones funcionales consolidadas

## 1. Objetivo

Permitir que cada propietario administre uno o varios negocios y que
cada negocio pueda operar múltiples sucursales desde el inicio.

## 2. Negocios

Cada negocio tendrá:

- Identificador.
- Propietario y membresías de usuarios.
- Nombre comercial.
- Categoría.
- País.
- Zona horaria de referencia.
- Moneda principal.
- Página pública y slug.
- Configuración general.
- Suscripción independiente.

Una cuenta podrá administrar varios negocios.

## 3. Sucursales

Cada sucursal tendrá:

- Nombre.
- Dirección.
- Teléfono propio.
- Correo de contacto propio.
- Zona horaria.
- Moneda configurada.
- Horarios por día de la semana.
- Estado activo/inactivo.
- Configuración de reservas.
- Servicios y profesionales asignados.

Los datos de contacto de una sucursal serán independientes de los datos
generales del negocio.

## 4. Horarios

- Se podrán configurar horarios diferentes por día.
- Se permitirá que una sucursal opere 24 horas.
- Se permitirán horarios nocturnos que crucen la medianoche.
- Se podrán definir cierres y excepciones.
- El cálculo de disponibilidad respetará la zona horaria de la sucursal.

## 5. Copiar configuración

Al crear una sucursal, el propietario podrá copiar la configuración de
otra sucursal.

La copia podrá incluir horarios y configuraciones operativas
seleccionadas. Los identificadores, reservas e historial no se copiarán.

## 6. Calendario multi-sucursal

Los empleados podrán consultar en un calendario unificado las sucursales
a las que estén asignados, respetando sus permisos.

El calendario deberá permitir identificar a qué sucursal pertenece cada
reserva.

## 7. Monedas

Monedas iniciales:

- DOP — Peso dominicano.
- USD — Dólar estadounidense.

Regla definida: cada negocio tendrá una moneda principal predeterminada,
pero cada sucursal podrá sobrescribirla.

No se mezclarán importes de monedas diferentes en los reportes sin una
conversión explícita y documentada.

## 8. Zona horaria y reservas futuras

Recomendación aceptada:

- Cada sucursal tendrá una zona horaria IANA.
- Los instantes se almacenarán en UTC.
- La hora local acordada con el cliente se conservará para reservas
  futuras cuando se cambie la zona horaria de la sucursal.
- Se recalculará el instante UTC correspondiente.
- Se notificará a los afectados cuando corresponda.
- Las reservas históricas no se modificarán.

## 9. Límites por plan

| Plan     | Sucursales máximas |
|----------|-------------------:|
| Free     |                  1 |
| Pro      |                  5 |
| Business |                 15 |

## 10. Criterios de aceptación

- Un negocio puede tener varias sucursales dentro de su límite.
- Cada sucursal tiene contacto propio.
- Cada sucursal tiene horarios por día.
- Se admiten operaciones 24/7 y horarios que cruzan medianoche.
- Se puede copiar configuración.
- Los empleados ven las sucursales autorizadas en un calendario
  unificado.
- La moneda puede heredarse del negocio o sobrescribirse por sucursal.
- Los cambios de zona horaria respetan la política de reservas futuras e
  históricas.
- Los límites del plan se aplican al crear sucursales.

## 11. Pendientes

- Definir el proveedor de geocodificación/direcciones.
- Definir validaciones de dirección.
- Definir reglas para sucursales inactivas.
- Definir el flujo exacto de publicación y cambio de slug por negocio.
