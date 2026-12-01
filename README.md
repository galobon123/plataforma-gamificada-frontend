# Plataforma Gamificada · Frontend

> Copia para portafolio del frontend del **Trabajo Práctico Integrador 2026**
> (Programación IV + Metodología de Sistemas II, Tecnicatura Universitaria en Programación, UTN FRC).
> El repositorio original es privado de la organización de la cátedra. Esta copia es un snapshot
> sin historial, con la infraestructura interna y los datos personales reemplazados por placeholders.

Repos relacionados de la misma plataforma:
[sandbox](https://github.com/galobon123/plataforma-gamificada-sandbox) ·
[community](https://github.com/galobon123/plataforma-gamificada-community)

---

## Qué es

El frontend único de una plataforma de aprendizaje gamificado: login y onboarding, cursos y
comisiones, desafíos teóricos y prácticos, banco de XP y monedas, marketplace, ranking con podio 3D,
roadmap, tutor IA, chat, notificaciones, backoffice y la comunidad por cohorte. Lo construyeron más
de cien alumnos organizados en equipos, cada uno dueño de una *feature*.

**Arquitectura**
- **Angular 22** standalone, **zoneless** y con **Signals**: `httpResource` para las lecturas y
  comandos imperativos para las mutaciones.
- **Vertical slices** en `src/app/features/`: cada dominio tiene sus `pages/`, `ui/`, `data-access/`
  y rutas lazy-loaded.
- `core/` con el HTTP genérico, interceptores funcionales (auth, conversión snake/camel case,
  logging) y manejo global de errores.
- Una librería de componentes compartida (`@2026-p4-fe/ui`), i18n en es, en y pt, y tests con
  **Vitest** y **Playwright**.

## Mi participación

Trabajé en la feature **Community** (`src/app/features/community/`), sobre el backend
[community](https://github.com/galobon123/plataforma-gamificada-community), con **18 commits** en
`main`:

- **Bandeja de moderación** (HU-C6.2): la página bajo la comunidad de la cohorte, su data-access, el
  diálogo de decisión y el aviso de contenido oculto. Recorta los reportes largos, muestra el último
  cambio de moderación y sigue el estado actual del contenido.
- **Pantalla de moderación unificada**, con pestañas de reportes, auditoría y moderadores, y links de
  vuelta desde la bandeja y el panel de moderadores.
- **Modal de reporte** y botón de reportar en preguntas y respuestas del hilo. El reporte se envía una
  sola vez aunque se haga doble clic. El modal avisa que una decisión cierra todos los reportes
  pendientes del mismo contenido.
- **Mejoras del hilo**: el cuerpo se renderiza como Markdown, no se puede votar el contenido propio,
  los hilos ocultos se etiquetan «OCULTO», los alumnos moderadores ven el link a moderación, y hay un
  link de vuelta en el editor de preguntas.
- Textos de i18n de todo lo anterior en español, inglés y portugués.

## Cómo correrlo

> La librería `@2026-p4-fe/ui` se publica en el GitHub Packages privado de la organización de la
> cátedra. Sin acceso a esa organización, `npm install` no la puede descargar y la app no compila.
> El repo queda como muestra del código.

Con acceso:

```bash
npm run auth        # configura el token de GitHub Packages e instala dependencias
npm start           # ng serve con el proxy local
npm test            # Vitest
```

[PROXY.md](PROXY.md) explica cómo apuntar el front a un microservicio local.

## Documentación

- [README original de la cátedra](docs/README-original.md)
- [Guía del proxy](PROXY.md)
- [Producto](PRODUCT.md)

## Créditos

El frontend fue un trabajo colectivo de todos los equipos de alumnos y de la cátedra de la UTN FRC.
Esta copia solo busca mostrar mi aporte. El código pertenece a sus autores.
