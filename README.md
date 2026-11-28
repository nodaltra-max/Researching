# NODALTRA CORE v0.3 — Problem-to-Solution Intelligence

> Extensión del CORE v0.2. Añade diagnóstico de problemas basado en evidencia, catálogo de soluciones, registro de integraciones/APIs, emparejamiento explicable y retroalimentación con calibración bajo aprobación humana.

## Qué agrega v0.3

- Taxonomía inicial de ocho problemas frecuentes en restaurantes.
- Motor determinista de detección de hipótesis a partir de señales normalizadas.
- Diferenciación entre observación pública, declaración del cliente y revisión del operador.
- Estados de validación: `HYPOTHESIS`, `CUSTOMER_REPORTED`, `OPERATOR_VERIFIED`, `CUSTOMER_CONFIRMED`, `DISPROVEN`, `RESOLVED`.
- Catálogo de soluciones internas, externas o de desarrollo a medida.
- Registro de proveedores e integraciones con capacidades declaradas.
- Matching de soluciones con puntuación explicable.
- Matching de APIs/proveedores del registro por capacidades requeridas.
- Eventos de retroalimentación y resumen de resultados.
- Propuestas de recalibración que requieren aprobación humana.
- API administrativa integrada al Worker existente.

## Qué NO hace todavía

- No entrena ni modifica automáticamente un modelo de IA.
- No convierte una ausencia observada en un problema confirmado.
- No consulta inventarios, reservaciones ni procesos internos de un restaurante sin datos aportados por el propio negocio.
- No busca proveedores arbitrarios en Internet ni ejecuta URLs de APIs registradas. El registro de proveedor es metadata; cada integración necesita un adaptador específico revisado.
- No ejecuta APIs externas ni almacena llaves de proveedores.
- No envía mensajes comerciales, crea cotizaciones ni procesa pagos.
- Los conectores sociales de v0.2 no están conectados automáticamente a este módulo. La persistencia de señales Instagram/Facebook queda bloqueada por defecto mediante `META_OBSERVATION_RETENTION_APPROVED=false`.
- Google Places continúa siendo ID-only: sus fichas no se transforman en evidencia persistente del CRM.

## Arquitectura

```text
DENUE / OSM / Web / Meta autorizado / CRM
                  |
                  v
       Normalización de señales
                  |
                  v
        Problem Intelligence
                  |
      +-----------+-----------+
      |                       |
      v                       v
 Catálogo de problemas   Validación humana
      |
      v
 Solution Matching <---- Solution Catalog
      |
      v
 Integration Registry / API candidates
      |
      v
 Propuesta de solución
      |
      v
 Feedback Events
      |
      v
 Learning Summary -> Learning Proposal -> Aprobación humana
```

## Requisitos

- Node.js >= 22.6 para ejecutar las pruebas incluidas.
- Wrangler 4 para desarrollo y despliegue.
- Cloudflare Worker + D1 + Queues configurados según v0.2.
- Token administrativo y token de DENUE almacenados como secretos, nunca en Git.

## Instalación

```bash
npm install
npm run typecheck
npm test
```

## Migraciones

Aplicar en orden en la base D1 existente:

```bash
npx wrangler d1 migrations apply nodaltra-core-db --local
npx wrangler d1 migrations apply nodaltra-core-db --remote
```

**No ejecutes primero la migración remota.** Verifica que el `database_id` de `wrangler.toml` corresponda a la base del proyecto correcto, aplica localmente y confirma el esquema antes de producción.

`0003_problem_intelligence.sql` es aditiva; no reemplaza ni borra las tablas v0.1/v0.2.

## Variables y secretos

`.dev.vars.example` contiene los nombres esperados. Copia a `.dev.vars` solo para desarrollo local y no subas ese archivo.

- `ADMIN_API_TOKEN`: secreto de acceso a rutas administrativas.
- `INEGI_TOKEN`: token de DENUE utilizado por el módulo de descubrimiento existente.
- `META_OBSERVATION_RETENTION_APPROVED`: debe permanecer `false` hasta revisar los términos de Meta y autorizar por escrito la retención del conjunto mínimo de señales que se quiera almacenar.

