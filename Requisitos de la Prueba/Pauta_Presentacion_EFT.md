# Evaluación Final Transversal (EFT) · Presentación

**DSY1107 · Desarrollo Cloud Native I** · Instrucciones y pauta (estudiante), 2025

Transcrita de `EFT_DSY1107_Estudiante_presentación.pdf`.

## 1. Instrucciones generales

La EFT es el producto final del proyecto desarrollado en parejas durante el semestre, y su defensa, evaluada individualmente: una solución distribuida de microservicios en la nube, con frontend y backend integrados con un IDaaS, un API Manager, un clúster RabbitMQ y una arquitectura Kafka.

| Parte | Peso dentro de la EFT | Modalidad |
|---|---|---|
| Encargo | 20 % | Grupal |
| Defensa | 80 % | Individual |

- La EFT pondera 40 % de la asignatura. Tiempo: 4 horas pedagógicas; 2 semanas en total.
- Instrucciones en la semana 16; entrega de producto y presentación en la semana 18.
- El encargo se elabora en parejas.
- El documento dice en una parte que la defensa es un **video individual** y en otra que se realiza **de manera grupal respondiendo dudas del docente**. Conviene confirmarlo con el docente.

## 2. Qué debe incluir la defensa

Cada estudiante fundamenta la propuesta, justifica el diseño y las tecnologías, y muestra su funcionamiento.

1. Mostrar en la plataforma cloud la instancia de **API Manager** en funcionamiento.
2. Mostrar la **configuración del API Manager** que permite llamar a los endpoints del backend.
3. Demostrar que el **frontend consume los endpoints a través del API Manager**.
4. Mostrar que el API Manager **valida JWT**: rechaza peticiones inválidas y acepta las correctas.
5. Mostrar la creación del **tenant en IDaaS** y los usuarios registrados.
6. Demostrar que el frontend usa **OAuth 2.0 / OpenID Connect** para iniciar sesión y obtener un JWT válido.
7. Mostrar en la nube que **backend y frontend están desplegados**, activos e integrados.
8. Mostrar **dos nodos RabbitMQ** configurados y su integración en un **clúster**.
9. Demostrar que existen **tres colas** con sus respectivas **DLQ** funcionando.
10. Mostrar exchanges **direct** y **topic** correctamente configurados.
11. Demostrar en la nube la ejecución de **docker-compose** levantando RabbitMQ o Kafka.
12. Mostrar en **Kafka-ui** dos tópicos con **3 particiones y 3 réplicas** cada uno.

### Aspectos formales
- Duración: entre 5 y 10 minutos.
- Orden e hilo conductor, con lenguaje técnico.

## 3. Pauta de evaluación

Niveles de logro: Muy buen desempeño 100 % · Buen desempeño 80 % · Aceptable 60 % · Incipiente 30 % · No logrado 0 %.

| # | Indicador | Para el 100 % | Peso |
|---|---|---|---|
| 1 | Crea una instancia del API Manager en la nube | La crea y la muestra totalmente funcional | 7 % |
| 2 | Configura el API Manager para llamar a todos los endpoints del backend | Todas las rutas configuradas correctamente | 9 % |
| 3 | El API Manager puede ser llamado desde el frontend y expone todos los endpoints | Expone todos y el frontend accede sin problemas | 9 % |
| 4 | Integra el API Manager con el IDaaS para validar los JWT antes de llegar al backend | Valida por completo: rechaza inválidos y acepta válidos | 10 % |
| 5 | Crea un tenant que almacene usuarios en la nube | Tenant con usuarios almacenados correctamente | 6 % |
| 6 | Tenant configurado para OAuth 2.0 / OpenID Connect, con JWT | Configura y demuestra el login en el frontend con JWT válido | 11 % |
| 7 | Despliega todos los componentes backend y frontend en la nube | Desplegados, accesibles e integrados | 9 % |
| 8 | Configura dos nodos RabbitMQ | Dos nodos activos en la nube | 2 % |
| 9 | Clúster RabbitMQ con esos dos nodos | Clúster funcional | 5 % |
| 10 | Tres colas para distintas funcionalidades | Tres colas funcionales e integradas al sistema | 6 % |
| 11 | Cada cola con su DLQ para los mensajes muertos | DLQ en cada cola **y demuestra la redirección** de mensajes fallidos | 6 % |
| 12 | Exchanges direct y topic | Ambos configurados y asociados correctamente | 5 % |
| 13 | Dos tópicos con 3 particiones y 3 réplicas | Ambos tópicos así configurados | 9 % |
| 14 | Kafka-ui con docker-compose para administrar Kafka | Demuestra la administración completa de brokers y tópicos | 6 % |
| | **Total** | | **100 %** |
