# MÓDULO 09 — Reportes y estadísticas

**Versión:** 0.1  
**Estado:** definición funcional

## 1. Objetivo

Proporcionar analítica a los negocios y al equipo interno de Bookly.

Habrá dos áreas independientes:

1.  Estadísticas de cada negocio.
2.  Estadísticas globales de la plataforma.

## 2. Dashboard del negocio

Indicadores:

- Total de reservas.
- Confirmadas.
- Completadas.
- Canceladas.
- Inasistencias.
- Clientes nuevos.
- Clientes recurrentes.
- Ingresos registrados.
- Pagos pendientes.
- Tasa de inasistencia.

Se podrá filtrar por período y sucursal, comparar períodos y visualizar
tendencias.

## 3. Reservas

Reportes de:

- Reservas por estado.
- Reservas por día, semana y mes.
- Horarios de mayor demanda.
- Cancelaciones.
- Inasistencias.
- Reservas por sucursal.
- Reservas por empleado.
- Reservas por servicio.

## 4. Finanzas

Indicadores:

- Cobros brutos.
- Reembolsos.
- Cobros netos.
- Pagos pendientes.
- Ingresos por sucursal.
- Ingresos por servicio.
- Métodos de pago.

Solo se considerarán cobrados los pagos confirmados.

Los importes DOP y USD se presentarán por separado, sin sumas directas
ni conversiones ficticias.

## 5. Servicios

- Servicios más reservados.
- Servicios menos reservados.
- Ingresos por servicio.
- Reservas completadas.
- Cancelaciones por servicio.
- Demanda por sucursal.

## 6. Empleados

- Reservas asignadas.
- Reservas completadas.
- Cancelaciones.
- Inasistencias.
- Servicios realizados.
- Ingresos asociados a servicios atendidos.
- Ocupación de agenda.
- Horarios de mayor actividad.

Los ingresos asociados no equivalen automáticamente a comisiones o
salarios. Nómina y comisiones quedan fuera del MVP.

## 7. Sucursales

Comparación de:

- Reservas.
- Completadas.
- Cancelaciones.
- Inasistencias.
- Cobros.
- Servicios más solicitados.
- Clientes atendidos.
- Ocupación.

Se respetarán las monedas por sucursal.

## 8. Clientes

- Clientes nuevos.
- Clientes recurrentes.
- Frecuencia de visitas.
- Reservas por cliente.
- Clientes inactivos.
- Historial de visitas.

La clasificación se realizará dentro del negocio. No se compartirán
datos personales entre negocios.

## 9. Filtros

Períodos predeterminados:

- Hoy.
- Ayer.
- Últimos 7 días.
- Últimos 30 días.
- Este mes.
- Mes anterior.
- Este año.
- Personalizado.

Filtros adicionales:

- Sucursal.
- Empleado.
- Servicio.
- Estado.
- Método de pago.
- Moneda.

Las fechas respetarán la zona horaria de la sucursal.

## 10. Exportaciones

Formatos:

- CSV.
- XLSX.
- PDF.

Las exportaciones respetarán filtros y permisos. Los informes grandes
podrán generarse en segundo plano.

## 11. Dashboard administrativo de Bookly

Indicadores:

- Negocios registrados.
- Negocios activos.
- Nuevos negocios.
- Negocios suspendidos/cancelados.
- Usuarios registrados y activos.
- Negocios por plan.
- Negocios por país.
- Pruebas gratuitas.
- Conversiones.
- Renovaciones.
- Cancelaciones.
- Pagos fallidos.
- Ingresos de suscripciones.
- MRR y ARR.

Esta área será exclusiva del equipo autorizado de Bookly.

Los pagos de clientes a negocios no se contabilizarán como ingresos de
Bookly.

## 12. Definiciones de métricas

**Tasa de cancelación:** reservas canceladas divididas entre reservas
creadas en el período, utilizando la misma cohorte.

**Tasa de inasistencia:** reservas marcadas NoShow divididas entre
reservas confirmadas cuyo horario ya transcurrió.

**Tasa de ocupación:** tiempo reservado dividido entre tiempo disponible
programado, excluyendo bloqueos ajenos a la operación.

**Clientes recurrentes:** clientes con al menos dos reservas completadas
durante el período de análisis.

**Conversión de prueba:** negocios que pasan de prueba a suscripción
pagada divididos entre las pruebas que finalizaron en el período.

**MRR:** valor mensual equivalente de suscripciones pagadas activas,
excluyendo impuestos, reembolsos y pagos únicos.

**ARR:** MRR multiplicado por doce; es una métrica anualizada, no el
importe efectivamente cobrado.

## 13. Disponibilidad por plan

| Funcionalidad             | Free     | Pro       | Business  |
|---------------------------|----------|-----------|-----------|
| Dashboard general         | Sí       | Sí        | Sí        |
| Estadísticas de reservas  | Básicas  | Completas | Completas |
| Reportes financieros      | Básicos  | Completos | Completos |
| Servicios más solicitados | Sí       | Sí        | Sí        |
| Rendimiento de empleados  | Básico   | Completo  | Completo  |
| Comparación de sucursales | No       | Sí        | Sí        |
| Análisis de clientes      | Básico   | Completo  | Completo  |
| CSV/XLSX/PDF              | Limitado | Sí        | Sí        |
| Reportes empresariales    | No       | No        | Sí        |

## 14. Seguridad y rendimiento

- Aislamiento por negocio.
- Permisos por rol y sucursal.
- Datos personales mínimos.
- Consultas optimizadas.
- Agregaciones cuando el volumen lo requiera.
- Exportaciones protegidas y enlaces temporales.
- Indicar la fecha de última actualización si no es en tiempo real.

## 15. Criterios de aceptación

- Dashboard del negocio.
- Reportes de reservas, finanzas, servicios, empleados, sucursales y
  clientes.
- Filtros.
- Exportaciones.
- Dashboard interno de Bookly.
- Estadísticas de suscripciones.
- MRR y ARR.
- Separación de monedas.
- Aislamiento y permisos.

## 16. Futuras versiones

- Pronósticos de ingresos.
- Recomendaciones automáticas.
- Detección de patrones.
- Rentabilidad avanzada.
- Informes personalizados.
- Integraciones de Business Intelligence.
- Comparaciones anónimas entre negocios.
