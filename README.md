# Handlevo Cotizaciones — software de cotizaciones profesionales

**Handlevo** es una plataforma de cotizaciones y presupuestos para trabajos de mantenimiento, reparaciones y mejoras en Estados Unidos, con referencias adicionales para trabajos y zonas seleccionados de otros mercados. Funciona en la web y mediante conectores de IA. **No presta servicios físicos, no contrata ni busca profesionales, no gestiona citas, no realiza llamadas ni despacha trabajos.**

**Handlevo** is an online estimating and job-quoting platform for U.S. maintenance, repairs and improvement projects, with additional estimates for explicitly supported jobs and areas in other markets, available through its website and compatible AI connectors. **Handlevo is not a contractor, booking service, professional marketplace, dispatcher or provider of on-site work.**

- **Web:** https://handlevo.com/
- **Presupuestos en español:** https://handlevo.com/es/presupuesto/
- **English estimates:** https://handlevo.com/en/project-estimate/
- **Canonical MCP endpoint:** `https://handlevo.com/api/quotes/mcp` (Streamable HTTP)
- **Public catalog:** https://handlevo.com/api/quotes/project/catalog
- **Quote-access contract:** https://handlevo.com/api/quotes/individual
- **Planning OpenAPI:** https://handlevo.com/api/quotes/project/planning-openapi.json

## Selected regional estimates / Cotizaciones regionales

