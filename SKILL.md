---
name: juspay-express-checkout
description: >
  Integrate Juspay Express Checkout (EC API) payment gateway into any web or mobile application.
  Use this skill whenever the user mentions Juspay, Express Checkout, EC API, Indian payment
  gateway integration, or wants to accept payments via UPI, cards, netbanking, or wallets in India.
  Also trigger when the user asks about creating orders, processing payments, handling webhooks,
  or issuing refunds through Juspay. Covers the full 5-step integration: customer creation,
  payment methods discovery, order creation, transaction initiation (cards, UPI, netbanking,
  wallets), payment status handling, webhooks, and refunds. Works with Node.js, Python, Go,
  Java, PHP, Ruby, and cURL examples. Even if the user just says "add payments" or "checkout
  flow" in an India-focused project, consider using this skill.
---

# Juspay Express Checkout (EC API) Integration Skill

This skill helps you integrate Juspay's Express Checkout API into any application. Juspay is one of India's largest payment orchestrators, powering checkout for Amazon, Flipkart, Swiggy, and many others.

## Overview

The Express Checkout API follows a **5-step server-to-server integration**:

```
Step 1: Create Customer  →  Step 2: Discover Payment Methods  →  Step 3: Create Order
    →  Step 4: Initiate Transaction  →  Step 5: Handle Payment Response
```

**All API calls use HTTP Basic Auth** with the API key as username and empty password, Base64-encoded.

---

## Pre-Requisites

Before starting, the user needs these from their Juspay dashboard:

| Credential     | Where to Find                                         | Used For              |
|----------------|-------------------------------------------------------|-----------------------|
| `merchant_id`  | Provided by Juspay team during onboarding             | All API / SDK calls   |
| `client_id`    | Same as merchant_id                                   | All API / SDK calls   |
| `api_key`      | Dashboard → EC Operations → Settings → Security       | Server-to-server auth |

### Authentication

All server APIs use **HTTP Basic Auth**:
- Username = API Key
- Password = empty string
- Header: `Authorization: Basic <base64(api_key + ":")>`

### Environments

| Environment | Base URL                        |
|-------------|--------------------------------|
| Sandbox     | `https://sandbox.juspay.in`    |
| Production  | `https://api.juspay.in`        |

### Common Required Headers

Every API call MUST include these headers:

```
Content-Type: application/x-www-form-urlencoded
x-merchantid: <your_merchant_id>
x-routing-id: <customer_id or session tracking id>
Authorization: Basic <base64_encoded_key>
```

> **IMPORTANT**: The `x-routing-id` must remain consistent for the same customer across all API calls in a payment session. Use `customer_id` when available, or a cart/order ID for guest checkouts.

### Sandbox Restrictions

Production accounts start in restricted mode: max 200 transactions/day, max ₹10 per transaction. Restrictions are removed after Juspay QA signoff.

---

## Step 1: Customer Creation

Customer creation is required for tokenisation/card storage, saving VPAs, linked wallet flows, and subscriptions.

### 1.1 Check if Customer Exists

**GET** `/customers/<customer_id>`

```bash
curl -X GET "https://sandbox.juspay.in/customers/cust_123489" \
  -H "Authorization: Basic <base64_key>" \
  -H "x-merchantid: your_merchant_id" \
  -H "x-routing-id: cust_123489"
```

- If customer exists → returns customer object
- If not found → returns `object_not_found` error → proceed to create

### 1.2 Create Customer

**POST** `/customers`

**Required Parameters:**

| Parameter              | Type   | Required | Description                                                   |
|------------------------|--------|----------|---------------------------------------------------------------|
| `object_reference_id`  | string | Yes      | Unique customer ID in your system (min 8 chars)               |
| `mobile_number`        | string | Yes      | Customer mobile number (10 digits, no country code prefix)    |
| `mobile_country_code`  | string | No       | Country code without `+` (e.g., `91`)                         |
| `email_address`        | string | Conditional | Required by some gateways (Razorpay, PayU, Cashfree, etc.) |
| `first_name`           | string | No       | Alphanumeric + `().-_` only                                   |
| `last_name`            | string | No       | Alphanumeric + `().-_` only                                   |

**Example (Node.js):**

