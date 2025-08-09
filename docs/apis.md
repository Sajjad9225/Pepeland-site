## Public APIs

Currently, this repository contains no programmatic API endpoints or JavaScript SDK. The UI is a static HTML prototype.

### Integration Guidance (Future)
If you add a backend, consider these endpoints and payloads:

- `POST /api/users`
  - Create a user from the Join form
  - Request: `{ firstName, lastName, email, message? }`
  - Response: `{ id, firstName, lastName, email, createdAt }`

- `POST /api/packages/select`
  - Save selected package
  - Request: `{ userId, packageName }`
  - Response: `{ selectionId, userId, packageName, createdAt }`

- `POST /api/payments/confirm`
  - Confirm a payment by TX hash
  - Request: `{ userId, amountUsd, txHash }`
  - Response: `{ confirmationId, status: "pending" | "confirmed", createdAt }`

- `GET /api/dashboard/:userId`
  - Retrieve dashboard stats
  - Response: `{ email, packageName, investedUsd, dailyProfitUsd, daysPassed, totalEarnedUsd }`

### Frontend Usage Example
```js
async function postJson(url, data) {
  const res = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });
  if (!res.ok) throw new Error(`Request failed ${res.status}`);
  return res.json();
}

// Example: submit Join form
postJson('/api/users', { firstName, lastName, email, message });
```