# Handlevo Cotizaciones

Get a preliminary labor estimate for eligible home repairs, maintenance, and other physical services in the United States. The tool uses the job’s ZIP code, the service, and the quantity when it applies. Results are available in English and Spanish.

The estimate covers labor. Materials are priced separately. Handlevo confirms the scope and final price before booking.

## Connect in Claude

1. Open **Plugins → Add → Add custom connector**.
2. Enter **Handlevo Cotizaciones** and `https://handlevo.com/api/quotes/mcp/claude`.
3. Select **No sign-in** and connect. In a chat, describe the job and provide its ZIP code. Include the size or quantity if you know it.

The server uses Streamable HTTP. It offers the read-only `estimate_home_service` tool and links to the appropriate page on Handlevo to continue.

[Get an estimate on Handlevo](https://handlevo.com/en/coverage/) · [How estimates are calculated](https://handlevo.com/en/how-we-estimate/) · [Privacy](https://handlevo.com/en/privacy/) · [Contact](https://handlevo.com/en/support/contact/)

## Español

Handlevo Cotizaciones consulta estimados preliminares de mano de obra por ZIP en Estados Unidos. Indica el trabajo, el ZIP y la cantidad o las medidas cuando correspondan. Los materiales se calculan por separado y Handlevo confirma el precio final antes de contratar.

En Claude, abre **Plugins → Agregar → Agregar conector personalizado**. Escribe **Handlevo Cotizaciones**, pega `https://handlevo.com/api/quotes/mcp/claude` y elige la opción sin inicio de sesión.

[Cobertura y precios](https://handlevo.com/es/cobertura/) · [Cómo calculamos los estimados](https://handlevo.com/es/como-calculamos-estimados/) · [Privacidad](https://handlevo.com/es/privacidad/) · [Contacto](https://handlevo.com/es/soporte/contacto/)