```javascript
const createCustomer = async (apiKey, merchantId, customerData) => {
  const authHeader = "Basic " + Buffer.from(apiKey + ":").toString("base64");

  const params = new URLSearchParams({
    object_reference_id: customerData.customerId,
    mobile_number: customerData.mobile,
    mobile_country_code: customerData.countryCode || "91",
    email_address: customerData.email,
    first_name: customerData.firstName,
    last_name: customerData.lastName,
  });

  const response = await fetch("https://sandbox.juspay.in/customers", {
    method: "POST",
    headers: {
      "Authorization": authHeader,
      "x-merchantid": merchantId,
      "x-routing-id": customerData.customerId,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: params.toString(),
  });

  return response.json();
};
```

**Success Response (200):**

```json
{
  "id": "cus_abc123",
  "object": "customer",
  "object_reference_id": "cust_123489",
  "mobile_number": "9988998899",
  "mobile_country_code": "91",
  "email_address": "customer@gmail.com",
  "first_name": "John",
  "last_name": "Doe",
  "date_created": "2024-03-17T14:29:17Z",
  "last_updated": "2024-03-17T14:29:17Z"
}
```

### Gateway-Specific Requirements

Some gateways mandate email/phone. Key ones:

| Gateway      | Required Fields             |
|--------------|-----------------------------|
| Razorpay     | Mobile number, Email        |
| PayU         | Mobile number, Email        |
| Cashfree     | Mobile number, Email        |
| Paytm        | Mobile number, Email        |
| BillDesk     | Mobile number               |
| PayPal       | Email                       |

---

## Step 2: Discover Payment Methods

### 2.1 Payment Methods API

Fetch all payment methods enabled for your merchant account. Use this to render your checkout UI.

### 2.2 Eligibility API

Check which payment methods are eligible for a specific transaction amount and customer.

### 2.3 EMI Plans API

Fetch available EMI plans for card-based EMI transactions.

> **Note**: These APIs help you build a custom checkout UI. Refer to the Juspay docs for full parameter details: https://juspay.io/in/docs/ec-api/docs/base-integration/payment-methods-api

---

## Step 3: Create Order

**POST** `/orders`

This is the central API that creates a payment order in Juspay and returns a `client_auth_token` for SDK flows.

### Required Parameters

| Parameter                       | Type   | Required    | Description                                       |
|---------------------------------|--------|-------------|---------------------------------------------------|
| `order_id`                      | string | Yes         | Unique order ID, alphanumeric, max 21 chars       |
| `amount`                        | double | Yes         | Amount with up to 2 decimal places (e.g., `100.50`) |
| `customer_id`                   | string | Yes         | Customer ID (empty string for guest)              |
| `customer_email`                | string | Conditional | Required by some gateways                         |
| `customer_phone`                | string | Conditional | Required by some gateways                         |
| `currency`                      | string | No          | Default: `INR`. Also supports `USD`, `EUR`, `GBP` |
| `return_url`                    | string | No          | Redirect URL after payment (no query params or IPs) |
| `description`                   | string | No          | Short order description                           |
| `product_id`                    | string | No          | Product identifier                                |
| `options.get_client_auth_token` | string | No          | Set `true` for SDK integration                    |

### Optional: Address Fields

Billing and shipping address fields are available with prefixes `billing_address_*` and `shipping_address_*` (first_name, last_name, line1, line2, line3, city, state, country, postal_code, phone, country_code_iso).

### Optional: UDF Fields

- `udf1` to `udf5`: No special characters allowed
- `udf6` to `udf10`: Special characters allowed
- Max 255 characters each
- Returned in order status and webhooks

### Optional: Gateway Metadata

Pass gateway-specific params via `metadata.<GATEWAY>:<param>`. Examples:
- `metadata.RAZORPAY:offer_id` — Apply Razorpay offer
- `metadata.PAYU:offer_key` — Apply PayU offer
- `metadata.webhook_url` — Dynamic webhook URL for this order

**Example (Node.js):**

```javascript
const createOrder = async (apiKey, merchantId, orderData) => {
  const authHeader = "Basic " + Buffer.from(apiKey + ":").toString("base64");

  const params = new URLSearchParams({
    order_id: orderData.orderId,
    amount: orderData.amount.toString(),
    customer_id: orderData.customerId,
    customer_email: orderData.email,
    customer_phone: orderData.phone,
    currency: orderData.currency || "INR",
    return_url: orderData.returnUrl,
    "options.get_client_auth_token": "true",
  });

  const response = await fetch("https://sandbox.juspay.in/orders", {
    method: "POST",
    headers: {
      "Authorization": authHeader,
      "x-merchantid": merchantId,
      "x-routing-id": orderData.customerId,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: params.toString(),
  });

  return response.json();
};
```

