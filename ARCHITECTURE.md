## MuleSoft E‑commerce Reference Architecture

This repo sketches a realistic MuleSoft architecture for an e‑commerce app with:
- **Front-end**: Next.js storefront
- **Backends**: MySQL (catalog, orders), SAP (ERP), Stripe (payments)
- **Integration**: MuleSoft 3‑layered API‑led connectivity (Experience, Process, System)

---

## High-level layout

- **`frontend/`** – Next.js storefront (outside scope here, just integration touchpoints)
- **`mule/`**
  - **`experience/`** – APIs consumed directly by the Next.js app
    - `ecommerce-experience-api.raml`
    - `ecommerce-experience-api.xml`
  - **`process/`** – Orchestrates multi‑system flows
    - `order-orchestration-api.raml`
    - `order-orchestration-api.xml`
  - **`system/`** – System APIs that front each backend
    - `mysql-catalog-system-api.raml` / `.xml`
    - `mysql-orders-system-api.raml` / `.xml`
    - `sap-erp-system-api.raml` / `.xml`
    - `stripe-payments-system-api.raml` / `.xml`
- **`examples/`**
  - Sample payloads and mock responses
- **`config/`**
  - `mule-app.properties` – environment‑agnostic props (keys only)
  - `mule-app-dev.properties`, `mule-app-qa.properties`, etc. – env‑specific values

---

## Logical flows

- **Product listing**
  - Next.js → `ecommerce-experience-api` → `mysql-catalog-system-api` → MySQL
- **Place order**
  - Next.js → `ecommerce-experience-api` → `order-orchestration-api`
  - `order-orchestration-api`:
    - calls `mysql-catalog-system-api` (validate items / prices)
    - calls `stripe-payments-system-api` (authorize / capture payment)
    - calls `mysql-orders-system-api` (persist order)
    - calls `sap-erp-system-api` (update ERP / stock, async if desired)

---

## Front-end integration touchpoints

The Next.js app typically uses:

- **REST/JSON** over HTTPS to:
  - `GET /products` – product listing
  - `GET /products/{id}` – product details
  - `POST /checkout` – create order + charge via Stripe
  - `GET /orders/{id}` – order status
- **Auth**:
  - Front-end sends an **OAuth 2.0 access token** (e.g., via Anypoint API Manager/IdP).
  - Mule APIs enforce scopes/roles at the **experience** layer.

---

## MuleSoft layers in this example

- **Experience layer (`mule/experience`)**
  - Shapes APIs for **front-end needs** (search, browse, checkout).
  - Performs coarse‑grained validation, response shaping, and caching if needed.

- **Process layer (`mule/process`)**
  - Contains **business processes and orchestration** like `checkoutOrder`.
  - Handles compensation logic (e.g., cancel payment if ERP update fails).

- **System layer (`mule/system`)**
  - Encapsulates each backend with a **stable, reusable contract**.
  - Deals with system‑specific details: JDBC queries, SAP IDocs/BAPIs, Stripe SDK / REST.

---

## Config and environments

- **`config/mule-app.properties`**
  - Logical properties only (no secrets):
    - `mysql.catalog.datasource`
    - `mysql.orders.datasource`
    - `sap.erp.host`
    - `stripe.base.url`
    - `stripe.payments.timeout.ms`
- **Env-specific files**
  - `mule-app-dev.properties` – dev URLs, test keys
  - `mule-app-qa.properties` – QA endpoints
  - `mule-app-prod.properties` – prod URLs, stricter timeouts

Secrets (DB passwords, Stripe secret keys) should be stored in:
- **Anypoint Secrets Manager**, **CloudHub secure properties**, or **on-premise secure vaults**.

---

## Example contracts included

This reference includes **minimal but realistic contracts** so you can explore the architecture:

- `mule/experience/ecommerce-experience-api.raml`
  - High-level operations for the storefront.
- `mule/process/order-orchestration-api.raml`
  - Checkout orchestration entrypoints.
- `mule/system/*-system-api.raml`
  - System-facing CRUD-like APIs.

Each RAML has:
- Basic resource structure
- Example requests/responses
- Traits for pagination and error handling (simplified)

---

## How to extend this

- Add more resources (cart, customer profile, promotions) in the **experience** API.
- Add specialized processes (returns, cancellations) in the **process** layer.
- Change only **system** APIs when the underlying systems evolve, while keeping the upper layers (and Next.js) stable.