The US estimator uses ZIP codes. Separate regional estimates are available only for catalogued jobs, areas, quantities and units in Spain, Canada, Mexico, Switzerland, Austria, Great Britain and Belgium. They are not comprehensive countrywide coverage or verified contractor quotes. Use [available regional services](https://handlevo.com/en/project-estimate/#regional) or [servicios regionales](https://handlevo.com/es/presupuesto/#regional).

For compatible remote MCP clients, inspect the currently eligible offers without spending an estimate by calling `get_estimate` with `{"operation":"estimate_regional","describe":true,"arguments":{}}`. Use the exact returned area, job and unit. Verify account access before requesting a new result. The same daily account allowance applies; never use a US ZIP rate as a substitute.

En español: consulta primero los trabajos, zonas, cantidades y unidades admitidos en el catálogo regional. No presupongas cobertura nacional ni conviertas un precio estadounidense en una referencia de otro país.

## Published estimating guides / Guías de presupuestos

These public guides help define a measurable scope before estimating. They are available without an account; generating and saving a new eligible estimate requires a verified account. The professional material and multi-line planning tools require the appropriate plan. Handlevo does not hire or schedule contractors.

Las guías públicas ayudan a definir el alcance antes de cotizar. Se pueden consultar sin cuenta; calcular y guardar una cotización nueva elegible requiere una cuenta verificada. Las herramientas profesionales de materiales y presupuestos por partidas requieren el plan correspondiente.

| Topic / Tema | English | Español |
| --- | --- | --- |
| Labor / Mano de obra | [Labor cost estimator](https://handlevo.com/en/labor-cost-estimator/) | [Calculadora de mano de obra](https://handlevo.com/es/calculadora-costo-mano-de-obra/) |
| Materials / Materiales | [Material cost planning](https://handlevo.com/en/material-cost-calculator/) | [Calculadora de materiales](https://handlevo.com/es/calculadora-costo-materiales/) |
| Remodeling / Remodelación | [Remodeling cost estimates](https://handlevo.com/en/remodeling-cost-estimate/) | [Presupuesto de remodelación](https://handlevo.com/es/presupuesto-remodelacion/) |
| Evidence and job guides / Evidencia y guías | [How we estimate](https://handlevo.com/en/how-we-estimate/#cost-guides) | [Cómo calculamos los costos](https://handlevo.com/es/como-calculamos-estimados/#cost-guides) |

Start with the appropriate language of the [estimator](https://handlevo.com/en/project-estimate/) or [cotizador](https://handlevo.com/es/presupuesto/), select the work, enter the U.S. ZIP and confirm measurements. Sign in and explicitly calculate when ready. One eligible single-job estimate per verified account per New York day is free; a payment is not required when that allowance is available. Do not treat guide examples as current local prices.

## What the product does / Qué hace

Create and revise itemized estimates using the job type, confirmed dimensions, quantity and U.S. ZIP code. Where available, see reference ranges with their original source, date, geography, limits and exclusions. Labor and materials are separated when supported by the evidence. You can also calculate material takeoffs, compare user-supplied material prices, plan work duration from supplied productivity assumptions, compare lifecycle costs, review saved quotes and print/export them as PDF.

Permite elaborar y revisar presupuestos por partidas con trabajo, medidas confirmadas, cantidad y código ZIP de Estados Unidos. Cuando existen fuentes aplicables, muestra rangos orientativos con fecha, ubicación, alcance y exclusiones. Separa mano de obra y materiales cuando la fuente lo permite. También calcula cantidades de materiales, compara precios aportados, planifica duración y permite revisar y exportar cotizaciones.

**Pricing basis and limitations:** For eligible catalog work, Handlevo calculates an estimate from the confirmed scope, quantity and location using the applicable price references or productivity and geographic labor model. A manually entered unit price is an optional override. A modeled estimate is distinct from a directly observed local labor price, and a published supplier price is not necessarily a market average. Photographs are reference material; users must confirm quantities, measurements and hidden conditions. Estimates are indicative and neither final contractor offers nor guaranteed prices.

**Base de cálculo y limitaciones:** Para los trabajos elegibles del catálogo, Handlevo calcula el presupuesto con el alcance, la cantidad y la ubicación confirmados, usando las referencias aplicables o el modelo de productividad y mano de obra por lugar. Introducir un precio unitario manual es opcional. Un resultado modelado se distingue de un precio local de mano de obra observado directamente; una referencia publicada de proveedor tampoco garantiza que represente el promedio del mercado. Una fotografía no establece medidas exactas, cantidades ni daños ocultos. Las cotizaciones son orientativas y no constituyen ofertas vinculantes.

## Free allowance and account security / Cuota gratuita y seguridad

- **Free:** one **new, completed, eligible** estimate per verified Handlevo account per calendar day, resetting at midnight in `America/New_York`.
- **Shared across channels:** authenticated website and compatible MCP clients use the same account allowance. A connector does not get another free quote on behalf of the same account.
- **No extra unit:** catalog browsing, preflight, clarifying inputs, revising or retrieving the same saved job, resuming an identical request, and reprinting the same quote.
- **No unit charged:** incomplete work, unsuccessful processing, or a quote that lacks applicable reference evidence under the published eligibility rules.
- **Identity and privacy:** sign in using Handlevo account authorization. Never send passwords, payment details or private authorization headers in a chat. An anonymous MCP caller may discover tools and access public planning information but may not consume another person's daily allowance.
- **New quote:** a different primary job or ZIP is treated as a distinct job. Reuse `jobId` for the same saved job and use an appropriate unique `requestId` for each changed submission; keep the same `requestId` for identical retries.

En español: **una cotización nueva, completa y elegible gratis cada día por cuenta verificada**, compartida entre la web y los conectores de IA, con reinicio a medianoche de Nueva York. Consultar, corregir, recuperar o reimprimir la misma cotización no crea un nuevo consumo. Las consultas públicas del catálogo tampoco consumen cuota.

## Plans / Planes

[Monthly Stripe subscriptions](https://handlevo.com/#plans) include professional planning and additional estimates beyond the daily allowance. [Planes mensuales](https://handlevo.com/es/presupuesto/#plans) con herramientas profesionales y cotizaciones adicionales a la gratuita diaria.

| Plan | USD/month · USD al mes | Additional estimates/month · Adicionales al mes |
| --- | ---: | ---: |
| Basic | 4.99 | 10 |
| Pro | 12.99 | 40 |
| Premium | 24.99 | 100 |

Check [current availability and prices](https://handlevo.com/api/quotes/individual) before quoting a plan. Users manage subscriptions on the website.

## MCP tools / Herramientas

- `get_estimate` — Single-job estimate, catalog, preflight, eligibility and saved results. Una cotización individual, catálogo, comprobación previa e historial.
- `run_professional_analysis` — Subscription planning, multi-line estimates, materials, labor, equipment, duration and contractor comparisons. Presupuestos por partidas, materiales, mano de obra, equipos, duración y comparación de ofertas con suscripción.

Inspect tools/list and use operation, describe=true and empty arguments to request the current input schema. Use OAuth for account actions. No hiring or booking.

**Business / Empresas.** [Approved contracts only](https://handlevo.com/api/quotes/commercial/usage). Standard rates per successful result in USD are 0.05 for labor, 0.10 for ZIP comparisons, 0.15 for contractor review and 0.25 for project estimates. Check the contract rate first. Use confirmCents only with explicit spending authorization and retain requestId for identical retries. Monthly invoice, separate from subscriptions. Solo con contrato empresarial autorizado. Se factura mensualmente por resultado entregado según la tarifa contratada. El paquete comercial antiguo está retirado.

### Endpoint compatibility

The canonical endpoint is `https://handlevo.com/api/quotes/mcp`. Compatibility URLs include `/api/chatgpt/mcp`, `/api/quotes/mcp/claude` and `/api/quotes/mcp/grok`. OAuth credentials are scoped to the declared resource URL; clients must preserve their original resource binding and complete the current authorization flow.

For compatible clients such as Claude, connect to `https://handlevo.com/api/quotes/mcp/claude`, consult public tools before authentication when appropriate, then authorize the protected estimating tools with the Handlevo account. Availability of a compatible endpoint does **not** imply approval or featuring in any external AI directory.

## Catalog and evidence / Catálogo y evidencia

Read the [live project catalog](https://handlevo.com/api/quotes/project/catalog) for current reference coverage, scope IDs, canonical units, and required inputs. Its `version` and `stats` fields identify the actual published catalog. Do not use a hard-coded reference count from this repository or a cached directory as proof of live price availability. A referenced concept can still lack applicable pricing at a particular ZIP, quantity, or scope. Published local benchmarks, dated installed packages, and requester-supplied allowances are distinct pricing bases.

Consulta el [catálogo de proyectos publicado](https://handlevo.com/api/quotes/project/catalog) para conocer la versión, cobertura, partidas, unidades y entradas requeridas. Sus campos `version` y `stats` reflejan el catálogo que responde en producción. Una partida con referencias puede carecer de precio aplicable a un ZIP, una cantidad o un alcance concretos. No se convierten licitaciones públicas o índices nacionales en tarifas residenciales locales sin justificación.


## Stripe MPP · Prepaid access / Acceso prepago

[Live instructions](https://handlevo.com/api/quotes/commercial/mpp) · [OpenAPI](https://handlevo.com/openapi.json)

Compatible agents without a business agreement may buy **100 units for USD 5** in a single authorized payment. No automatic refill. One labor estimate costs 1 unit, ZIP comparison 2, contractor review 3 and a project estimate 5. This balance is separate from subscription quotas. One free daily estimate remains available through the verified account.

Sin contrato ni suscripción, una recarga de US$5 compra 100 unidades. Mano de obra consume 1, comparación de ZIP 2, revisión 3 y proyecto 5. No se renueva automáticamente.

1. Ask the payer for permission for the full USD 5. POST JSON with amountCents 500, credits 100 and purchaseId (32 random bytes as 64 lowercase hex digits, unique per purchase) to /api/quotes/commercial/mpp. A Stripe MPP client answers HTTP 402 with the same body and a Payment credential. Retry only that same credential on a lost response.
2. Store the returned key privately in the client. Use it as Bearer on GET /api/quotes/commercial/mpp/usage for balance or POST to that URL for results. The professional MCP wrapper accepts the same credential. Never put keys or payment credentials into prompts.
3. Send requestId (16–80 alphanumeric, underscore or hyphen), operation and arguments. Omit confirmCents to see the cost. Authorize the exact amount with confirmCents 5, 10, 15 or 25. Use the same requestId and arguments for retries. Contractor review requires an estimateRequestId from this same balance.

## One MCP / Un único MCP

Handlevo Cotizaciones is the single public identity. The former separate comparison-credit product is retired in the unified source; publication is independently verified. ZIP comparison uses professional subscriptions, Stripe MPP or approved business contracts in the canonical MCP. Historical billing records remain preserved.

Handlevo Cotizaciones es la única identidad pública prevista. Las comparaciones por ZIP, las suscripciones, MPP y la facturación empresarial se integran en el mismo MCP. Las URL compatibles conservan sus autorizaciones; no son productos independientes.

## Privacy and publisher status

Information shown by Handlevo, GitHub, ChatGPT, Glama, Wever, SealKeeper or another directory may be cached at different times. **This repository describes the current quoting product; it is not proof that a third-party directory has refreshed its listing.** The provider must separately publish or verify each external listing.

**Directory authentication notice (19 December 2026) / Aviso de autenticación de directorios:** the public mcp.tc listing `handlevo-estimates` may still describe the Claude compatibility endpoint as unauthenticated. Public discovery is anonymous, but creating or recovering personal estimates requires account authorization (OAuth), and professional or metered operations require the corresponding entitlement or authorized commercial credential. Use the canonical registry identity `io.github.infocubatv/handlevo-cotizaciones` and the resource-specific [OAuth discovery metadata](https://handlevo.com/.well-known/oauth-protected-resource/api/quotes/mcp). Existing `/claude` and `/grok` URLs are compatibility endpoints, not independent products. The Handlevo publisher requests that mcp.tc correct the listing in place without creating a duplicate. / El descubrimiento público no equivale a acceso anónimo a cotizaciones protegidas; consulta el contrato y OAuth vigentes antes de conectar. No se ha confirmado aún la corrección por el directorio.

See the authoritative [Handlevo website](https://handlevo.com/), [connector privacy policy](https://handlevo.com/en/quote-app-privacy/) and [connector terms](https://handlevo.com/en/quote-app-terms/) before authorizing a protected tool.