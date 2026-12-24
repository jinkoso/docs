# Install the Jinko CLI and test a flight search in sandbox

The Jinko CLI lets a developer or coding agent run a travel search from a terminal. Use this example to inspect results before wiring a [REST API or MCP integration](travel-api-and-mcp.md). It stops at search.

## Install from npm

Use a machine with Node.js and npm installed.

```bash
npm install -g @gojinko/cli
```

## Run one isolated search

Create a [sandbox tenant key](https://docs.gojinko.com/authentication/api-keys) and supply it through your secret manager as `JINKO_SANDBOX_KEY`. The CLI targets production by default. This command explicitly selects sandbox and scopes the key to one command. Run it in a shell without a custom `JINKO_API_BASE` override.

```bash
JINKO_API_KEY="${JINKO_SANDBOX_KEY:?Set a sandbox key first}" \
  jinko flight-search --env sandbox --origin JFK --destination LHR \
  --departure-date 2027-06-15 --include-carriers ZZ --adults 1 --format json
```

Use a date from tomorrow UTC onward. The sandbox carrier ZZ is Jinko Airline. Look for ZZ101 for a standard test. No travel is booked by this command.

## Interpret the result

| Symptom | Check |
| --- | --- |
| Authentication fails | Confirm that your key is for sandbox. `JINKO_API_KEY` takes precedence over saved profiles. |
| No matching test itinerary | Check the route and date, then read the returned instruction before adjusting filters. |
| You see a table in a script | Use `--format json` for machine readable output. |

Use the same inputs in the [flight guide](flights.md) to compare REST and MCP. Compare route, date and carrier. Offer tokens may change between searches.

[Official CLI installation](https://docs.gojinko.com/connect/cli) · [CLI flight search](https://docs.gojinko.com/cli/flight-search) · [CLI hotel search](https://docs.gojinko.com/cli/hotel-search) · [All guides](../README.md)
