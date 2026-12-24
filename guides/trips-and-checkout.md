# Trips and checkout with the Jinko Travel API and MCP

A trip holds the offers a traveler chooses. Start with one flight or hotel. If the traveler adds another item, keep the same trip ID. The traveler can review the total and pay on a page hosted by Jinko without sharing card details in chat.

## Create a trip with one item

Choose a [fare](flights.md) or [room rate](hotels.md). Use one sandbox user and replace the placeholders with values from that environment. For this step, send the JSON as the body of `POST /v1/trip` or as the `arguments` of the MCP `trip` tool. See [connection settings](travel-api-and-mcp.md).

```json
{
  "add_item": {
    "trip_item_token": "<SELECTED_TOKEN>"
  }
}
```

Save the returned `trip_id`. If this is the only item, continue to [traveler details](#add-traveler-details).

## Book a flight and hotel in one checkout

Suppose the first item is a flight that leaves New York on June 15 and lands in London on June 16. For three nights, select a room from June 16 to 19. Match the dates to local arrival.

Send a second trip request with the hotel rate and the ID returned above. Omitting that ID would create a separate trip.

```json
{
  "trip_id": "<TRIP_ID>",
  "add_item": {
    "trip_item_token": "<RATE_TOKEN>"
  }
}
```

Check that the trip contains both items and the hotel dates match the flight. The next steps apply to single and combined bookings.

## Add traveler details

On an existing trip, you can provide the full party and contact with the same operation. The following example uses fictional sandbox data. When editing, preserve traveler order and resubmit the whole list because the update replaces it.

```json
{
  "trip_id": "<TRIP_ID>",
  "upsert_travelers": {
    "travelers": [
      {
        "first_name": "Alex",
        "last_name": "Example",
        "date_of_birth": "1990-01-15",
        "gender": "FEMALE",
        "traveler_type": "adult"
      }
    ],
    "contact": {
      "email": "alex@example.com",
      "phone": "+12025550144"
    }
  }
}
```

## Request the hosted page

The following two calls are alternatives for the same trip. Reading a trip does not start pricing. Checkout does.

**REST API** · `POST /v1/checkout`

```json
{
  "trip_id": "<TRIP_ID>"
}
```

**MCP** · parameters for `tools/call`

```json
{
  "name": "checkout",
  "arguments": {
    "trip_id": "<TRIP_ID>"
  }
}
```

If the trip holds no travelers yet, you can supply the party by type at checkout. For one adult add `"travelers": [{"traveler_type":"adult"}]` beside `trip_id`. The hosted page can collect outstanding details listed in `missing_customer_details`.

## Decide what to show

| Result | Next action |
| --- | --- |
| Valid `checkout_url` | Show the current total and terms. Share the link privately with the intended traveler. |
| Partial quote | Resolve each failed item and reprice. [See partial quotes](#what-if-only-the-flight-prices-successfully). |
| Protected trip without a URL | Check the owner key and link request below. Near expiry, a link may be unavailable. |
| Unsupported currency for the hosted page | Read the returned message. Do not construct a URL yourself. |
| `QUOTE_EXPIRED` | Request a fresh quote and obtain approval for the new amount. |

For shared applications, isolate trips by user. On REST, supply the same secret `X-Trip-Owner-Key` from creation onward. On MCP, verify version 2 support for protected checkout. The host supplies the secret in `_meta["gojinko.com/owner_key"]` outside the model’s arguments. For a protected trip, request `include_checkout_url: true` at checkout and respect `checkout_url_expires_at`. Anyone holding that link may be able to pay until expiry. [Protected trips](https://docs.gojinko.com/guides/trips-and-checkout#protected-trips).

## What if only the flight prices successfully?

A partial quote blocks payment. Inspect each item’s `quote_status` and `failure_reason`.

| Failed hotel rate | Recovery |
| --- | --- |
| `provider_error` | Retry checkout on the unchanged trip. |
| `offer_expired` or `offer_unavailable` | Search again, show the alternative and obtain approval. Replace the failed item using its item ID. |

For a replacement, send the following body to `POST /v1/trip` or use it as the `arguments` of the MCP `trip` tool. Removal happens first. Keep the flight on the same trip.

```json
{
  "trip_id": "<TRIP_ID>",
  "remove_item": {
    "item_id": "<FAILED_HOTEL_ITEM_ID>"
  },
  "add_item": {
    "trip_item_token": "<NEW_RATE_TOKEN>"
  }
}
```

Run checkout again after editing. Confirm the new total with the traveler. Never silently remove a stay to make a quote payable.

## Verify fulfillment

After payment, Jinko starts booking automatically. Read `GET /v1/trip/{trip_id}` or call `get_trip`. A `booking_ref` can exist before authorization. Check `booking_state` and individual item outcomes before confirming anything to the traveler. If the connection drops, look up the existing trip before retrying.

| `booking_state` | What to tell the traveler |
| --- | --- |
| `completed` | Report the confirmed items and their references. |
| `partial` | Identify what booked and what failed. Check the payment outcome before proposing another purchase. |
| `failed` | Explain the failure and check the payment status. |
| `needs_review` | The result is unresolved. Wait for an update before retrying. |

[Checkout link](https://docs.gojinko.com/guides/checkout-link) · [Payment outcomes](https://docs.gojinko.com/guides/payment-outcomes) · [Webhooks](https://docs.gojinko.com/guides/webhooks) · [All guides](../README.md)
