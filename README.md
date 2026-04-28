# MIPIT-PoC

Middleware de interoperabilidad para pagos instantáneos transfronterizos basado en ISO 20022.

MIPIT-PoC es una prueba de concepto académica orientada a demostrar la viabilidad técnica de una arquitectura capaz de traducir, normalizar y enrutar mensajes financieros entre rieles de pago heterogéneos como PIX, SPEI y bre-b, utilizando un modelo canónico basado en un subconjunto de ISO 20022. El proyecto se enfoca en la capa de mensajería y orquestación, sin procesar dinero real y operando únicamente con datos sintéticos, sandboxes o simuladores controlados.

## Descripción

En distintos países, los sistemas de pagos inmediatos evolucionaron con formatos, reglas y contratos diferentes, lo que vuelve costosa la interoperabilidad directa entre rieles. MIPIT-PoC propone una arquitectura middleware que desacopla esa heterogeneidad mediante una API unificada, un traductor canónico, un motor de normalización, un enrutador inteligente y adaptadores específicos por riel.

El objetivo del PoC es generar evidencia técnica y académica de que una arquitectura modular basada en estándares abiertos puede soportar interoperabilidad semántica, trazabilidad end-to-end e idempotencia, sentando bases para futuras extensiones del sistema.

## Objetivo

Desarrollar y validar un prototipo de middleware de interoperabilidad para pagos instantáneos transfronterizos que permita traducir y enrutar transacciones entre rieles heterogéneos mediante un modelo canónico alineado con ISO 20022.

## Alcance

Este PoC se limita a un entorno académico y demostrativo centrado en la capa de mensajería y orquestación del middleware. Dentro del alcance se incluyen los siguientes componentes:

- API unificada para crear y consultar transacciones simuladas.
- Traductor canónico bidireccional entre formatos nativos de riel y un subset de ISO 20022.
- Módulo de normalización y validación semántica.
- Enrutador inteligente basado en reglas configurables.
- Adaptadores para rieles como PIX, SPEI y bre-b en modalidad sandbox o simulada.
- Persistencia para trazabilidad, auditoría e idempotencia con PostgreSQL.
- Observabilidad mediante logs, métricas y trazas distribuidas.
- Frontend de simulación para inspeccionar el flujo end-to-end y los mensajes transformados.

## Fuera de alcance

Por tratarse de una prueba de concepto académica, el sistema no implementa capacidades completas de producción.

- No hay liquidación real de fondos.
- No hay integración productiva con infraestructuras bancarias reales.
- No se implementan procesos completos de AML o KYC.
- No se cubre cumplimiento regulatorio integral ni certificaciones de operación financiera real.
- No se incluyen mecanismos avanzados de alta disponibilidad, continuidad operativa o infraestructura financiera productiva.

## Arquitectura

La solución se estructura alrededor de una API unificada que recibe solicitudes de pago, valida el request, aplica idempotencia y genera un identificador único para cada transacción. A partir de allí, el middleware traduce la instrucción a un modelo canónico alineado con ISO 20022, normaliza campos, decide el riel destino mediante reglas de ruteo y delega el envío al adaptador correspondiente.

A nivel conceptual, la arquitectura está compuesta por:

- Frontend de simulación.
- Core del middleware.
- Traductor canónico.
- Normalización.
- Enrutador inteligente.
- Adaptadores de riel.
- Persistencia y auditoría.
- Observabilidad con Prometheus, Grafana y OpenTelemetry.
- Infraestructura reproducible con Docker y Docker Compose.

## Flujo funcional

El flujo general de una transacción dentro del PoC sigue estas etapas:

