---
tags:
  - quizz
  - ksi
---



**Context:** Your store has `POST /orders/:orderId/invoice`. It creates an `Invoice` row with status `PENDING`, returns 200 with no data, and a background worker renders the PDF and sets the status to `READY` or `FAILED`. An order can have only one invoice: if one is `PENDING` or `READY`, the endpoint returns 409.

**Question:** Rendering sometimes fails, and users should be able to try again. How would you build this? If you'd add an endpoint, what would you call it?

> [!answer]- Answer
> You don't need a new endpoint. Let `POST /orders/:orderId/invoice` decide based on the invoice's current state:
>
> ```ts
> const invoice = await findInvoice(orderId);
> if (invoice && invoice.status !== 'FAILED') throw new ConflictException();
> const id = invoice ? await resetToPending(invoice.id) : await createPending(orderId);
> void renderInvoice(id);
> ```
>
> Write `resetToPending` as `update({ where: { id, status: 'FAILED' } })`, so if two retries arrive together, only one goes through.
>
> **Why:** With a separate `/retry` route, the client has to work out whether the last attempt failed before choosing which endpoint to call. Both routes would also repeat the same checks: ownership, the one-per-order limit and starting the render. With one endpoint, "Generate" and "Try again" are the same call.
>
>
> **Rule:** When a resource is generated in the background and limited to one per scope, make the create endpoint safe to call again: it creates, retries or refuses depending on the current state.
> 

