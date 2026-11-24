# Evaluación Parcial N° 5
## Encargo | Estudiante

| Sigla | Nombre Asignatura | Tiempo Asignado | % Ponderación | Semana inicio |
| :--- | :--- | :--- | :--- | :--- |
| **DSY1107** | Desarrollo Cloud Native I | 5 horas pedagógicas | 12% | EFT |

> Transcripción de [`EP5_DSY1107_Estudiante_encargo.pdf`](EP5_DSY1107_Estudiante_encargo.pdf).
> Comparte descripción con la [pauta de presentación](Pauta_Presentacion_Prueba3.md): aquí puntúa el **código entregado**, en EP6 lo **explicado y demostrado en vivo**.
> A diferencia de la Prueba 2, **esta pauta no pide matriz de funcionalidades**. Las instrucciones de RabbitMQ, JWT, BD cloud y `.gitignore` se mantienen: son acumulativas.

---

## 1. Instrucciones generales

### Descripción
* Esta etapa busca evaluar la capacidad del estudiante para **integrar sistemas de streaming y analítica**.
* Se observará el **uso correcto de tópicos**, la **publicación y consumo de eventos**, la **justificación del diseño**, y cómo **Kafka complementa la arquitectura existente sin afectar las integraciones previas con RabbitMQ**.

| Evaluación | Tipo de situación evaluativa | Distribución de porcentajes | Individual/Grupal |
| :--- | :--- | :--- | :--- |
| **Evaluación Parcial N°5** (12%) | Encargo | 100% | **Parejas** |
| **Total** | | 100% | |

* El encargo corresponde al código de los componentes frontend y backend del sistema, entregado vía GitHub.
* El tiempo asignado para desarrollar esta evaluación es de 2 semanas para la elaboración del encargo y de la presentación.
* Las/los estudiantes inician el trabajo del encargo en el Taller de Proyectos (TAITE 7), pero deben finalizarlo junto a presentación en su tiempo de trabajo personal.

### Instrucciones específicas de la Evaluación
| # | Instrucción | Origen |
|---|---|---|
| 1 | Los componentes desarrollados, frontend y backend, se entregan mediante el envío a el/la docente del código fuente. | heredada |
| 2 | El código de todos los componentes del backend debe **compilar, seguir buenas prácticas y responder a pruebas básicas**. | heredada |
| 3 | El código del frontend debe estar **completo, modular, sin errores de compilación y con vistas funcionales**. | heredada |
| 4 | La integración del backend con la **base de datos cloud** debe estar configurada correctamente mediante **entidades, repositorios y propiedades de conexión**. | heredada |
| 5 | El backend debe incluir **filtros que validen el JWT** recibido desde el IDaaS para autorizar las peticiones. | heredada |
| 6 | El frontend debe implementar el **flujo de login con IDaaS** y utilizar el JWT en las llamadas al backend. | heredada |
| 7 | Para ambos contextos, front y back, solo debe subirse a los repositorios lo que corresponda a la tecnología utilizada, configurando los archivos **`.gitignore`** necesarios para lograr esto. | heredada |
| 8 | Los microservicios deben incluir en su código **productores y consumidores que se conecten a colas RabbitMQ**. | heredada |
| 9 | Los microservicios deben manejar mensajes no entregados **enviándolos a DLQ y registrándolos en logs**. | heredada |
| 10 | El **microservicio administrador de RabbitMQ** debe permitir la creación y eliminación de colas, exchanges y bindings. | heredada |
| 11 | Los microservicios deben incluir en su código **productores y consumidores que se conecten a tópicos Kafka**. | **nueva** |
| 12 | El **microservicio administrador de Kafka** debe permitir la **creación, modificación y eliminación de tópicos y configuraciones**. | **nueva** |
| 13 | El proyecto debe incluir un archivo **docker-compose funcional para levantar un clúster de RabbitMQ**. | heredada |
| 14 | El proyecto debe incluir un archivo **docker-compose funcional para levantar una arquitectura Kafka con Zookeeper y brokers**. | **nueva** |
| 15 | El proyecto debe incluir un archivo **docker-compose funcional para levantar Kafka-ui** y permitir la administración de brokers y tópicos. | **nueva** |

