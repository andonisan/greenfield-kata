# greenfield-kata

Kata para practicar cómo arrancar un proyecto greenfield con IA en el que podamos confiar: reglas deterministas, linters estrictos, hooks, CI y un flujo de trabajo con agentes. El producto es la excusa.

**Producto:** un dashboard acotado que muestra qué versión de cada microservicio hay en cada entorno y si son compatibles para hacer release. Primero con datos fijos, después con login y desplegado de punta a punta.

**Stack:** backend en Rust. El frontend, el login y el resto se deciden con ADRs.

- [Tablero del proyecto](https://github.com/users/andonisan/projects/2)
- [Backlog](https://github.com/andonisan/greenfield-kata/issues), ordenado por [fases](https://github.com/andonisan/greenfield-kata/milestones)
- [Plan de sesiones](docs/plan-sesiones.md)

## Referencias

- [bootstrap-2027](https://github.com/andonisan/bootstrap-2027): repo de partida con harness completo (arranque y CI con un comando, salud con suelos que solo suben, especificaciones Gherkin, SBOM).
