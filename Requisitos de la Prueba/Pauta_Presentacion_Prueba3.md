# Evaluación Parcial N° 6
## Presentación | Instrucciones y pauta de evaluación | Estudiante

| Sigla | Nombre Asignatura | Tiempo Asignado | % Ponderación | Semana inicio |
| :--- | :--- | :--- | :--- | :--- |
| **DSY1107** | Desarrollo Cloud Native I | 5 horas pedagógicas | 18% | EFT |

> Transcripción de [`EP6_DSY1107_Estudiante_presentacion.pdf`](EP6_DSY1107_Estudiante_presentacion.pdf).
> El **checklist de demo** repite los 11 ítems de EP4 (el 11 se amplía a "RabbitMQ **o Kafka**") y suma el **ítem 12 (Kafka UI)**.
> La **rúbrica es 100% Kafka**: arquitectura, tópicos, Kafka UI, flujo, eventos, tiempo real, administración, monitoreo y casos de uso.

---

## 1. Instrucciones generales

### Descripción
* Esta etapa busca evaluar la capacidad del estudiante para **integrar sistemas de streaming y analítica**.
* Se observará el **uso correcto de tópicos**, la **publicación y consumo de eventos**, la **justificación del diseño**, y cómo **Kafka complementa la arquitectura existente sin afectar las integraciones previas con RabbitMQ**.

| Evaluación | Tipo de situación evaluativa | Distribución de porcentajes | Individual/Grupal |
| :--- | :--- | :--- | :--- |
| **Evaluación Parcial N°6** (18%) | Presentación | 100% | **Individual** |
| **Total** | | 100% | |

* El encargo corresponde al código de los componentes frontend y backend del sistema, entregado vía GitHub.
* El tiempo asignado para desarrollar esta evaluación es de 2 semanas para la elaboración del encargo y de la presentación.
* Las/los estudiantes inician el trabajo del encargo en el Taller de Proyectos (TAITE 7), pero deben finalizarlo junto a presentación en su tiempo de trabajo personal.

### Instrucciones específicas de la Evaluación
La presentación del proyecto se realiza de **manera grupal**, respondiendo dudas que el docente realice. **Cada estudiante fundamenta la propuesta desarrollada**, justificando el diseño, tecnologías utilizadas en el sistema y mostrando su funcionamiento.

La presentación debe incluir los siguientes elementos:

| # | El estudiante debe… | vs EP4 |
|---|---|---|
| 1 | mostrar en la plataforma cloud la **creación de la instancia de API Manager** en funcionamiento. | igual |
| 2 | mostrar la **configuración del API Manager** que permite llamar a los endpoints del backend. | igual |
| 3 | demostrar que el **frontend consume los endpoints a través del API Manager** correctamente configurado. | igual |
| 4 | mostrar que el **API Manager valida JWT**, rechazando peticiones inválidas y aceptando las correctas. | igual |
| 5 | mostrar la **creación del tenant en IDaaS** y la existencia de usuarios registrados. | igual |
| 6 | demostrar que el frontend utiliza **OAuth 2.0 / OpenID Connect** para iniciar sesión y obtener un JWT válido. | igual |
| 7 | mostrar en la nube que el **backend y el frontend están desplegados, activos e integrados**. | igual |
| 8 | mostrar la existencia de **dos nodos RabbitMQ** configurados y su **integración en un clúster**. | igual |
| 9 | demostrar que existen **tres colas de mensajes con sus respectivas DLQ** funcionando. | igual |
| 10 | mostrar la existencia de **exchanges de tipo direct y topic** correctamente configurados en RabbitMQ. | igual |
| 11 | demostrar en la nube la ejecución de **docker-compose levantando servicios de RabbitMQ o Kafka**. | ampliado |
| 12 | mostrar en **Kafka-ui** la creación de **dos tópicos con 3 particiones y 3 réplicas cada uno**. | **nuevo** |

### Aspectos formales
* **La presentación debe tener entre 5 y 10 minutos de duración.**
* La información presentada debe tener un **orden e hilo conductor**, haciendo uso de un **lenguaje técnico**.

### Materiales, herramientas o insumos requeridos
* Materiales y contenidos académicos proporcionados durante el curso, incluyendo especificaciones técnicas, análisis previos y guías de referencia.
* Computadores disponibles en taller de proyectos (TAITE 7).

---

## 2. Pauta de Evaluación

