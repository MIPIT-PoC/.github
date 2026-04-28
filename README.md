# MIPIT-PoC

Middleware de interoperabilidad para pagos instantáneos transfronterizos basado en ISO 20022.

MIPIT-PoC es una prueba de concepto académica orientada a demostrar la viabilidad técnica de una arquitectura capaz de traducir, normalizar y enrutar mensajes financieros entre rieles de pago heterogéneos como PIX, SPEI y bre-b, utilizando un modelo canónico basado en un subconjunto de ISO 20022.[file:1][file:2][file:3][file:5] El proyecto se enfoca en la capa de mensajería y orquestación, sin procesar dinero real y operando únicamente con datos sintéticos, sandboxes o simuladores controlados.[file:1][file:2][file:5]

## Descripción

En distintos países, los sistemas de pagos inmediatos evolucionaron con formatos, reglas y contratos diferentes, lo que vuelve costosa la interoperabilidad directa entre rieles.[file:3] MIPIT-PoC propone una arquitectura middleware que desacopla esa heterogeneidad mediante una API unificada, un traductor canónico, un motor de normalización, un enrutador inteligente y adaptadores específicos por riel.[file:1][file:2][file:5]

El objetivo del PoC es generar evidencia técnica y académica de que una arquitectura modular basada en estándares abiertos puede soportar interoperabilidad semántica, trazabilidad end-to-end e idempotencia, sentando bases para futuras extensiones del sistema.[file:1][file:2][file:3]

## Objetivo

Desarrollar y validar un prototipo de middleware de interoperabilidad para pagos instantáneos transfronterizos que permita traducir y enrutar transacciones entre rieles heterogéneos mediante un modelo canónico alineado con ISO 20022.[file:1][file:2][file:3]

## Alcance

Este PoC se limita a un entorno académico y demostrativo centrado en la capa de mensajería y orquestación del middleware.[file:1][file:2] Dentro del alcance se incluyen los siguientes componentes:[file:1][file:2][file:5]

- API unificada para crear y consultar transacciones simuladas.[file:1][file:2][file:5]
- Traductor canónico bidireccional entre formatos nativos de riel y un subset de ISO 20022.[file:1][file:2][file:5]
- Módulo de normalización y validación semántica.[file:1][file:5]
- Enrutador inteligente basado en reglas configurables.[file:1][file:2][file:5]
- Adaptadores para rieles como PIX, SPEI y bre-b en modalidad sandbox o simulada.[file:1][file:2][file:5]
- Persistencia para trazabilidad, auditoría e idempotencia con PostgreSQL.[file:1][file:2]
- Observabilidad mediante logs, métricas y trazas distribuidas.[file:1][file:2][file:5]
- Frontend de simulación para inspeccionar el flujo end-to-end y los mensajes transformados.[file:1][file:2]

## Fuera de alcance

Por tratarse de una prueba de concepto académica, el sistema no implementa capacidades completas de producción.[file:1][file:2][file:5]

- No hay liquidación real de fondos.[file:1][file:2]
- No hay integración productiva con infraestructuras bancarias reales.[file:1][file:2][file:5]
- No se implementan procesos completos de AML o KYC.[file:1][file:5]
- No se cubre cumplimiento regulatorio integral ni certificaciones de operación financiera real.[file:1][file:5]
- No se incluyen mecanismos avanzados de alta disponibilidad, continuidad operativa o infraestructura financiera productiva.[file:5]

## Arquitectura

La solución se estructura alrededor de una API unificada que recibe solicitudes de pago, valida el request, aplica idempotencia y genera un identificador único para cada transacción.[file:1][file:2] A partir de allí, el middleware traduce la instrucción a un modelo canónico alineado con ISO 20022, normaliza campos, decide el riel destino mediante reglas de ruteo y delega el envío al adaptador correspondiente.[file:1][file:2][file:5]

A nivel conceptual, la arquitectura está compuesta por:[file:1][file:2][file:5]

