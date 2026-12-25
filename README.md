# Selenium tests for Automation Exercise

UI tests for [automationexercise.com](https://www.automationexercise.com), a public website made for practising test automation. Written in Java with Selenium and TestNG, using the Page Object Model.

## What is tested

7 test methods. With their data sets they run as 17 cases.

| Area | Test | Cases |
|---|---|---|
| Registration | Create an account, check it is logged in, then delete it | 2 |
| Products | The products page shows products | 1 |
| Products | The product detail page opens | 1 |
| Search | A valid keyword returns results | 5 |
| Search | Unusual input: SQL and script text, 200 characters, symbols | 6 |
| Checkout | A guest is asked to log in before checkout | 1 |
| Checkout | A logged-in user pays and the order is placed | 1 |

## Run it

You need Java 11 or newer, Maven and Google Chrome.

Run everything except the checkout that needs an account:

```bash
mvn test "-Dtest=Workflow1_RegistrationLoginTest,Workflow2_ProductSearchCartTest,Workflow3_CheckoutTest#testGuestCheckoutBlocked"
```

Run one area:

```bash
mvn test "-Dtest=Workflow2_ProductSearchCartTest"
```

`mvn test` runs the whole suite in `testng.xml`. That includes the full checkout, which needs an existing account on the site, and it runs the positive tests a second time as a smoke group.

The report is saved to `test-output/ExtentReport.html`, with a screenshot of each failure in `test-output/screenshots/`.

To change the browser or run without a window, edit `src/test/resources/config.properties`.

## How it is organised

| Folder | What is in it |
|---|---|
| `src/main/java/com/autoex/pages` | One class for each page of the site |
| `src/main/java/com/autoex/utils` | Browser setup, configuration, report and random data |
| `src/test/java/com/autoex/tests` | The tests |
| `src/test/java/com/autoex/dataproviders` | The test data |

## What it does not cover yet

- Login with wrong details, failed registration, searches with no results, cart quantities and declined payments. Data for several of these is ready in `dataproviders`, but no test uses it yet.
- The unusual search tests only check that the page source shows no uncaught error. They do not prove the site is secure.
- GitHub Actions only checks that the code compiles. The site refuses Selenium from GitHub servers with a 403 error, so the tests run locally. A green check does not mean the tests passed.
- The tests use a live public site, so they can fail when the site is slow or changes.
