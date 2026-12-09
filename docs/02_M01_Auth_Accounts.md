# MÓDULO 01 — Autenticación y cuentas

**Versión:** consolidación de decisiones; versión original no
recuperada  
**Estado:** definición funcional consolidada

## 1. Objetivo

Permitir que una persona cree y administre una cuenta Bookly, verifique
su correo, acceda de forma segura y gestione uno o varios negocios.

## 2. Registro de cuenta

### Campos obligatorios confirmados

- Nombre.
- Teléfono.
- Correo electrónico.
- Contraseña.

El correo deberá ser único en el sistema. La normalización de correo y
teléfono se definirá técnicamente.

## 3. Registro de negocio

### Información inicial obligatoria

- Nombre comercial.
- Categoría o tipo de negocio.
- País.
- Zona horaria.
- Moneda principal.

La cuenta propietaria podrá administrar varios negocios.

## 4. Verificación del correo

La prueba gratuita no comenzará al enviar el formulario, sino después de
verificar el correo electrónico.

Reglas:

1.  Al registrarse se enviará un enlace de verificación.
2.  El enlace tendrá una validez de 10 minutos.
3.  Será de un solo uso.
4.  El token será seguro y no predecible.
5.  Al utilizarlo correctamente, quedará invalidado.
6.  Se permitirá solicitar un nuevo enlace.
7.  No se activará la prueba gratuita antes de verificar el correo.

La verificación del teléfono no será obligatoria inicialmente; queda
como propuesta para una versión futura.

## 5. Contraseñas

Requisitos confirmados:

- Más de 8 caracteres.
- Al menos una letra mayúscula.
- Al menos una letra minúscula.
- Al menos un carácter especial.

La política definitiva de longitud máxima, listas de contraseñas
comprometidas, bloqueo por intentos y protección contra fuerza bruta se
concretará en el diseño de seguridad.

Las contraseñas se almacenarán mediante un algoritmo de hashing
adaptativo apropiado; nunca en texto plano ni mediante cifrado
reversible.

## 6. Recuperación de contraseña

1.  El usuario solicita recuperación mediante su correo.
2.  Bookly genera un token seguro.
3.  El enlace será válido durante 10 minutos.
4.  Será de un solo uso.
5.  Tras cambiar la contraseña, el token quedará invalidado.
6.  La respuesta pública no deberá revelar si un correo está registrado.

## 7. Negocios y dirección pública

La dirección pública se generará automáticamente a partir del nombre
comercial, usando un identificador legible (slug).

Ejemplo conceptual: `bookly.com/bella-beauty`.

El propietario podrá modificar el slug si está disponible.

Si se cambia después de publicar la página, el slug anterior deberá
redirigir al nuevo para evitar enlaces rotos.

## 8. Sesiones y seguridad

Requisitos funcionales:

- Cierre de sesión.
- Revocación de sesiones cuando corresponda.
- Protección de endpoints privados.
- Limitación de intentos de autenticación.
- Respuestas sin contraseñas, hashes ni tokens.
- Registro de eventos de seguridad importantes.

La estrategia concreta de cookies, tokens, refresh tokens y
almacenamiento seguro se definirá en el diseño de autenticación del
backend.

## 9. Criterios de aceptación

- Se puede crear una cuenta con los campos obligatorios.
- No se permite duplicar el correo.
- El correo se verifica antes de activar la prueba.
- Los enlaces vencen a los 10 minutos y son de un solo uso.
- Se puede recuperar la contraseña.
- Se puede crear más de un negocio con una cuenta.
- El slug se genera automáticamente y puede modificarse.
- Las contraseñas cumplen la política establecida.

## 10. Pendientes técnicos

- Elegir el mecanismo de autenticación de ASP.NET Core.
- Definir cookies seguras o estrategia de tokens.
- Definir política de sesiones y revocación.
- Definir límites de intentos y recuperación.
- Definir unicidad y normalización de correo y teléfono.