**Success Response (200):**

```json
{
  "status": "NEW",
  "status_id": 1,
  "id": "ord_abc123",
  "order_id": "order_12345",
  "payment_links": {
    "web": "https://api.juspay.in/pay/...",
    "mobile": "https://api.juspay.in/pay/...",
    "iframe": "https://api.juspay.in/pay/..."
  },
  "juspay": {
    "client_auth_token": "tkn_abc123...",
    "client_auth_token_expiry": "2024-03-17T14:45:26Z"
  }
}
```

> **Payment Links**: The response includes `payment_links.web`, `.mobile`, and `.iframe` URLs that can be sent directly to customers via email/SMS. Links expire when the order expires.

### Recommended Timeout: 2000ms (TP99.9: ~1511ms)

---

## Step 4: Initiate Transaction

After creating an order, initiate the actual payment based on the chosen method.

### 4.1 Card Payment (Credit/Debit)

**POST** `/txns`

Two flows exist:

**New Card Flow:**
1. Call Card Info API to validate card BIN
2. Call Transaction API with card details + CVV

**Saved Card Flow:**
1. Call List Cards API to get stored card tokens
2. Call Transaction API with card token + CVV

> **PCI DSS Compliance**: Merchants who are NOT PCI DSS compliant must use Juspay's PayV3.js for card handling instead of the raw API.

### 4.2 UPI Collect Payment

Initiate a UPI collect request to the customer's VPA (e.g., `user@upi`).

### 4.3 UPI Intent Payment

Generate a UPI intent link/deep link for apps like Google Pay, PhonePe, etc.

### 4.4 Netbanking Payment

Redirect-based flow where customer selects their bank and completes payment on the bank's page.

### 4.5 Wallet Payment

Two sub-flows:
- **Wallet Redirection**: Redirect to wallet provider's page
- **Wallet Direct Debit**: Debit a linked wallet directly

### 4.6 Consumer Finance

For BNPL (Buy Now Pay Later) options like LazyPay, Simpl, etc.

> **Reference**: For detailed request/response for each payment method, see: https://juspay.io/in/docs/ec-api/docs/base-integration/credit--debit-card-transaction

---

## Step 5: Handle Payment Response

### 5.1 Order Status API

**GET** `/orders/<order_id>`

Poll this API to get the current status of an order. **Always validate both `status` and `amount` before fulfilling.**