### Niveles de Desempeño
* **Muy buen desempeño (100%)**: Demuestra un desempeño destacado, evidenciando el logro de todos los aspectos evaluados en el indicador.
* **Buen desempeño (80%)**: Demuestra un alto desempeño del indicador, presentando pequeñas omisiones, dificultades y/o errores.
* **Desempeño aceptable (60%)**: Demuestra un desempeño competente, evidenciando el logro de los elementos básicos del indicador, pero con omisiones, dificultades o errores.
* **Desempeño incipiente (30%)**: Presenta importantes omisiones, dificultades o errores en el desempeño, que no permiten evidenciar los elementos básicos del logro del indicador, por lo que no puede ser considerado competente.
* **Desempeño no logrado (0%)**: Presenta ausencia o incorrecto desempeño.

### Resumen de ponderaciones

| # | Indicador | Ponderación |
|---|---|---|
| 1 | Arquitectura Kafka en Docker Compose: rol de los **3 Zookeeper y 3 brokers**, disponibilidad y tolerancia a fallos | 10% |
| 2 | Justificación de **2 tópicos × 3 particiones × 3 réplicas** (paralelismo, rendimiento, resiliencia) | 10% |
| 3 | **Kafka UI**: administrar brokers, tópicos, particiones y mensajes | 5% |
| 4 | **Flujo completo** de producción y consumo entre microservicios, y por qué streaming resuelve el requerimiento | 12% |
| 5 | **Diseño de los eventos**: estructura y por qué cada campo es necesario | 6% |
| 6 | **Reacción en tiempo real** a nuevos eventos (actualizaciones automáticas o procesos derivados) | 12% |
| 7 | **Administración**: particiones, réplicas, retention, consumer groups y configuraciones según necesidad | **15%** |
| 8 | **Monitoreo**: offsets, **lag** y distribución del consumo en Kafka UI o CLI | **15%** |
| 9 | **Casos de uso** de streaming y cómo tópicos, grupos y retención responden a cada uno | **15%** |
| | **Total** | **100%** |

---

### Indicadores de Evaluación (Ponderación Total: 100%)

1. **El estudiante explica de manera clara la arquitectura Kafka implementada con Docker Compose, describiendo el rol de los tres nodos Zookeeper, los tres brokers y cómo esta configuración soporta disponibilidad y tolerancia a fallos dentro del sistema (Ponderación: 10%)**
   * **100%**: Explica con claridad **el rol de cada nodo Zookeeper y broker** y relaciona correctamente esta estructura con **tolerancia a fallos y alta disponibilidad**.
   * **80%**: Explica la arquitectura en general con buena comprensión, aunque falta profundidad en algunos detalles.
   * **60%**: Describe la arquitectura, pero de forma superficial, sin conectar completamente con tolerancia a fallos.
   * **30%**: Explicación incompleta o con confusión sobre el rol de Zookeeper o de los brokers.
   * **0%**: No explica la arquitectura Kafka implementada.

2. **El estudiante justifica la creación de dos tópicos con tres particiones y tres réplicas, explicando cómo esta configuración contribuye al procesamiento distribuido y a la resiliencia del sistema frente a grandes volúmenes de datos (Ponderación: 10%)**
   * **100%**: Justifica con claridad la elección de tres particiones y tres réplicas, explicando cómo **aumentan el rendimiento, permiten paralelismo y aseguran resiliencia ante fallos**.
   * **80%**: Explica correctamente la utilidad de particiones y réplicas, aunque con menor profundidad en su impacto sobre el rendimiento o la robustez del sistema.
   * **60%**: Menciona la configuración, pero no relaciona claramente su importancia con los requerimientos del sistema o con el procesamiento distribuido.
   * **30%**: Menciona las particiones o réplicas de forma superficial o con explicación incompleta.
   * **0%**: No justifica la configuración de los tópicos.

3. **El estudiante muestra el uso de Kafka UI levantado con Docker Compose y explica cómo, a través de esta herramienta, se administran los brokers, los tópicos, las particiones y los mensajes, demostrando comprensión de su relevancia en la operación del sistema (Ponderación: 5%)**
   * **100%**: Demuestra y explica claramente cómo se administran **brokers, tópicos, particiones y mensajes** usando Kafka UI, relacionando estas acciones con el funcionamiento y monitoreo del sistema.
   * **80%**: Muestra el uso general de Kafka UI y explica la mayoría de sus funciones principales.
   * **60%**: Muestra Kafka UI, pero explica solo parte de su funcionalidad o sin suficiente claridad.
   * **30%**: Presentación superficial que no permite comprender el rol de Kafka UI en la administración del sistema.
   * **0%**: No muestra Kafka UI ni explica su uso.

