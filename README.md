# Handlevo Cotizaciones

[Handlevo](https://handlevo.com/) is an online-only platform in the United States, not a local service company. This public MCP connector returns preliminary labor estimates for eligible home projects using the job type, ZIP code, and measurements or quantities when applicable. Results are available in English and Spanish.

An estimate is not a final price or a booking. Materials are priced separately.

## One connector, shared account access

The canonical endpoint is `https://handlevo.com/api/quotes/mcp` (Streamable HTTP). Existing URLs remain supported: `/api/chatgpt/mcp`, `/api/quotes/mcp/claude`, and `/api/quotes/mcp/grok`. Keep the exact resource URL used during OAuth; tokens are bound to that URL.

Sign in to the same Handlevo account on the website and in each compatible MCP client. One useful individual quote is available per account per day, resetting at midnight in America/New_York. The allowance is shared across channels. Additional photos, clarifications, revisions of the same job, identical retries and saved-result retrieval do not use another unit. Incomplete calculations do not consume the allowance. Hiring a professional and tracking an order remain independent of the estimate allowance.

Keep the returned `jobId` for the same job. Change `requestId` when revising inputs; preserve it for an identical retry. A changed ZIP or primary job requires an explicit new job. Account identity does not prove that several accounts belong to the same person, or that two scopes in one ZIP concern the same property.

Individual credit purchases are not enabled. The commercial comparison product below has its own existing entitlement; its credits do not pay for individual project estimates.

## Tools and when to use them

| Tool | Purpose | Access |
| --- | --- | --- |
| `get_estimate_catalog` | Find exact concepts, units, measurement bases and missing inputs | Public |
| `preflight_project_estimate` | Validate up to 20 project lines without amounts or consumption | Public |
| `get_price_evidence` | Read dated evidence with source, scope, sector and geography | Public |
| `calculate_material_takeoff` | Calculate material quantities and whole packages from confirmed measurements and coverage | Public, no quote unit |
| `get_material_cost_indices` | Read dated national material-price indices; not retail prices | Public, no quote unit |
| `compare_material_options` | Compare 2–5 supplied package prices for equivalent use | Public, explicit comparison assumptions |
| `plan_work_duration` | Calculate person-hours and crew working days from supplied productivity or hours | Public, no inferred productivity |
| `compare_material_lifecycle` | Compare supplied installation, maintenance and replacement assumptions | Public, no forecast of market prices |
| `get_estimate_access` | Read the account allowance and revision access | OAuth |
| `estimate_home_service` | Preliminary labor estimate for a measured routine service | OAuth and available allowance |
| `estimate_project_cost` | Structured project estimate with labor, materials, waste, sources and exclusions | OAuth and available allowance |
| `get_saved_estimate` | Recover a saved result and its original date | OAuth, no additional unit |
| `evaluate_contractor_quote` | Compare a supplied amount with the same saved scope and cost basis | OAuth, explicit scope confirmation, no additional unit |
| `compare_home_labor_by_zip` | Compare one labor-only job in 2–5 ZIP codes | Existing commercial bearer entitlement |

Estimate tools write a saved result and may consume a unit; they are not read-only. They do not book a service, charge a card or buy credits. Existing service-request and professional-registration tools retain their separate consent scopes.

### Public planning tools

The quote server release 0.6.0 adds material takeoff, purchase alternatives, work-duration arithmetic, lifecycle comparisons and dated national indices. These tools calculate from explicit measurements and requester-supplied prices or assumptions; they do not generate another current local market quotation. They do not use the individual allowance or commercial comparison credits.

[Public planning OpenAPI](https://handlevo.com/api/quotes/project/planning-openapi.json) · [Planning forms](https://handlevo.com/en/project-estimate/#project-planning)

### Data quality

The catalog has 535 planning concepts: 59 routine labor references, 29 installed-price references, and 36 concepts with conditional local labor references (47 observations). The remaining 411 scopes require supplied prices. Local references preserve exact geography, quantity limits, source and scope; a published provider price is not a representative market average. A catalog entry is not a verified local rate. The 133 historical REMDB models remain separate 2023-dollar references. Public-road bid observations are identified by sector and location and do not become residential tariffs.

Current outputs keep labor and materials separate where the underlying source allows it. An inseparable installed package is labeled as such. Dates, unavailable source dates, confidence, exclusions, and planning-only status remain visible. A difference from a reference range does not prove overcharging. Photos are supporting evidence; unconfirmed measurements and hidden conditions are not treated as known facts.

[Project estimator](https://handlevo.com/en/project-estimate/) · [Access contract](https://handlevo.com/api/quotes/individual) · [Connector privacy](https://handlevo.com/en/quote-app-privacy/) · [Connector terms](https://handlevo.com/en/quote-app-terms/)

## Commercial comparisons for agents

Use [Handlevo US Home Labor Comparisons](https://handlevo.com/api/quotes/commercial) to compare the same job across 2–5 US ZIP codes. A one-time USD 5 purchase covers 100 completed comparisons. Materials are excluded. Individual estimates use the separate daily account allowance described above.

1. Read the [OpenAPI and MPP terms](https://handlevo.com/openapi.json). Validate the service, quantity and locations with the free preflight before paying.
2. With buyer approval, purchase a pack through Stripe Checkout or MPP. Keep the key in secret storage. Never paste it into a conversation, URL or tool arguments.
3. Connect to `https://handlevo.com/api/quotes/mcp/commercial` using Streamable HTTP and an Authorization header with the Bearer scheme. Call `compare_home_labor_by_zip`. Reuse the same request ID and input on retries.

[Commercial registration metadata](commercial/server.json) · [Individual registration metadata](server.json)

## Connect in Claude

1. Open **Plugins → Add → Add custom connector**.
2. Enter **Handlevo Cotizaciones** and `https://handlevo.com/api/quotes/mcp/claude`.
3. Connect and authorize your Handlevo account when a protected tool requests sign-in. Public catalog and preflight tools can be used before sign-in. In a chat, describe the job, ZIP code, and size or quantity.

The server supports OAuth with PKCE and resource-bound tokens. Claude supports OAuth registration and lazy authentication; clients must complete the sign-in flow before requesting a personal estimate. In xAI remote MCP integrations, use an authorized bearer credential in the Authorization header. API compatibility does not mean that a directory listing has been reviewed or approved.

[Get an estimate on Handlevo](https://handlevo.com/en/coverage/) · [How estimates are calculated](https://handlevo.com/en/how-we-estimate/) · [Privacy](https://handlevo.com/en/privacy/)

## Español

[Handlevo](https://handlevo.com/es/) es una plataforma 100 % en línea en Estados Unidos, no una empresa local de servicios. Este conector MCP público consulta estimados preliminares de mano de obra para trabajos elegibles. Indica el trabajo, el código ZIP y la cantidad o las medidas cuando correspondan. Los materiales se calculan por separado. El estimado no es un precio final ni una reserva.

En Claude, abre **Plugins → Agregar → Agregar conector personalizado**. Escribe **Handlevo Cotizaciones**, pega `https://handlevo.com/api/quotes/mcp/claude` y autoriza tu cuenta de Handlevo cuando la herramienta solicite iniciar sesión.

[Cobertura y precios](https://handlevo.com/es/cobertura/) · [Cómo calculamos los estimados](https://handlevo.com/es/como-calculamos-estimados/) · [Privacidad](https://handlevo.com/es/privacidad/)

### Cuota y presupuestos por partidas

Tienes una cotización útil por cuenta y día, compartida entre la web y los conectores. Las correcciones, fotos adicionales, reintentos y recuperaciones del mismo trabajo no consumen otra. Conserva el `jobId`; usa un `requestId` nuevo sólo cuando cambien los datos. Solicitar profesionales y seguir encargos mantiene su acceso gratuito.

El [presupuesto por partidas](https://handlevo.com/es/presupuesto/) admite hasta 20 líneas, separa mano de obra y materiales y muestra fuentes, fechas y exclusiones. Los conceptos sin tarifa verificada piden un precio aportado. El paquete comercial de comparaciones entre ZIP tiene un saldo distinto. No está activada la compra de cotizaciones individuales.

El catálogo actual reúne 535 conceptos: 124 tienen alguna referencia compatible y 411 necesitan precios aportados. Las 47 observaciones locales conservan límites de zona, cantidad y alcance. También hay herramientas públicas para calcular materiales y paquetes, comparar precios aportados, planificar duración con rendimientos indicados y comparar costes de mantenimiento y reemplazo. No inventan precios ni sustituyen una cotización local.

## Platform distribution

The server preserves existing endpoint URLs and verification routes. Connector behavior and public documentation can be updated immediately; a third-party directory may require a separate review or publication step. Follow each platform's current commerce rules. The ChatGPT connector does not offer or initiate digital-credit purchases; it may use already acquired entitlements.

## HVAC cost guide / Guía de costos de climatización

- [English: What affects HVAC repair costs?](https://handlevo.com/en/guides/hvac-replacement-cost/)
- [Español: ¿Cuánto puede costar reparar el aire o la calefacción?](https://handlevo.com/es/costos-de-aire-acondicionado-y-calefaccion/)

The guides are informational and do not offer or quote HVAC work. Las guías son informativas: no ofrecen ni cotizan trabajos de climatización.

## Online estimate checklist

- [Garage organization: online estimate checklist](community/garage-organization-estimate-checklist.md): a copyable description for an initial online estimate.
