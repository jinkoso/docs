# Hotel Booking API and MCP for AI agents

Two rooms at the same hotel can differ in price, cancellation rights and meals. With Jinko, the agent books the specific rate the guest selects. A hotel ID alone cannot capture that choice.

## Define the stay before comparing prices

The example requests London for one adult, June 16 to 19, 2027. Use future dates. For several rooms or children, ask how guests are split and use one `occupancies` entry per room with the children’s ages. If the traveler names a specific hotel, add the city and country to help resolve the property. Ask the traveler to clarify an uncertain match.

## Hotel Booking API

Set `JINKO_SANDBOX_KEY` to a [sandbox tenant key](https://docs.gojinko.com/authentication/api-keys) in your server environment. This request only searches.

```bash
curl --fail-with-body --silent --show-error \
  'https://api.sandbox.gojinko.com/v1/hotel_search' \
  -H "X-API-Key: ${JINKO_SANDBOX_KEY:?Set JINKO_SANDBOX_KEY first}" \
  -H 'Content-Type: application/json' \
  --data '{
  "city_name": "London",
  "country_code": "gb",
  "checkin": "2027-06-16",
  "checkout": "2027-06-19",
  "adults": 1
}'
```

## Hotel Booking MCP

Connect the [Jinko Travel MCP server](travel-api-and-mcp.md). Pass the following parameters to `tools/call`. Group city and country in `destination`. Read `structuredContent.search_criteria` to verify the resolved location and stay dates.

```json
{
  "name": "hotel_search",
  "arguments": {
    "destination": {
      "city_name": "London",
      "country_code": "GB"
    },
    "checkin": "2027-06-16",
    "checkout": "2027-06-19",
    "adults": 1
  }
}
```

## An empty page can still be a live search

If `has_more` is true, use the latest `next_handle` alone. This continues the search even if the current page is empty with `search_in_progress`. Send the following body to `POST /v1/hotel_search` or use it as the MCP `hotel_search` arguments.

```json
{
  "next_handle": "<NEXT_HANDLE>"
}
```

## Which room is really cheaper?

Illustrative totals for three nights, one room and one guest:

| Rate | Stay total | Meals | If the guest cancels |
| --- | --- | --- | --- |
| A | £420 | Room only | Entire stay charged |
| B | £450 | Breakfast included | Free before the stated cutoff |

Rate B adds £10 per night. Ask whether breakfast and flexibility justify the extra £30. Check the actual cutoff, time zone and any charges due at the property. An absent cancellation schedule does not establish free cancellation.

Read `rates[].total_amount_money` for the whole stay. Show its `display`, or divide `value` by `10 ** decimal_places`. Use [hotel details](https://docs.gojinko.com/tools/hotel-details) to check room descriptions and facilities and [reviews](https://docs.gojinko.com/tools/hotel-reviews) for guest feedback.

## Book the selected rate

1. Use the chosen rate’s `trip_item_token` to [create a trip or add a room to an existing flight](trips-and-checkout.md).
2. For a supported booking of 2 to 8 rooms at the same property for the same dates, use a single `add_item.rooms` array with one token object per room. Omit the single token field. Verify the guests for each room.
3. Include requests such as late arrival or a cot where needed. Explain that the property must confirm these requests.
4. Check the guest names, local dates, total and rate terms before [hosted checkout](trips-and-checkout.md). After payment verify the hotel confirmation on the booked item.

## Can this stay be cancelled?

Retrieve the booking, select the hotel item and preview its current penalty and refund. Show the guest the amounts before asking for approval. A preview leaves the stay in place.

[Hotel lifecycle](https://docs.gojinko.com/guides/hotel-booking) · [REST search](https://docs.gojinko.com/api/hotel-search) · [MCP search](https://docs.gojinko.com/tools/hotel-search) · [Cancellation](https://docs.gojinko.com/tools/hotel-cancel) · [All guides](../README.md)