1. La UI o un cliente envía una solicitud de pago a la API unificada.
2. La API valida el payload y aplica idempotencia mediante `Idempotency-Key`.
3. El middleware genera un identificador único y registra el evento inicial de la transacción.
4. El traductor transforma el mensaje hacia el modelo canónico basado en ISO 20022.
5. El módulo de normalización estandariza formatos, monedas, identificadores y estados internos.
6. El enrutador selecciona el riel destino según reglas de negocio y disponibilidad.
7. El adaptador correspondiente envía la transacción al sandbox o simulador del riel destino.
8. La respuesta del riel se normaliza y se actualiza el estado de la transacción.
9. La UI consulta el estado y permite inspeccionar el mensaje original, el canónico y el traducido.

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| API unificada | Recibir solicitudes, validar requests, exponer endpoints REST e implementar idempotencia. |
| Traductor canónico | Convertir mensajes entre formatos nativos de riel y el modelo canónico ISO 20022 subset. |
| Normalización | Estandarizar monedas, identificadores, fechas y estados internos. |
| Enrutador inteligente | Seleccionar el riel destino con base en reglas configurables. |
| Adaptadores de riel | Encapsular la integración con PIX, SPEI y bre-b por medio de sandboxes o simuladores. |
| Persistencia | Almacenar transacciones, eventos de auditoría, reglas y claves de idempotencia. |
| Observabilidad | Exponer logs, métricas y trazas para monitoreo y evidencia experimental. |
| Frontend | Simular transacciones y visualizar el flujo end-to-end. |

## Ecosistema de repositorios

La organización `MIPIT-PoC` agrupa varios repositorios especializados que representan el ecosistema del proyecto en torno al middleware, la UI, los adaptadores, la observabilidad, la infraestructura, las pruebas y la documentación.

