# AI Agent MCP - Playwright Testing Project

This is a Playwright testing project for automated browser testing of the AI Agent MCP application.

## Project Structure

```
├── tests/
│   └── example.spec.ts       # Example test file
├── playwright.config.ts       # Playwright configuration
├── package.json              # Project dependencies and scripts
├── .gitignore               # Git ignore rules
└── README.md                # This file
```

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

This will install:
- `@playwright/test` - Playwright testing framework

### Running Tests

- **Run all tests:**
  ```bash
  npm test
  ```

- **Run tests in debug mode:**
  ```bash
  npm run test:debug
  ```

- **Run tests in headed mode (with browser UI):**
  ```bash
  npm run test:headed
  ```

- **Run tests with UI mode:**
  ```bash
  npm run test:ui
  ```

### Configuration

The `playwright.config.ts` file contains the test configuration. Key settings:

- **Test Directory:** `./tests` - Where test files are located
- **Browsers:** Chromium, Firefox, and WebKit
- **Mobile Views:** iPhone 12, Pixel 5
- **Base URL:** `http://localhost:3000` (modify as needed)
- **Reporter:** HTML report generation

### Writing Tests

Test files should be named with the `.spec.ts` or `.test.ts` extension and placed in the `tests/` directory.

Example test structure:
```typescript
import { test, expect } from '@playwright/test';

test('example test', async ({ page }) => {
  await page.goto('/');
  await expect(page).toHaveTitle(/expected title/);
});
```

### Reports

After running tests, an HTML report is generated in the `playwright-report/` directory. Open `index.html` to view the results.

## More Resources

- [Playwright Documentation](https://playwright.dev)
- [Playwright Test Framework](https://playwright.dev/docs/intro)
