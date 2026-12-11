# Petición del cliente: panel de compatibilidad de releases

> **Cliente ficticio.** Nubaria Logística no existe: es un cliente inventado para este kata. La petición está escrita como nos llegaría de un cliente real, con sus huecos y ambigüedades, para que el grupo la analice, la debata y la convierta en backlog.

**De:** Equipo de Plataforma, Nubaria Logística
**Asunto:** Solicitud de propuesta para un panel de compatibilidad de releases
**Versión:** 0.2 (borrador para discusión)

---

## 1. Quiénes somos

Nubaria Logística gestiona el transporte y la entrega de paquetería en el norte de la península. Nuestra plataforma tiene unos veinte microservicios, cada uno en su propio repositorio y desplegado por su equipo. Tenemos tres entornos: desarrollo, preproducción y producción.

## 2. El problema

Antes de cada release alguien tiene que revisar a mano qué versión de cada servicio hay en cada entorno y si los servicios que se hablan entre sí siguen entendiéndose. Lo hacemos con una hoja de cálculo que nadie mantiene al día.

En los últimos seis meses hemos tenido tres incidentes en producción por subir un servicio que cambiaba un contrato del que dependía otro. En los tres casos la información para evitarlo existía, pero repartida entre repositorios y personas.

## 3. Qué pedimos

Un panel web donde, antes de una release, cualquiera del equipo pueda ver de un vistazo:

- qué versión de cada servicio está desplegada en cada entorno,
- qué servicios dependen de cuáles y por qué contrato,
- si subir una versión concreta a un entorno rompería a alguien.

Queremos empezar pequeño. Para la primera entrega nos vale con que el panel funcione con datos de ejemplo cargados de forma fija (sección 7). Conectarlo a nuestros repositorios y pipelines vendrá después.

## 4. Reglas de negocio

Son las reglas que el panel tiene que respetar. Las hemos numerado para poder referirnos a ellas. Los números no se reutilizan ni se reordenan: las reglas añadidas en esta versión (BR-018 a BR-021) están en el apartado que les toca, aunque su número sea más alto.

### Servicios y versiones

- **BR-001.** Cada servicio tiene un identificador único y un equipo responsable.
- **BR-002.** Las versiones siguen Semantic Versioning (`MAJOR.MINOR.PATCH`). Una versión con otro formato no se usa para ningún cálculo: el panel la muestra tal como viene, marcada como **error de datos**, en el lugar del estado. Todo lo que dependa de ese dato se trata como información que falta (BR-010).
- **BR-003.** En cada entorno hay, como mucho, una versión desplegada de cada servicio.
- **BR-004.** Los entornos tienen un orden: desarrollo → preproducción → producción. Una versión solo llega a un entorno después de pasar por el anterior. Como por ahora no guardamos histórico, se comprueba con la foto actual: la versión de un servicio en un entorno no puede ser posterior a la que tiene en el entorno anterior, y un servicio no puede estar en un entorno si falta en el anterior. Si los datos dicen lo contrario, el panel lo marca como **anomalía**.

### Contratos y dependencias

- **BR-005.** Los datos incluyen un catálogo con todas las versiones conocidas de cada servicio, estén desplegadas o no. Cada versión del catálogo declara los contratos que **ofrece** (con su versión) y los que **consume** (con la versión que necesita).
- **BR-018.** Se depende de un contrato, no de un servicio concreto. En un entorno, el proveedor de un contrato es el servicio desplegado allí que lo ofrece. Si ninguno lo ofrece, falta información (BR-010). Si lo ofrecen dos a la vez, es un error de datos y también cuenta como información que falta.
- **BR-006.** Un consumidor es compatible con un proveedor si la versión del contrato ofrecido tiene el mismo `MAJOR` que la que el consumidor necesita y un `MINOR` igual o mayor.
- **BR-007.** Un cambio de `MAJOR` en un contrato ofrecido rompe a todos los consumidores que siguen necesitando el `MAJOR` anterior.

### Evaluar una release

- **BR-008.** Una release candidata es un servicio, una versión y un entorno de destino. Solo se pueden evaluar versiones que estén en el catálogo (BR-005).
- **BR-009.** El resultado de evaluar una release candidata es uno de tres: **segura**, **insegura** o **desconocida**.
  - Es **insegura** si hay al menos una incompatibilidad:
    - algo que consume se ofrece en el entorno de destino con una versión que no es compatible (BR-006),
    - un servicio ya desplegado en ese entorno consume un contrato que la candidata pasaría a ofrecer con una versión que no es compatible, o que la versión a la que sustituye ofrecía y la candidata deja de ofrecer,
    - la candidata se saltaría un entorno (BR-004): su versión es posterior a la que el servicio tiene en el entorno anterior, o el servicio no está en él.
  - Es **desconocida** si no hay ninguna incompatibilidad pero falta información para decidir (BR-010).
  - Es **segura** solo si no hay incompatibilidades y no falta información.
