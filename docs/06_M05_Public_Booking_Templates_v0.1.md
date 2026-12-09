# MÓDULO 05 — Página pública de reservas y plantillas

**Versión:** 0.1  
**Estado:** consolidación de decisiones confirmadas

## 1. Objetivo

Proporcionar a cada negocio una página pública de reservas que pueda
compartir con sus clientes, sin que estos tengan que crear una cuenta
obligatoriamente.

## 2. Página pública automática

Cada negocio tendrá una página pública propia, asociada a un slug único.

La página presentará información comercial, sucursales, servicios y el
flujo de reservas.

## 3. Plantillas prediseñadas y editables

Bookly incluirá plantillas predeterminadas para que el negocio pueda
elegir una y personalizarla.

El propietario podrá editar:

- Colores.
- Imágenes.
- Textos.
- Secciones.
- Información comercial.
- Presentación de servicios.
- Información de sucursales.

El contenido del negocio estará separado de la plantilla para permitir
cambiar el diseño sin perder información.

## 4. Publicación

La página tendrá un estado de borrador y otro publicado.

Los cambios podrán revisarse antes de publicarse.

La dirección pública será compartible.

Si el slug cambia, se conservará una redirección desde el anterior
cuando corresponda.

## 5. Flujo de reserva pública

Flujo propuesto:

1.  El cliente abre la página del negocio.
2.  Selecciona una sucursal.
3.  Selecciona un servicio.
4.  Selecciona un profesional específico o “cualquier profesional
    disponible”.
5.  Selecciona una fecha.
6.  Consulta horarios disponibles.
7.  Selecciona un horario.
8.  Introduce los datos solicitados.
9.  Selecciona modalidad de pago cuando aplique.
10. Confirma la reserva o completa el pago requerido.
11. Recibe confirmación.

## 6. Reservas sin registro obligatorio

Decisión confirmada:

- El cliente podrá reservar sin crear una cuenta.
- Se solicitarán los datos mínimos necesarios para gestionar la reserva.
- Podrá crear una cuenta posteriormente.
- La creación posterior de cuenta no deberá duplicar reservas ni exponer
  datos de otros negocios.
- La vinculación de reservas con una cuenta deberá verificarse de forma
  segura.

## 7. Selección de profesional

El cliente podrá:

- Elegir un profesional específico.
- Elegir cualquier profesional disponible.

Cuando elija cualquier profesional, el backend determinará qué
profesionales pueden atender el servicio y horario.

No se expondrán datos internos de otros negocios.

## 8. Experiencia y accesibilidad

Recomendaciones de producto:

- Diseño adaptable a móviles.
- Flujo de reserva simple.
- Mensajes claros cuando no haya disponibilidad.
- Accesibilidad de formularios.
- Rendimiento optimizado.
- Metadatos para compartir y SEO.
- Presentación clara de precio, moneda, duración y ubicación.

## 9. Criterios de aceptación

- Cada negocio dispone de página pública.
- Se puede elegir una plantilla prediseñada.
- Se pueden editar colores, imágenes, textos y secciones.
- La página muestra servicios y sucursales.
- Se puede compartir la dirección.
- El cliente puede reservar sin cuenta.
- Se puede crear una cuenta después.
- Se puede elegir un profesional o cualquier profesional disponible.
- La disponibilidad proviene del motor central.
- La página respeta la moneda y zona horaria de la sucursal.

## 10. Pendientes

- Definir el editor visual y sus límites.
- Definir biblioteca de plantillas iniciales.
- Definir dominios personalizados.
- Definir contenido SEO y metadatos.
- Definir qué campos del cliente serán obligatorios.
- Definir políticas de privacidad y consentimiento en el formulario.