```javascript
const getOrderStatus = async (apiKey, merchantId, orderId, customerId) => {
  const authHeader = "Basic " + Buffer.from(apiKey + ":").toString("base64");

  const response = await fetch(
    `https://sandbox.juspay.in/orders/${orderId}`,
    {
      method: "GET",
      headers: {
        "Authorization": authHeader,
        "x-merchantid": merchantId,
        "x-routing-id": customerId,
        "Content-Type": "application/x-www-form-urlencoded",
      },
    }
  );

  return response.json();
};
```

**Key Response Fields:**

| Field                | Description                                          |
|----------------------|------------------------------------------------------|
| `status`             | Order status: NEW, PENDING_VBV, CHARGED, FAILED, etc.|
| `status_id`          | Numeric status ID                                    |
| `amount`             | Order amount                                         |
| `txn_id`             | Transaction ID for the payment attempt               |
| `payment_method_type`| CARD, NB, WALLET, UPI, CONSUMER_FINANCE              |
| `payment_method`     | Specific method (e.g., VISA, NB_HDFC, GOOGLEPAY)     |
| `refunded`           | Boolean — true if fully refunded                     |
| `amount_refunded`    | Total amount refunded so far                         |
| `txn_detail`         | Detailed transaction info including gateway response  |
| `card`               | Card details (masked) if card payment                |

### Order Status Values

| Status          | Meaning                              | Action                    |
|-----------------|--------------------------------------|---------------------------|
| `NEW`           | Order created, no payment attempted  | Wait                      |
| `PENDING_VBV`   | Awaiting 3DS / OTP authentication    | Wait                      |
| `CHARGED`       | Payment successful                   | **Fulfill the order**     |
| `FAILED`        | Payment failed                       | Show error, allow retry   |
| `AUTHENTICATION_FAILED` | 3DS/OTP auth failed          | Show error, allow retry   |
| `AUTHORIZATION_FAILED`  | Bank declined                | Show error, allow retry   |
| `AUTO_REFUNDED` | Auto-refunded by system              | Notify customer           |

### Recommended Timeout: 1000ms (TP99.9: ~594ms)

### 5.2 Webhooks (Mandatory)

Juspay sends POST notifications to your configured webhook URL for payment events.

**Setup (Juspay Dashboard → Settings → Webhook Tab):**

1. Configure a valid HTTPS webhook URL
2. Set username & password for Basic Auth verification
3. Enable desired webhook events (ORDER_SUCCEEDED, TRANSACTION_CHARGED, etc.)

**Webhook Authentication:**
- Juspay sends `Authorization: Basic <base64(username:password)>` in headers
- Verify this matches your configured credentials
- Optionally add custom headers for extra security

**Handling Rules:**
- Return HTTP `200` to acknowledge — Juspay retries on non-200
- Handle idempotency — webhooks may be delivered more than once
- Always verify via Order Status API as the source of truth

**Juspay Webhook IPs (for whitelisting):**

Production: `13.126.232.13`, `35.154.93.248`, `65.2.117.44`, `3.110.250.172`
Sandbox: `52.221.151.249`, `13.228.4.195`, `13.234.141.165`, `3.111.27.22`, `3.109.41.51`, `13.235.85.36`, `3.6.2.61`

**Example Webhook Handler (Express.js):**

```javascript
const express = require("express");
const app = express();
app.use(express.json());

app.post("/juspay/webhook", (req, res) => {
  // 1. Verify Basic Auth
  const authHeader = req.headers.authorization;
  const expected = "Basic " + Buffer.from("myuser:mypass").toString("base64");
  if (authHeader !== expected) {
    return res.status(401).send("Unauthorized");
  }

  // 2. Process the event
  const payload = req.body;
  const orderId = payload.content?.order?.order_id;
  const status = payload.content?.order?.status;
  const eventName = payload.event_name;

  console.log(`Webhook: ${eventName} for order ${orderId} — status: ${status}`);

  switch (eventName) {
    case "ORDER_SUCCEEDED":
    case "TXN_CHARGED":
      // Verify via Order Status API, then fulfill
      break;
    case "ORDER_FAILED":
    case "TXN_FAILED":
      // Update order as failed
      break;
    case "ORDER_REFUNDED":
      // Process refund
      break;
  }

  // 3. Always return 200
  res.status(200).send("OK");
});
```

**Dynamic Webhook URL**: Pass `metadata.webhook_url` in the Create Order request to override the dashboard URL per-order.

**Encrypted Webhooks (JWT)**: Enable JWT webhooks in dashboard for encrypted payloads. Decrypt using JWE/JWT. See: https://juspay.io/in/docs/api-reference/docs/express-checkout/jwejwt-encryption-guide

---

## Refunds

Refunds can only be initiated for orders with status `CHARGED`.

### Refund via API

**POST** `/orders/<order_id>/refunds`

```javascript
const initiateRefund = async (apiKey, merchantId, orderId, amount, uniqueRequestId) => {
  const authHeader = "Basic " + Buffer.from(apiKey + ":").toString("base64");

  const params = new URLSearchParams({
    unique_request_id: uniqueRequestId,
    amount: amount.toString(),
  });

  const response = await fetch(
    `https://sandbox.juspay.in/orders/${orderId}/refunds`,
    {
      method: "POST",
      headers: {
        "Authorization": authHeader,
        "x-merchantid": merchantId,
        "Content-Type": "application/x-www-form-urlencoded",
      },
      body: params.toString(),
    }
  );

  return response.json();
};
```

### Refund Status Values

| Status         | Description                                        |
|----------------|----------------------------------------------------|
| `PENDING`      | Refund initiated, sent to gateway                  |
| `SUCCESS`      | Refund completed                                   |
| `FAILURE`      | Refund failed                                      |
| `MANUAL_REVIEW`| Pending > 10 days, needs manual intervention       |

### Track Refunds

- Poll Order Status API → check `refunds` array in response
- Consume webhooks: `ORDER_REFUNDED`, `ORDER_REFUND_FAILED`, `REFUND_MANUAL_REVIEW_NEEDED`

---

## HMAC Signature Verification

When Juspay redirects back to your `return_url`, verify the response authenticity using HMAC signature.

See: https://juspay.io/in/docs/ec-api/docs/resources/hmac-signature-verification-for-return-url

---

## Complete Integration Example (Node.js / Express)

Below is a full-stack example showing all 5 steps wired together:

```javascript
const express = require("express");
const crypto = require("crypto");
const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// --- Config ---
const JUSPAY_API_KEY = process.env.JUSPAY_API_KEY;
const JUSPAY_MERCHANT_ID = process.env.JUSPAY_MERCHANT_ID;
const JUSPAY_BASE_URL = process.env.JUSPAY_ENV === "production"
  ? "https://api.juspay.in"
  : "https://sandbox.juspay.in";
