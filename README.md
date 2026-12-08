🛒 Ecommerce Playwright POM Automation Framework





An end-to-end web UI test automation framework built with Playwright and JavaScript, using the Page Object Model (POM) design pattern to automate key e-commerce customer journeys across multiple browsers.

Application under test: CloudBerry Store

Repository: ecommerce-playwright-pom-framework
📑 Table of Contents
- Project Overview
- Key Features
- Technology Stack
- Framework Architecture
- Test Coverage
- Getting Started
- Test Execution
- Data-Driven Testing
- Framework Configuration
- Reporting and Debugging
- GitHub Actions CI/CD
- Troubleshooting
- Future Enhancements
- Author
📌 Project Overview
This project demonstrates a modular approach to automated functional and end-to-end testing of an e-commerce web application. It covers application launch, customer authentication, product selection, shopping cart operations, checkout, wishlist management, and affiliate registration.

The framework separates test scenarios from page-specific locators and actions, making test scripts easier to read, maintain, reuse, and extend. It combines browser automation with external JSON test data, tagged test suites, assertions, parallel execution, diagnostic artifacts, and a GitHub Actions workflow.

The project is intended for QA automation practice and to demonstrate practical test automation engineering skills.
✨ Key Features
- Page Object Model (POM): Encapsulates page locators and reusable UI interactions in dedicated JavaScript classes.
- End-to-end UI automation: Covers core customer journeys from browsing products through order confirmation.
- Data-driven testing: Executes login scenarios using multiple customer datasets stored in an external JSON file.
- Cross-browser testing: Supports Chromium, Firefox, Microsoft Edge, and WebKit.
- Tag-based execution: Supports sanity, regression, and data-driven suites without maintaining duplicate test scripts.
- Parallel execution: Uses Playwright workers to execute independent tests concurrently.
- Dynamic test data: Generates a delivery date five days ahead of the current date in YYYY-MM-DD format.
- Smart synchronization: Uses Playwright locators, actionability checks, and web-first assertions.
- Retry mechanism: Configured to retry a failed test once.
- HTML reporting: Provides test outcomes and detailed execution information.
- Failure diagnostics: Captures screenshots, videos, and traces for investigating failures.
- CI/CD workflow: Includes GitHub Actions configuration for automated execution and report artifact retention.
🛠 Technology Stack
Technology	Purpose
Playwright Test 1.61.1	Browser automation, assertions, execution, and reporting
JavaScript (ES6+)	Test scripts and reusable page objects
Node.js	JavaScript runtime
npm	Dependency management and execution scripts
Page Object Model	Modular test design and separation of concerns
JSON	External data-driven test inputs
Git & GitHub	Version control and source management
GitHub Actions	Continuous integration workflow
Visual Studio Code	Development and debugging environment


🏗 Framework Architecture
Design approach
```mermaid
flowchart TD
    A[Playwright Test Runner] --> B[Test Specifications]
    C[JSON Test Data] --> B
    D[Playwright Configuration] --> A
    B --> E[Page Object Classes]
    E --> F[Browser Locators and Actions]
    F --> G[CloudBerry Store]
    A --> H[HTML Report and Failure Artifacts]
    I[GitHub Actions] --> A
```
Project structure
ecommerce-playwright-pom-framework/
├── .github/
│   └── workflows/
│       └── playwright.yml
├── pages/
│   ├── HomePage.js
│   ├── LoginPage.js
│   ├── AccountPage.js
│   ├── CategoryPage.js
│   ├── ProductPage.js
│   ├── CheckoutPage.js
│   └── AffiliatePage.js
├── tests/
│   ├── TC01_LaunchApplication.spec.js
│   ├── TC02_Login.spec.js
│   ├── TC03_AddToCart.spec.js
│   ├── TC04_CompletePurchase.spec.js
│   ├── TC05_AddToWishList.spec.js
│   └── TC06_AddAffiliate.spec.js
├── utils/
│   └── CloudBerryStoreTestData.json
├── .gitignore
├── package.json
├── package-lock.json
├── playwright.config.js
└── README.md
Page objects
Page class	Responsibility
HomePage	Launch the storefront and navigate through account, category, and checkout links.
LoginPage	Perform customer authentication.
AccountPage	Provide account page elements for login verification.
CategoryPage	Locate and open products by name.
ProductPage	Manage product selection actions, delivery date, cart and wishlist operations, and success checks.
CheckoutPage	Handle checkout login, shipping address, shipping and payment steps, and order confirmation.
AffiliatePage	Navigate to the affiliate page, enter registration details, submit, and verify success.


