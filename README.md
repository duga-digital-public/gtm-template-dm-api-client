# DataManager API Client

A server-side Google Tag Manager client from Duga Digital.

## How it works

The client claims requests sent to the `/datamanager_request` path of your tagging server. It reads the JSON request body as the event data, runs the container with it and returns `200`.

Use it to send events from a back end or CRM to your server container, for example to trigger the [Data Manager API Conversions tag](https://github.com/duga-digital-public/gtm-template-dm-api-conversions).

## Setup

1. Add the client to your server container.
2. Send a `POST` request with a JSON body to `https://<your tagging server>/datamanager_request`.
3. Trigger your tags on events claimed by this client.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
