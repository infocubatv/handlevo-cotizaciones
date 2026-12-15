# Handlevo Cotizaciones — software de cotizaciones profesionales

**Handlevo** es una plataforma de cotizaciones y presupuestos para trabajos de mantenimiento, reparaciones y mejoras en Estados Unidos. Funciona en la web y mediante conectores de IA. **No presta servicios físicos, no contrata ni busca profesionales, no gestiona citas, no realiza llamadas ni despacha trabajos.**

**Handlevo** is an online estimating and job-quoting platform for U.S. maintenance, repairs and improvement projects, available through its website and compatible AI connectors. **Handlevo is not a contractor, booking service, professional marketplace, dispatcher or provider of on-site work.**

- **Web:** https://handlevo.com/
- **Presupuestos en español:** https://handlevo.com/es/presupuesto/
- **English estimates:** https://handlevo.com/en/project-estimate/
- **Canonical MCP endpoint:** `https://handlevo.com/api/quotes/mcp` (Streamable HTTP)
- **Public catalog:** https://handlevo.com/api/quotes/project/catalog
- **Quote-access contract:** https://handlevo.com/api/quotes/individual
- **Planning OpenAPI:** https://handlevo.com/api/quotes/project/planning-openapi.json

## What the product does / Qué hace

Create and revise itemized estimates using the job type, confirmed dimensions, quantity and U.S. ZIP code. Where available, see reference ranges with their original source, date, geography, limits and exclusions. Labor and materials are separated when supported by the evidence. You can also calculate material takeoffs, compare user-supplied material prices, plan work duration from supplied productivity assumptions, compare lifecycle costs, review saved quotes and print/export them as PDF.

Permite elaborar y revisar presupuestos por partidas con trabajo, medidas confirmadas, cantidad y código ZIP de Estados Unidos. Cuando existen fuentes aplicables, muestra rangos orientativos con fecha, ubicación, alcance y exclusiones. Separa mano de obra y materiales cuando la fuente lo permite. También calcula cantidades de materiales, compara precios aportados, planifica duración y permite revisar y exportar cotizaciones.

**Data limitations:** A published supplier price is not necessarily a market average. A catalog concept does not guarantee local price coverage. If suitable evidence is missing, Handlevo requires an explicitly supplied amount rather than inventing one. Photographs are reference material; users must confirm quantities, measurements and hidden conditions. Estimates are indicative and neither final contractor offers nor guaranteed prices.

**Limitaciones:** Una referencia publicada no garantiza que represente el precio promedio del mercado. Si no existe una fuente aplicable, el usuario debe aportar el importe y validar sus supuestos. Una fotografía no establece medidas exactas, cantidades ni daños ocultos. Las cotizaciones son orientativas y no constituyen ofertas vinculantes.

## Free allowance and account security / Cuota gratuita y seguridad

- **Free:** one **new, completed, eligible** estimate per verified Handlevo account per calendar day, resetting at midnight in `America/New_York`.
- **Shared across channels:** authenticated website and compatible MCP clients use the same account allowance. A connector does not get another free quote on behalf of the same account.
- **No extra unit:** catalog browsing, preflight, clarifying inputs, revising or retrieving the same saved job, resuming an identical request, and reprinting the same quote.
- **No unit charged:** incomplete work, unsuccessful processing, or a quote that lacks applicable reference evidence under the published eligibility rules.
- **Identity and privacy:** sign in using Handlevo account authorization. Never send passwords, payment details or private authorization headers in a chat. An anonymous MCP caller may discover tools and access public planning information but may not consume another person's daily allowance.
- **New quote:** a different primary job or ZIP is treated as a distinct job. Reuse `jobId` for the same saved job and use an appropriate unique `requestId` for each changed submission; keep the same `requestId` for identical retries.

En español: **una cotización nueva, completa y elegible gratis cada día por cuenta verificada**, compartida entre la web y los conectores de IA, con reinicio a medianoche de Nueva York. Consultar, corregir, recuperar o reimprimir la misma cotización no crea un nuevo consumo. Las consultas públicas del catálogo tampoco consumen cuota.

**Plans / Planes:** Free, Básico, Pro and Equipo may appear as provisional offerings. **Prices and paid subscriptions are not presently open for new purchases.** Do not treat sample prices as approved tariffs. Existing commercial entitlements are separate and must not be silently converted into new subscriptions.

## MCP tools

