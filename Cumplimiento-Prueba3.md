# Cumplimiento Prueba 3 (EP5 + EP6) — Caso BarrioDigital

Este documento cruza, punto por punto, lo que piden la [pauta del encargo EP5](Requisitos%20de%20la%20Prueba/Pauta_Encargo_Prueba3.md), la [pauta de presentación EP6](Requisitos%20de%20la%20Prueba/Pauta_Presentacion_Prueba3.md) y el [enunciado del caso](Requisitos%20de%20la%20Prueba/Caso_BarrioDigital.md) con dónde está resuelto hoy, qué falta y qué hay que hacer. Los conceptos nuevos (qué es cada cosa y cómo funciona) están en [Conceptos-Kafka-Prueba3.md](Conceptos-Kafka-Prueba3.md).

**Estado al 23-11-2026.** Verificado contra `origin/main` de los 10 repos, con `git fetch` hecho ese día, y **no contra los clones locales**: 4 clones estaban atrasados (ver [P0](#p0--antes-de-tocar-código)). Las rutas `archivo:línea` corresponden a `origin/main`. La nube no se revisó en vivo esta vez; el estado de la demo se toma de [Cumplimiento-Prueba2.md](Cumplimiento-Prueba2.md) (verificado el 18-10) y hay que confirmarlo al levantar el lab.

Decisiones tomadas para esta prueba:
- **BD cloud:** se mantiene **Oracle Free en `ec2-db`** (AWS), con Flyway y 4 esquemas. No se migra a RDS.
- **Administrador de Kafka:** será un **repo nuevo, `ms-barriodigital-kafkaadmin`**, siguiendo el molde de `ms-barriodigital-rabbitadmin`.
- **Segundo tópico:** `audit.timeline`, tal como lo define el Caso §9 (`Caso_BarrioDigital.md:125-131`).

> **EP5 puntúa el código** y **EP6 la explicación y la demo en vivo**. La rúbrica EP6 es **100% Kafka**. El checklist de demo de EP6 repite los 11 ítems de EP4 (API Manager, IDaaS, nube, RabbitMQ) más el de Kafka UI: esos ítems no tienen peso propio, pero si fallan en vivo se ve mal toda la presentación.

---

## Resumen ejecutivo

### EP5 (encargo, 12% de la nota)

El tramo "hoy" es **una estimación propia** de cómo quedaría el código actual contra la pauta. No es una nota oficial.

| # | Indicador | % | Estado hoy | Tramo hoy (est.) | Qué lo sube a 100 |
|---|---|---|---|---|---|
| 1 | Config completa del cliente Kafka | 12 | ⚠️ bootstrap, serializers y group-id están; faltan propiedades avanzadas explícitas y el 2º tópico | 60 | acks, idempotencia, `ErrorHandlingDeserializer`, concurrency y trusted packages acotados, en yml |
| 2 | Prod/cons con DTO en **los 2 tópicos** | 12 | ❌ solo existe `requests.events` | 60 | `audit.timeline` con productor (requests) y consumidor (audit) |
| 3 | Admin: crear, listar y mantener tópicos y configs | 6 | ❌ no hay microservicio | 0 | `ms-barriodigital-kafkaadmin` |
| 4 | Productores con DTO y serializers | 14 | ⚠️ DTO + `JsonSerializer` + key=tramiteId; el resultado de `send()` se ignora | 80 | callback que loguea, 2º productor, config explícita |
| 5 | Consumidores `@KafkaListener`, dominio separado | 14 | ⚠️ los listeners llaman directo al repositorio | 80 | capa `service` (el listener solo traduce y delega) |
| 6 | Manejo de errores (logging, validación, reintentos) | 12 | ⚠️ solo idempotencia; sin error handler, sin validación; un JSON malo bloquea la partición | 30 | `DefaultErrorHandler` + backoff + DLT + validación + log con contexto |
| 7 | Parámetros de tópicos (retención, cleanup, particiones, RF) | 12 | ⚠️ solo los defaults del broker (3/3); no hay retención ni cleanup por flujo | 30 | `TopicBuilder` por tópico con los valores del Caso §9 |
| 8 | Consumer groups | 12 | ✅ `audit-svc` y `report-svc` leen el mismo tópico por separado; 1 hilo para 3 particiones | 80 | `concurrency: 3` y la justificación de los grupos |
| 9 | Admin/scripts para tópicos **y consumer groups** | 6 | ❌ solo Kafka UI (herramienta de terceros) | 0–30 | endpoints de consumer groups + lag en kafkaadmin |
| | **Total estimado hoy** | | | **≈ 55%** | **objetivo: 100%** |

Lo que más pesa: **errores (12) + parámetros (12) + 2º tópico (12) + admin (6+6)**. Esos 48 puntos dependen de 3 piezas de trabajo: el 2º tópico, el manejo de errores y kafkaadmin.

### EP6 (presentación, 18% de la nota): qué tenemos para mostrar

| # | Indicador | % | ¿Hay qué mostrar hoy? |
|---|---|---|---|
| 1 | Arquitectura: 3 ZK + 3 brokers, tolerancia a fallos | 10 | ✅ el compose existe; falta `min.insync.replicas` para justificar bien la tolerancia |
| 2 | 2 tópicos × 3 particiones × 3 réplicas | 10 | ❌ hay 1 tópico |
| 3 | Kafka UI | 5 | ⚠️ está levantado, pero nunca se ensayó en una demo |
| 4 | Flujo completo prod → cons | 12 | ⚠️ falta el flujo del 2º tópico |
| 5 | Diseño de eventos (por qué cada campo) | 6 | ⚠️ `TramiteEvent` tiene 10 campos; el Caso pide además `type` y `correlationId` |
| 6 | Reacción en tiempo real | 12 | ⚠️ los consumidores reaccionan, pero `/reports` y `/audit` **no se refrescan solos** |
| 7 | Administración: particiones, réplicas, retention, groups | 15 | ❌ no hay configuración propia que explicar (solo defaults) |
| 8 | Monitoreo: offsets, **lag**, distribución | 15 | ⚠️ Kafka UI y la CLI lo permiten, pero falta guion y ensayo |
| 9 | Casos de uso ↔ tópicos, grupos, retención | 15 | ❌ no hay retención por caso de uso |

---

## 1. Matriz EP5 detallada

Por indicador: qué pide el 100%, qué hay hoy con evidencia, la brecha y la acción concreta.

### Ind. 1 — Configuración completa del cliente Kafka (12%)
- **El 100% pide:** bootstrap servers, serializers, consumer groups y **propiedades avanzadas**, y poder publicar y consumir en **ambos tópicos sin cambios**.
- **Hoy:**
  - `ms-barriodigital-requests/src/main/resources/application.yml:33-45` tiene `bootstrap-servers` por variable de entorno, `StringSerializer` para la key y `JsonSerializer` para el valor, y `max.block.ms`, `request.timeout.ms` y `delivery.timeout.ms` (bien justificados en comentarios).
  - `ms-barriodigital-audit/src/main/resources/application.yml:21-31` y `ms-barriodigital-report/src/main/resources/application.yml:21-31` tienen `group-id`, `auto-offset-reset: earliest`, `JsonDeserializer`, `spring.json.value.default.type` y `spring.json.trusted.packages: "*"`.
- **Brecha:**
  - `acks` y `enable.idempotence` no se ven (rigen los defaults de kafka-clients 3.x, `acks=all` e idempotencia activa, pero el revisor no los encuentra en el código).
  - `trusted.packages: "*"` es un comodín inseguro.
  - El `JsonDeserializer` no está envuelto en `ErrorHandlingDeserializer`.
  - Falta `listener.concurrency`.
  - Hay un solo tópico.
- **Acción:** explicitar en el yml `acks: all`, `enable.idempotence: true` y `compression-type` (opcional); en los consumidores, `ErrorHandlingDeserializer` con el `JsonDeserializer` como delegado, trusted packages con el paquete exacto y `listener.concurrency: 3`. Llevar los nombres de tópico a `barriodigital.kafka.topics.*` en el yml, porque hoy el nombre está escrito en el código (`RequestsEventPublisher.java:13`, `AuditEventListener.java:22`, `ReportEventListener.java:22`).

### Ind. 2 — Productores y consumidores con DTO en los dos tópicos (12%)
- **Hoy:** los DTO tipados existen: `TramiteEvent` (record de 10 campos, `ms-barriodigital-requests/.../kafka/TramiteEvent.java:11-22`) y `TramiteEventIn` en audit y report. Pero todo pasa por **un solo tópico**.
- **Brecha:** `audit.timeline` está en el Caso §9 y en el comentario de `barriodigital-infra/kafka/compose.yml:3-4`, pero **nadie lo produce ni lo consume**.
- **Acción:** ver el [diseño objetivo](#4-diseño-objetivo-propuesta-para-las-sesiones-de-mejora): requests publica un `AuditEntry` en `audit.timeline` y audit lo consume.

### Ind. 3 — Microservicio administrador: crear, listar y mantener (6%)
- **Hoy:** ❌ no existe. Lo más cercano es Kafka UI (`barriodigital-infra/kafka/compose.yml:87-94`), que no es código propio.
- **Acción:** crear `ms-barriodigital-kafkaadmin` copiando la estructura de `ms-barriodigital-rabbitadmin` (seguridad JWT con rol Admin, `ApiExceptionHandler` con `ProblemDetail`, DTO validados, CI, Dockerfile). Los endpoints van en el diseño objetivo.

### Ind. 4 — Productores Kafka (14%)
- **Hoy:**
  - `RequestsEventPublisher.java:25-39` arma el evento y hace `kafka.send(TOPIC, tramiteId, evento)`. La key es el id del trámite, así que los eventos de un mismo trámite caen en la misma partición y llegan en orden.
  - Se invoca **después del commit** desde `TramiteEventRelay.java:51-69` (`@Async` + `@TransactionalEventListener(AFTER_COMMIT)`).
  - Los eventos de Spring se emiten en `TramiteService.java:123` (creación) y `:140` (cambio de estado).
- **Brecha:**
  - El `CompletableFuture` de `send()` se ignora (`:39`): una falla asíncrona del broker no deja log.
  - La entrega es at-most-once, documentado como `ponytail` en el relay; no hay outbox.
  - Falta el 2º productor.
- **Acción:**
  - Agregar `.whenComplete((r, ex) -> …)` que loguee la partición y el offset si sale bien, y `log.error` con eventId y tramiteId si falla.
  - Crear un `AuditTimelinePublisher` (o un segundo método en el mismo publisher) para `audit.timeline`.
  - El outbox **no se pide**: basta con defenderlo en la presentación como mejora conocida.

### Ind. 5 — Consumidores Kafka con dominio separado (14%)
- **Hoy:**
  - `ms-barriodigital-audit/.../kafka/AuditEventListener.java:22-33` y `ms-barriodigital-report/.../kafka/ReportEventListener.java:22-31` tienen `@KafkaListener`, idempotencia por `eventId` (`:27` / `:26`) y `repo.save`.
  - El listener habla **directo con el repositorio**. En report los KPIs se calculan al leer, en `KpiService.java:41-95`.
- **Brecha:** la pauta pide "clara separación entre lógica de dominio y mensajería".
- **Acción:** que el listener solo reciba el DTO y delegue a `AuditService.registrar(evento)` / `ReportIngestService.registrar(evento)`, que tienen la idempotencia y el guardado. El listener queda en el paquete `kafka/` y la lógica en `service/`.

### Ind. 6 — Manejo de errores (12%)
- **Hoy:** idempotencia ante reentregas (✅). En el productor, `publicarSinRomper` captura y loguea (`TramiteEventRelay.java:89-93`). En los consumidores no hay **try/catch, validación, error handler ni DLT**.
- **Riesgo real:** con el `JsonDeserializer` sin envolver, un mensaje mal formado lanza una excepción **antes** del listener y el contenedor reintenta el mismo offset para siempre: una *poison pill* que deja la partición bloqueada.
- **Acción:**
  - Un `DefaultErrorHandler` con `ExponentialBackOff` o `FixedBackOff` (3 reintentos) y un `DeadLetterPublishingRecoverer`, que envía a `<topic>.DLT` en la misma partición con headers de causa y grupo de origen.
  - `ErrorHandlingDeserializer` para que el JSON malo vaya directo a la DLT.
  - Validar el payload (`eventId` y `tramiteId` no nulos), lanzando una excepción **no reintentable** (`addNotRetryableExceptions`).
  - Un `log.warn` o `log.error` con tópico, partición, offset, eventId y motivo.

### Ind. 7 — Parámetros de administración de tópicos (12%)
- **Hoy:** solo los defaults del broker: `KAFKA_CFG_NUM_PARTITIONS: 3`, `KAFKA_CFG_DEFAULT_REPLICATION_FACTOR: 3` y `KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR: 3` (`barriodigital-infra/kafka/compose.yml:54-56`). `requests.events` se **auto-crea** con el primer envío. No hay `retention.ms`, `cleanup.policy` ni `min.insync.replicas` en ninguna parte.
- **Acción:**
  - Declarar cada tópico con `TopicBuilder` (`NewTopic`) en kafkaadmin, con los valores del Caso §9 leídos desde `application.yml` (tabla en el [diseño objetivo](#tópicos)).
  - En el compose: `KAFKA_CFG_MIN_INSYNC_REPLICAS: 2` y, **una vez declarados los tópicos**, `KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: "false"`.

### Ind. 8 — Consumer groups (12%)
- **Hoy:** dos grupos distintos (`audit-svc`, `report-svc`) leen el **mismo** tópico, cada uno con sus offsets. Es el patrón publish-subscribe de Kafka y está bien alineado al caso de uso: auditoría y reportería son responsabilidades distintas.
- **Brecha:** cada grupo tiene **1 consumidor para 3 particiones** (sin `concurrency`), así que no se ve el balanceo.
- **Acción:**
  - `spring.kafka.listener.concurrency: 3`: 3 hilos, uno por partición. Dentro del grupo se reparten las particiones; si un hilo o una instancia cae, hay rebalanceo.
  - Con `audit.timeline`, `audit-svc` pasa a consumir **2 tópicos**.
  - Justificar en la presentación: "grupos distintos = cada servicio recibe todo; mismo grupo = se reparten la carga".

### Ind. 9 — Administrar tópicos y consumer groups de forma replicable (6%)
- **Hoy:** ❌ solo Kafka UI.
- **Acción:**
  - En kafkaadmin: `GET /admin/consumer-groups` y `GET /admin/consumer-groups/{id}` (miembros, partición asignada, offset comprometido, end offset y **lag**).
  - Opcional: `POST /admin/consumer-groups/{id}/reset-offsets` (replay).
  - Además, documentar los comandos CLI en el README de infra (`kafka-topics.sh`, `kafka-consumer-groups.sh`), que cuentan como "scripts de infraestructura".

---

## 2. Instrucciones específicas EP5 (las 15)

| # | Instrucción | Estado | Evidencia / acción |
|---|---|---|---|
| 1 | Entrega del código vía links | ✅ | `Repositorios-Entrega-Prueba3.txt` (raíz del workspace, fuera de los repos). **Falta crear el repo kafkaadmin en GitHub**: hoy su link da 404 |
| 2 | El backend compila, sigue buenas prácticas y pasa pruebas básicas | ✅ / ⚠️ | Los 7 ms tienen `.github/workflows/ci.yml` (`mvn -B verify`) con tests: requests 5 clases, audit 3, report 2, notify 2, rabbitadmin 2, bff 1, catalog 1. **Faltan** tests de `RequestsEventPublisher` y `ReportEventListener`, y los del código Kafka nuevo |
| 3 | El frontend compila, es modular y tiene vistas funcionales | ✅ | CI con prod build; componentes standalone por vista (`frontend-barriodigital/src/app/app.routes.ts:13-24`) |
| 4 | BD cloud con entidades, repositorios y propiedades | ✅ | Oracle en `ec2-db`. Por servicio, datasource en `application.yml` con `ddl-auto: validate` + Flyway (requests, catalog, audit, report). ⚠️ El SQL que crea los 4 usuarios solo vive en [AWS-Infraestructura.md](AWS-Infraestructura.md): **versionarlo en infra** |
| 5 | Filtros que validan el JWT del IDaaS | ✅ | `ms-barriodigital-bff/.../security/ResourceServerSecurityConfig.java:17-21` (firma vía JWKS + issuer + `AudienceValidator`), replicado en cada ms |
| 6 | Login IDaaS en el front + JWT en las llamadas | ✅ | MSAL v3 con Authorization Code + PKCE; interceptor sobre `${apiBaseUrl}/api` |
| 7 | `.gitignore` en front y back | ✅ / ⚠️ | Los 7 ms, el front y la infra lo tienen. **`barriodigital-docs` no tiene `.gitignore` y tiene `.idea/` versionado** (5 archivos) |
| 8 | Productores y consumidores RabbitMQ | ✅ | `requests` publica (`NotificationPublisher`); `notify` consume con 3 `@RabbitListener` |
| 9 | DLQ + logs | ✅ | `ms-barriodigital-notify/.../amqp/AckManual.java:65,78,84` (`log.error("NACK->DLQ …")`); 3 DLQ quorum (`RabbitTopologyConfig.java:72-73`) |
| 10 | Admin RabbitMQ: crear y eliminar colas, exchanges y bindings | ✅ | `ms-barriodigital-rabbitadmin/.../web/QueueAdminController.java:36-63`, `ExchangeAdminController.java:27-33`, `BindingAdminController.java:19-26` |
| 11 | Productores y consumidores **Kafka** | ⚠️ | Hay 1 tópico. Ver ind. 2 |
| 12 | Admin Kafka: **crear, modificar y eliminar tópicos y configuraciones** | ❌ | kafkaadmin. Ojo: aquí dice **modificar** (configs), además de crear y eliminar |
| 13 | docker-compose del clúster RabbitMQ | ✅ | `barriodigital-infra/mq/compose.yml:34-51` (rabbitmq1 + rabbitmq2) |
| 14 | docker-compose Kafka con Zookeeper y brokers | ✅ | `barriodigital-infra/kafka/compose.yml:13-85` (zk1-3, kafka1-3) |
| 15 | docker-compose de Kafka UI | ✅ | `barriodigital-infra/kafka/compose.yml:87-94`. Sugerencia: fijar la versión de la imagen (hoy `:latest`) |

---

## 3. EP6: checklist de demo y qué mostrar

### 3.1 Los 12 ítems del checklist

| # | Ítem | Estado | Qué mostrar / pendiente |
|---|---|---|---|
| 1 | Instancia API Manager | ✅ (18-10) | AWS API Gateway HTTP API `barriodigital-api` (`AWS-Infraestructura.md:247-259`) |
| 2 | Config del API Manager hacia el backend | ✅ | La ruta `ANY /api/{proxy+}` con el authorizer `entra-jwt` va hacia `ec2-apps:8080` |
| 3 | El front consume vía API Manager | ✅ | `environment.prod.ts`: `apiBaseUrl` = Invoke URL |
| 4 | El gateway valida el JWT (rechaza inválidos, acepta válidos) | ⚠️ | Solo está registrado el caso **sin token → 401**. Preparar curl con un token **adulterado o expirado → 401** y uno **válido → 200** |
| 5 | Tenant IDaaS + usuarios registrados | ⚠️ | **I2 abierto desde EP4**: confirmar en el portal de Entra los App Roles y al menos un usuario por rol |
| 6 | Login OAuth2/OIDC → JWT | ✅ | MSAL `loginPopup`; la barra superior muestra roles, scopes y expiración |
| 7 | Back y front desplegados e integrados | ✅ (18-10) | El Learner Lab apaga las EC2: **encenderlas y revisar `docker compose ps`** antes de presentar |
| 8 | 2 nodos RabbitMQ en clúster | ✅ | `rabbitmqctl cluster_status` |
| 9 | 3 colas + 3 DLQ | ✅ | `q.cmd.{email,crew,certificate}` y sus `.dlq`; también la vista `/queues` del front (`queues.component.ts`) |
| 10 | Exchanges direct y topic | ✅ | `cmd.direct`, `cmd.topic`, `cmd.dead.dlx` |
| 11 | docker-compose en la nube (RabbitMQ **o Kafka**) | ✅ / ⚠️ | El de RabbitMQ en `ec2-mq` está verificado. **`ec2-kafka` se verificó por última vez en EP1 (septiembre)**: levantarlo y revisarlo |
| 12 | **Kafka UI: 2 tópicos × 3 particiones × 3 réplicas** | ❌ | Requiere `audit.timeline`. Kafka UI se abre por túnel: `ssh -L 8085:10.0.1.29:8085 apps` |

### 3.2 Rúbrica EP6: qué decir y qué mostrar en cada indicador

| # | % | Qué mostrar | Dónde está | Falta |
|---|---|---|---|---|
| 1 | 10 | Los 3 ZK forman un **quórum** (2 de 3) y toleran la caída de 1. Los 3 brokers con RF=3 y `min.insync=2` toleran 1 broker caído sin perder escrituras. Demo: `docker stop kafka2`; Kafka UI muestra el ISR 2/3, el líder se mueve y la app sigue funcionando | `kafka/compose.yml:13-85` | `min.insync.replicas=2` |
| 2 | 10 | 3 particiones = 3 consumidores en paralelo por grupo, con orden por trámite gracias a la key. 3 réplicas = sobrevive a la caída de 1 broker (y a 2 para lecturas) | Kafka UI › Topics | `audit.timeline` |
| 3 | 5 | Kafka UI: Brokers (3, el controller), Topics (particiones, réplicas, configs), Messages (key, partition, offset, value), Consumers | `kafka-ui` :8085 | Ensayo |
| 4 | 12 | Flujo: crear un trámite en el front → `requests` hace commit en Oracle → publica `requests.events` (key=tramiteId) y `audit.timeline` → `audit-svc` y `report-svc` consumen por separado → `/audit` y `/reports` muestran el cambio. **Por qué streaming:** reportería y auditoría no bloquean el core, varios lectores leen el mismo hecho y se puede hacer replay | `TramiteEventRelay.java:51-69` | 2º tópico |
| 5 | 6 | Campos del evento y para qué sirve cada uno (ver [Conceptos §Diseño de eventos](Conceptos-Kafka-Prueba3.md#11-diseño-de-eventos)) | `TramiteEvent.java:11-22` | `type` / `correlationId` (Caso L123) |
| 6 | 12 | Cambiar el estado de un trámite y ver que `/reports` y `/audit` se actualizan **solos** en ~10 s | `reports.component.ts:24` (hoy un botón manual) | Polling, reutilizando el patrón de `queues.component.ts:104` |
| 7 | 15 | Particiones, RF, `retention.ms`, `cleanup.policy` y `min.insync` **por tópico y por qué**; grupos por servicio | `kafkaadmin` `application.yml` (por crear) | Todo |
| 8 | 15 | Kafka UI › Consumers › `report-svc`: offset por partición, end offset y **lag**. Demo: detener `report`, crear 5 trámites, el lag sube a 5; levantarlo y el lag vuelve a 0 (no se pierde nada). CLI: `kafka-consumer-groups.sh --describe --group report-svc` | Kafka UI / CLI | Guion y ensayo |
| 9 | 15 | Casos de uso → configuración (tabla del [diseño objetivo](#tópicos)): KPIs (`requests.events`, 7 d, delete, replay para recalcular), auditoría (`audit.timeline`, 30 d), DLT (14 d para analizar fallos) | Caso §9 | Configs reales |

---

## 4. Diseño objetivo (propuesta para las sesiones de mejora)

### Flujo

```text
                        ┌──────────── RabbitMQ (comandos, sin cambios) ────────────┐
  Front ─► API GW ─► BFF ─► ms-requests ──AFTER_COMMIT──► cmd.direct / cmd.topic ─► notify
                               │
                               ├─► Kafka  requests.events   (key = tramiteId)
                               │      ├─► group audit-svc  ─► ms-audit  ─► Oracle (evento_auditoria)
                               │      └─► group report-svc ─► ms-report ─► Oracle (report_event) ─► KPIs
                               │
                               └─► Kafka  audit.timeline    (key = eventId)
                                      └─► group audit-svc  ─► ms-audit  ─► timeline quién/qué/cuándo/desde dónde

  Errores de consumo ─► DefaultErrorHandler (3 reintentos con backoff) ─► <topic>.DLT
  ms-kafkaadmin (AdminClient) ─► declara, lista, modifica y borra tópicos; inspecciona consumer groups y lag
```

### Tópicos

| Tópico | Part. | RF | `cleanup.policy` | `retention.ms` | `min.insync` | Key | Productor | Consumidores (grupo) | Caso de uso |
|---|---|---|---|---|---|---|---|---|---|
| `requests.events` | 3 | 3 | `delete` | 7 d (604800000) | 2 | `tramiteId` | requests | `audit-svc`, `report-svc` | Hechos del trámite: KPIs y timeline de estados. 7 d permiten un replay para recalcular KPIs |
| `audit.timeline` | 3 | 3 | `compact,delete` | 30 d (2592000000) | 2 | `eventId` | requests | `audit-svc` | Registro de acciones: quién, qué, cuándo y desde dónde. Compact elimina duplicados del mismo `eventId`; delete borra pasados 30 d (la historia larga queda en Oracle) |
| `requests.events.DLT` | 3 | 3 | `delete` | 14 d | 2 | la del original | error handler | (análisis manual / Kafka UI) | Mensajes que fallaron tras los reintentos, con headers de causa y grupo de origen |
| `audit.timeline.DLT` | 3 | 3 | `delete` | 14 d | 2 | la del original | error handler | (análisis manual) | Ídem |

> **¿Por qué `audit.timeline` usa key = `eventId` y no `tramiteId`?** Con `compact`, Kafka conserva **solo el último registro de cada key**. Con key = tramiteId, la compactación borraría la historia de cada trámite y dejaría solo la última acción. Con key = eventId, cada acción sobrevive y la compactación solo colapsa reenvíos del mismo evento. El orden por trámite no hace falta aquí porque audit ordena por `timestamp`. Esta pregunta es muy probable en la presentación.
>
> **¿Por qué las DLT tienen 3 particiones?** El `DeadLetterPublishingRecoverer` publica por defecto en **la misma partición** del registro original. Si la DLT tuviera menos particiones, fallaría.

### Eventos

- **`TramiteEvent`** (`requests.events`), los 10 campos actuales: `eventId, timestamp, traceId, tramiteId, tipoId, vecinoUsername, estadoAnterior, estadoNuevo, usuario, nota`.
  - Agregar **`type`** (`TRAMITE_CREADO` | `ESTADO_CAMBIADO`): el Caso lo pide en el envelope (`Caso_BarrioDigital.md:123`) y permite que los consumidores distingan el evento sin inferirlo de `estadoAnterior == null`.
  - `correlationId` es opcional (`tramiteId` ya cumple ese rol).
  - Hoy `traceId` es un UUID aleatorio (`RequestsEventPublisher.java`): sería mejor tomarlo del request HTTP si viene un header, y si no, dejarlo como está y explicarlo.
- **`AuditEntry`** (`audit.timeline`, nuevo): `eventId, timestamp, actor, rolActor, accion (CREAR|CAMBIAR_ESTADO|…), tramiteId, vecinoUsername, detalle/nota, origen (ip / user-agent, reenviados por el BFF)`.

### Configuración de clientes (yml)
- **Productor (requests):** `acks: all`, `properties.enable.idempotence: true`, los timeouts actuales, `spring.json.add.type.headers: false`, y un callback en `send()`.
- **Consumidores (audit, report):**
  - `key-deserializer` y `value-deserializer` como `ErrorHandlingDeserializer`, con `spring.deserializer.value.delegate.class: JsonDeserializer`.
  - `trusted.packages` con el paquete exacto.
  - `listener.concurrency: 3`.
  - `auto-offset-reset: earliest`, que se mantiene: un grupo nuevo procesa todo lo retenido.
- **Bean `DefaultErrorHandler`:** `DeadLetterPublishingRecoverer` + `ExponentialBackOffWithMaxRetries(3)` + `addNotRetryableExceptions(ValidacionEventoException.class, DeserializationException.class)`. Spring Boot lo conecta solo a la factory por defecto si es un bean único.

### ms-barriodigital-kafkaadmin (puerto 8087, rol Admin)

| Verbo | Ruta | Qué hace | API de Kafka |
|---|---|---|---|
| GET | `/admin/cluster` | Brokers, controller, id del clúster | `describeCluster` |
| GET | `/admin/topics` | Lista con particiones y RF | `listTopics` + `describeTopics` |
| GET | `/admin/topics/{nombre}` | Detalle: líder, réplicas e ISR por partición, más las configs | `describeTopics` + `describeConfigs` |
| POST | `/admin/topics` | Crear `{nombre, particiones, replicas, configs{retention.ms, cleanup.policy, min.insync.replicas}}` | `createTopics` |
| PATCH | `/admin/topics/{nombre}/config` | Modificar configs (retención, cleanup…) | `incrementalAlterConfigs` |
| POST | `/admin/topics/{nombre}/partitions` | Aumentar particiones (Kafka no permite reducirlas) | `createPartitions` |
| DELETE | `/admin/topics/{nombre}` | Eliminar | `deleteTopics` |
| GET | `/admin/consumer-groups` | Lista de grupos y estado | `listConsumerGroups` |
| GET | `/admin/consumer-groups/{id}` | Miembros, asignación, offset comprometido, end offset y **lag** por partición | `describeConsumerGroups` + `listConsumerGroupOffsets` + `listOffsets` |

- Además, beans `NewTopic` con `TopicBuilder` para los 4 tópicos de la tabla, leídos de `barriodigital.kafka.topics.*`. `KafkaAdmin` los crea al arrancar y no toca los que ya existen.
- Validación: nombre `^[a-zA-Z0-9._-]{1,249}$`, particiones ≥ 1, RF entre 1 y 3, y configs dentro de una lista blanca. Errores con `ProblemDetail`: 400, 404 (`UnknownTopicOrPartitionException`), 409 (`TopicExistsException`), 502 (broker no disponible).
- Tests: servicio con un `AdminClient` mockeado y API con MockMvc (401, 403, 201, 400, 404, 409), igual que `AdminApiTest` en rabbitadmin.

### Infra
- **`kafka/compose.yml`:**
  - `KAFKA_CFG_MIN_INSYNC_REPLICAS: 2`
  - `KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: "false"` (después de que kafkaadmin haya creado los tópicos)
  - `KAFKA_CFG_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3` (opcional)
  - versión fija de `kafka-ui`
- **`apps/compose.yml`:** servicio `kafkaadmin` en :8087 con `KAFKA_BOOTSTRAP_SERVERS` y la config de Entra (`&aad`). En `apps/compose.local.yml`, agregar `rabbitadmin` (hoy falta) y `kafkaadmin`.
- **BD:** versionar en `infra/db/` el SQL de creación de los 4 usuarios Oracle (hoy solo está en `AWS-Infraestructura.md`).

### Frontend
- `/reports` y `/audit` con **auto-refresh cada 10 s** y botón de pausa. Se reutiliza el patrón de `frontend-barriodigital/src/app/queues/queues.component.ts:104` (`merge(timer(0, CADA_MS)…, refrescar$)` + `exhaustMap`) y se muestra "actualizado hace X s". Esto es lo que se muestra en el indicador 6 de EP6 (12%).
- Opcional: una vista `/kafka` (Admin) que llame a kafkaadmin vía el BFF para mostrar el lag dentro de la app. EP6 se puede cumplir solo con Kafka UI.

### Fuera de alcance (decidido)
- **Kafka Streams** (clase 3.1.2): ninguna pauta lo pide. Si sobra tiempo, podría calcular "trámites por hora" con una ventana *tumbling* en report.
- **Outbox transaccional:** se defiende como mejora conocida (at-most-once documentado en `TramiteEventRelay`).
- **Migrar la BD a RDS:** se mantiene Oracle en EC2.

---

## 5. Backlog priorizado

### P0 — antes de tocar código
| # | Tarea | Detalle |
|---|---|---|
| P0.1 | **Actualizar clones locales** | `frontend`, `audit`, `bff` y `requests` están **2 commits detrás** de GitHub (PR de Francisco del 19-10: seguimiento por pasos, nota, auditoría por persona y vista `/queues`): `git pull --ff-only`. `notify` (13↔13) y `rabbitadmin` (10↔10) tienen historias divergentes **con contenido idéntico** (`git diff HEAD origin/main` vacío): se pueden igualar sin perder nada con `git reset --hard origin/main` |
| P0.2 | Crear el repo `PhamNukz/ms-barriodigital-kafkaadmin` | El link ya está en el `.txt` de entrega |

### Sesión A — Kafka backend (`requests`, `audit`, `report`) · EP5 ind. 1, 2, 4, 5, 6, 8
1. Nombres de tópico en yml (`barriodigital.kafka.topics.*`).
2. Productor: config explícita (`acks`, idempotencia) + callback de `send()` + campo `type`.
3. Productor y DTO de `audit.timeline` (`AuditEntry`) en requests; listener en audit (grupo `audit-svc`).
4. Capa `service` en audit y report; los listeners solo delegan.
5. `ErrorHandlingDeserializer` + `DefaultErrorHandler` + DLT + validación + logs con contexto.
6. `listener.concurrency: 3` y trusted packages acotados.
7. Tests: publisher (tópico y key), report listener, error handler (opcional `@EmbeddedKafka`).

### Sesión B — `ms-barriodigital-kafkaadmin` (repo nuevo) · EP5 ind. 3, 7, 9 + instrucción 12
1. Copiar el molde de rabbitadmin: pom con `spring-kafka`, seguridad, `ApiExceptionHandler`, CI, Dockerfile y `.gitignore`.
2. Beans `NewTopic` desde el yml (4 tópicos con sus configs).
3. Endpoints de la tabla, `KafkaAdminService` con `AdminClient` y DTO validados.
4. Tests (servicio + API) y README con la tabla de endpoints y los comandos CLI equivalentes.

### Sesión C — infra + frontend · EP5 ind. 7, EP6 ind. 1, 6
1. `kafka/compose.yml`: `min.insync`, `auto.create=false` (después de B) y versión fija de `kafka-ui`.
2. `apps/compose.yml` y `compose.local.yml`: kafkaadmin (+ rabbitadmin en local).
3. `infra/db/init.sql` (usuarios Oracle) + README de infra con la CLI de tópicos y grupos.
4. Frontend: auto-refresh en `/reports` y `/audit`.
5. Higiene: `.gitignore` en `barriodigital-docs` y `git rm --cached -r .idea`.

### Sesión D — demo EP6 (después de A–C)
1. Encender el lab, desplegar (`apps`, `kafka` por scp) y verificar `ec2-kafka`.
2. Entra I2: roles y usuarios por rol en el portal.
3. Script curl para el JWT: sin token, adulterado, expirado y válido.
4. Guion EP6 (5–10 min) que cubra los 9 indicadores, con demos de broker caído, lag y poison pill → DLT.
5. Regenerar `ruta-barriodigital-prueba3.html` con las líneas definitivas.

**Dependencias:** A y B pueden ir en paralelo porque tocan repos distintos. C necesita que B haya creado los tópicos antes de apagar el auto-create. D va al final. Todos los cambios de compose quedan en C, para que dos sesiones no editen los mismos archivos.
