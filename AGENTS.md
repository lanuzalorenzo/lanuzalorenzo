# Guía para agentes: perfil público (lanuzalorenzo)

README de perfil de GitHub: una tarjeta de presentación, no la biografía ni el archivo de proyectos.

## Contenido

- La fuente única de trayectoria, stack, formación y certificaciones es la web personal: <https://lanuzalorenzo.github.io>. Aquí solo posicionamiento, proyectos y enlaces; no dupliques el contenido largo.
- Mantén la tabla de proyectos y estados alineada con el portfolio; no presentes un diseño o un runbook preparado como validación.
- Enlaces clave: [guía de lectura](https://github.com/lanuzalorenzo/portfolio-ciberseguridad-lorenzo/blob/main/docs/guia-de-lectura.md) y [CV ATS](https://lanuzalorenzo.github.io/assets/cv/lanuza-lorenzo-cv.pdf). Si cambian sus rutas, actualízalos.
- `main` exige PR, los checks de CI y rama actualizada; solo el propietario fusiona, salvo las PRs de Dependabot de parche y minor, que fusiona el flujo automático si pasan los checks. La línea base pública se aplica sin excepción: Gitleaks sobre el historial completo, Dependabot con auto-merge de parche y minor, política de eventos para `pull_request_target`, permisos mínimos y `main` protegida.

## Estilo

- El estándar editorial completo —español claro, apertura llana, jerga y claridad que no cambia lo que se afirma— está en el [contrato del portfolio](https://github.com/lanuzalorenzo/portfolio-ciberseguridad-lorenzo/blob/main/AGENTS.md). En este README: estados explícitos (Validado · Parcial · Runbook preparado · Diseño · Pendiente), sin secretos, datos personales sensibles, rutas locales del equipo (prefijos de directorio personal o `~`) ni menciones o enlaces a repositorios privados en archivos nuevos, modificados o commits nuevos; la exposición histórica se documenta sin reescribir para ocultar errores. Antes de abrir o publicar un cambio se revisa el historial completo.

## Verificación

```bash
gitleaks detect --source . --redact --verbose --exit-code 2
```

Los enlaces relativos y sus anclas, y la cabecera y los estados de la documentación, los comprueban las acciones compartidas de [`core`](https://github.com/lanuzalorenzo/core) desde `.github/workflows/ci.yml`; aquí queda el escaneo de secretos sobre el historial completo.

## Commits

Formato: `type(scope): imperative summary in English`. Scopes: `profile`, `deps`, `repo`. Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`. Asunto imperativo, conciso y en inglés. El título de la PR y el commit de squash siguen el mismo formato; Dependabot se normaliza a `chore(deps): bump ...`.