The individual and public estimating connector provides these tools. Some tools require OAuth; others are read-only public planning operations.

| Tool | Purpose | Access |
| --- | --- | --- |
| `get_estimate_catalog` | Concepts, units, scope and missing inputs | Public |
| `preflight_project_estimate` | Validate project lines without generating a quote | Public |
| `get_price_evidence` | Source, date, market sector, scope and geography | Public |
| `calculate_material_takeoff` | Material quantities and whole packages | Public |
| `get_material_cost_indices` | Dated aggregate indices, not retail prices | Public |
| `compare_material_options` | Compare user-supplied equivalent packages | Public |
| `plan_work_duration` | Person-hours and workdays from confirmed assumptions | Public |
| `compare_material_lifecycle` | Compare user-supplied life-cycle assumptions | Public |
| `get_estimate_access` | Quote allowance and eligible revision access | OAuth |
| `estimate_home_service` | Routine labor-only estimate for a confirmed job | OAuth, quote allowance |
| `estimate_project_cost` | Itemized estimate with labor, materials and exclusions | OAuth, quote allowance |
| `get_saved_estimate` | Retrieve a saved dated quote | OAuth |
| `evaluate_contractor_quote` | Compare an externally supplied contractor amount with a confirmed saved scope | OAuth |

The tools **do not book a service, hire a professional, initiate SMS/phone calls or charge a payment card**. Any legacy `request_service`, appointment, dispatch, messaging or professional-registration action still visible in an old client is **obsolete**, not a feature of the current quoting product; update the client or visit the website for the correct quoting workflow.

### Endpoint compatibility

The canonical endpoint is `https://handlevo.com/api/quotes/mcp`. Compatibility URLs include `/api/chatgpt/mcp`, `/api/quotes/mcp/claude` and `/api/quotes/mcp/grok`. OAuth credentials are scoped to the declared resource URL; clients must preserve their original resource binding and complete the current authorization flow.

For compatible clients such as Claude, connect to `https://handlevo.com/api/quotes/mcp/claude`, consult public tools before authentication when appropriate, then authorize the protected estimating tools with the Handlevo account. Availability of a compatible endpoint does **not** imply approval or featuring in any external AI directory.

## Catalog and evidence / Catálogo y evidencia

Read the [live project catalog](https://handlevo.com/api/quotes/project/catalog) for current reference coverage, scope IDs, canonical units, and required inputs. Its `version` and `stats` fields identify the actual published catalog. Do not use a hard-coded reference count from this repository or a cached directory as proof of live price availability. A referenced concept can still lack applicable pricing at a particular ZIP, quantity, or scope. Published local benchmarks, dated installed packages, and requester-supplied allowances are distinct pricing bases.

Consulta el [catálogo de proyectos publicado](https://handlevo.com/api/quotes/project/catalog) para conocer la versión, cobertura, partidas, unidades y entradas requeridas. Sus campos `version` y `stats` reflejan el catálogo que responde en producción. Una partida con referencias puede carecer de precio aplicable a un ZIP, una cantidad o un alcance concretos. No se convierten licitaciones públicas o índices nacionales en tarifas residenciales locales sin justificación.


## Commercial comparisons — legacy entitlements

The existing [Handlevo US Home Labor Comparisons](https://handlevo.com/api/quotes/commercial) compatibility endpoint is part of Handlevo, not a second estimating product. It compares the labor-only cost basis of one eligible job across 2–5 U.S. ZIP codes. It has its **own historical bearer-credit entitlement**, separate from the individual daily allowance. **New pack purchases are currently unavailable during the quoting-platform transition.** Previously issued valid keys may continue to have access according to their existing terms; do not purchase a new pack unless the live checkout explicitly reopens and publishes its applicable terms.

- Commercial MCP: `https://handlevo.com/api/quotes/mcp/commercial`
- Commercial manifest: [commercial/server.json](commercial/server.json)
- Individual manifest: [server.json](server.json)

## Privacy and publisher status

Information shown by Handlevo, GitHub, ChatGPT, Glama, Wever, SealKeeper or another directory may be cached at different times. **This repository describes the current quoting product; it is not proof that a third-party directory has refreshed its listing.** The provider must separately publish or verify each external listing.

See the authoritative [Handlevo website](https://handlevo.com/), [connector privacy policy](https://handlevo.com/en/quote-app-privacy/) and [connector terms](https://handlevo.com/en/quote-app-terms/) before authorizing a protected tool.