4. **El estudiante explica cómo los microservicios producen y consumen eventos desde los tópicos definidos, mostrando el flujo completo de datos y justificando cómo este mecanismo de streaming resuelve los requerimientos funcionales o de rendimiento del sistema (Ponderación: 12%)**
   * **100%**: Explica el **flujo completo de producción y consumo** de eventos, mostrando cómo los microservicios interactúan mediante tópicos y **justificando claramente por qué este mecanismo resuelve los requerimientos** del sistema.
   * **80%**: Describe correctamente el flujo entre microservicios, aunque sin total profundidad o detalle en los beneficios de este enfoque.
   * **60%**: Explica solo una parte del flujo o lo hace de forma superficial.
   * **30%**: La explicación es confusa y no permite entender cómo se comunican los microservicios mediante eventos.
   * **0%**: No explica el flujo de producción y consumo de eventos.

5. **El estudiante describe el diseño de los eventos utilizados en la solución, explicando la estructura de la información transmitida y cómo se garantiza que los mensajes contienen los datos necesarios para responder a los casos de uso planteados (Ponderación: 6%)**
   * **100%**: Describe claramente la estructura de los eventos, explicando **por qué cada campo es necesario** y cómo esto garantiza que los casos de uso puedan resolverse adecuadamente.
   * **80%**: Explica la estructura general de los eventos con comprensión adecuada, aunque sin detallar cada elemento.
   * **60%**: Menciona la estructura, pero sin relacionarla bien con los requerimientos o casos de uso.
   * **30%**: Explicación superficial o incompleta de la estructura de los eventos.
   * **0%**: No explica cómo están diseñados los eventos.

6. **El estudiante muestra cómo el sistema responde a la llegada de nuevos eventos en tiempo real o cuasi real, evidenciando que la solución basada en streaming permite detectar cambios, actualizar estados o generar procesos automáticamente según lo solicitado (Ponderación: 12%)**
   * **100%**: Demuestra claramente cómo el sistema reacciona a nuevos eventos, **mostrando actualizaciones automáticas o procesos derivados** del flujo de streaming.
   * **80%**: Presenta la reacción del sistema a eventos, aunque con menor detalle sobre el funcionamiento interno.
   * **60%**: Muestra evidencia parcial del funcionamiento reactivo, sin cubrir todo el proceso.
   * **30%**: La demostración es confusa o insuficiente para evidenciar comportamiento basado en eventos.
   * **0%**: No muestra cómo el sistema responde a eventos.

7. **El estudiante explica cómo administra la plataforma Kafka, mostrando comprensión de conceptos como particiones, réplicas, retention, consumer groups y configuraciones utilizadas para resolver diferentes necesidades del sistema como rendimiento, disponibilidad o consistencia (Ponderación: 15%)**
   * **100%**: Explica con claridad **particiones, réplicas, retention, consumer groups** y cómo estas configuraciones permiten resolver necesidades específicas del sistema como **rendimiento, disponibilidad o consistencia**.
   * **80%**: Explica correctamente la mayoría de los conceptos, aunque con menor nivel de profundidad o conexión entre ellos.
   * **60%**: Menciona conceptos clave, pero sin explicar bien su relación con la administración de Kafka.
   * **30%**: Explica de forma superficial o con errores los conceptos fundamentales.
   * **0%**: No explica cómo administra Kafka ni sus conceptos principales.

8. **El estudiante demuestra mediante Kafka UI o CLI cómo supervisa el estado de los tópicos y consumidores, mostrando métricas relevantes como offsets, lag y distribución del consumo, y explica cómo esta información permite anticipar o resolver problemas operacionales (Ponderación: 15%)**
   * **100%**: Muestra claramente métricas como **offsets, lag y distribución del consumo**, explicando su significado y cómo permiten **detectar o anticipar problemas operacionales**.
   * **80%**: Muestra las métricas principales y explica su utilidad con detalle adecuado.
   * **60%**: Muestra métricas, pero sin explicar completamente su relevancia.
   * **30%**: La supervisión es limitada o la explicación no muestra comprensión real de las métricas.
   * **0%**: No supervisa métricas ni explica su uso.

9. **El estudiante describe cómo definió distintos casos de uso que requieren streaming y explica cómo la administración de tópicos, grupos de consumidores o políticas de retención permite que el sistema responda adecuadamente a cada necesidad funcional (Ponderación: 15%)**
   * **100%**: Describe casos de uso y explica claramente cómo **tópicos, consumer groups y políticas de retención se ajustan para satisfacer cada necesidad funcional**.
   * **80%**: Explica los casos de uso con buena claridad, aunque sin entrar en todos los detalles de administración.
   * **60%**: Presenta casos de uso, pero con conexión limitada entre ellos y la configuración de Kafka.
   * **30%**: Explicación parcial o incoherente de los casos de uso y su relación con la administración del sistema.
   * **0%**: No explica casos de uso asociados al streaming ni cómo se configuran.

> Estado de cada ítem e indicador, y qué mostrar en la demo: ver [`Cumplimiento-Prueba3.md`](../Cumplimiento-Prueba3.md).
