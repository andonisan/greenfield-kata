# Petición del cliente: panel de compatibilidad de releases

> **Cliente ficticio.** Nubaria Logística no existe: es un cliente inventado para este kata. La petición está escrita como nos llegaría de un cliente real, con sus huecos y ambigüedades, para que el grupo la analice, la debata y la convierta en backlog.

**De:** Equipo de Plataforma, Nubaria Logística
**Asunto:** Solicitud de propuesta para un panel de compatibilidad de releases
**Versión:** 0.1 (borrador para discusión)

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

Son las reglas que el panel tiene que respetar. Las hemos numerado para poder referirnos a ellas.

### Servicios y versiones

- **BR-001.** Cada servicio tiene un identificador único y un equipo responsable.
- **BR-002.** Las versiones siguen Semantic Versioning (`MAJOR.MINOR.PATCH`). Una versión con otro formato se rechaza y se muestra como error de datos.
- **BR-003.** En cada entorno hay, como mucho, una versión desplegada de cada servicio.
- **BR-004.** Los entornos tienen un orden: desarrollo → preproducción → producción. Una versión no puede estar en un entorno sin haber estado antes en el anterior. Si los datos dicen lo contrario, el panel lo marca como anomalía.

### Contratos y dependencias

- **BR-005.** Cada versión de un servicio declara los contratos que **ofrece** (con su versión) y los que **consume** (con la versión que necesita).
- **BR-006.** Un consumidor es compatible con un proveedor si la versión del contrato ofrecido tiene el mismo `MAJOR` que la que el consumidor necesita y un `MINOR` igual o mayor.
- **BR-007.** Un cambio de `MAJOR` en un contrato ofrecido rompe a todos los consumidores que siguen necesitando el `MAJOR` anterior.

### Evaluar una release

- **BR-008.** Una release candidata es un servicio, una versión y un entorno de destino.
- **BR-009.** Una release candidata es **segura** solo si se cumplen las dos cosas:
  - todo lo que consume está disponible y es compatible en el entorno de destino,
  - ningún servicio ya desplegado en ese entorno deja de ser compatible con ella.
- **BR-010.** Si falta información para decidir (por ejemplo, un servicio del que se depende no está desplegado en ese entorno), el resultado es **desconocido**, nunca seguro.
- **BR-011.** Cada incompatibilidad dice qué servicio, qué contrato, qué versión se necesita y qué versión se ofrece.
- **BR-012.** Con los mismos datos, el panel da siempre el mismo resultado.

### Lo que se ve en el panel

- **BR-013.** La vista principal es una matriz de servicios por entornos, con la versión desplegada y un estado: compatible, incompatible o desconocido.
- **BR-014.** Si un servicio tiene versiones distintas en entornos contiguos, el panel lo señala como diferencia pendiente de promocionar.
- **BR-015.** Se pueden comparar dos entornos y ver solo los servicios que difieren.

### Acceso

- **BR-016.** Solo personas autenticadas pueden ver el panel.
- **BR-017.** En la primera entrega los datos son de solo lectura: nadie los modifica desde el panel.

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

Para la primera entrega, un conjunto de datos fijo con una plataforma reducida de previsión de entregas:

| Servicio | Ofrece | Consume |
| --- | --- | --- |
| `gateway` | `public-api` | `forecast`, `geo` |
| `forecast-api` | `forecast` | `geo`, `units` |
| `geo-api` | `geo` | — |
| `units-api` | `units` | — |

Los datos deben incluir, a propósito, al menos:

- un servicio con versiones distintas en cada entorno,
- una release candidata segura,
- una release candidata que rompe a un consumidor por un cambio de `MAJOR`,
- un caso desconocido porque falta una dependencia en el entorno de destino,
- una versión mal formada.

## 8. Preguntas que dejamos abiertas

Nos gustaría que vuestra propuesta las responda o las convierta en preguntas para nosotros:

1. ¿Basta con la regla de versiones de BR-006 o habría que comparar los contratos de verdad (campos, tipos)?
2. ¿Hace falta distinguir roles (por ejemplo, quien solo mira y quien evalúa releases)?
3. Tenemos Keycloak en la casa. ¿Tiene sentido usarlo para el login?
4. ¿Cómo pasaríamos de los datos fijos a datos reales más adelante?
5. ¿Qué haría falta para guardar el histórico de evaluaciones?

## 9. Cómo daremos por buena la primera entrega

- Con los datos de ejemplo, el panel muestra la matriz y los tres estados de BR-013.
- Los cinco casos de la sección 7 dan el resultado que dicen las reglas.
- Sin iniciar sesión no se ve nada.
- Está desplegado en un entorno accesible por URL y el despliegue es automático.