- Frontend de simulación.[file:1][file:2]
- Core del middleware.[file:1][file:2][file:5]
- Traductor canónico.[file:1][file:2][file:5]
- Normalización.[file:1][file:5]
- Enrutador inteligente.[file:1][file:2][file:5]
- Adaptadores de riel.[file:1][file:2][file:5]
- Persistencia y auditoría.[file:1][file:2]
- Observabilidad con Prometheus, Grafana y OpenTelemetry.[file:1][file:2][file:5]
- Infraestructura reproducible con Docker y Docker Compose.[file:1][file:2]

## Flujo funcional

El flujo general de una transacción dentro del PoC sigue estas etapas:[file:1][file:2][file:5]

1. La UI o un cliente envía una solicitud de pago a la API unificada.[file:1][file:2]
2. La API valida el payload y aplica idempotencia mediante `Idempotency-Key`.[file:1][file:2][file:5]
3. El middleware genera un identificador único y registra el evento inicial de la transacción.[file:1][file:2][file:5]
4. El traductor transforma el mensaje hacia el modelo canónico basado en ISO 20022.[file:1][file:2][file:5]
5. El módulo de normalización estandariza formatos, monedas, identificadores y estados internos.[file:1][file:5]
6. El enrutador selecciona el riel destino según reglas de negocio y disponibilidad.[file:1][file:2][file:5]
7. El adaptador correspondiente envía la transacción al sandbox o simulador del riel destino.[file:1][file:2][file:5]
8. La respuesta del riel se normaliza y se actualiza el estado de la transacción.[file:1][file:2]
9. La UI consulta el estado y permite inspeccionar el mensaje original, el canónico y el traducido.[file:1][file:2]

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| API unificada | Recibir solicitudes, validar requests, exponer endpoints REST e implementar idempotencia.[file:1][file:2] |
| Traductor canónico | Convertir mensajes entre formatos nativos de riel y el modelo canónico ISO 20022 subset.[file:1][file:2][file:5] |
| Normalización | Estandarizar monedas, identificadores, fechas y estados internos.[file:1][file:5] |
| Enrutador inteligente | Seleccionar el riel destino con base en reglas configurables.[file:1][file:2][file:5] |
| Adaptadores de riel | Encapsular la integración con PIX, SPEI y bre-b por medio de sandboxes o simuladores.[file:1][file:2][file:5] |
| Persistencia | Almacenar transacciones, eventos de auditoría, reglas y claves de idempotencia.[file:1][file:2] |
| Observabilidad | Exponer logs, métricas y trazas para monitoreo y evidencia experimental.[file:1][file:2][file:5] |
| Frontend | Simular transacciones y visualizar el flujo end-to-end.[file:1][file:2] |

## Ecosistema de repositorios

La organización `MIPIT-PoC` agrupa varios repositorios especializados que representan el ecosistema del proyecto en torno al middleware, la UI, los adaptadores, la observabilidad, la infraestructura, las pruebas y la documentación.[web:23]

