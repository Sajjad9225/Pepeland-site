## Architecture and Structure

### Files
- `index.html` — Single static document that renders all sections:
  - Top navigation (Sign Up, Login)
  - Join Pepeland form
  - Package selection
  - Payment confirmation
  - Bottom navigation (Dashboard, Packages, Logout)
  - Dashboard summary
- `docs/` — Documentation set

### Styling
- Inline CSS in `index.html` for simplicity

### Extension Tips
- Add a script tag at the end of `body` or link an external `app.js` to handle events and API calls
- Use the selectors in `components.md` to bind logic
- Consider splitting sections into components if you adopt a framework (React/Vue/Svelte)
- Extract CSS into a dedicated stylesheet for maintainability

### Progressive Enhancement Plan
1. Add client-side validation for form inputs
2. Wire package selection and store the choice (in memory or localStorage)
3. Build API endpoints (see `apis.md`) and integrate via `fetch`
4. Render dashboard with real data from backend