🧪 Test Coverage
ID	Test scenario	Validation	Tags
TC01	Launch Application	Verify the storefront title, Your store of fun.	@sanity @regression
TC02	Customer Login	Verify the My Account heading after login with each dataset.	@sanity @datadriven @regression
TC03	Add to Cart	Select HP LP3065, set a dynamic delivery date, add to cart, and check the success notification.	@sanity @regression
TC04	Complete Purchase	Add a product, log in at checkout, complete shipping and payment, and verify order confirmation.	@sanity @regression
TC05	Add to Wishlist	Log in, select HP LP3065, add to the wishlist, and verify success.	@regression
TC06	Add Affiliate	Log in, submit affiliate information, and validate the success message.	@regression


Cross-browser coverage
Project name	Browser / engine	Scope
chrome	Bundled Chromium	Chromium-based browser coverage
firefox	Playwright Firefox	Firefox coverage
edge	Microsoft Edge (msedge channel)	Branded Edge coverage
safari	Playwright WebKit	Safari-like rendering engine coverage


The chrome project currently uses bundled Chromium rather than branded Google Chrome. The safari project uses Playwright WebKit, not the native Safari application.

Test suite size
With five login datasets and four configured browser projects:
Suite	Tests per browser	Total across four browsers
Sanity	8	32
Data-driven	5	20
Regression	10	40


The counts reflect configured test instances, not a claim that every test passes. They may change when the dataset or browser projects change.
🚀 Getting Started
Prerequisites
- A Node.js LTS release supported by the installed Playwright version
- npm and Git
- Access to the CloudBerry Store test environment
- Authorized demo customer accounts, with the necessary shipping and affiliate test data
- Microsoft Edge installed for the edge project
- An operating system supported by the installed Playwright browser binaries
1. Clone the repository
git clone https://github.com/Elakiya1505/ecommerce-playwright-pom-framework.git
cd ecommerce-playwright-pom-framework
2. Install dependencies
npm ci
3. Install Playwright browsers
npx playwright install
If Microsoft Edge is not installed, install it separately where supported:
npx playwright install msedge
On Linux, browser system dependencies can be installed using:
npx playwright install --with-deps
4. Configure test data
Review utils/CloudBerryStoreTestData.json and the account inputs in the checkout, wishlist, and affiliate tests. Use only accounts authorized for testing and ensure that their required application state is available.
Security: The current framework uses account inputs in JSON and some test scripts. Before sharing or running the project publicly, remove real credentials from version-controlled files and history, rotate any exposed passwords, and migrate to environment variables or GitHub Actions Secrets. Do not commit .env files or authentication state.

5. Run the tests
npx playwright test
▶️ Test Execution
Execute by test suite
The following npm scripts are defined in package.json:
Command	Purpose
npm run sanity	Run essential application functionality checks.
npm run regression	Run the complete regression suite.
npm run datadriven	Run the parameterized customer login tests.
npx playwright test	Run all discovered tests across configured projects.


Execute by browser
npx playwright test --project=chrome
npx playwright test --project=firefox
npx playwright test --project=edge
npx playwright test --project=safari
Combine a suite and a browser
npm run regression -- --project=chrome
npm run datadriven -- --project=firefox
Execute an individual test file
npx playwright test TC04_CompletePurchase.spec.js --project=chrome
Control execution mode and parallelism
# Headed execution
npx playwright test --project=chrome --headed

# Sequential worker execution for diagnosing test data conflicts
npx playwright test --workers=1

# Run with four workers
npx playwright test --workers=4

# List the discovered test instances without executing them
npx playwright test --list
For headless execution, set headless: true in the applicable project in playwright.config.js and then execute the suite. The existing configuration uses headed mode.
📊 Data-Driven Testing
The login specification reads external data from utils/CloudBerryStoreTestData.json, using the Sheet1 array. Each record supplies a username and password, and a separate test instance is generated for every record.

