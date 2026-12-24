<img src="public/logo.svg" width="76" height="76" alt="">

# GuardCart

Two sleeping bags at $89 each. Both clear the $100 item limit. Together they break the shopper’s $150 budget.

That’s the case I built GuardCart around. Claude can search a small shop, compare products and fill a basket. A TypeScript function checks each proposed addition against the shopper’s rules. In this run, the only thing that made it into the basket was a $24 headlamp.

[Try the sandbox](https://guardcart.onrender.com) · [Full checkout screen](docs/hero-guard-blocks.png) · [Cart rules](src/lib/mandate.ts)

<img src="docs/guard-steps.png" width="620" alt="Activity log showing the rejected tent and sleeping bags, followed by the accepted headlamp and two price checks.">

## Try the camping request

Leave the default budget in place and turn off **Agent sees these rules**. Ask for a tent, two sleeping bags and a headlamp. The model can choose different items on each run. The useful part to watch is what happens when a tool call fails.

The $129 Ridgeline tent trips the item limit. The sleeping bags trip the total. Both rejections leave the cart unchanged. The agent can still quote a hypothetical basket, which explains the $233.50 price check in the log.

With the switch off, the model learns about a limit from the rejection. Turn it on and the model gets the rules up front.

## Where checkout happens

1. [The agent](src/lib/agent.ts) searches, quotes and requests checkout. The shopper sets the budget, item cap, quantity, excluded categories, seller rating and delivery window. Shipping counts towards the budget once per seller.
2. [The order route](src/app/api/orders/route.ts) looks up prices in the [catalogue](src/lib/catalog.ts), runs the cart checks again and creates an itemised PayPal order.
3. The buyer approves in PayPal. [Before capture](src/app/api/orders/%5BorderId%5D/capture/route.ts), the server fetches the order and checks its approval status, USD currency and total against the submitted budget.

This is a sandbox prototype. The catalogue is fictional and the browser supplies the spending rules with each request. A production checkout would need to store those rules against the buyer and order on the server.

## Run locally

Use Node.js 20.9 or newer. From the repository root, install the locked packages and copy [.env.example](.env.example) to `.env.local`.

```sh
npm ci
```

Set `PAYPAL_CLIENT_ID` and `PAYPAL_CLIENT_SECRET` from a [PayPal sandbox app](https://developer.paypal.com/dashboard), keep `PAYPAL_ENVIRONMENT=sandbox` and add an [Anthropic API key](https://console.anthropic.com/) as `ANTHROPIC_API_KEY`. Optional settings include `ANTHROPIC_MODEL` and `AGENT_EFFORT`. Model requests can incur API charges.

```sh
npm run dev
```

Open [localhost:3000](http://localhost:3000). For checkout, use a PayPal **sandbox Personal** account. Select **Simulate a card decline** to try the recovery flow. The [Render blueprint](render.yaml) lists the settings for a hosted demo.

Built for the [PayPal AI Hackathon](https://paypalaihackathon.devpost.com/). [MIT licence](LICENSE)
