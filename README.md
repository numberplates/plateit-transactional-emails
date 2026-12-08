# Plateit Transactional Emails

A small webhook handler that despatches transactional emails in response to Plateit webhook events.

PHP 8.2+, Twig and PHPMailer.

## Setup

1. Run `composer install` (PHP cURL and OpenSSL are required).
2. Copy `.env.example` to `.env` and configure each company's webhook secret and SMTP credentials using `COMPANY_<id>_...` keys. Port 465 defaults to SMTPS; other ports use STARTTLS.
3. Serve **public/** over HTTPS, keeping configuration and templates outside the document root.
4. Set each Plateit company's webhook endpoint to `/index.php`, with the matching secret and subscriptions below.

Local development: `php -S localhost:8080 -t public`.

## Events

| Event | Email |
| --- | --- |
| `order:place` | Order confirmation, items and conditionally entitlement document instructions |
| `order-package:status-update` | Package status update |
| `order-document:status-update` | Replacement document request only when the document `status` is `rejected`; other statuses return 202 |

Sending requires a valid HMAC-SHA256 `Signature` and `X-Webhook-Contact-Hint: true`. Successful sends return 200; invalid payloads return 400, invalid signatures 401, and processing failures 500 for retry. Repeated webhooks send again; there is no database.

For testing, set `WEBHOOK_VERIFY_SIGNATURE=false` in `.env` to skip signature verification for all companies. Verification is enabled by default; only an explicit `false` disables it. Email sending and relaying still run, and relays forward the supplied signature without generating one.

## Webhook Relays

Set optional URLs per company and event in `.env`:

```dotenv
COMPANY_1_RELAY_ORDER_PLACE_URL=https://example.com/webhooks/orders
COMPANY_1_RELAY_ORDER_PACKAGE_STATUS_UPDATE_URL=https://example.com/webhooks/packages
COMPANY_1_RELAY_ORDER_DOCUMENT_STATUS_UPDATE_URL=https://example.com/webhooks/documents
```

Empty or absent URLs disable forwarding. After authentication and payload validation, the listener relays before applying email rules, including for non-rejected documents and false contact hints. It forwards the exact raw body, original `Signature`, event and contact-hint headers, with JSON content type. The receiver verifies using the same company's webhook secret.

Only 2XX responses count as success. Network errors, timeouts (10 seconds), redirects and other HTTP responses return 502 and prevent email sending, allowing Plateit to retry. If the relay succeeds but email processing fails, the retry forwards the webhook again; receivers must tolerate duplicates. Use HTTP(S) endpoints and avoid relay loops.

## Previewing Emails

Preview never relays webhooks.

POST a webhook JSON payload to `/preview.php` with headers:

```text
Content-Type: application/json
X-Webhook-Event: order:place
```

Use the relevant event header and payload structure: package and document events contain a nested `order` object.

Returns HTML by default; `?format=text` returns plain text, and `?format=json` returns `subject`, `html` and `text`. Preview is always enabled, skips signatures and contact hints, and never sends email. Non-rejected document statuses return 202 here too.

## Templates and Company-Specific Branding

Shared layouts, headers, footers, URLs and CSS live in `src/templates/shared/`. Event subjects, bodies and specialised partials live in:

```text
src/templates/order_place/
src/templates/order-package_status-update/
src/templates/order-document_status-update/
```

Template lookup order (first match wins):

1. `overrides/<event>/companies/<id>/`
2. `src/templates/<event>/`
3. `overrides/shared/companies/<id>/`
4. `overrides/shared/`
5. `src/templates/shared/`

For example, `overrides/shared/order_url.twig` changes the order URL for all companies; company-specific files take precedence.

Paths above are relative to the application root. Copy only files that differ. For example, `overrides/shared/companies/1/footer.html.twig` overrides company 1's shared HTML footer; `overrides/order_place/companies/1/body.html.twig` changes only its order confirmation body.

The root `overrides/` directory is Git-ignored, so local branding survives repository updates without merge conflicts. Create it as needed and back it up separately.

All templates receive `order`; original payload fields remain available. HTML templates use `.html.twig` and automatic escaping; plain text templates use `.twig`. Override `order_url.twig` to change the status/upload link; output only the URL with query values URL-encoded.

CSS cascades in this order: shared default → event default → global shared override → shared company override → event company override. Defaults live under `src/templates/`; company styles live under `overrides/` using the same paths as above. Edit `styles.css` at the appropriate level; both preview and delivery automatically inline it.

## Company Images

Store public branding images in `public/company-assets/` (Git-ignored). Set the global absolute base URL in `.env`:

```dotenv
ASSETS_BASE_URL=https://emails.example.com/company-assets
```

Use `assets_base_url` in any HTML template override:

```twig
{% if assets_base_url %}
  <img src="{{ assets_base_url }}/{{ order.company_id }}/logo.png" alt="{{ order.company.name }}" width="180">
{% endif %}
```

The URL is available in previews and sent emails, with trailing slashes removed; it is empty when unconfigured. Use HTTPS in production. Images are publicly accessible; back them up alongside `overrides/`.
