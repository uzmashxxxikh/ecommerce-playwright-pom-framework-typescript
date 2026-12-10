# Ecommerce Playwright POM Framework - TypeScript

Automated end-to-end tests for the CloudBerry Store built with Playwright Test and the Page Object Model pattern.

## Project Structure

```text
pages/          Page object classes
tests/          Playwright test specifications
utils/          Test data files
playwright.config.ts  Playwright configuration
package.json    Project scripts and dependencies
tsconfig.json   TypeScript compiler configuration
```

## Prerequisites

- Node.js 18 or later
- npm
- Supported browsers for the configured Playwright projects

## Installation

```powershell
npm install
npx playwright install
```

## Running Tests

Run all tests:

```powershell
npm test
```

Run sanity tests:

```powershell
npm run sanity
```

Run regression tests:

```powershell
npm run regression
```

Run data-driven tests:

```powershell
npm run datadriven
```

Run a specific test:

```powershell
npx playwright test tests/TC02_Login.spec.ts
```

## Browser Projects

The project runs tests in four browser projects:

- Chrome
- Firefox
- Edge
- Safari

You can run one project explicitly:

```powershell
npx playwright test --project=chrome
npx playwright test --project=firefox
npx playwright test --project=edge
npx playwright test --project=safari
```

## Reports

Screenshots, videos, traces, HTML reports, and test artifacts are generated according to the settings in `playwright.config.ts`.

Open the latest HTML report:

```powershell
npm run report
```

Check TypeScript compilation:

```powershell
npx tsc --noEmit
```

## Test Coverage

- Launch application
- Login
- Add to cart
- Complete purchase
- Add to wishlist
- Add affiliate account

## Test Data

Data-driven tests use `utils/CloudBerryStoreTestData.json`. Each object can be mapped to test parameters such as username and password.

## Framework Conventions

- Reusable page interactions belong in `pages/`.
- Test scenarios belong in `tests/`.
- Static test data belongs in `utils/`.
- Browser and timeout settings belong in `playwright.config.ts`.