### Aspectos formales
* **Formato**: el backend debe corresponder a varios microservicios construidos en Java con Spring Boot, el frontend debe ser un componente Angular. Ambos tipos de componentes deben ser entregados como enlaces a GitHub.
* **Medio de entrega**: copiar los enlaces de los repositorios de GitHub a AVA y enviar copia al correo del docente, en el plazo de entrega establecido. (Lista lista para pegar: [`Repositorios-Entrega-Prueba3.txt`](../../Repositorios-Entrega-Prueba3.txt), archivo local fuera del repo.)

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
| 1 | Configuración completa del cliente Kafka (bootstrap servers, serializers, consumer groups, propiedades avanzadas) | 12% |
| 2 | Productores y consumidores con DTO que interactúan con **los dos tópicos** | 12% |
| 3 | Microservicio administrador: crear, listar y mantener tópicos y configuraciones | 6% |
| 4 | **Productores Kafka** con DTO bien estructurados y serializers adecuados | **14%** |
| 5 | **Consumidores Kafka** (`@KafkaListener`) con lógica de dominio separada de la mensajería | **14%** |
| 6 | Manejo de errores: logging, validación de payloads, control de reintentos | 12% |
| 7 | Parámetros de tópicos: retención, cleanup policy, particiones, factor de replicación | 12% |
| 8 | Consumer groups para balancear carga y dar resiliencia | 12% |
| 9 | Administrador o scripts: crear, actualizar e inspeccionar tópicos **y consumer groups** | 6% |
| | **Total** | **100%** |

---

### Indicadores de Evaluación (Ponderación Total: 100%)

1. **El código del microservicio incluye la configuración completa del cliente Kafka, con conexión a los brokers levantados en Docker Compose y propiedades que permiten publicar y consumir mensajes desde los tópicos con sus particiones y réplicas definidas (Ponderación: 12%)**
   * **100%**: La configuración del cliente Kafka está completa y correctamente definida, **incluyendo bootstrap servers, serializers, consumer groups y propiedades avanzadas**. Permite publicar y consumir mensajes **desde ambos tópicos sin cambios adicionales**.
   * **80%**: La configuración es funcional y contiene todos los elementos principales, aunque falta algún parámetro secundario o mejora menor.
   * **60%**: La configuración está presente pero incompleta o dispersa, lo que dificulta su mantenimiento o provoca inconsistencias en el consumo o la publicación.
   * **30%**: La configuración existe pero es incorrecta, insuficiente o no permite la comunicación estable con los brokers.
   * **0%**: No existe configuración del cliente Kafka en el código de los microservicios.

2. **El código declara productores y consumidores que interactúan con los dos tópicos configurados, utilizando estructuras tipadas como DTO y validando que los microservicios puedan escribir y leer mensajes de manera coherente con la arquitectura Kafka del proyecto (Ponderación: 12%)**
   * **100%**: Productores y consumidores están completamente implementados usando **DTO estructurados** y lógica clara. **Interactúan correctamente con ambos tópicos** siguiendo la arquitectura definida.
   * **80%**: Productores y consumidores funcionan de forma adecuada, aunque presentan oportunidades menores de mejora en la estructura o validación.
   * **60%**: Los productores o consumidores están implementados de forma parcial o **no interactúan consistentemente con ambos tópicos**.
   * **30%**: El código incluye productores o consumidores, pero funcionan de manera incorrecta o inestable.
   * **0%**: No se observa implementación funcional de productores o consumidores.

3. **El código del microservicio administrador incluye endpoints o clases que permiten crear, listar o mantener componentes de Kafka como tópicos y configuraciones básicas, demostrando capacidad de gestión sobre la plataforma de streaming (Ponderación: 6%)**
   * **100%**: El microservicio administrador implementa **operaciones completas para crear, listar y administrar tópicos y configuraciones básicas**, funcionando como una capa de gestión sólida.
   * **80%**: Implementa la mayoría de las operaciones necesarias, aunque alguna función secundaria está incompleta.
   * **60%**: El microservicio ofrece solo un subconjunto de las operaciones y requiere acciones externas para tareas de administración.
   * **30%**: Las capacidades de administración son mínimas o no confiables.
   * **0%**: No implementa endpoints o clases para administrar componentes de Kafka.

4. **El código de los microservicios contiene productores Kafka correctamente implementados, enviando eventos a los tópicos configurados con uso de DTO bien estructurados y serializers adecuados para los tipos de datos manejados (Ponderación: 14%)**
   * **100%**: Los productores están correctamente implementados con **DTO claros, serializers adecuados y lógica alineada al diseño del sistema**.
   * **80%**: Los productores funcionan de manera correcta, aunque existe algún detalle menor por mejorar en validación o estructura.
   * **60%**: Los productores existen pero presentan inconsistencias o cubren solo parte del flujo esperado.
   * **30%**: Los productores están implementados pero no son funcionales o presentan errores frecuentes.
   * **0%**: No existen productores Kafka en el código.

