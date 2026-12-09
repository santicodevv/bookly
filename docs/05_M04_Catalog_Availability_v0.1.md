# MÓDULO 04 — Catálogo de servicios y disponibilidad

**Versión:** 0.1  
**Estado:** consolidación funcional; detalles específicos pendientes de
revisión

## 1. Objetivo

Permitir que cada negocio configure los servicios que ofrece y determine
cuándo pueden reservarse en cada sucursal y con qué profesionales.

## 2. Catálogo del negocio

El catálogo pertenecerá al negocio. Podrá incluir:

- Servicios.
- Categorías.
- Descripción.
- Duración.
- Precio.
- Moneda.
- Estado activo/inactivo.
- Imagen opcional.
- Requisitos o instrucciones para el cliente.

Los servicios podrán habilitarse en una o varias sucursales.

## 3. Configuración por sucursal

Cada sucursal podrá tener configuraciones comerciales y operativas
propias para los servicios, incluyendo disponibilidad, precio y moneda
cuando se habilite una sobrescritura.

La moneda predeterminada será la de la sucursal, heredada de la moneda
principal del negocio salvo que se haya configurado otra.

Los cambios de precio o descripción no deberán modificar los datos
históricos de reservas ya creadas.

## 4. Profesionales y servicios

Un servicio podrá estar asociado a uno o varios profesionales.

La disponibilidad de un servicio dependerá de que exista al menos un
profesional habilitado y disponible en la sucursal y horario
seleccionados, salvo que el negocio permita servicios sin profesional
asignado.

La regla final de asignación de profesionales deberá validarse durante
el diseño de disponibilidad.

## 5. Motor central de disponibilidad

Existirá un único motor de disponibilidad utilizado por:

- Página pública.
- Calendario administrativo.
- Creación manual de reservas.
- Reprogramaciones.
- Confirmación de reservas.

El frontend no será responsable de decidir si un horario está libre. El
backend realizará la validación final.

## 6. Factores de disponibilidad

El motor considerará como mínimo:

- Horarios de apertura de la sucursal.
- Horarios de trabajo del profesional.
- Servicios que puede realizar.
- Descansos y pausas.
- Vacaciones y permisos aprobados.
- Bloqueos de agenda.
- Reservas existentes.
- Retenciones temporales de horarios.
- Zona horaria de la sucursal.
- Duración del servicio.

Se permitirán horarios nocturnos y operaciones de 24 horas.

No se configurarán tiempos de desplazamiento entre sucursales, según la
decisión tomada.

## 7. Conflictos y concurrencia

La disponibilidad mostrada al cliente puede cambiar antes de confirmar
la reserva. Por ello, el backend deberá volver a validar el horario al
crear o confirmar una reserva.

Se deberán impedir reservas solapadas para un mismo profesional.

El diseño técnico evaluará restricciones de base de datos de PostgreSQL
para proteger contra condiciones de carrera.

## 8. Criterios de aceptación

- El negocio puede crear, editar y desactivar servicios.
- Los servicios pueden habilitarse por sucursal.
- Los profesionales pueden asociarse a los servicios que realizan.
- La duración y precio se utilizan para calcular la reserva.
- La disponibilidad respeta horarios y ausencias.
- Se admiten horarios que cruzan medianoche y sucursales 24/7.
- No se ofrecen horarios ocupados.
- El backend valida nuevamente al reservar.
- No se permiten reservas solapadas para el mismo profesional.

## 9. Pendientes de definición

Este documento consolida el alcance conocido; la especificación original
detallada de M04 no pudo recuperarse íntegramente.

Queda por cerrar:

- Campos definitivos del servicio.
- Variantes y complementos.
- Duraciones variables.
- Buffers de preparación/limpieza, si se necesitan.
- Reglas de precio por sucursal.
- Servicios grupales o con capacidad.
- Reglas de disponibilidad cuando un servicio requiere varios
  profesionales.
- Antelación mínima y máxima para reservar.
- Intervalos de generación de horarios.