Las credenciales de cada proveedor se registran como bindings de secreto de Cloudflare; el valor del secreto nunca se envía a estos endpoints ni se almacena en D1.

## API

Todas las rutas Problem Intelligence están bajo `/api/v1/problem-intelligence` y requieren:

```http
Authorization: Bearer <ADMIN_API_TOKEN>
Content-Type: application/json
```

Endpoints principales:

- `GET /taxonomy`
- `POST /detect`
- `GET /problems?businessId=...` o `?candidateId=...`
- `GET /problems/{problemId}`
- `POST /problems/{problemId}/validation`
- `GET /solutions`
- `POST /solutions`
- `GET /integrations`
- `POST /integrations`
- `POST /integrations/{integrationId}/review`
- `POST /solutions/{solutionId}/integrations`
- `POST /problems/{problemId}/matches`
- `GET /problems/{problemId}/matches`
- `POST /problems/{problemId}/discover-integrations`
- `GET /problems/{problemId}/integration-candidates`
- `POST /matches/{matchId}/feedback`
- `GET /learning/summary`
- `POST /learning/proposals`
- `POST /learning/proposals/{proposalId}/decision`

Ejemplos completos: `docs/API_CONTRACT_PROBLEM_INTELLIGENCE.md`.

## Scoring y límites de interpretación

- `evidence_strength_score` es una puntuación heurística de fuerza de evidencia. No es probabilidad estadística.
- Las observaciones públicas producen `HYPOTHESIS`.
- Una declaración del cliente produce `CUSTOMER_REPORTED`, no un hecho operativo auditado.
- Inventarios, mermas, ventas, compras, pedidos duplicados y procesos internos solo se detectan mediante declaración del cliente, revisión del operador o integración autorizada.
- Matching: compatibilidad funcional 45%, cobertura de capacidades 25%, madurez 15%, readiness de integración 15%.
- Los resultados `IDEA`/`PROTOTYPE` no son productos comerciales disponibles.
- La retroalimentación requiere al menos 10 resultados de implementación verificados por combinación problema-solución para generar una propuesta de recalibración. La propuesta requiere aprobación humana y se invalida si el peso cambió desde su creación.

## Seguridad

- Las rutas administrativas reutilizan autenticación Bearer del Worker.
- Los endpoints de registro no ejecutan URLs externas.
- `apiBaseUrl`, `docsUrl` y `websiteUrl` deben ser HTTPS y rechazan hosts locales/IP privados.
- No existe un proxy HTTP genérico: evita SSRF y uso de credenciales contra destinos arbitrarios.
- Un proveedor `APPROVED` aún no está `CONNECTED`; hace falta un adaptador específico y una prueba de conexión revisada.
- No se guardan payloads crudos de Google Places ni Meta.
- Las señales OSM conservan atribución y licencia ODbL.
- Las pruebas no contienen credenciales reales.

## Descubrimiento de APIs con APIs.guru

El módulo incluye una búsqueda de solo lectura sobre el directorio público APIs.guru.

- `GET /api/v1/problem-intelligence/api-catalog/providers?query=square` busca dominios de proveedores en el índice.
- `POST /api/v1/problem-intelligence/problems/{problemId}/api-catalog-search` consulta metadatos de APIs para hasta 8 dominios de proveedor seleccionados.
- Solo se consulta `https://api.apis.guru/v2`; las URLs `swaggerUrl`/`swaggerYamlUrl` devueltas son metadatos no confiables y no se descargan.
- Los resultados no prueban que el proveedor sea gratuito, confiable, vigente o compatible. La incorporación al registro, revisión contractual, precio, seguridad, privacidad y conexión requieren pasos separados.
- La búsqueda devuelve candidatos; no ejecuta operaciones de terceros ni almacena automáticamente sus especificaciones.

## Validación de esta entrega

- `tsc --noEmit`: PASS.
- `npm test`: 13/13 PASS (Node test runner nativo).
- Migraciones SQLite `0001`, `0002`, `0003`: PASS.
- Taxonomía inicial: 8 problemas.
- Catálogo inicial: 8 soluciones internas en IDEA/PROTOTYPE, todas `NOT_OFFERED`.
- Mapeos problema-solución: 9.
- No se ejecutaron pruebas contra APIs externas ni despliegue remoto.