Illustrative data structure (placeholders only):
{
  "Sheet1": [
    {
      "username": "test-user@example.com",
      "password": "REPLACE_WITH_AUTHORIZED_TEST_PASSWORD"
    }
  ]
}
Each dataset is executed independently against the configured browsers, and successful authentication is validated using the My Account heading. A unique test title is generated for each username using a JavaScript template literal.
for (const data of users) {
  test(`@sanity @datadriven @regression TC02_Login - ${data.username}`,
    async ({ page }) => {
      // Navigate to login, authenticate, and verify the account page.
    });
}
Run the complete data-driven suite:
npm run datadriven
⚙️ Framework Configuration
The playwright.config.js file centralizes the browser and execution settings.
Setting	Current configuration
Test directory	./tests
Test timeout	31,000 ms
Assertion timeout	10,000 ms
Retries	1
Reporter	HTML
Headless mode	false (headed) for all four projects
Screenshots	only-on-failure
Videos	retain-on-failure
Traces	retain-on-failure


The number of workers can be controlled at runtime using --workers. Tests that modify shared customer state should use isolated test accounts or run sequentially until their data dependencies are removed.
📈 Reporting and Debugging
HTML report
Open the latest Playwright HTML report after execution:
npx playwright show-report
The report provides test outcomes (passed, failed, flaky), execution durations, retries, error details, and available diagnostic attachments.
Failure artifacts
playwright-report/    # Generated HTML report
test-results/        # Screenshots, videos, traces, and failure context
These folders are generated during execution and should not be committed to source control.
Playwright Inspector
npx playwright test TC06_AddAffiliate.spec.js --project=chrome --debug
Use the Inspector to step through test actions, inspect locators, and identify synchronization problems. A temporary await page.pause() can be added at a specific point during local debugging.
Trace Viewer
npx playwright show-trace path/to/trace.zip
Trace Viewer provides action-by-action execution details, DOM snapshots, and network information for root-cause analysis.
🔄 GitHub Actions CI/CD
The repository includes [playwright.yml](.github/workflows/playwright.yml), which defines a GitHub Actions workflow named Playwright Tests.

The workflow is configured to run on pushes and pull requests targeting main or master.
```mermaid
flowchart LR
    A[Push or Pull Request] --> B[Checkout Repository]
    B --> C[Setup Node.js LTS]
    C --> D[Install npm Dependencies]
    D --> E[Install Browsers and System Dependencies]
    E --> F[Run Playwright Tests]
    F --> G[Upload HTML Report]
```
CI configuration	Details
Runner	ubuntu-latest
Node.js	lts/*
Dependency installation	npm ci
Browser installation	npx playwright install --with-deps
Test execution	npx playwright test
Report artifact	playwright-report
Artifact retention	30 days


View workflow runs in the repository's Actions tab.

CI setup note: The current browser projects use headed execution, and the Edge project requires branded Microsoft Edge. For reliable Linux CI execution, configure headless mode for CI (or run headed tests under Xvfb) and explicitly install Edge or exclude that project from the CI run. The workflow is present, but successful CI execution is not assumed. Migrate account credentials to CI secrets before enabling tests that require authentication.
🔍 Troubleshooting
Issue	Recommended action
WebKit protocol error on older macOS	Install the browser binaries matching the pinned Playwright version. Check OS compatibility before upgrading Playwright.
Payment button blocked by shipping dialog	Select a valid shipping option and wait for the shipping modal to close before interacting with payment controls.
Affiliate Company field not found	Verify page navigation and whether the account is already an affiliate. Use an eligible fresh test account or reset application state.
Tests fail only in parallel	Use separate customer accounts and isolated test data. Diagnose using --workers=1.
Browser executable not found	Install the required browser binaries and explicitly install Edge if needed.
Missing element or locator timeout	Inspect the failed screenshot, trace, and current page state rather than adding arbitrary delays.


Tests that place orders or register affiliates can change server-side state. Use a designated test environment and accounts, and reset state where necessary to keep repeated executions reliable.
🌱 Future Enhancements
- Secure credential management using environment variables and GitHub Actions Secrets.
- Unique customer account generation and test data cleanup for repeatable parallel execution.
- CI-specific headless configuration and explicit browser provisioning.
- Additional negative login, checkout validation, and boundary-value scenarios.
- API-based test data preparation and cleanup where supported by the application.
- Extended reporting and automated quality checks.

👩‍💻 Author
Elakiya Krishnaraj
QA Automation | Software Testing | Playwright | JavaScript | Page Object Model
- LinkedIn: https://www.linkedin.com/in/elakiya-krishnaraj-b549447b/
