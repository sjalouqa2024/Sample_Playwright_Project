# Playwright Automation Course Assignments

A TypeScript Playwright learning repository containing UI automation exercises, Page Object Model implementations, data-driven scenarios, and API-assisted browser testing.

## What's included

### 1. Page Object Model exercises
Page classes organize interactions for login, registration, dashboards, shopping carts, checkout, payment, and order-related pages.

### 2. Locator and shopping workflows
Tests cover form submission, product selection, cart validation, checkout, and delivery/order flows using Playwright locators and assertions.

### 3. Data-driven end-to-end scenario
The data-driven suite reads scenario values from `test data/dataDrivenTestData.json` and exercises a broader e-commerce journey:

- Register a user with a unique email for the run.
- Exercise negative login cases through the authentication API.
- Authenticate a registered user through the API and inject the returned token into browser local storage.
- Validate dashboard products and reject a non-existent product.
- Add selected products to the cart and verify cart contents.
- Complete checkout, apply a coupon, select a country, and place the order.
- Verify the confirmation and check the resulting order records.

### 4. API testing utilities
- `api/AuthApi.ts` wraps authentication API requests and exposes both raw responses and successful-login token retrieval.
- `utils/TokenHelper.ts` injects the token into browser local storage to support API-assisted UI setup.

## Technology

- TypeScript
- Playwright Test
- Browser UI and APIRequestContext
- Page Object Model
- JSON-driven test data
- Chromium, Firefox, and WebKit projects
- HTML reporting, screenshots, and trace-on-retry configuration

## Run locally

```bash
npm install
npx playwright install
npx playwright test
```

The tests use a public practice e-commerce application. They depend on that external service and its test data/API behavior being available.

## Notes

- Test data is maintained in `test data/dataDrivenTestData.json`.
- The data-driven suite is configured to run serially because later steps depend on the account created earlier in the scenario.
- Use only synthetic test data and practice-site credentials. Do not add real credentials, access tokens, or customer information to the repository.
- This repository is a learning portfolio of automation exercises, not a production-ready framework.