const WEBHOOK_USERNAME = process.env.JUSPAY_WEBHOOK_USER;
const WEBHOOK_PASSWORD = process.env.JUSPAY_WEBHOOK_PASS;

const authHeader = () =>
  "Basic " + Buffer.from(JUSPAY_API_KEY + ":").toString("base64");

const juspayFetch = async (path, method, body, routingId) => {
  const options = {
    method,
    headers: {
      "Authorization": authHeader(),
      "x-merchantid": JUSPAY_MERCHANT_ID,
      "Content-Type": "application/x-www-form-urlencoded",
    },
  };
  if (routingId) options.headers["x-routing-id"] = routingId;
  if (body) options.body = new URLSearchParams(body).toString();
  const res = await fetch(`${JUSPAY_BASE_URL}${path}`, options);
  return res.json();
};

// Step 1: Create or fetch customer
app.post("/api/customers", async (req, res) => {
  const { customerId, email, phone, firstName, lastName } = req.body;

  // Try to get existing customer
  try {
    const existing = await juspayFetch(`/customers/${customerId}`, "GET", null, customerId);
    if (existing.object === "customer") return res.json(existing);
  } catch (e) { /* not found, create */ }

  const customer = await juspayFetch("/customers", "POST", {
    object_reference_id: customerId,
    mobile_number: phone,
    mobile_country_code: "91",
    email_address: email,
    first_name: firstName,
    last_name: lastName,
  }, customerId);

  res.json(customer);
});

// Step 3: Create order
app.post("/api/orders", async (req, res) => {
  const { orderId, amount, customerId, email, phone, returnUrl } = req.body;

  const order = await juspayFetch("/orders", "POST", {
    order_id: orderId,
    amount: amount.toString(),
    customer_id: customerId,
    customer_email: email,
    customer_phone: phone,
    return_url: returnUrl,
    "options.get_client_auth_token": "true",
  }, customerId);

  res.json(order);
});

// Step 5a: Check order status
app.get("/api/orders/:orderId/status", async (req, res) => {
  const { orderId } = req.params;
  const { customerId } = req.query;
  const status = await juspayFetch(`/orders/${orderId}`, "GET", null, customerId);
  res.json(status);
});

// Step 5b: Webhook handler
app.post("/api/juspay/webhook", (req, res) => {
  const auth = req.headers.authorization;
  const expected = "Basic " + Buffer.from(`${WEBHOOK_USERNAME}:${WEBHOOK_PASSWORD}`).toString("base64");

  if (auth !== expected) return res.status(401).send("Unauthorized");

  const { event_name, content } = req.body;
  const order = content?.order;

  console.log(`[Webhook] ${event_name}: order=${order?.order_id} status=${order?.status}`);

  // IMPORTANT: Always verify via Order Status API before fulfilling
  // processWebhookEvent(event_name, order);

  res.status(200).send("OK");
});

// Refund
app.post("/api/orders/:orderId/refund", async (req, res) => {
  const { orderId } = req.params;
  const { amount, uniqueRequestId } = req.body;

  const refund = await juspayFetch(`/orders/${orderId}/refunds`, "POST", {
    unique_request_id: uniqueRequestId,
    amount: amount.toString(),
  });

  res.json(refund);
});

