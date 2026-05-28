# PhysioBridge API (Draft)

## Appointment Opportunity Query

GET /availability

Example response:

```json
{
  "praxis_id": "praxis_001",
  "date": "2026-01-12",
  "slot_type": "initial_consultation",
  "availability": "open"
}
````

---

## Appointment Request

POST /request

Example payload:

```json
{
  "phone": "+49...",
  "preferred_area": "Berlin Mitte",
  "time_preference": "afternoon"
}
```

---

## Confirmation Status

GET /request/{id}

Example response:

```json
{
  "request_id": "req_001",
  "status": "pending_praxis_confirmation"
}
```

---

## Design Principles

* Vendor-neutral
* Minimal data collection
* Non-invasive interoperability
* Praxis-controlled confirmation workflow
* Public API specification