| Repositorio | Rol dentro del ecosistema |
|---|---|
| [`mipit-core`](https://github.com/MIPIT-PoC/mipit-core) | Núcleo del middleware, donde vive la lógica principal de traducción, normalización, enrutamiento y orquestación del flujo. |
| [`mipit-ui`](https://github.com/MIPIT-PoC/mipit-ui) | Interfaz web de simulación para iniciar transacciones, consultar estados e inspeccionar mensajes. |
| [`mipit-adapter-pix`](https://github.com/MIPIT-PoC/mipit-adapter-pix) | Adaptador encargado de encapsular la integración con el riel PIX o su entorno simulado. |
| [`mipit-adapter-spei`](https://github.com/MIPIT-PoC/mipit-adapter-spei) | Adaptador encargado de encapsular la integración con el riel SPEI o su entorno simulado. |
| [`mipit-adapter-breb`](https://github.com/MIPIT-PoC/mipit-adapter-breb) | Adaptador orientado a experimentación o extensión del middleware hacia el riel bre-b dentro del alcance del PoC ampliado. |
| [`mipit-observability`](https://github.com/MIPIT-PoC/mipit-observability) | Configuración y artefactos de observabilidad, incluyendo métricas, trazas, dashboards y monitoreo técnico. |
| [`mipit-infra`](https://github.com/MIPIT-PoC/mipit-infra) | Infraestructura reproducible del proyecto, especialmente orientada a Docker, Compose, redes internas y servicios auxiliares. |
| [`mipit-testkit`](https://github.com/MIPIT-PoC/mipit-testkit) | Artefactos y utilidades para pruebas funcionales, validación de flujo, datasets sintéticos o automatización de escenarios. |
| [`mipit-docs`](https://github.com/MIPIT-PoC/mipit-docs) | Repositorio de documentación del proyecto, incluyendo SRS, diseño, trazabilidad y evidencias. |

## Stack tecnológico

La documentación del proyecto muestra variaciones entre distintas iteraciones, incluyendo una línea con backend en TypeScript y otra con Spring Boot, por lo que esta sección debe ajustarse al stack efectivamente implementado en cada repositorio. Aun así, los documentos coinciden en varios componentes del entorno técnico del PoC.

Tecnologías y herramientas mencionadas de forma consistente:

- Node.js y Next.js para frontend y simulación visual.
- PostgreSQL para persistencia.
- Docker y Docker Compose para despliegue reproducible.
- Prometheus y Grafana para monitoreo.
- OpenTelemetry para trazabilidad distribuida.
- RabbitMQ como opción de mensajería asíncrona en insumos de diseño.

## API esperada

La API unificada del PoC expone un conjunto mínimo de endpoints REST para iniciar y consultar transacciones, además de un endpoint de salud del servicio.

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/payments` o `/transactions` | Crea o inicia una nueva transacción simulada. |
| `GET` | `/payments/{paymentId}` o `/transactions/{transactionId}` | Consulta el estado actual de una transacción. |
| `GET` | `/health` | Verifica la disponibilidad del servicio. |

> Nota: en los documentos aparecen variaciones entre `/payments` y `/transactions`; conviene alinear esta sección con el contrato real implementado en `mipit-core`.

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

Este estilo de request es coherente con la idea de una API unificada con monto, moneda, identificadores de origen y destino, y metadatos opcionales para trazabilidad.

## Ejemplo de respuesta

```json
{
  "paymentId": "PMT-01HPX9Y3Q9K1Z8G7V2",
  "status": "RECEIVED",
  "receivedAt": "2026-02-17T15:22:10Z",
  "destination": "SPEI"
}
```

El diseño del PoC plantea respuestas normalizadas con identificador único, estado inicial y timestamp de recepción, manteniendo independencia frente al riel subyacente.

## Estados de transacción

El flujo contempla estados internos para representar la evolución de una transacción desde que se recibe hasta que finaliza o falla.

- `RECEIVED`.
- `VALIDATED`.
- `CANONICALIZED`.
- `ROUTED`.
- `QUEUED`.
- `SENT_TO_DESTINATION`.
- `ACKED_BY_RAIL`.
- `COMPLETED`.
- `FAILED`.
- `REJECTED`.
- `DUPLICATE`.

## Persistencia y trazabilidad

El modelo de datos del PoC busca registrar lo mínimo necesario para asegurar consistencia, auditoría e idempotencia. Las entidades o tablas principales descritas en la documentación son `payments`, `auditevents`, `idempotencykeys`, `mappingtable` y `routerules`.

Esto permite reconstruir el flujo completo de una transacción, registrar cambios de estado, aplicar control de duplicados y conservar evidencia del procesamiento durante las sesiones de prueba.

## Observabilidad

La observabilidad es una capacidad transversal del PoC para medir latencias, errores, eventos y trazabilidad de extremo a extremo. El proyecto contempla logs estructurados, métricas compatibles con Prometheus, dashboards en Grafana y trazas distribuidas con OpenTelemetry.

Entre las métricas relevantes se incluyen conteo total de transacciones, volumen de éxitos y fallos, latencia por etapa, número de reintentos y errores por componente o riel.

## Seguridad

El PoC implementa controles mínimos de seguridad adecuados para un entorno académico, sin prometer un perfil productivo completo.

- Comunicación sobre HTTPS/TLS.
- Autenticación básica con token o JWT en `Authorization`.
- Uso de `Idempotency-Key` para evitar duplicados ante reintentos.
- Manejo de secretos mediante variables de entorno.
- Enmascaramiento o uso sintético de datos sensibles en UI y logs.

## Ejecución local

El entorno de ejecución del PoC está pensado para ser reproducible mediante contenedores Docker y orquestación con Docker Compose. La documentación indica que el entorno puede levantarse con un comando tipo `docker compose up -d --build`.

```bash
docker compose up -d --build
```

En escenarios de prueba, también puede reiniciarse limpiando volúmenes con:

```bash
docker compose down -v
docker compose up -d --build
```

## Puertos de referencia

| Servicio | Puerto |
|---|---|
| API unificada | `443` / `8080`. |
| Frontend | `3000`. |
| Prometheus | `9090`. |
| Grafana | `3001` o `3000`, según el documento. |
| PostgreSQL | `5432`. |
| Jaeger | `16686` opcional. |

## Estructura sugerida del ecosistema

La organización del proyecto puede entenderse como un ecosistema modular de repositorios desacoplados, alineado con la separación entre core, adaptadores, UI, infraestructura, observabilidad y documentación descrita en los documentos del PoC.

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

El PoC está orientado a demostrar al menos un flujo end-to-end entre rieles heterogéneos, por ejemplo PIX hacia SPEI o SPEI hacia PIX, preservando trazabilidad y consistencia semántica durante todo el procesamiento. La verificación académica del proyecto se apoya en pruebas de traducción, enrutamiento, observabilidad y consistencia del historial de eventos registrado en auditoría.

## Autores

Proyecto académico desarrollado en el contexto de trabajo de grado de la Pontificia Universidad Javeriana.

- Luis Nicolás Calderón Correa.
- Carlos Esteban Mejía Coy.
- María Camila Osuna Avellaneda.
- Miguel Ángel Rico Llanos.

## Licencia

Pendiente por definir según la política del repositorio y los lineamientos institucionales del proyecto.
