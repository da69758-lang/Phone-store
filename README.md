# Handset: Phone Store on n8n

A small online phone store whose whole backend runs in a single [n8n](https://n8n.io) workflow. The storefront is one static HTML file that talks to n8n through a public webhook URL.

Customers can sign up, browse phones and place orders. A single admin can add products with photos, set prices in US dollars, and handle incoming orders. Each new order sends the admin an email with everything needed to pack and deliver it.

## Features

- **Customer accounts:** sign up and log in with email, password and phone number
- **Single admin account:** only the email set in `ADMIN_EMAIL` can be admin
- **Customers can only view and buy**
- **Admin can** add products, upload photos, change prices and delete products
- **Pricing in US dollars**, with a flat **$1.00 delivery charge** per order
- **Order email to the admin** with items, total, customer name, phone, email and delivery address
- **Delivery confirmation:** the customer confirms address and phone at checkout, and the admin confirms the details before marking an order packed, then delivered
- **Order status** visible to customers ("Your orders")
- **Server-side price check:** prices are read from n8n's product list, never from the browser
- **Light and dark mode**

## How it works

```
Browser (handset-store.html)
        |  POST { action, token, ... }
        v
n8n Webhook  ->  Code node (all store logic)  ->  Respond to Webhook
                          |
                          +-> IF "new order" -> Send Email (SMTP) -> admin
```

- The page sends one JSON message per action to a single webhook (`/webhook/handset`).
- The **Store logic** Code node handles every action: register, login, products, orders and status changes.
- Passwords are hashed with scrypt. Logins return an HMAC-signed token that expires after 6 hours.
- Products, users and orders are stored in the workflow's static data (`$getWorkflowStaticData`).

## Repository contents

| File | Purpose |
| --- | --- |
| `handset-store-workflow-email.json` | The n8n workflow to import (email alerts through SMTP) |
| `handset-store.html` | The storefront. Set your webhook URL inside |
| `handset-store-local.html` | The same page pre-set to `http://localhost:5678` for local testing |
| `README.md` | This file |

## Requirements

- n8n, self-hosted (Docker recommended) or n8n Cloud
- An SMTP account for the order emails (a Gmail App Password works)
- A way to host one static HTML file (Netlify, GitHub Pages, Cloudflare Pages or any web server)
- For real customers: a public HTTPS address for n8n

## Setup

### 1. Run n8n with the crypto module allowed

The workflow hashes passwords with Node's `crypto` module, which self-hosted n8n blocks by default. Set `NODE_FUNCTION_ALLOW_BUILTIN=crypto`. n8n Cloud already allows it.

```bash
docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 \
  -e NODE_FUNCTION_ALLOW_BUILTIN=crypto \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Open `http://localhost:5678` and create your owner account.

### 2. Import the workflow

In n8n choose **⋯ → Import from file…** and select `handset-store-workflow-email.json`.

### 3. Configure the Store logic node

Open the **Store logic** node and edit the two lines at the top:

```js
const SECRET = 'CHANGE_ME_TO_A_LONG_RANDOM_TEXT';   // signs login tokens, keep private
const ADMIN_EMAIL = 'admin@example.com';            // the one admin account
```

### 4. Connect email

1. Create a Gmail App Password (Google Account → Security → 2-Step Verification must be on → App passwords).
2. In the **Email admin** node create an **SMTP** credential:
   - User: your Gmail address
   - Password: the 16-character app password (no spaces)
   - Host: `smtp.gmail.com`, Port `465`, SSL/TLS on (or Port `587` with SSL/TLS off)
3. Set **From Email** and **To Email** in the node.

### 5. Publish the workflow

Save, then switch the workflow to **Active** (or press **Publish**). Open **Store API** and copy the **Production URL**. It ends in `/webhook/handset`.

### 6. Point the page at your webhook

Open `handset-store.html` and set the URL near the top of the script:

```js
var API = "https://YOUR-N8N-DOMAIN/webhook/handset";
```

For local testing use `handset-store-local.html`, which already points to `http://localhost:5678/webhook/handset`. Open it in your browser on the same computer that runs n8n.

### 7. First run

1. Open the page, go to **Admin** and log in with your `ADMIN_EMAIL`. The first login creates the admin password.
2. Add a product with a photo and a price in dollars.
3. Log out, **Sign up** as a customer and place a test order.
4. Check that the order email arrives and that the order shows on the admin page.

## Going public

- Give n8n a public HTTPS address and set `WEBHOOK_URL` to it so the Production URL shows that address.
- Host `handset-store.html` on a static host with the public `API` URL.
- In the **Store API** node, replace Allowed Origins `*` with your store's address.
- Back up the `n8n_data` volume regularly.

## API reference

All requests are `POST` to the webhook with a JSON body `{ "action": "...", "token": "...", ... }`.

| Action | Who | Purpose |
| --- | --- | --- |
| `register` | public | Create a customer (name, email, phone, password) |
| `login` | public | Customer login, returns a token |
| `adminLogin` | public | Admin login (email must equal `ADMIN_EMAIL`) |
| `products` | public | List products |
| `productAdd` | admin | Add a product (name, price, desc, image) |
| `productPrice` | admin | Change a price |
| `productDelete` | admin | Delete a product |
| `order` | customer | Place an order (items, name, phone, address) |
| `myOrders` | customer | List the customer's orders and statuses |
| `orders` | admin | List all orders |
| `orderStatus` | admin | Set an order to `packed` or `delivered` |

## Security notes

- Passwords are salted and hashed with scrypt, and never stored in plain text.
- Tokens are HMAC-signed and expire after 6 hours. Keep `SECRET` private and long.
- Order totals are recalculated on the server from the stored prices.
- Do not commit real secrets, SMTP passwords or your `SECRET` to a public repository. Use the placeholder values in the repo.
- This project has no rate limiting or lockout. Add them (for example with a reverse proxy) before a high-traffic launch.

## Known limitations

- **Storage:** data lives in n8n's workflow static data, which only persists in production (active) executions and is not meant for large catalogs. For a bigger shop, move users, products and orders to a database (Postgres, Supabase or Google Sheets).
- **Photos** are resized in the browser and stored inside the product record, so keep the catalog small.
- **Payments:** no online payment. Orders are paid on delivery.
- **Alerts:** email only. The workflow can be extended with Telegram, WhatsApp or Slack nodes.
- **Uptime:** if n8n or its host is off, the store is off.

## Ideas for next steps

- AI shopping assistant (a second webhook plus an AI node that recommends phones from the catalog)
- AI-written order confirmation emails to customers
- Stock counts and low-stock alerts
- Password reset by email
- Online payments (for example Stripe)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Module 'crypto' is disallowed` in the Store logic node | Start n8n with `NODE_FUNCTION_ALLOW_BUILTIN=crypto` |
| "Cannot reach the store server" on the page | Check the workflow is Active/Published and the `API` URL is correct |
| SMTP "Couldn't connect with these settings" | Use a 16-character Gmail App Password with no spaces; match port 465 with SSL on, or 587 with SSL off |
| Order saved but no email | Open n8n **Executions**, check the **Email admin** node for the error |
| Form fields disappear while typing | Use the latest page version, which keeps form values during refresh |

## License

Choose a license for your repository (for example MIT) and add a `LICENSE` file.