app.listen(3000, () => console.log("Server running on :3000"));
```

### Environment Variables

```env
JUSPAY_API_KEY=your_api_key_here
JUSPAY_MERCHANT_ID=your_merchant_id
JUSPAY_ENV=sandbox
JUSPAY_WEBHOOK_USER=webhook_username
JUSPAY_WEBHOOK_PASS=webhook_password
```

---

## Python Example (requests)

```python
import requests
import base64

class JuspayClient:
    def __init__(self, api_key, merchant_id, sandbox=True):
        self.api_key = api_key
        self.merchant_id = merchant_id
        self.base_url = "https://sandbox.juspay.in" if sandbox else "https://api.juspay.in"
        self.auth = base64.b64encode(f"{api_key}:".encode()).decode()

    def _headers(self, routing_id=None):
        h = {
            "Authorization": f"Basic {self.auth}",
            "x-merchantid": self.merchant_id,
            "Content-Type": "application/x-www-form-urlencoded",
        }
        if routing_id:
            h["x-routing-id"] = routing_id
        return h

    def create_customer(self, customer_id, mobile, email, first_name="", last_name=""):
        return requests.post(
            f"{self.base_url}/customers",
            headers=self._headers(customer_id),
            data={
                "object_reference_id": customer_id,
                "mobile_number": mobile,
                "mobile_country_code": "91",
                "email_address": email,
                "first_name": first_name,
                "last_name": last_name,
            },
        ).json()

    def create_order(self, order_id, amount, customer_id, email, phone, return_url):
        return requests.post(
            f"{self.base_url}/orders",
            headers=self._headers(customer_id),
            data={
                "order_id": order_id,
                "amount": str(amount),
                "customer_id": customer_id,
                "customer_email": email,
                "customer_phone": phone,
                "return_url": return_url,
                "options.get_client_auth_token": "true",
            },
        ).json()

    def get_order_status(self, order_id, customer_id):
        return requests.get(
            f"{self.base_url}/orders/{order_id}",
            headers=self._headers(customer_id),
        ).json()

    def refund_order(self, order_id, amount, unique_request_id):
        return requests.post(
            f"{self.base_url}/orders/{order_id}/refunds",
            headers=self._headers(),
            data={
                "unique_request_id": unique_request_id,
                "amount": str(amount),
            },
        ).json()
```

---

## Error Handling Best Practices

1. **Always validate** `status` AND `amount` before order fulfillment
2. **Idempotency**: Use unique `order_id` values; Juspay rejects duplicates
3. **Timeouts**: Set appropriate timeouts (Create Order: 2s, Order Status: 1s)
4. **Webhook + Polling**: Use BOTH webhooks and Order Status API polling — never rely on just one
5. **Return URL reliability**: Browser redirects can fail on poor connections; webhooks catch these cases
6. **x-routing-id consistency**: Always pass the same x-routing-id for the same customer across all calls

## Common Error Codes

| HTTP Code | Error               | Meaning                        |
|-----------|---------------------|--------------------------------|
| 400       | Bad Request         | Missing/invalid parameters     |
| 401       | access_denied       | Invalid API key or auth header |
| 500       | Internal Error      | Juspay server error — retry    |

---

## Quick Reference: API Endpoints

| Action          | Method | Sandbox Endpoint                                    |
|-----------------|--------|-----------------------------------------------------|
| Create Customer | POST   | `https://sandbox.juspay.in/customers`               |
| Get Customer    | GET    | `https://sandbox.juspay.in/customers/<customer_id>` |
| Create Order    | POST   | `https://sandbox.juspay.in/orders`                  |
| Order Status    | GET    | `https://sandbox.juspay.in/orders/<order_id>`       |
| Initiate Txn    | POST   | `https://sandbox.juspay.in/txns`                    |
| Refund          | POST   | `https://sandbox.juspay.in/orders/<order_id>/refunds`|

> Replace `sandbox.juspay.in` with `api.juspay.in` for production.

---

## Official Documentation

- **EC API Docs**: https://juspay.io/in/docs/ec-api
- **API Reference**: https://docs.juspay.in/api-reference
- **LLMs.txt**: https://juspay.io/in/docs/llms.txt
- **Juspay Dashboard**: https://portal.juspay.in
- **Contact Support**: https://juspay.in/contact
