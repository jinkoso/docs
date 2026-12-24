# Jinko Travel API and MCP for AI agents

Jinko offers two ways to build a travel booking workflow. The Travel API exposes HTTP endpoints for your application. The Travel MCP server exposes tools an assistant can call through the Model Context Protocol. Both support live searches, trip creation, checkout and booking status.

## What can you build?

| Task | REST API | MCP tool |
| --- | --- | --- |
| [Find a flight](flights.md) | `POST /v1/flight_search` | `flight_search` |
| [Find a hotel](hotels.md) | `POST /v1/hotel_search` | `hotel_search` |
| [Build or update a trip](trips-and-checkout.md) | `POST /v1/trip` | `trip` |
| Request a quote and payment options | `POST /v1/checkout` | `checkout` |
| Check the reservation | `GET /v1/trip/{trip_id}` | `get_trip` |

## Connect to the Travel API

Create a [tenant key](https://dashboard.gojinko.com/developers/keys). On your server, send the key in the `X-API-Key` header and use JSON for request bodies. Keep the key out of browsers, logs and prompts.

| Environment | Base URL | Access |
| --- | --- | --- |
| Sandbox | `https://api.sandbox.gojinko.com` | Sandbox tenant key |
| Production | `https://api.gojinko.com` | Production tenant key after approval |

For a first request, set `JINKO_SANDBOX_KEY` in your server environment and use the [flight API example](flights.md#flight-booking-api) or [hotel API example](hotels.md#hotel-booking-api). Inspect the HTTP status and JSON body. An empty result can mean a search is still running, so check the response fields before changing the request.

[REST API reference](https://docs.gojinko.com/api-reference/introduction) · [Authentication](https://docs.gojinko.com/authentication/api-keys)

## Connect to the Travel MCP server

| Environment | Remote endpoint | Authentication |
| --- | --- | --- |
| Sandbox | `https://mcp.builders.sandbox.gojinko.com/mcp` | Sandbox tenant key as a bearer token |
| Production | `https://mcp.builders.gojinko.com/mcp` | OAuth by default, or a production tenant key as a bearer token |

Add the remote endpoint in your client. For sandbox, set `Authorization: Bearer <SANDBOX_TENANT_KEY>` in the client’s secure header settings. The REST header `X-API-Key` does not work here. Keep the key out of prompts and source files. See [MCP connection](https://docs.gojinko.com/connect/mcp) and [authentication](https://docs.gojinko.com/authentication/api-keys).

After initialization, use `tools/list` to check the available tools and their current input schemas. The MCP examples with `name` and `arguments` are the **params** for `tools/call`. Your client supplies the protocol envelope.

Read `structuredContent` for IDs, prices and tokens. The short summary in `content[].text` can change. See [MCP output schemas](https://docs.gojinko.com/connect/mcp-output-schema).

Try asking your connected assistant:

> In sandbox, find one flight from JFK to London Heathrow for June 15, 2027, then compare two London hotels for June 16 to 19. Show me the terms before adding anything to a trip.

Use future dates. Compare the calls with the [flight MCP example](flights.md#flight-booking-mcp) and [hotel MCP example](hotels.md#hotel-booking-mcp).

## Should I use the REST API or MCP for my travel assistant?

Choose REST when your backend already controls the steps, for example a form that always collects dates, shows rates and asks for approval in the same order. Choose MCP when your assistant needs to decide which tool to use as the traveler changes the request. Check that the host supports remote MCP and your authentication method.

In either case, verify that a selected offer reaches a priced trip in sandbox. Use the [checkout guide](trips-and-checkout.md) to check what happens after the traveler approves a selection.

[All guides](../README.md) · [Jinko Travel skill](https://docs.gojinko.com/connect/skills)
