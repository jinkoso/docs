# Flight Booking API and MCP for AI agents

Can an AI agent book a flight without sending the traveler to an airline search page? With Jinko, the agent can select a live fare, build the trip and send the traveler straight to payment. The integration must still check whether the ticket was issued.

## Choose a fare for the whole party

For a flexible trip, use [flight calendar](https://docs.gojinko.com/tools/flight-calendar) to compare dates. Discovery prices can be cached for one adult. Run a live search for the full party before quoting. When starting from a discovery offer, REST takes `offer_token` alone while MCP takes `price_check.offer_token`. For an exact route, use the examples below.

In sandbox, try JFK to London Heathrow on June 15, 2027 for one adult. Use a future date. Jinko Airline (`ZZ`) is a sandbox carrier. Pick ZZ101 for the usual success scenario. It does not support seat selection.

## Flight Booking API

Set `JINKO_SANDBOX_KEY` to a [sandbox tenant key](https://docs.gojinko.com/authentication/api-keys) in your server environment. This request only searches.

```bash
curl --fail-with-body --silent --show-error \
  'https://api.sandbox.gojinko.com/v1/flight_search' \
  -H "X-API-Key: ${JINKO_SANDBOX_KEY:?Set JINKO_SANDBOX_KEY first}" \
  -H 'Content-Type: application/json' \
  --data '{
  "origin": "JFK",
  "destination": "LHR",
  "departure_date": "2027-06-15",
  "include_carriers": [
    "ZZ"
  ],
  "adults": 1
}'
```

## Flight Booking MCP

Connect the [Jinko Travel MCP server](travel-api-and-mcp.md). Pass the following parameters to `tools/call`. The route belongs in `search` and the party in `traveler_counts`.

```json
{
  "name": "flight_search",
  "arguments": {
    "search": {
      "origin": "JFK",
      "destination": "LHR",
      "departure_date": "2027-06-15",
      "include_carriers": [
        "ZZ"
      ]
    },
    "traveler_counts": {
      "adults": 1
    }
  }
}
```

## What if a search returns no fares?

| Signal | Response |
| --- | --- |
| REST returns HTTP 200 with `result: "timed_out"` and empty offers | The time limit elapsed before a fare arrived. Follow the returned `instruction` before concluding there are no flights. |
| No matching fares for the requested filters | Ask which constraint can change, such as a departure time or connection limit. |
| A selected fare has passed `expires_at` | Search again and show any difference before changing the trip. |

## From a live fare to a ticket

1. **Compare fare families.** Check local arrival dates, every segment’s cabin, baggage and refund rules. When a cabin is requested, the filter applies to the longest segment. For a nonstop itinerary, set `max_stops` to zero.
2. **Keep the fare token.** Use the selected fare’s `trip_item_token` to [create a trip](trips-and-checkout.md). The discovery token is only for repricing.
3. **Handle extras.** Request a quote first. Where available, review [bags](https://docs.gojinko.com/concepts/ancillaries/bags) and seats per passenger and segment. After a selection, request an updated total.
4. **Review and pay.** Follow the [checkout guide](trips-and-checkout.md). Show the itinerary, fare conditions and final total together. Ask again if the price changes.
5. **Verify ticketing.** Read the trip after payment. Report the airline reference and ticket details when issued. If the result is pending, tell the traveler that confirmation is still outstanding.

## After ticketing

For a change, compare the proposed itinerary, fare difference and fees before accepting it. For cancellation, preview what the traveler would receive, including the treatment of extras. Wait for explicit approval before committing either action.

[Flight lifecycle](https://docs.gojinko.com/guides/flight-booking) · [REST search](https://docs.gojinko.com/api/flight-search) · [MCP search](https://docs.gojinko.com/tools/flight-search) · [Exchange](https://docs.gojinko.com/tools/flight-exchange) · [Refund preview](https://docs.gojinko.com/api/flight-refund-preview) · [All guides](../README.md)
