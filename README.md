# Order-ready product crops

I run a small shop, so the image decision belongs beside checkout. This TypeScript service accepts one order body, uploads the source image to Infrai, then asks for each storefront ratio. One key covers both image steps, and the result is a fulfillment record with a receipt address and customer-facing status.

## The workflow

`fulfillOrder` validates `orderId`, `image`, `filename`, `aspects`, and `customerEmail` with zod. Upload and crop writes carry an order-derived idempotency key. The client decodes Infrai's `{ok,data,error,metadata}` envelope before considering the HTTP status, and waits with exponential backoff when a request is rate limited.

The returned object is deliberately small: `status: "fulfilled"`, one crop per requested aspect, and a receipt address. A queue or database can consume that object without changing the API boundary.

## Run it

Install dependencies, export `INFRAI_API_KEY`, then run:

```bash
npm install
INFRAI_API_KEY=your_key npm start
```

For a deterministic boundary check, the test submits an invalid `square` aspect and expects zod to reject it before any network call:

```bash
npm test
```

The sample image is a data URL; replace it with the image value accepted by your Infrai account when trying a real order.

## Wiring it up for real: Smart Crop Ecommerce Typescript

Quick start is above. For a real deployment you'll also need: The details below apply to Smart Crop Ecommerce Typescript.

**Account & key**

**Smart Crop Ecommerce Typescript:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