- **BR-010.** Falta información cuando ningún servicio desplegado en el entorno de destino ofrece un contrato que se consume, o cuando el dato que haría falta es un error de datos (BR-002, BR-018). Si falta información, el resultado nunca es seguro. Una incompatibilidad pesa más que un dato que falta: si se dan las dos cosas, el resultado es inseguro.
- **BR-011.** Cada incompatibilidad dice qué servicio, qué contrato, qué versión se necesita y qué versión se ofrece (o que ya no se ofrece). Si el motivo es un salto de entorno, lo dice así.
- **BR-012.** Con los mismos datos, el panel da siempre el mismo resultado.

### Lo que se ve en el panel

- **BR-013.** La vista principal es una matriz de servicios por entornos. Cada celda muestra la versión desplegada y un estado: **compatible**, **incompatible** o **desconocido**. Si el servicio no está desplegado en ese entorno, la celda queda vacía.
- **BR-019.** El estado de una celda se calcula mirando solo lo que ese servicio consume en ese entorno:
  - **incompatible** si algún contrato que consume se ofrece allí con una versión que no es compatible,
  - **desconocido** si no hay incompatibilidades pero falta información (BR-010),
  - **compatible** en el resto de casos, incluido el servicio que no consume nada.

  Las anomalías (BR-004) se señalan aparte y no cambian el estado.
- **BR-014.** Si un servicio tiene en un entorno una versión posterior a la del entorno siguiente, o está en uno y todavía no en el siguiente, el panel lo señala como diferencia pendiente de promocionar. El caso contrario no es una diferencia pendiente, sino una anomalía (BR-004).
- **BR-015.** Se pueden comparar dos entornos y ver solo los servicios que difieren. Un servicio que está en uno y no en el otro también difiere.
- **BR-020.** Desde el panel se puede elegir un servicio, una versión de su catálogo y un entorno de destino, y ver el resultado de la evaluación (BR-009) con el detalle de cada incompatibilidad (BR-011) o de la información que falta.
- **BR-021.** Para cada servicio desplegado se puede ver de qué contratos depende y quién depende de los suyos en ese entorno, con la versión que se necesita y la que se ofrece.

### Acceso

- **BR-016.** Solo personas autenticadas pueden ver el panel.
- **BR-017.** En la primera entrega los datos son de solo lectura: nadie los modifica desde el panel. Evaluar una release no cambia los datos.

## 5. Requisitos no funcionales

- **NFR-001.** El panel carga la matriz en menos de 2 segundos con 50 servicios y 3 entornos.
- **NFR-002.** Funciona en las dos últimas versiones de Chrome, Edge y Firefox.
- **NFR-003.** Tiene trazas y logs que nos permitan saber qué ha pasado si algo falla.
- **NFR-004.** Se despliega de forma automática y repetible; no queremos pasos manuales.
- **NFR-005.** Nuestro equipo tiene que poder mantenerlo después. Esperamos documentación de las decisiones técnicas.

## 6. Lo que no pedimos (por ahora)

- Desplegar servicios desde el panel.
- Conectarse a nuestros repositorios, registros de artefactos o pipelines.
- Analizar el código o los esquemas para deducir contratos: los contratos vienen declarados.
- Notificaciones o alertas.
- Una app móvil.

## 7. Datos de ejemplo

Para la primera entrega, un conjunto de datos fijo con una plataforma reducida de previsión de entregas. Son cinco servicios; `eta-api` es nuevo y todavía solo está en desarrollo.

### Catálogo de versiones

