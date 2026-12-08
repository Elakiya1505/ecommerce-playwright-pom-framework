🛒 Ecommerce Playwright POM Framework
A scalable end-to-end UI automation framework built using Playwright, JavaScript, and the Page Object Model (POM) design pattern for the CloudBerry Store ecommerce application.

This project demonstrates reusable page objects, data-driven testing, cross-browser execution, and CI/CD integration.

Application under test: CloudBerry Store
✨ Key Highlights
- Page Object Model (POM) architecture
- Separation of test logic, locators, and reusable actions
- Data-driven login testing using external JSON
- Cross-browser testing (Chromium, Firefox, WebKit, and Edge)
- Sanity, regression, and data-driven test suites
- Parallel execution and retry mechanism
- HTML reporting with screenshots, videos, and traces on failure
- GitHub Actions CI/CD workflow
🏗️ Architecture Overview
Test Specifications → Page Objects → Browser Actions → Web Application
Page objects encapsulate locators and reusable actions, keeping test scripts clean, readable, and easy to maintain.

📁 Project Structure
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
├── playwright.config.js
├── package.json
├── package-lock.json
└── README.md

🧪 Test Scenarios
Test ID	Test Scenario
TC01	Launch application and validate page title
TC02	Data-driven login with multiple user credentials
TC03	Add a product to the cart with a dynamic delivery date
TC04	Complete purchase and validate order confirmation
TC05	Add a product to the wishlist
TC06	Register an affiliate and validate success


⚙️ Tech Stack
- Playwright Test
- JavaScript (Node.js)
- Page Object Model (POM)
- JSON, npm, Git & GitHub
- GitHub Actions (CI/CD)
🛠️ Installation & Setup
git clone https://github.com/Elakiya1505/ecommerce-playwright-pom-framework.git
cd ecommerce-playwright-pom-framework
npm install
npx playwright install
For the Edge project, install Microsoft Edge if needed:
npx playwright install msedge
Use authorized test accounts and ensure the required test data is available before execution.
▶️ Running Tests
Command	Description
npx playwright test	Run all tests
npm run sanity	Run sanity tests
npm run regression	Run regression tests
npm run datadriven	Run data-driven login tests
npx playwright test --headed	Run in headed mode
npx playwright test tests/TC02_Login.spec.js	Run a specific test file
npx playwright test --debug	Run in debug mode


Cross-Browser Execution
npx playwright test --project=chrome
npx playwright test --project=firefox
npx playwright test --project=safari
npx playwright test --project=edge
The chrome and safari projects use Playwright Chromium and WebKit respectively.
📊 Reporting
Playwright generates HTML reports and captures screenshots, videos, and traces on failure.
- test-results/ — Failure artifacts
- playwright-report/ — HTML report
To view the report:
npx playwright show-report
🔄 CI/CD Integration
The GitHub Actions workflow (.github/workflows/playwright.yml) provides automated test execution and report artifact retention. CI execution requires compatible browsers and test environment configuration.
🎯 What This Project Demonstrates
- Maintainable and reusable automation framework design
- Data-driven and cross-browser test strategies
- End-to-end ecommerce workflow automation
- Test reporting, debugging, and CI/CD integration

👩‍💻 Author
Elakiya Krishnaraj
QA Automation | Software Testing | Playwright | Selenium
- LinkedIn: https://www.linkedin.com/in/elakiya-krishnaraj-b549447b/
