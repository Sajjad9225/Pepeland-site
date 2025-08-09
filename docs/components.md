## Components and Public Surface

This UI is a static HTML prototype. Public surface is defined by element structure, IDs, and class names you can hook into with JavaScript.

### Top Navigation (Auth)
- **Purpose**: Entry points for auth (non-functional in prototype)
- **Selectors**:
  - `nav button:nth-of-type(1)` — Sign Up
  - `nav button:nth-of-type(2)` — Login
- **Example (wire click handlers)**:
```js
const [signupBtn, loginBtn] = document.querySelectorAll('nav button');
signupBtn.addEventListener('click', () => {/* open signup modal */});
loginBtn.addEventListener('click', () => {/* open login modal */});
```

### Join Pepeland Form
- **Purpose**: Capture basic user info
- **Structure**: First Name, Last Name, Email, optional Message
- **Selectors**:
  - `#firstName` — text input (required)
  - `#lastName` — text input (required)
  - `#email` — email input (required)
  - `#message` — text input (optional)
  - `section form button[type="submit"]` — Continue
- **Example (capture submission)**:
```js
const form = document.querySelector('section form');
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const payload = {
    firstName: document.getElementById('firstName').value.trim(),
    lastName: document.getElementById('lastName').value.trim(),
    email: document.getElementById('email').value.trim(),
    message: document.getElementById('message').value.trim() || null,
  };
  // TODO: send payload to backend
  console.log('Join payload', payload);
});
```

### Package Selection
- **Purpose**: Select an investment package
- **Structure**: Four static `div.package` entries and a continue button
- **Selectors**:
  - `.package` — individual package options
  - `section button` (in this section) — Continue to Payment
- **Example (select a package)**:
```js
const packageEls = Array.from(document.querySelectorAll('.package'));
let selectedPackage = null;
packageEls.forEach((el) => {
  el.addEventListener('click', () => {
    packageEls.forEach(p => p.classList.remove('selected'));
    el.classList.add('selected');
    selectedPackage = el.textContent;
  });
});
```

### Payment Confirmation
- **Purpose**: Display wallet address and capture TX details
- **Selectors**:
  - Wallet address container: `section strong` (this section)
  - Amount input: `section input[type="text"]` (first input in section)
  - TX hash input: `section input[type="text"]` (second input in section)
  - Confirm button: `section button` (this section)
- **Example (validate and submit)**:
```js
const paymentSection = document.querySelectorAll('section')[2];
const [amountInput, txInput] = paymentSection.querySelectorAll('input');
const confirmBtn = paymentSection.querySelector('button');
confirmBtn.addEventListener('click', () => {
  const amount = parseFloat(amountInput.value);
  const tx = (txInput.value || '').trim();
  if (!Number.isFinite(amount) || amount <= 0) return alert('Enter a valid USD amount');
  if (tx.length < 8) return alert('Enter a valid transaction hash');
  console.log('Payment submitted', { amount, tx });
});
```

### Bottom Navigation (App)
- **Purpose**: App navigation (Dashboard, Packages, Logout)
- **Selectors**:
  - `nav:nth-of-type(2) button:nth-of-type(1)` — Dashboard
  - `nav:nth-of-type(2) button:nth-of-type(2)` — Packages
  - `nav:nth-of-type(2) button:nth-of-type(3)` — Logout

### Dashboard Summary
- **Purpose**: Display user and investment stats
- **Selectors**:
  - Email label: `section:nth-of-type(4) p:nth-of-type(1) strong`
  - Package label: `section:nth-of-type(4) p:nth-of-type(2) strong`
  - Invested label: `section:nth-of-type(4) p:nth-of-type(3) strong`
  - Daily Profit label: `section:nth-of-type(4) p:nth-of-type(4) strong`
  - Days Passed label: `section:nth-of-type(4) p:nth-of-type(5) strong`
  - Total Earned label: `section:nth-of-type(4) p:nth-of-type(6) strong`
- **Example (render data)**:
```js
function renderDashboard({ email, packageName, investedUsd, dailyProfitUsd, daysPassed, totalEarnedUsd }) {
  const section = document.querySelectorAll('section')[3];
  const p = section.querySelectorAll('p');
  p[0].innerHTML = `<strong>Email:</strong> ${email}`;
  p[1].innerHTML = `<strong>Package:</strong> ${packageName}`;
  p[2].innerHTML = `<strong>Invested:</strong> $${investedUsd.toFixed(2)}`;
  p[3].innerHTML = `<strong>Daily Profit:</strong> $${dailyProfitUsd.toFixed(2)}`;
  p[4].innerHTML = `<strong>Days Passed:</strong> ${daysPassed}`;
  p[5].innerHTML = `<strong>Total Earned:</strong> $${totalEarnedUsd.toFixed(2)}`;
}
```