| Servicio | Versión | Ofrece | Consume |
| --- | --- | --- | --- |
| `gateway` | `3.0.0` | `public-api 1.0.0` | `forecast 1.4.0`, `geo 1.2.0` |
| `gateway` | `3.1.0` | `public-api 1.1.0` | `forecast 1.5.0`, `geo 1.2.0` |
| `gateway` | `3.2.0` | `public-api 1.2.0` | `forecast 1.5.0`, `geo 1.2.0`, `eta 1.0.0` |
| `forecast-api` | `2.3.0` | `forecast 1.4.0` | `geo 1.2.0`, `units 1.0.0` |
| `forecast-api` | `2.4.0` | `forecast 1.5.0` | `geo 1.3.0`, `units 1.0.0` |
| `forecast-api` | `2.5.0` | `forecast 1.6.0` | `geo 1.3.0`, `units 1.1.0` |
| `geo-api` | `1.4.0` | `geo 1.2.0` | — |
| `geo-api` | `1.5.0` | `geo 1.3.0` | — |
| `geo-api` | `2.0.0` | `geo 2.0.0` | — |
| `units-api` | `1.0.0` | `units 1.0.0` | — |
| `units-api` | `1.1.0` | `units 1.1.0` | — |
| `eta-api` | `1.0` | `eta 1.0.0` | `forecast 1.5.0` |

La versión `1.0` de `eta-api` está mal formada a propósito.

### Qué hay desplegado

| Servicio | Desarrollo | Preproducción | Producción |
| --- | --- | --- | --- |
| `gateway` | `3.2.0` | `3.1.0` | `3.0.0` |
| `forecast-api` | `2.5.0` | `2.4.0` | `2.3.0` |
| `geo-api` | `1.5.0` | `1.5.0` | `1.4.0` |
| `units-api` | `1.0.0` | `1.0.0` | `1.1.0` |
| `eta-api` | `1.0` | — | — |

### Resultado esperado en la matriz

| Servicio | Desarrollo | Preproducción | Producción |
| --- | --- | --- | --- |
| `gateway` | desconocido (el proveedor de `eta` es un error de datos) | compatible | compatible |
| `forecast-api` | incompatible (necesita `units 1.1.0`, se ofrece `1.0.0`) | compatible | compatible |
| `geo-api` | compatible | compatible | compatible |
| `units-api` | compatible | compatible | compatible, con anomalía (`1.1.0` es posterior a la `1.0.0` de preproducción) |
| `eta-api` | error de datos | vacía | vacía |

### Resultado esperado de las releases candidatas

| Candidata | Resultado | Por qué |
| --- | --- | --- |
| `geo-api 1.5.0` a producción | segura | No consume nada y `gateway` y `forecast-api` necesitan `geo 1.2.0`; se ofrecería `1.3.0`. |
| `geo-api 2.0.0` a desarrollo | insegura | Cambio de `MAJOR`: rompe a `gateway` (necesita `geo 1.2.0`) y a `forecast-api` (necesita `geo 1.3.0`); se ofrecería `2.0.0`. |
| `forecast-api 2.4.0` a producción | insegura | `MINOR` insuficiente: necesita `geo 1.3.0` y en producción se ofrece `1.2.0`. |
| `gateway 3.2.0` a preproducción | desconocida | Nadie ofrece `eta` en preproducción. |
| `gateway 3.2.0` a producción | insegura | Se salta preproducción (allí está la `3.1.0`) y además necesita `forecast 1.5.0` y se ofrece `1.4.0`. También falta `eta`, pero la incompatibilidad pesa más. |

Con esto quedan cubiertos, a propósito: un servicio con versiones distintas en cada entorno, una candidata segura, una rotura por cambio de `MAJOR`, una por `MINOR` insuficiente, un caso desconocido porque falta una dependencia en el destino, un salto de entorno, una anomalía de orden y una versión mal formada.

## 8. Preguntas que dejamos abiertas

Nos gustaría que vuestra propuesta las responda o las convierta en preguntas para nosotros:

1. ¿Basta con la regla de versiones de BR-006 o habría que comparar los contratos de verdad (campos, tipos)?
2. ¿Hace falta distinguir roles (por ejemplo, quien solo mira y quien evalúa releases)?
3. Tenemos Keycloak en la casa. ¿Tiene sentido usarlo para el login?
4. ¿Cómo pasaríamos de los datos fijos a datos reales más adelante?
5. ¿Qué haría falta para guardar el histórico de evaluaciones?

## 9. Cómo daremos por buena la primera entrega

- Con los datos de ejemplo, el panel muestra la matriz con los estados, el error de datos y la anomalía que indica la sección 7.
- Las cinco releases candidatas de la sección 7 dan el resultado esperado, con su motivo.
- Se puede ver de quién depende cada servicio y por qué contrato (BR-021).
- Sin iniciar sesión no se ve nada.
- Está desplegado en un entorno accesible por URL y el despliegue es automático.
