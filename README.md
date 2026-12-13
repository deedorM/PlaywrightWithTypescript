# UI Test Automation with Protractor and TypeScript

UI tests written in **TypeScript** with **Protractor** and **Jasmine**, using the **Page Object Model**.

> Note: despite the repository name, this project uses **Protractor**, not Playwright. Protractor has since been deprecated by Google; the project is kept to show TypeScript, Page Object Model and Angular app testing experience.

## What is tested

| App | Tests |
|---|---|
| [XYZ Bank](https://www.globalsqa.com/angularJs-protractor/BankingProject/) (AngularJS demo) | Bank manager adds a customer, opens an account, searches customers; alert handling |
| [Super Calculator](https://juliemr.github.io/protractor-demo/) (Protractor demo) | Basic calculations and result checks |

## Tech stack

- TypeScript
- Protractor (WebDriver-based, built for Angular apps)
- Jasmine (test framework)
- log4js (logging)

## Project structure

```
pages/        Page objects: BasePage, AddCustomerPage, OpenAccountPage, CustomersPage
testspec/     Bank tests, including the Page Object Model version (banktestPOM.ts) and an async version
specs/        Calculator tests
testdata/     Test data
util/         Helpers (alert handling)
config/       Logging configuration
```

## How to run

You need Node.js and Chrome.

```bash
npm install
npm run webdriver:update
npm test
```

`npm test` runs `protractor protractor.conf.js`. Add a Protractor config file that points `specs` at the files in `testspec/` and `specs/`.

## Design notes

- **Page Object Model:** each page has its own class, so tests describe user actions, not locators.
- **Shared BasePage:** common navigation and actions live in one place.
- **Test data in separate files:** data can change without touching test code.
