# Plan de sesiones · Greenfield con IA

Propuesta para revisar en grupo. Dos sesiones por semana de 1 hora: **martes** (arrancar el tema y dejar a la IA trabajando) y **viernes** (revisar lo que ha hecho y cerrar). Si alguien falta a una, la transcripción y el resumen lo ponen al día.

El objetivo es aprender a montar un greenfield con IA en el que confiemos: reglas deterministas, harness, CI y flujo. El producto es la excusa.

| # | Fecha | Tema | Backlog |
|---|-------|------|---------|
| 1 | Mar 15 dic | Producto y decisiones: repaso de bootstraps de referencia ([bootstrap-2027](https://github.com/andonisan/bootstrap-2027) y otro de cliente), objetivo acotado, glosario, DoR/DoD, ciclo de vida de issues, Foundation vs Producto, monorepo vs multirepo, ADRs vs OpenSpec | Fase 0 |
| 2 | Vie 18 dic | Bootstrap Rust y linter extremo: warnings como errores, sin comentarios, complejidad | Fase 1 |
| 3 | Mar 22 dic | Hooks, CI y guardarraíles: main protegida, no borrar tests, zonas protegidas, AGENTS.md corto | Fase 1 |
| — | 25 dic – 6 ene | Pausa de Navidad | |
| 4 | Vie 8 ene | Arquitectura vertical slice y framework web: ADRs y esqueleto de API con health | Fase 2 |
| 5 | Mar 12 ene | Microservicios demo con contratos y datos fijos; alcance de la comparación | Fase 2 |
| 6 | Vie 15 ene | Frontend: elección de framework, DESIGN.md y harness del front | Fase 3 |
| 7 | Mar 19 ene | Dashboard de versiones e incompatibilidades | Fase 3 |
| 8 | Vie 22 ene | BDD y E2E: user journeys en Gherkin, métrica CRAP | Fase 3 |
| 9 | Mar 26 ene | Login: decisión de IdP e integración | Fase 4 |
| 10 | Vie 29 ene | Deploy end-to-end: IaC, CD y smoke tests | Fase 5 |
| 11 | Mar 2 feb | Flujo agéntico: comandos y skills, riesgo de PR, retrolog, telemetría humano vs agente, worktrees | Fase 6 |
| 12 | Vie 5 feb | Sandbox para agentes y retro final de la mentoría | Fase 6 |

## Antes de la sesión 1

- Pasar a Andoni vuestro usuario de GitHub para daros acceso.
- Leer el [backlog](https://github.com/andonisan/greenfield-kata/issues) (organizado por [fases](https://github.com/andonisan/greenfield-kata/milestones)) y comentar lo que falte o sobre.

## Decisiones abiertas (cada una acaba en un ADR)

- Monorepo o varios repos
- ADRs, OpenSpec o ambos
- Estructura de carpetas (vertical slice)
- Framework web de Rust
- Alcance de la comparación de contratos
- Framework de frontend (no Angular)
- Proveedor de identidad (Keycloak u otro)
- Destino del deploy
