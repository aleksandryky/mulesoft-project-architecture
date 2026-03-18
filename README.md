## MuleSoft E‑commerce Architecture Demo

This repository contains a **reference MuleSoft project structure** for an e‑commerce application:

- **Front-end** (conceptual): Next.js storefront
- **Backends**: MySQL (catalog, orders), SAP ERP, Stripe payments
- **Integration**: MuleSoft API‑led connectivity (Experience, Process, System APIs)

It is meant for **learning and architecture discussions**, not production use.

---

## Structure

- `ARCHITECTURE.md` – High-level overview of the architecture and flows.
- `mule/experience/`
  - `ecommerce-experience-api.raml` – RAML contract exposed to the Next.js app.
  - `ecommerce-experience-api.xml` – Mule flows implementing the Experience API.
- `mule/process/`
  - `order-orchestration-api.raml` – Process API contract for checkout.
  - `order-orchestration-api.xml` – Orchestration flow calling system APIs.
- `mule/system/`
  - `mysql-catalog-system-api.raml` / `.xml` – Product catalog System API.
  - `mysql-orders-system-api.raml` – Orders persistence System API (RAML only for now).
  - `sap-erp-system-api.raml` – SAP ERP inventory System API (RAML only for now).
  - `stripe-payments-system-api.raml` / `.xml` – Stripe payments System API.
- `config/`
  - `mule-app.properties` – Sample properties (non‑secret, demo values).
- `examples/`
  - `sample-checkout-request.json` – Example request body for `/checkout`.

---

## End-to-end flow (summary)

1. **Next.js storefront** calls the **Ecommerce Experience API**:
   - `GET /products` – list products
   - `POST /checkout` – create order + charge payment
2. Experience API delegates to **Order Orchestration Process API**.
3. Process API calls **System APIs**:
   - **MySQL Catalog** – validate products/prices/stock.
   - **Stripe** – create and capture the payment.
   - **MySQL Orders** – persist the order.
   - **SAP ERP** – adjust inventory.

For a deeper explanation, see `ARCHITECTURE.md`.

---

## Notes

- All credentials and real endpoints should be injected via **secure property providers**
  (Anypoint Secrets Manager, CloudHub secure properties, or your vault of choice).
- The flows and payloads are simplified to focus on **MuleSoft layering and integration
  patterns**, not detailed business rules.