| Repositorio | Rol dentro del ecosistema |
|---|---|
| [`mipit-core`](https://github.com/MIPIT-PoC/mipit-core) | Núcleo del middleware, donde vive la lógica principal de traducción, normalización, enrutamiento y orquestación del flujo.[file:1][file:2][file:5] |
| [`mipit-ui`](https://github.com/MIPIT-PoC/mipit-ui) | Interfaz web de simulación para iniciar transacciones, consultar estados e inspeccionar mensajes.[file:1][file:2] |
| [`mipit-adapter-pix`](https://github.com/MIPIT-PoC/mipit-adapter-pix) | Adaptador encargado de encapsular la integración con el riel PIX o su entorno simulado.[file:1][file:2][file:5] |
| [`mipit-adapter-spei`](https://github.com/MIPIT-PoC/mipit-adapter-spei) | Adaptador encargado de encapsular la integración con el riel SPEI o su entorno simulado.[file:1][file:2][file:5] |
| [`mipit-adapter-breb`](https://github.com/MIPIT-PoC/mipit-adapter-breb) | Adaptador orientado a experimentación o extensión del middleware hacia el riel bre-b dentro del alcance del PoC ampliado.[file:2][file:5] |
| [`mipit-observability`](https://github.com/MIPIT-PoC/mipit-observability) | Configuración y artefactos de observabilidad, incluyendo métricas, trazas, dashboards y monitoreo técnico.[file:1][file:2][file:5] |
| [`mipit-infra`](https://github.com/MIPIT-PoC/mipit-infra) | Infraestructura reproducible del proyecto, especialmente orientada a Docker, Compose, redes internas y servicios auxiliares.[file:1][file:2] |
| [`mipit-testkit`](https://github.com/MIPIT-PoC/mipit-testkit) | Artefactos y utilidades para pruebas funcionales, validación de flujo, datasets sintéticos o automatización de escenarios.[file:2][file:5] |
| [`mipit-docs`](https://github.com/MIPIT-PoC/mipit-docs) | Repositorio de documentación del proyecto, incluyendo SRS, diseño, trazabilidad y evidencias.[file:1][file:2][file:3] |

## Stack tecnológico

La documentación del proyecto muestra variaciones entre distintas iteraciones, incluyendo una línea con backend en TypeScript y otra con Spring Boot, por lo que esta sección debe ajustarse al stack efectivamente implementado en cada repositorio.[file:1][file:2] Aun así, los documentos coinciden en varios componentes del entorno técnico del PoC.[file:1][file:2][file:5]

Tecnologías y herramientas mencionadas de forma consistente:[file:1][file:2][file:5]

- Node.js y Next.js para frontend y simulación visual.[file:2]
- PostgreSQL para persistencia.[file:1][file:2]
- Docker y Docker Compose para despliegue reproducible.[file:1][file:2]
- Prometheus y Grafana para monitoreo.[file:1][file:2]
- OpenTelemetry para trazabilidad distribuida.[file:1][file:2][file:5]
- RabbitMQ como opción de mensajería asíncrona en insumos de diseño.[file:5]

## API esperada

La API unificada del PoC expone un conjunto mínimo de endpoints REST para iniciar y consultar transacciones, además de un endpoint de salud del servicio.[file:1][file:2][file:5]

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/payments` o `/transactions` | Crea o inicia una nueva transacción simulada.[file:1][file:2][file:5] |
| `GET` | `/payments/{paymentId}` o `/transactions/{transactionId}` | Consulta el estado actual de una transacción.[file:1][file:2][file:5] |
| `GET` | `/health` | Verifica la disponibilidad del servicio.[file:1][file:5] |

> Nota: en los documentos aparecen variaciones entre `/payments` y `/transactions`; conviene alinear esta sección con el contrato real implementado en `mipit-core`.[file:1][file:2]

## Ejemplo de request

```json
{
  "amount": 150.25,
  "currency": "USD",
  "debtor": {
    "alias": "PIX-ABC12345",
    "name": "Alice Doe"
  },
  "creditor": {
    "alias": "SPEI-123456789012345678",
    "name": "Bob Roe"
  },
  "purpose": "P2P",
  "reference": "MIPIT-POC-DEMO"
}
```

Este estilo de request es coherente con la idea de una API unificada con monto, moneda, identificadores de origen y destino, y metadatos opcionales para trazabilidad.[file:1][file:2][file:5]

## Ejemplo de respuesta

```json
{
  "paymentId": "PMT-01HPX9Y3Q9K1Z8G7V2",
  "status": "RECEIVED",
  "receivedAt": "2026-02-17T15:22:10Z",
  "destination": "SPEI"
}
```

El diseño del PoC plantea respuestas normalizadas con identificador único, estado inicial y timestamp de recepción, manteniendo independencia frente al riel subyacente.[file:1][file:2][file:5]

## Estados de transacción

El flujo contempla estados internos para representar la evolución de una transacción desde que se recibe hasta que finaliza o falla.[file:1][file:5]

- `RECEIVED`.[file:1][file:5]
- `VALIDATED`.[file:5]
- `CANONICALIZED`.[file:5]
- `ROUTED`.[file:5]
- `QUEUED`.[file:5]
- `SENT_TO_DESTINATION`.[file:5]
- `ACKED_BY_RAIL`.[file:5]
- `COMPLETED`.[file:5]
- `FAILED`.[file:1][file:2][file:5]
- `REJECTED`.[file:5]
- `DUPLICATE`.[file:5]

## Persistencia y trazabilidad

El modelo de datos del PoC busca registrar lo mínimo necesario para asegurar consistencia, auditoría e idempotencia.[file:1][file:2][file:5] Las entidades o tablas principales descritas en la documentación son `payments`, `auditevents`, `idempotencykeys`, `mappingtable` y `routerules`.[file:1][file:2][file:5]

Esto permite reconstruir el flujo completo de una transacción, registrar cambios de estado, aplicar control de duplicados y conservar evidencia del procesamiento durante las sesiones de prueba.[file:1][file:2]

## Observabilidad

La observabilidad es una capacidad transversal del PoC para medir latencias, errores, eventos y trazabilidad de extremo a extremo.[file:1][file:2][file:5] El proyecto contempla logs estructurados, métricas compatibles con Prometheus, dashboards en Grafana y trazas distribuidas con OpenTelemetry.[file:1][file:2][file:5]

Entre las métricas relevantes se incluyen conteo total de transacciones, volumen de éxitos y fallos, latencia por etapa, número de reintentos y errores por componente o riel.[file:1][file:2][file:5]

## Seguridad

El PoC implementa controles mínimos de seguridad adecuados para un entorno académico, sin prometer un perfil productivo completo.[file:1][file:2][file:5]

- Comunicación sobre HTTPS/TLS.[file:1][file:2][file:5]
- Autenticación básica con token o JWT en `Authorization`.[file:1][file:5]
- Uso de `Idempotency-Key` para evitar duplicados ante reintentos.[file:1][file:2][file:5]
- Manejo de secretos mediante variables de entorno.[file:1][file:2]
- Enmascaramiento o uso sintético de datos sensibles en UI y logs.[file:1][file:2][file:5]

## Ejecución local

El entorno de ejecución del PoC está pensado para ser reproducible mediante contenedores Docker y orquestación con Docker Compose.[file:1][file:2] La documentación indica que el entorno puede levantarse con un comando tipo `docker compose up -d --build`.[file:1]

```bash
docker compose up -d --build
```

En escenarios de prueba, también puede reiniciarse limpiando volúmenes con:[file:2]

```bash
docker compose down -v
docker compose up -d --build
```

## Puertos de referencia

| Servicio | Puerto |
|---|---|
| API unificada | `443` / `8080`.[file:1][file:2] |
| Frontend | `3000`.[file:1][file:2] |
| Prometheus | `9090`.[file:1][file:2] |
| Grafana | `3001` o `3000`, según el documento.[file:1][file:2] |
| PostgreSQL | `5432`.[file:1][file:2] |
| Jaeger | `16686` opcional.[file:2][file:5] |

## Estructura sugerida del ecosistema

La organización del proyecto puede entenderse como un ecosistema modular de repositorios desacoplados, alineado con la separación entre core, adaptadores, UI, infraestructura, observabilidad y documentación descrita en los documentos del PoC.[file:1][file:2][file:5]

```bash
MIPIT-PoC/
├── mipit-core
├── mipit-ui
├── mipit-adapter-pix
├── mipit-adapter-spei
├── mipit-adapter-breb
├── mipit-observability
├── mipit-infra
├── mipit-testkit
└── mipit-docs
```

## Casos de uso que demuestra

El PoC está orientado a demostrar al menos un flujo end-to-end entre rieles heterogéneos, por ejemplo PIX hacia SPEI o SPEI hacia PIX, preservando trazabilidad y consistencia semántica durante todo el procesamiento.[file:1][file:2][file:5] La verificación académica del proyecto se apoya en pruebas de traducción, enrutamiento, observabilidad y consistencia del historial de eventos registrado en auditoría.[file:2]

## Autores

Proyecto académico desarrollado en el contexto de trabajo de grado de la Pontificia Universidad Javeriana.[file:1][file:2][file:3]

- Luis Nicolás Calderón Correa.[file:1][file:2][file:3]
- Carlos Esteban Mejía Coy.[file:1][file:2][file:3]
- María Camila Osuna Avellaneda.[file:1][file:2][file:3]
- Miguel Ángel Rico Llanos.[file:1][file:2][file:3]

## Licencia

Pendiente por definir según la política del repositorio y los lineamientos institucionales del proyecto.[file:3]
