# BOOKLY — Product Requirements Document (PRD)

**Versión:** 0.1  
**Estado:** Validado como primera definición del producto  
**Fecha de compilación:** 2 de diciembre de 2026

## 1. Visión del producto

Bookly será una plataforma SaaS multi-tenant para que negocios de
servicios administren sus operaciones y permitan a sus clientes reservar
citas por internet.

La plataforma permitirá gestionar negocios, múltiples sucursales,
empleados, servicios, disponibilidad, reservas, notificaciones, pagos y
reportes desde un entorno centralizado.

## 2. Problema que resuelve

Muchos negocios coordinan citas mediante mensajes, llamadas, hojas de
cálculo o calendarios separados. Esto dificulta controlar la
disponibilidad, coordinar profesionales, administrar sucursales, reducir
inasistencias y conocer el rendimiento del negocio.

Bookly centralizará estas operaciones y ofrecerá una página pública de
reservas para cada negocio.

## 3. Usuarios del producto

- Propietarios de negocios.
- Administradores.
- Gerentes.
- Recepcionistas.
- Profesionales que prestan servicios.
- Clientes que reservan citas.
- Equipo interno de administración de Bookly.

## 4. Principios del producto

1.  Multi-tenancy: los datos de cada negocio deben estar aislados.
2.  Multi-sucursal desde el inicio.
3.  Una cuenta puede administrar varios negocios.
4.  Los empleados pueden trabajar para varios negocios con una misma
    cuenta.
5.  Los clientes pueden reservar sin crear una cuenta obligatoriamente.
6.  Los clientes podrán crear una cuenta posteriormente.
7.  El negocio dispondrá de una página pública con plantillas
    prediseñadas y editables.
8.  El cliente podrá seleccionar un profesional concreto o cualquier
    profesional disponible.
9.  Los permisos podrán limitarse por sucursal.
10. Los estados de reserva y pago serán independientes.
11. La plataforma utilizará un modelo Freemium.

## 5. Alcance funcional

### Módulos

1.  Autenticación y cuentas.
2.  Negocios y sucursales.
3.  Empleados, roles y permisos.
4.  Catálogo de servicios y disponibilidad.
5.  Página pública y plantillas.
6.  Calendario y gestión de citas.
7.  Sistema de notificaciones.
8.  Pagos y monetización.
9.  Reportes y estadísticas.

## 6. Modelo de negocio

Bookly utilizará un modelo Freemium con tres planes:

| Característica            |      Free |       Pro |      Business |
|---------------------------|----------:|----------:|--------------:|
| Sucursales                |         1 |         5 |            15 |
| Empleados activos         |         3 |        25 |           100 |
| Página pública            |        Sí |        Sí |            Sí |
| Reservas online           |        Sí |        Sí |            Sí |
| Reportes                  |   Básicos | Avanzados | Empresariales |
| Roles personalizados      |        No |        Sí |            Sí |
| Comparación de sucursales |        No |        Sí |            Sí |
| Exportaciones             | Limitadas |        Sí |            Sí |

Los precios de Pro y Business quedan pendientes de investigación
comercial y validación de costes.

La prueba gratuita propuesta es de 14 días de Pro, después de verificar
el correo y crear el primer negocio. No se exige tarjeta para iniciar la
prueba.

## 7. Reservas públicas

- Cada negocio tendrá una dirección pública.
- El negocio podrá elegir una plantilla prediseñada y editarla.
- El cliente no necesitará una cuenta para reservar.
- Se podrá crear una cuenta posteriormente.
- El cliente seleccionará sucursal, servicio, fecha y hora.
- Podrá elegir un profesional específico o cualquier profesional
  disponible.
- La disponibilidad se validará en el backend.

## 8. Sucursales y monedas

Cada sucursal tendrá sus propios datos de contacto y horarios por día.
Se permitirán operaciones de 24 horas y horarios que crucen la
medianoche.

Las monedas iniciales serán DOP y USD. Cada negocio tendrá una moneda
principal predeterminada y se permitirá sobrescribirla por sucursal.

## 9. Seguridad y privacidad

- Aislamiento entre negocios.
- Control de acceso basado en roles y permisos.
- Alcance por sucursal.
- Protección de credenciales y enlaces de seguridad.
- Acceso de empleados únicamente a los datos de clientes necesarios para
  atender reservas.
- Verificación de webhooks de pagos.
- Auditoría de operaciones sensibles.

## 10. Indicadores de éxito

- Negocios registrados y activos.
- Conversión de prueba a plan de pago.
- Reservas creadas y completadas.
- Reducción de cancelaciones e inasistencias.
- Uso de sucursales y empleados.
- Retención de negocios.
- Ingresos recurrentes de Bookly.

## 11. Fuera del alcance inicial

- WhatsApp y notificaciones push.
- Predicciones avanzadas con IA.
- Nómina y cálculo de salarios.
- Sistema completo de contabilidad fiscal.
- Microservicios desde el primer lanzamiento.
- Aplicaciones móviles nativas.

## 12. Criterio de finalización del PRD

El PRD establece el alcance y la dirección del producto. Los detalles de
implementación se definirán en los documentos de cada módulo, decisiones
transversales y arquitectura técnica.
