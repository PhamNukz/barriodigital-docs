# Conceptos Kafka para la Prueba 3: qué son, cómo funcionan y dónde están en el código

Esta es la guía de estudio de lo nuevo en EP5/EP6. Cada concepto trae:
- una explicación corta;
- un diagrama, cuando aporta;
- **Dónde está hoy**: archivo y línea en `origin/main` al 23-11-2026;
- **Dónde irá**: archivo planificado en [Cumplimiento-Prueba3.md §4](Cumplimiento-Prueba3.md#4-diseño-objetivo-propuesta-para-las-sesiones-de-mejora);
- la **pregunta probable del docente**, con su respuesta.

Base: las 3 clases de la unidad (3.1.1 Streaming vs colas, 3.1.2 Particiones y consumer groups, 3.2.1 Guía de topic, productor y consumidor), las pautas [EP5](Requisitos%20de%20la%20Prueba/Pauta_Encargo_Prueba3.md) y [EP6](Requisitos%20de%20la%20Prueba/Pauta_Presentacion_Prueba3.md), y el [Caso §9](Requisitos%20de%20la%20Prueba/Caso_BarrioDigital.md).

| # | Concepto | Pesa en |
|---|---|---|
| 1 | [Streaming vs colas: por qué Kafka y RabbitMQ conviven](#1-streaming-vs-colas-por-qué-kafka-y-rabbitmq-conviven) | EP6 4, 9 |
| 2 | [Arquitectura: 3 ZooKeeper + 3 brokers](#2-arquitectura-3-zookeeper--3-brokers) | EP6 1 |
| 3 | [Tópico, partición y offset](#3-tópico-partición-y-offset) | EP6 2, 7 |
| 4 | [Key y particionador: orden por trámite](#4-key-y-particionador-orden-por-trámite) | EP5 4 · EP6 2 |
| 5 | [Réplicas, líder, ISR, `min.insync.replicas` y `acks`](#5-réplicas-líder-isr-mininsyncreplicas-y-acks) | EP6 1, 2, 7 |
| 6 | [Consumer groups y rebalanceo](#6-consumer-groups-y-rebalanceo) | EP5 8 · EP6 7, 9 |
| 7 | [Commit de offsets, `auto-offset-reset` y replay](#7-commit-de-offsets-auto-offset-reset-y-replay) | EP6 8 |
| 8 | [Retención y `cleanup.policy`](#8-retención-y-cleanuppolicy) | EP5 7 · EP6 7, 9 |
| 9 | [Serialización JSON y DTO](#9-serialización-json-y-dto) | EP5 1, 2, 4 |
| 10 | [Productor confiable](#10-productor-confiable) | EP5 1, 4 |
| 11 | [Diseño de eventos](#11-diseño-de-eventos) | EP6 5 |
| 12 | [Manejo de errores: reintentos, DLT y poison pill](#12-manejo-de-errores-reintentos-dlt-y-poison-pill) | EP5 6 |
| 13 | [Administración programática: `KafkaAdmin`, `NewTopic` y `AdminClient`](#13-administración-programática-kafkaadmin-newtopic-y-adminclient) | EP5 3, 7, 9 |
| 14 | [Monitoreo: Kafka UI, CLI y lag](#14-monitoreo-kafka-ui-cli-y-lag) | EP6 3, 8 |
| 15 | [Tiempo real en el frontend](#15-tiempo-real-en-el-frontend) | EP6 6 |
| 16 | [Kafka Streams (opcional)](#16-kafka-streams-opcional) | — |
| 17 | [Tecnologías involucradas](#17-tecnologías-involucradas) | — |

---

## 1. Streaming vs colas: por qué Kafka y RabbitMQ conviven

**Qué es:**
- Una **cola** (RabbitMQ) entrega cada mensaje a **un** consumidor y lo borra cuando este lo confirma.
- Un **stream** (Kafka) es un **log inmutable**: el mensaje queda escrito durante la retención y **cada consumidor lo lee a su ritmo**, guardando su propia posición (offset). Por eso varios servicios pueden leer el mismo hecho y se puede volver a leer (*replay*).

| | RabbitMQ | Kafka |
|---|---|---|
| Transporta | **Comandos**: "manda este email" | **Hechos**: "el trámite 42 pasó a RESUELTO" |
| Lectores | 1 por mensaje | N grupos, cada uno con todo |
| Después de leer | Se borra | Se conserva hasta que vence la retención |
| Orden | Por cola | **Por partición** |
| Al fallar | Reintento por mensaje y DLQ | Reintento y DLT; si no, se bloquea la partición |

**En BarrioDigital** las dos cosas salen del mismo punto: el relay que corre después del commit publica el **hecho** en Kafka y los **comandos** en RabbitMQ, sin que uno afecte al otro. Este es el requisito de EP5/EP6: "Kafka complementa la arquitectura **sin afectar** las integraciones previas con RabbitMQ".
- **Dónde está hoy:**
  - `ms-barriodigital-requests/src/main/java/cl/duoc/barriodigital/requests/service/event/TramiteEventRelay.java:64-69`: primero `events.publicar(...)` (Kafka) y luego el `switch` de comandos RabbitMQ.
  - La justificación completa está en [Justificacion-Mensajeria.md §2](Justificacion-Mensajeria.md).

> **Pregunta del docente:** ¿por qué no usan solo RabbitMQ? **Respuesta:** porque `audit` y `report` necesitan ver **el mismo hecho**. En una cola, el primero que consume se lo quita al otro. Y al revés: un email que falla no debe frenar toda una partición de Kafka; RabbitMQ lo reintenta solo a él. La regla: *"haz algo", con un solo dueño → RabbitMQ; "esto pasó", y lo puede querer cualquiera → Kafka.*

---

## 2. Arquitectura: 3 ZooKeeper + 3 brokers

**Qué es:**
- **Broker:** el servidor Kafka. Guarda las particiones, atiende a los productores y consumidores, y replica a los otros brokers.
- **ZooKeeper:** el coordinador del clúster (modo clásico, no KRaft). Guarda los metadatos (qué brokers están vivos, qué tópicos existen, configs) y **elige al controller**, el broker que decide los líderes de partición.

```text
              ┌────── ensemble ZooKeeper (quórum 2 de 3) ──────┐
              │   zk1:2181        zk2:2181        zk3:2181      │
              └───────────────┬────────────────────────────────┘
                              │ metadatos, elección de controller
      ┌───────────────────────┼───────────────────────┐
  kafka1 :9092            kafka2 :9093            kafka3 :9094      ← clientes (bootstrap = los 3)
  P0 líder               P1 líder               P2 líder           ← cada broker lidera ~1/3
  P1,P2 réplica          P0,P2 réplica          P0,P1 réplica
                              │
                        kafka-ui :8085
```

**Tolerancia a fallos:**
- **ZooKeeper** necesita mayoría (quórum) para funcionar. Con 3 nodos la mayoría es 2, así que **tolera 1 caído**. Con 2 nodos la mayoría sigue siendo 2 y no tolera ninguno: por eso son 3 y no 2.
- **Brokers:** con RF=3 cada partición está en los 3 brokers. Si cae el líder, el controller promueve una réplica del ISR (§5) en segundos y los clientes se reconectan solos, porque `bootstrap-servers` lista los 3.

**Dónde está hoy:**
- `barriodigital-infra/kafka/compose.yml:13-44`: `zk1-3`, `ZOO_SERVERS` con los 3 nodos en los puertos 2888/3888 (replicación y elección del ensemble).
- `:46-85`: `kafka1-3`, cada uno con su `KAFKA_CFG_BROKER_ID`, `ZOOKEEPER_CONNECT` a los 3 ZK y `ADVERTISED_LISTENERS` con la IP privada de `ec2-kafka`.
- `:54-56`: defaults del clúster: 3 particiones y RF 3, también para `__consumer_offsets`.
- Los clientes usan `KAFKA_BOOTSTRAP_SERVERS` con los 3 brokers (`barriodigital-infra/apps/.env.example`).

**Dónde irá:** `KAFKA_CFG_MIN_INSYNC_REPLICAS: 2` en el mismo anchor `&kafka-env` (§5).

> **Pregunta:** ¿qué pasa si se cae ZooKeeper? **Respuesta:** si cae 1 de 3, nada: el quórum sigue con 2. Si caen 2, el clúster no puede elegir controller ni cambiar metadatos (crear tópicos, mover líderes). Los brokers que ya son líderes siguen sirviendo un rato, pero no hay failover. Kafka 4 elimina ZooKeeper (KRaft), pero la pauta pide ZooKeeper.

**Demo sugerida (EP6 ind. 1):** `docker stop kafka2`. En Kafka UI › Topics › `requests.events` › Partitions, el ISR baja a 2 y el líder de P1 cambia. Crear un trámite: llega igual. Después `docker start kafka2` y el ISR vuelve a 3.

---

## 3. Tópico, partición y offset

**Qué es:**
- **Tópico:** canal lógico con nombre (`requests.events`).
- **Partición:** cada tópico se divide en N logs *append-only*. Es la **unidad de paralelismo**: dentro de un grupo, una partición la lee un solo consumidor, así que 3 particiones permiten hasta 3 consumidores en paralelo por grupo.
- **Offset:** posición secuencial **dentro de una partición** (0, 1, 2…). Cada partición tiene su propia numeración.

```text
requests.events
  P0: [0][1][2][3]...      ← trámites cuyo hash(key) % 3 == 0
  P1: [0][1][2]...
  P2: [0][1][2][3][4]...
```

**Dónde está hoy:**
- El nombre del tópico está escrito en el código: `RequestsEventPublisher.java:13` (`TOPIC = "requests.events"`), `AuditEventListener.java:22` y `ReportEventListener.java:22`.
- La cantidad de particiones sale del **default del broker** (`compose.yml:55`) porque el tópico **se auto-crea**.

**Dónde irá:**
- Nombres en `barriodigital.kafka.topics.*` (yml de cada servicio).
- Declaración explícita con `TopicBuilder` en kafkaadmin (§13).
- Segundo tópico `audit.timeline`.

> **Pregunta:** ¿por qué 3 particiones y no 1 o 10? **Respuesta:** 3 es el máximo de consumidores paralelos por grupo, y tenemos 3 brokers: cada broker lidera una partición y la carga queda pareja. Con 1 no hay paralelismo. Con 10, el volumen del caso (trámites municipales) no lo justifica: cada partición cuesta archivos, memoria y tiempo de failover. Se pueden **aumentar** después (no reducir), aunque al hacerlo cambia el mapeo key→partición.

---

## 4. Key y particionador: orden por trámite

**Qué es:** el productor elige la partición así:
- **con key**, la partición es `murmur2(key) % numParticiones`: la misma key siempre cae en la misma partición, y eso **garantiza el orden** de esa key;
- **sin key**, reparte entre particiones (*sticky partitioner*, que en la guía 3.2.1 se ve como round-robin) y **no hay orden** entre mensajes.

**Dónde está hoy:** `RequestsEventPublisher.java:39`, `kafka.send(TOPIC, String.valueOf(tramite.getId()), evento)`. La **key es el `tramiteId`**, así que `INGRESADO → ADMITIDO → EN_TERRENO → RESUELTO` del trámite 42 llegan en ese orden a audit y report. El comentario `:37-38` lo dice.

**Dónde irá:** `audit.timeline` usará key = `eventId` (ver §8: con `compact`, una key por trámite borraría su historia).

> **Pregunta:** ¿qué pasaría sin key? **Respuesta:** los eventos de un mismo trámite podrían caer en particiones distintas y procesarse desordenados. Report podría contar un `RESUELTO` antes que su `INGRESADO` y calcular mal el tiempo de resolución. Es la "Prueba 2: con key" de la guía 3.2.1 (`orden-555` siempre en la misma partición).

---

## 5. Réplicas, líder, ISR, `min.insync.replicas` y `acks`

**Qué es:**
- **RF (replication factor) = 3:** cada partición existe en 3 brokers. Uno es **líder** (recibe lecturas y escrituras) y los otros dos son **seguidores**, que copian.
- **ISR (In-Sync Replicas):** las réplicas que van al día con el líder. Solo una réplica del ISR puede pasar a líder.
- **`min.insync.replicas` (por tópico o broker):** cuántas réplicas del ISR deben confirmar una escritura con `acks=all`. Con RF=3 y `min.insync=2`: se puede escribir con **1 broker caído**; con 2 caídos el productor recibe un error (`NotEnoughReplicas`) en vez de perder datos en silencio.
- **`acks` (productor):** `0` no espera nada; `1` espera solo al líder (si el líder muere antes de replicar, se pierde); `all` espera al ISR mínimo.

| RF | min.insync | acks | Escribe con brokers caídos | Riesgo de pérdida |
|---|---|---|---|---|
| 3 | 1 (default) | all | hasta 2 | sí: con 1 sola réplica viva, si muere se pierde |
| **3** | **2** | **all** | **1** | **no** (lo recomendado y lo que se dirá) |
| 3 | 3 | all | 0 | no, pero cualquier caída frena las escrituras |

**Dónde está hoy:**
- RF=3 por defecto (`compose.yml:54`).
- `min.insync` **no está configurado**, así que rige el default 1.
- `acks` **no está explícito** (`requests/application.yml:35-45`). Con kafka-clients 3.x el default ya es `all` con idempotencia, pero no se ve en el código.

**Dónde irá:** `KAFKA_CFG_MIN_INSYNC_REPLICAS: 2` (compose) + `min.insync.replicas=2` por tópico (kafkaadmin) + `acks: all` explícito (requests).

> **Pregunta:** "si tienen 3 réplicas, ¿por qué no `min.insync=3`?" **Respuesta:** porque entonces la caída de un solo broker detendría todas las escrituras. Con 2 se mantiene la **disponibilidad** ante 1 falla sin sacrificar **consistencia**, ya que siempre hay al menos 2 copias confirmadas.

---

## 6. Consumer groups y rebalanceo

**Qué es:**
- Un **consumer group** es un conjunto de consumidores con el mismo `group.id`.
- **Dentro de un grupo** las particiones se reparten: cada partición la lee 1 solo consumidor del grupo, y así se **balancea la carga**.
- **Entre grupos** cada uno recibe **todo** el tópico, con sus propios offsets: es *publish-subscribe*.
- Si un consumidor entra o sale (se cae, escala), el *group coordinator* **rebalancea**, es decir, reasigna sus particiones a los que quedan. Eso da la **resiliencia**.

```text
requests.events (P0 P1 P2)
  group audit-svc   (concurrency 3):  hilo1←P0  hilo2←P1  hilo3←P2   → timeline
  group report-svc  (concurrency 3):  hilo1←P0  hilo2←P1  hilo3←P2   → KPIs
  Si cae hilo2 de report-svc → rebalanceo: hilo1←P0,P1  hilo3←P2
```

**Dónde está hoy:**
- `AuditEventListener.java:22`: `groupId = "audit-svc"`. `ReportEventListener.java:22`: `groupId = "report-svc"`.
- También en `application.yml:24` de cada uno.
- Son dos grupos distintos sobre el mismo tópico (pub-sub).
- **Sin `concurrency`**: 1 hilo atiende las 3 particiones, así que no hay paralelismo dentro del grupo.

**Dónde irá:**
- `spring.kafka.listener.concurrency: 3` en audit y report.
- `audit-svc` también escucha `audit.timeline`: un mismo grupo puede consumir 2 tópicos.

> **Pregunta:** ¿y si levanto 2 réplicas del contenedor report? **Respuesta:** las dos se unen a `report-svc` y se reparten las 3 particiones (por ejemplo 2+1). Cada evento se procesa **una vez por grupo**, no dos. Si en cambio les pusiera grupos distintos, cada una procesaría todo, y eso duplicaría los KPIs.

---

## 7. Commit de offsets, `auto-offset-reset` y replay

**Qué es:**
- El consumidor **confirma (commit)** el offset hasta el que procesó. Kafka lo guarda por grupo en el tópico interno `__consumer_offsets`, que tiene RF 3 en nuestro compose (`:56`).
- Si el servicio se reinicia, **retoma desde el último commit**: no relee ni pierde. Es la "persistencia" de la guía 3.2.1 §6.
- **`auto-offset-reset`:** qué hacer si el grupo **no tiene** offset guardado (grupo nuevo, o el offset ya venció por retención). Con `earliest` lee desde lo más antiguo retenido; con `latest` lee solo lo nuevo.
- **Replay:** como el log se conserva, se puede volver a leer: con un grupo nuevo, o con `kafka-consumer-groups --reset-offsets`.
- En Spring Kafka el commit lo hace el contenedor (por defecto `AckMode.BATCH`, después de procesar el lote) y `enable.auto.commit` queda en false. Si el listener lanza una excepción, ese offset no se confirma.

**Dónde está hoy:**
- `auto-offset-reset: earliest` en `audit/application.yml:25` y `report/application.yml:25`.
- **Idempotencia** por `eventId` en `AuditEventListener.java:27` y `ReportEventListener.java:26`: si Kafka reentrega (at-least-once), no se duplica la fila.

**Dónde irá:** opcional, en kafkaadmin: `POST /admin/consumer-groups/{id}/reset-offsets` para demostrar un replay.

> **Pregunta:** ¿por qué necesitan idempotencia si Kafka guarda offsets? **Respuesta:** porque el commit ocurre **después** de procesar. Si el servicio guarda en Oracle y muere antes del commit, al volver recibe el mismo evento otra vez: eso es at-least-once. La tabla con `event_id` único descarta el duplicado.

---

## 8. Retención y `cleanup.policy`

**Qué es:**
- **`retention.ms` / `retention.bytes`:** cuánto tiempo (o espacio) se conservan los mensajes. Al vencer, se borran segmentos completos del log.
- **`cleanup.policy`:**
  - **`delete`**: borra por tiempo o tamaño. Es el log clásico.
  - **`compact`**: conserva **solo el último valor de cada key** (como una tabla "estado actual"), y una key con valor `null` (*tombstone*) la elimina.
  - **`compact,delete`**: compacta y además borra lo que excede la retención.

| Tópico | Política | Retención | Por qué (caso de uso) |
|---|---|---|---|
| `requests.events` | delete | 7 días | Los hechos ya quedan persistidos en Oracle (audit y report). 7 días alcanzan para un **replay** que recalcule KPIs o recupere un consumidor caído un fin de semana |
| `audit.timeline` | compact,delete | 30 días | Historial de acciones. Con key = `eventId`, compact solo elimina reenvíos duplicados del mismo evento, y delete limpia a los 30 días. El registro permanente es Oracle |
| `*.DLT` | delete | 14 días | Tiempo para que alguien revise por qué falló el mensaje y lo reinyecte |

**Dónde está hoy:** **no hay nada configurado**. Rigen los defaults del broker: `delete` y 7 días (168 h). El Caso §9 ya pedía estos valores (`Caso_BarrioDigital.md:125-131`).

**Dónde irá:** `TopicBuilder.name(...).partitions(3).replicas(3).config(TopicConfig.RETENTION_MS_CONFIG, …).config(TopicConfig.CLEANUP_POLICY_CONFIG, …)` en kafkaadmin, con los valores leídos del yml. También se podrán modificar en caliente con `PATCH /admin/topics/{nombre}/config`.

> **Pregunta:** ¿por qué no compactar `audit.timeline` con key = tramiteId? **Respuesta:** porque la compactación dejaría **solo la última acción de cada trámite** y se perdería la historia. La compactación por tramiteId sirve para un tópico de "estado actual del trámite", no para un historial.

---

## 9. Serialización JSON y DTO

**Qué es:**
- Kafka solo transporta bytes. El **serializer** convierte el objeto en bytes en el productor y el **deserializer** hace lo inverso en el consumidor.
- `JsonSerializer` de Spring escribe el record como JSON. Por defecto agrega un header `__TypeId__` con la clase Java.
- Como productor y consumidor son **servicios distintos con clases distintas**, el consumidor ignora ese header (`use.type.headers: false`) y usa su propio DTO (`value.default.type`).
- **`trusted.packages`:** lista blanca de paquetes que el deserializer acepta instanciar. `"*"` acepta cualquiera, lo que es un riesgo si alguien publica un tipo malicioso.

**Dónde está hoy:**
- Productor: `StringSerializer` para la key y `JsonSerializer` para el valor (`requests/application.yml:36-37`). DTO `TramiteEvent` (`TramiteEvent.java:11-22`, record inmutable).
- Consumidores: `JsonDeserializer` + `value.default.type` = su propio `TramiteEventIn` (`audit/application.yml:27,31`), un *tolerant reader* que trae un constructor de compatibilidad para eventos viejos sin `nota`.
- `trusted.packages: "*"` (`audit/application.yml:29`, `report/application.yml:29`).

**Dónde irá:**
- `ErrorHandlingDeserializer` envolviendo al `JsonDeserializer` (§12).
- `trusted.packages` con el paquete exacto.
- En el productor, `spring.json.add.type.headers: false`.
- DTO `AuditEntry` para `audit.timeline`.

> **Pregunta:** ¿por qué cada servicio tiene su propia copia del DTO y no una librería compartida? **Respuesta:** para no acoplar los despliegues. Cada consumidor lee los campos que necesita (*tolerant reader*). Si requests agrega un campo, audit y report siguen funcionando: los campos desconocidos se ignoran y los que faltan quedan en `null`.

---

## 10. Productor confiable

**Qué es:**
- **`enable.idempotence=true`:** el broker descarta duplicados cuando el productor reintenta un envío (usa un id de productor y un número de secuencia). Con eso, el reintento no duplica.
- **Timeouts:** `max.block.ms` (cuánto bloquea `send()` esperando metadata), `request.timeout.ms` y `delivery.timeout.ms` (el tiempo total, reintentos incluidos).
- **Callback:** `send()` es **asíncrono** y devuelve un `CompletableFuture<SendResult>`. Si nadie lo observa, una falla posterior pasa en silencio.
- **Garantías:** *at-most-once* (se puede perder, nunca se duplica), *at-least-once* (nunca se pierde, se puede duplicar) y *exactly-once* (transacciones). El **outbox transaccional** convierte la publicación en at-least-once aunque el broker esté caído.

**Dónde está hoy:**
- Timeouts acotados con su justificación en `requests/application.yml:39-45`.
- `send()` **sin callback** (`RequestsEventPublisher.java:39`).
- Se publica **después del commit** y en otro hilo (`TramiteEventRelay.java:51,64`, `@Async` + `AFTER_COMMIT`): un broker caído no rompe la respuesta HTTP.
- `publicarSinRomper` loguea las excepciones síncronas (`:89-93`). Es at-most-once, documentado con un comentario `ponytail` en el relay.

**Dónde irá:**
- `acks: all` y `enable.idempotence: true` explícitos en el yml.
- `.whenComplete((res, ex) -> …)` que loguee `partition/offset` si sale bien y `log.error` con eventId y tramiteId si falla.

> **Pregunta:** ¿qué pasa si Kafka está caído cuando se crea un trámite? **Respuesta:** el trámite se guarda igual (la BD es la fuente de verdad) y el evento se pierde con un `log.error`. Es una decisión consciente: no bloquear al vecino. La mejora conocida es un **outbox**: guardar el evento en la misma transacción y que un *poller* lo publique con reintentos.

---

## 11. Diseño de eventos

**Qué es:** el evento es un **hecho inmutable en pasado** (*"el trámite 42 cambió de ADMITIDO a EN_TERRENO"*), con lo justo para que cada consumidor resuelva su caso **sin llamar de vuelta** al productor (*Database per Service*).

**`TramiteEvent`** (`ms-barriodigital-requests/.../kafka/TramiteEvent.java:11-22`):

| Campo | Para qué sirve | Quién lo usa |
|---|---|---|
| `eventId` (UUID) | **Idempotencia**: detectar reentregas | audit, report (`findByEventId`) |
| `timestamp` (Instant) | Cuándo pasó: orden en el timeline, KPIs por hora y tiempo de resolución | audit, report |
| `traceId` | Correlacionar logs entre servicios | logs |
| `tramiteId` | Identidad del agregado y **key de partición** (orden) | ambos |
| `tipoId` | Agrupar por tipo de trámite: "top procedures" | report |
| `vecinoUsername` | Dueño del trámite: el filtro "por persona" del timeline | audit |
| `estadoAnterior` | Transición completa; `null` significa creación | audit, report (tiempo de resolución) |
| `estadoNuevo` | Estado actual: KPIs de activos/resueltos y tipo de evento en audit | ambos |
| `usuario` | **Actor**: quién hizo el cambio (vecino o funcionario) | audit |
| `nota` | Comentario del funcionario o "ingresado a nombre de…" | audit |

**Brecha frente al Caso** (`Caso_BarrioDigital.md:123`, envelope `type, eventId, timestamp, traceId, correlationId`): falta **`type`** (`TRAMITE_CREADO` | `ESTADO_CAMBIADO`) y `correlationId`. Además, `traceId` hoy es un UUID aleatorio (`RequestsEventPublisher.java`), así que no correlaciona nada.

**`AuditEntry`** (nuevo, para `audit.timeline`): `eventId, timestamp, actor, rolActor, accion, tramiteId, vecinoUsername, detalle, origen`. `origen` es la IP o el user-agent que reenvía el BFF: el "desde dónde" que pide el Caso §9.

> **Pregunta:** ¿por qué no mandan el trámite completo en el evento? **Respuesta:** porque el evento describe **el cambio**, no una copia de la tabla. Un payload chico es más barato de retener y replicar, y no filtra datos que el consumidor no necesita (dirección, documentos). Si un consumidor necesitara más, se agrega el campo con compatibilidad hacia atrás, como se hizo con `nota`.

---

## 12. Manejo de errores: reintentos, DLT y poison pill

**Qué es:**
- **Poison pill:** un mensaje que **siempre** falla, por ejemplo un JSON mal formado o un campo obligatorio nulo. Kafka entrega en orden por partición: si el consumidor no avanza el offset, **todo lo que viene detrás queda bloqueado**.
- **`DefaultErrorHandler`** (Spring Kafka) reintenta el registro N veces con *backoff*. Al agotar los reintentos llama a un **recoverer**.
- **`DeadLetterPublishingRecoverer`** publica el registro fallido en `<tópico>.DLT`, **en la misma partición**, con headers de diagnóstico (excepción, mensaje, tópico, partición y offset originales, `kafka_dlt-original-consumer-group`). Después **avanza el offset**: la partición sigue fluyendo.
- **`ErrorHandlingDeserializer`** envuelve al deserializer real. Si el JSON no se puede leer, en vez de explotar dentro del poll (bucle infinito), entrega el error al error handler, que lo manda a la DLT.
- **No reintentables:** errores que nunca se arreglan reintentando (validación, deserialización) van **directo** a la DLT (`addNotRetryableExceptions`).

```text
poll ─► ErrorHandlingDeserializer ─► @KafkaListener ─► service.registrar(evento)
              │ JSON malo                     │ excepción
              ▼                               ▼
        DefaultErrorHandler ── reintento 1s, 2s, 4s ──► DeadLetterPublishingRecoverer ─► requests.events.DLT
                                     (validación: sin reintentos)               + log.error(tópico, partición, offset, eventId, causa)
```

**Equivalencia con RabbitMQ** (Prueba 2): `AckManual` + NACK → DLQ (`ms-barriodigital-notify/.../amqp/AckManual.java:65-89`) es lo mismo que `DefaultErrorHandler` + DLT en Kafka.

**Dónde está hoy:** **nada en los consumidores.**
- Solo la idempotencia (`AuditEventListener.java:27`).
- Rige el handler implícito de Spring: 10 intentos sin espera, luego log y salto. Pero la deserialización fallida no llega ni a él.

**Dónde irá:**
- Un bean `DefaultErrorHandler` en `config/KafkaErrorConfig.java` de audit y report (Boot lo conecta a la factory por defecto).
- `ErrorHandlingDeserializer` en el yml.
- Validación en el `service` con una `EventoInvalidoException` no reintentable.
- Tópicos `*.DLT` declarados en kafkaadmin.

> **Pregunta:** ¿qué pasa si publico basura en el tópico? **Respuesta (demo):** en Kafka UI › Topics › `requests.events` › *Produce Message* se publica `{"hola":` (JSON roto). El log de audit muestra el error con partición y offset; el mensaje aparece en `requests.events.DLT` con el header de la excepción; se crea un trámite normal y **sigue llegando**. Sin DLT, ese mensaje habría bloqueado la partición.

---

## 13. Administración programática: `KafkaAdmin`, `NewTopic` y `AdminClient`

**Qué es:**
- **`AdminClient`** (kafka-clients) es la API para administrar el clúster desde código: `createTopics`, `deleteTopics`, `describeTopics`, `describeConfigs`, `incrementalAlterConfigs`, `createPartitions`, `listConsumerGroups`, `describeConsumerGroups`, `listConsumerGroupOffsets`, `listOffsets` y `describeCluster`.
- **`KafkaAdmin`** (Spring) es el bean que, al arrancar, **crea los `NewTopic`** declarados que no existan.
- **`TopicBuilder`** es el builder fluido de `NewTopic` (particiones, réplicas y configs).
- Es el equivalente de lo que `AmqpAdmin` hizo en `rabbitadmin` para RabbitMQ.

**Dónde está hoy:** **nada.** Los tópicos se auto-crean. La administración solo se puede hacer a mano por Kafka UI.

**Dónde irá:** el repo nuevo `ms-barriodigital-kafkaadmin`.
- `config/TopicsConfig.java`: beans `NewTopic` desde el yml.
- `service/KafkaAdminService.java`: envuelve el `AdminClient`; los controladores no ven tipos de Kafka.
- `web/TopicAdminController.java`, `web/ConsumerGroupController.java` y `web/ClusterController.java`.
- La tabla completa de endpoints está en [Cumplimiento-Prueba3.md §4](Cumplimiento-Prueba3.md#ms-barriodigital-kafkaadmin-puerto-8087-rol-admin).
- Molde a copiar: `ms-barriodigital-rabbitadmin`.
  - Seguridad: `config/SecurityConfig.java` (`/admin/**` → `hasRole("Admin")`).
  - DTO validados: `web/AdminDtos.java`.
  - Errores: `web/ApiExceptionHandler.java` (`ProblemDetail`).
  - Tests: `AdminApiTest`.

**Cálculo del lag (para `GET /admin/consumer-groups/{id}`):**
```text
lag(partición) = endOffset(partición)            ← listOffsets(OffsetSpec.latest())
               − committedOffset(grupo, partición) ← listConsumerGroupOffsets(grupo)
```

> **Pregunta:** ¿para qué un microservicio si existe Kafka UI? **Respuesta:** Kafka UI es para operar a mano. El microservicio deja la administración **versionada, validada, autorizada por rol y repetible** (*infra as code*). Además, los tópicos se crean con la configuración correcta en cada ambiente sin depender de clics.

---

## 14. Monitoreo: Kafka UI, CLI y lag

**Qué es:**
- **Lag** = mensajes producidos que el grupo **todavía no procesó** (end offset − offset comprometido), por partición.
- **Lag estable cerca de 0:** el consumidor va al día.
- **Lag creciente:** el consumidor está caído o es más lento que el productor. Se arregla escalando (más instancias o `concurrency`, hasta el número de particiones) o corrigiendo el error.
- **Lag concentrado en una partición:** una key "caliente" o un mensaje atascado (poison pill).
- **Distribución del consumo:** qué consumidor tiene asignada cada partición. Debería estar pareja.

**Kafka UI** (`barriodigital-infra/kafka/compose.yml:87-94`, puerto 8085, túnel `ssh -L 8085:10.0.1.29:8085 apps`):

| Pestaña | Qué mostrar |
|---|---|
| Brokers | Los 3 brokers, el controller, particiones por broker |
| Topics | Particiones, RF, ISR por partición, configs (retención, cleanup) |
| Messages | Key, partición, offset, valor (JSON); *Produce Message* para la demo de poison pill |
| Consumers | Grupos `audit-svc` / `report-svc`: miembros, partición asignada, offset, **lag** |

**CLI equivalente** (dentro de un broker: `docker exec -it barriodigital-kafka-kafka1-1 bash`):
```bash
kafka-topics.sh --bootstrap-server kafka1:9092 --list
kafka-topics.sh --bootstrap-server kafka1:9092 --describe --topic requests.events      # líder, réplicas, ISR
kafka-configs.sh --bootstrap-server kafka1:9092 --entity-type topics --entity-name audit.timeline --describe
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --list
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --describe --group report-svc   # CURRENT-OFFSET, LOG-END-OFFSET, LAG
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --group report-svc --reset-offsets --to-earliest --topic requests.events --execute  # replay (grupo detenido)
```
> En la imagen Bitnami los scripts terminan en `.sh`. En la de Confluent (guía 3.2.1) no.

**Demo sugerida (EP6 ind. 8, 15%):**
1. `docker stop report`.
2. Crear 5 trámites: en Consumers › `report-svc`, el lag sube a 5, repartido entre las particiones según la key.
3. `docker start report`: el lag vuelve a 0 y `/reports` muestra los 5.

Conclusión para la presentación: "nada se perdió; el lag me avisa antes de que el usuario note datos viejos".

---

## 15. Tiempo real en el frontend

**Qué es:** el streaming hace que los datos estén listos en el backend en milisegundos, pero la pantalla solo se actualiza si **pide o recibe** los datos nuevos. El API Gateway HTTP de AWS **no soporta WebSocket y corta SSE a los 30 s**, así que la opción realista es el **polling corto**.

**Dónde está hoy:**
- `/requests` hace polling cada 10 s (`frontend-barriodigital/src/app/requests/requests.component.ts:384`).
- `/queues` hace polling con pausa y `exhaustMap` (`src/app/queues/queues.component.ts:104`), el mejor patrón disponible.
- `/reports` **solo tiene un botón manual** (`src/app/reports/reports.component.ts:24`) y `/audit` carga al entrar y al filtrar.

**Dónde irá:** `/reports` y `/audit` con el patrón de `queues.component.ts:104` (`merge(timer(0, 10_000).pipe(filter(() => !pausado)), refrescar$)` + `exhaustMap`), más la marca "actualizado hace X s".

> **Pregunta (EP6 ind. 6):** ¿cómo demuestran que el sistema reacciona en tiempo real? **Respuesta (demo):** dos pestañas. En una, un Funcionario cambia el trámite a RESUELTO. En la otra, `/reports` (Admin) actualiza en ≤10 s los resueltos y el tiempo de resolución, y `/audit` muestra el evento nuevo arriba. Nadie llamó a report ni a audit: **reaccionaron al evento**.

---

## 16. Kafka Streams (opcional)

**Qué es** (clase 3.1.2): una librería Java para procesar el stream **dentro de la app**, sin un cluster aparte.
- Operaciones *stateless* (`map`, `filter`, `branch`) y *stateful* (`count`, `reduce`).
- **Ventanas:** tumbling, hopping y session.
- **State store** local (RocksDB), respaldado en un *changelog topic*, para recuperarse ante fallos.
- `application.id` hace de consumer group.

**En BarrioDigital:** **no lo pide ninguna pauta.** Hoy los KPIs se calculan al leer (`ms-barriodigital-report/.../service/KpiService.java:41-95`, sobre `repo.findAll()`). Si sobra tiempo, "trámites por hora" sería una **tumbling window de 1 h** con `groupByKey().windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofHours(1))).count()`. No está planificado.

> **Pregunta:** ¿por qué no usaron Kafka Streams para los KPIs? **Respuesta:** el volumen del caso no lo necesita. Una consulta sobre la tabla de eventos ya responde en milisegundos, y Streams agrega tópicos internos (changelog, repartition) y estado local que operar. Lo usaríamos si hubiera que alertar en tiempo real sobre ventanas, por ejemplo "más de N reclamos del mismo tipo en 10 min".

---

## 17. Tecnologías involucradas

| Tecnología | Versión | Rol | Dónde |
|---|---|---|---|
| Apache Kafka (Bitnami) | 3.7, modo ZooKeeper | 3 brokers | `barriodigital-infra/kafka/compose.yml:46-85` |
| Apache ZooKeeper (Bitnami) | 3.9 | Ensemble de 3 nodos, metadatos y controller | `kafka/compose.yml:13-44` |
| Kafka UI (provectuslabs) | `latest` (fijar versión) | Administración y monitoreo visual | `kafka/compose.yml:87-94` |
| Spring for Apache Kafka | la de Spring Boot 3.3.5 | `KafkaTemplate`, `@KafkaListener`, `JsonSerializer`/`JsonDeserializer`, `DefaultErrorHandler`, `DeadLetterPublishingRecoverer`, `ErrorHandlingDeserializer`, `KafkaAdmin`/`TopicBuilder` | requests, audit, report, kafkaadmin |
| kafka-clients `AdminClient` | 3.7 (vía Boot) | Administración programática | kafkaadmin |
| Kafka CLI (`kafka-topics.sh`, `kafka-configs.sh`, `kafka-consumer-groups.sh`) | 3.7 | Inspección y administración por terminal | dentro de los brokers |
| spring-kafka-test (`@EmbeddedKafka`) | vía Boot | Tests de integración (opcional) | audit, report |
| RxJS `timer` / `exhaustMap` | Angular 17 | Polling para la UI "en vivo" | frontend |
