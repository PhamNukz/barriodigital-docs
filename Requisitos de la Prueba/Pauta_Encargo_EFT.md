# Evaluación Final Transversal (EFT) · Encargo

**DSY1107 · Desarrollo Cloud Native I** · Instrucciones y pauta (estudiante), 2025

Transcrita de `EFT_DSY1107_Estudiante_encargo.pdf`.

## 1. Instrucciones generales

La EFT es el producto final del proyecto desarrollado en parejas durante el semestre y su defensa. El encargo pondera 20 % de la EFT (la defensa, 80 %) y la EFT pondera 40 % de la asignatura. Entrega en la semana 18.

## 2. Qué se entrega

El código fuente de los componentes del sistema:

- Todo el backend compila, sigue buenas prácticas y responde a pruebas básicas.
- El frontend está completo, modular, sin errores de compilación y con vistas funcionales.
- Integración con la base de datos cloud mediante entidades, repositorios y propiedades de conexión.
- El backend tiene filtros que validan el JWT del IDaaS para autorizar las peticiones.
- El frontend implementa el login con IDaaS y usa el JWT en las llamadas al backend.
- Productores y consumidores conectados a colas RabbitMQ.
- Mensajes no entregados enviados a DLQ y registrados en logs.
- Microservicio administrador de RabbitMQ: creación y eliminación de colas, exchanges y bindings.
- Productores y consumidores conectados a tópicos Kafka.
- Microservicio administrador de Kafka: creación, modificación y eliminación de tópicos y configuraciones.
- docker-compose funcional para un clúster RabbitMQ.
- docker-compose funcional para Kafka con Zookeeper y brokers.
- docker-compose funcional para Kafka-ui.

### Aspectos formales
- Código en GitHub, con buenas prácticas de versionamiento.
- Entrega: URL de los repositorios en AVA y copia al correo del docente, dentro del plazo.

## 3. Pauta de evaluación

Niveles de logro: Muy buen desempeño 100 % · Buen desempeño 80 % · Aceptable 60 % · Incipiente 30 % · No logrado 0 %.

| # | Indicador | Para el 100 % | Peso |
|---|---|---|---|
| 1 | Backend completo y sin errores | Compila y responde a todas las pruebas | 11 % |
| 2 | Frontend completo y sin errores | Compila y ejecuta todas las vistas | 9 % |
| 3 | Frontend integrado con el IDaaS | Flujo de login sin errores | 6 % |
| 4 | Backend integrado con el IDaaS | Valida JWT y controla el acceso a recursos | 6 % |
| 5 | Backend integrado con base de datos cloud | Entidades, repositorios y CRUD operativos | 6 % |
| 6 | Clúster RabbitMQ en la nube con docker-compose | El archivo levanta un clúster funcional | 8 % |
| 7 | Microservicios escriben y leen de las colas | Producen y consumen correctamente | 12 % |
| 8 | Microservicios integrados con las DLQ | Registran los mensajes no entregados desde la DLQ | 6 % |
| 9 | Microservicio administrador de RabbitMQ | Administra colas, exchanges y bindings por completo | 6 % |
| 10 | Kafka con Zookeeper de 3 nodos y 3 brokers (docker-compose) | Levanta 3 + 3 funcionales | 15 % |
| 11 | Microservicios escriben y leen de los tópicos | Producen y consumen en los tópicos configurados | 10 % |
| 12 | Microservicio administrador de Kafka | Administra tópicos y configuraciones por completo | 5 % |
| | **Total** | | **100 %** |
