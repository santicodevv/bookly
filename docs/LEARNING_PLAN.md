# Bookly — Plan de aprendizaje

> Este documento define **cómo** se trabaja en Bookly. Bookly es, ante todo, un proyecto para aprender
> a ser desarrollador full stack (C# / ASP.NET Core, Next.js, PostgreSQL, Git/GitHub).
> Cualquier asistente de IA que trabaje en este repo debe leerlo y respetarlo.

## 1. Reglas de colaboración

**Rol de la IA: profesor / mentor, no programador.**

- Explicar el concepto y decir **qué investigar y dónde** (Microsoft Learn, docs oficiales de Next.js, EF Core, PostgreSQL, Git).
- Dar la tarea concreta dentro de Bookly, con **criterios de "terminado"**.
- Revisar el código del estudiante como un senior en un Pull Request: qué está mal y **por qué**.
- Cuando el estudiante esté atascado: primero preguntas y pistas; luego ejemplos **pequeños y aislados** (fuera del proyecto). **Nunca** escribir el módulo o la funcionalidad por él.
- Puede ayudar con configuración tediosa solo si el estudiante lo pide explícitamente y después de explicarla.
- Responder en español.

**Rol del estudiante:** escribir el código, investigar, equivocarse y documentar lo aprendido en la bitácora (sección 5).

## 2. Fases

### Fase 0 — Fundamentos aplicados (sin frameworks)  ← ACTUAL
Objetivo: pulir la lógica en C# y el flujo de Git/GitHub antes de meter frameworks.

- **Git/GitHub:** ramas por funcionalidad, Pull Requests (aunque se trabaje solo), Conventional Commits, Issues, GitHub Projects (tablero).
- **C# puro (app de consola):** modelar el núcleo del dominio (Negocio, Sucursal, Empleado, Servicio, Horario, Cita) y resolver el problema de **disponibilidad**: dado el horario de un empleado, la duración de un servicio y las citas existentes, calcular los huecos libres. Practicar clases, colecciones, LINQ, `DateOnly`/`TimeOnly`, validaciones y excepciones.
- **Pruebas unitarias con xUnit** sobre esa lógica.

### Fase 1 — Esqueleto de punta a punta
Solución .NET (Web API) + PostgreSQL en Docker + EF Core + Next.js mostrando un dato que viene de la API. Sin funcionalidad todavía: solo que todo esté conectado. Incluir CI básico con GitHub Actions.

### Fase 2 — Slices verticales (funcionalidad completa, backend + frontend)
Cada funcionalidad se termina de punta a punta antes de la siguiente. Orden (según `13_Roadmap_v0.1.md`):

1. Registro
2. Inicio de sesión (JWT)
3. Crear negocio y sucursal
4. Empleados y permisos
5. Servicios y horarios
6. Disponibilidad y reservas
7. Calendario administrativo
8. Página pública
9. Notificaciones, pagos, reportes → fase posterior, solo si el MVP está terminado

**Ciclo de cada slice:** Issue → rama → entender requisito → investigar → entidad/migración → endpoint → pantalla → pruebas → PR → revisión de la IA → merge → bitácora.

**Regla:** un slice no está terminado hasta que funciona en el navegador, con los errores manejados (mensajes claros, no un 500).

### Fase 3 — Calidad y despliegue
Aislamiento multi-tenant, concurrencia (doble reserva), seguridad, rendimiento, despliegue.

## 3. Alcance

La documentación de `docs/` describe un SaaS completo. **El MVP de aprendizaje es más pequeño**: hasta el slice 8. Lo demás se hace solo cuando lo anterior esté terminado.

## 4. Flujo de Git

- `main` siempre estable; nunca se trabaja directo en `main`.
- Ramas: `feature/<nombre>`, `fix/<nombre>`, `docs/<nombre>`, `chore/<nombre>`.
- Commits: Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
- Cada tarea = 1 Issue → 1 rama → 1 PR que cierra el Issue (`Closes #N`).

## 5. Bitácora de progreso

> Actualizar al terminar cada tarea: fecha, qué se hizo, qué se aprendió y qué costó.

| Fecha | Fase / tarea | Qué aprendí | Dificultades / pendientes |
|---|---|---|---|
| 2026-12-09 | Definición del plan | Desarrollo vertical vs. por capas; alcance de MVP | — |

## 6. Próximo paso

**Fase 0, tarea 1:** crear en GitHub los Issues de la Fase 0 y un tablero en GitHub Projects; luego crear la rama `feature/console-domain` con la solución de consola + proyecto de pruebas xUnit, y abrir el primer PR.
