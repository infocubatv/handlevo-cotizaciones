# Handlevo Cotizaciones

[Handlevo](https://handlevo.com/) is an online-only platform in the United States, not a local service company. This public MCP connector returns preliminary labor estimates for eligible home projects using the job type, ZIP code, and measurements or quantities when applicable. Results are available in English and Spanish.

An estimate is not a final price or a booking. Materials are priced separately.

## Commercial comparisons for agents

Use [Handlevo US Home Labor Comparisons](https://handlevo.com/api/quotes/commercial) to compare the same job across 2–5 US ZIP codes. A one-time USD 5 purchase covers 100 completed comparisons. Materials are excluded. The individual estimate connector remains free.

1. Read the [OpenAPI and MPP terms](https://handlevo.com/openapi.json). Validate the service, quantity and locations with the free preflight before paying.
2. With buyer approval, purchase a pack through Stripe Checkout or MPP. Keep the key in secret storage. Never paste it into a conversation, URL or tool arguments.
3. Connect to `https://handlevo.com/api/quotes/mcp/commercial` using Streamable HTTP and an Authorization header with the Bearer scheme. Call `compare_home_labor_by_zip`. Reuse the same request ID and input on retries.

[Commercial registration metadata](commercial/server.json) · [Individual registration metadata](server.json)

## Connect in Claude

1. Open **Plugins → Add → Add custom connector**.
2. Enter **Handlevo Cotizaciones** and `https://handlevo.com/api/quotes/mcp/claude`.
3. Select **No sign-in** and connect. In a chat, describe the job and provide its ZIP code. Include the size or quantity if you know it.

The server uses Streamable HTTP. It offers the read-only `estimate_home_service` tool and links to the appropriate page on Handlevo to continue.

[Get an estimate on Handlevo](https://handlevo.com/en/coverage/) · [How estimates are calculated](https://handlevo.com/en/how-we-estimate/) · [Privacy](https://handlevo.com/en/privacy/)

## Español

[Handlevo](https://handlevo.com/es/) es una plataforma 100 % en línea en Estados Unidos, no una empresa local de servicios. Este conector MCP público consulta estimados preliminares de mano de obra para trabajos elegibles. Indica el trabajo, el código ZIP y la cantidad o las medidas cuando correspondan. Los materiales se calculan por separado. El estimado no es un precio final ni una reserva.

En Claude, abre **Plugins → Agregar → Agregar conector personalizado**. Escribe **Handlevo Cotizaciones**, pega `https://handlevo.com/api/quotes/mcp/claude` y elige la opción sin inicio de sesión.

[Cobertura y precios](https://handlevo.com/es/cobertura/) · [Cómo calculamos los estimados](https://handlevo.com/es/como-calculamos-estimados/) · [Privacidad](https://handlevo.com/es/privacidad/)

## HVAC cost guide / Guía de costos de climatización

- [English: What affects HVAC repair costs?](https://handlevo.com/en/guides/hvac-replacement-cost/)
- [Español: ¿Cuánto puede costar reparar el aire o la calefacción?](https://handlevo.com/es/costos-de-aire-acondicionado-y-calefaccion/)

The guides are informational and do not offer or quote HVAC work. Las guías son informativas: no ofrecen ni cotizan trabajos de climatización.

## Online estimate checklist

- [Garage organization: online estimate checklist](community/garage-organization-estimate-checklist.md): a copyable description for an initial online estimate.