5. **El código implementa consumidores Kafka que procesan eventos de forma coherente con los flujos de negocio, utilizando `@KafkaListener` u otra API equivalente y manteniendo la lógica de procesamiento separada de la infraestructura de mensajería (Ponderación: 14%)**
   * **100%**: Los consumidores están completamente implementados usando `@KafkaListener` o equivalente y procesan los eventos respetando los flujos de negocio, **con clara separación entre lógica de dominio y mensajería**.
   * **80%**: Los consumidores funcionan correctamente, aunque se observan oportunidades menores de mejora en separación de responsabilidades.
   * **60%**: Los consumidores están implementados pero de forma parcial o con uso inconsistente de los tópicos.
   * **30%**: Los consumidores existen pero no procesan eventos correctamente o la implementación es inestable.
   * **0%**: No existen consumidores Kafka en el código.

6. **El código demuestra manejo adecuado de errores durante el procesamiento de eventos, utilizando estrategias como logging, validación de payloads o control de reintentos que aseguran que los mensajes defectuosos o inesperados no interrumpan el funcionamiento del sistema (Ponderación: 12%)**
   * **100%**: El manejo de errores está completamente implementado, **incluyendo validaciones, logging contextual y control de reintentos**, evitando efectos adversos en el sistema.
   * **80%**: El manejo de errores es correcto, aunque falta cubrir algunos escenarios excepcionales.
   * **60%**: Existe un manejo básico de errores, pero no es suficiente para asegurar estabilidad ante situaciones complejas.
   * **30%**: El manejo de errores es mínimo y deja al sistema vulnerable ante fallas.
   * **0%**: No existe manejo de errores en el procesamiento de eventos.

7. **El código o archivos de configuración contienen parámetros de administración de tópicos tales como niveles de retención, cleanup policy, número de particiones y factor de replicación ajustados a los requerimientos de los distintos flujos de datos (Ponderación: 12%)**
   * **100%**: Los parámetros de administración están correctamente configurados y **alineados con los requerimientos de cada flujo de datos**.
   * **80%**: La configuración incluye la mayoría de los parámetros necesarios, con pequeños ajustes pendientes.
   * **60%**: Algunos parámetros están configurados, pero faltan elementos clave para la administración completa del tópico.
   * **30%**: La configuración existe pero es incorrecta o insuficiente para los requerimientos del sistema.
   * **0%**: No se observan configuraciones de administración de tópicos.

8. **El código demuestra la configuración y uso de consumer groups adecuados para balancear carga o asegurar procesamiento resiliente, permitiendo que distintos microservicios compartan o dividan responsabilidades según el caso de uso (Ponderación: 12%)**
   * **100%**: Los consumer groups están correctamente configurados y **permiten balanceo, resiliencia y distribución** según las necesidades del sistema.
   * **80%**: Los consumer groups están implementados de forma adecuada, aunque con menos detalle estratégico en su configuración.
   * **60%**: Existen consumer groups, pero no están bien alineados al caso de uso o están configurados parcialmente.
   * **30%**: Los consumer groups existen pero no funcionan correctamente o no influyen en el procesamiento.
   * **0%**: No se emplean consumer groups en el sistema.

9. **El código del microservicio administrador o scripts de infraestructura incluyen operaciones para crear, actualizar o inspeccionar tópicos y grupos de consumidores, mostrando capacidad de gestionar la plataforma Kafka de manera controlada y replicable (Ponderación: 6%)**
   * **100%**: El microservicio o scripts implementan **operaciones completas y replicables para administrar tópicos y consumer groups**, demostrando dominio total sobre la gestión de Kafka.
   * **80%**: Implementa la mayoría de las operaciones, aunque con algún detalle pendiente para casos más avanzados.
   * **60%**: Incluye algunas operaciones de administración, pero faltan funcionalidades clave para la gestión completa.
   * **30%**: La administración es mínima y no demuestra un uso real de las herramientas.
   * **0%**: No existen herramientas o servicios para administrar Kafka en el sistema.

> Estado de cada indicador frente al código actual: ver [`Cumplimiento-Prueba3.md`](../Cumplimiento-Prueba3.md).
