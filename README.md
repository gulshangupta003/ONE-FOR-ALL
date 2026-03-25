# Cross-Platform Test Framework

A scalable, multi-layer test automation framework built with **TypeScript**, covering **API**, **Web**, and **Mobile** platforms using a unified architecture.

## Architecture

```
├── test/
│   ├── api/                          # API test layer
│   │   ├── UltralessonApiAcademy/    # E-commerce API tests
│   │   │   ├── models/
│   │   │   │   ├── request/          # Typed request interfaces
│   │   │   │   └── response/         # Typed response interfaces + JSON schemas
│   │   │   ├── services/             # Service-layer classes (Auth, Cart, Product, Payment, Profile)
│   │   │   └── specs/                # Test specs
│   │   └── bookcart/                 # BookCart API tests
│   │       ├── models/
│   │       ├── services/
│   │       └── specs/
│   ├── mobile/                       # Mobile test layer (Android)
│   │   ├── screens/                  # Screen classes (Page Object Model)
│   │   │   └── base/                 # BaseScreen with reusable actions
│   │   ├── commonFunctions/          # Reusable workflows (Login, Search, Filter)
│   │   ├── resources/
│   │   │   ├── customTypes/          # TypeScript interfaces & enums
│   │   │   └── testdata/             # Test data (JSON fixtures)
│   │   └── specs/                    # Test specs
│   └── web/                          # Web test layer
│       ├── pages/                    # Page classes (Page Object Model)
│       │   └── base/                 # BasePage with reusable actions
│       ├── commonFunctions/          # Reusable workflows
│       ├── resources/
│       └── specs/
├── utils/                            # Shared utilities
│   ├── actions/                      # SwipeUtils, SwitchContextUtils
│   ├── api/                          # ResponseUtil (AJV schema validation)
│   ├── common/                       # RandomUtil, XpathUtil
│   ├── file/                         # FileUtil
│   └── reporting/                    # LoggerHelper (Winston)
└── config/                           # WebdriverIO configs
```

## Tech Stack

| Layer    | Tools                                              |
|----------|----------------------------------------------------|
| API      | Axios, Mocha, Chai, AJV (JSON Schema Validation)   |
| Web      | WebdriverIO, Mocha, Chai                            |
| Mobile   | WebdriverIO, Appium, UiAutomator2                  |
| Language | TypeScript                                          |
| Build    | npm                                                 |
| Reports  | Allure                                              |
| Logging  | Winston                                             |
| CI/CD    | GitHub Actions                                      |

## Key Design Patterns

- **Service Layer (API):** Each API domain (Auth, Cart, Product, Payment, Profile) is encapsulated in its own service class extending `BaseService`. Services handle URL construction, request execution, and response mapping.

- **Page Object Model (Web & Mobile):** UI interactions are abstracted into page/screen classes. `BasePage` and `BaseScreen` provide reusable methods for clicks, waits, text retrieval, and element assertions.

- **Typed Request/Response Models:** Every API endpoint uses TypeScript interfaces for both request bodies and response bodies, enabling compile-time type safety.

- **JSON Schema Validation:** API responses are validated against JSON schemas using AJV, ensuring contract compliance beyond simple status code checks.

- **Reusable Utility Classes:** Common operations like random data generation (`RandomUtil` via Faker.js), XPath manipulation (`XpathUtil`), swipe gestures (`SwipeUtils`), and context switching (`SwitchContextUtils`) are extracted into shared utilities.

## Getting Started

### Prerequisites

- Node.js (v18+)
- npm
- Android SDK & emulator (for mobile tests)
- Appium (installed globally for mobile tests)
- Chrome browser (for web tests)

### Installation

```bash
git clone https://github.com/gulshangupta003/<repo-name>.git
cd <repo-name>
npm install
```

### Environment Setup

Create a `.env` file in the project root:

```env
# API
API_BASE_URL=https://www.apicademy.dev

# Web
WEB_BASE_URL=https://bookcart.azurewebsites.net
WEB_USERNAME=<your-username>
WEB_PASSWORD=<your-password>

# Mobile
MOBILE_EMAIL=<your-email>
MOBILE_PASSWORD=<your-password>
```

### Running Tests

```bash
# API tests
npm run api-local

# Web tests (Chrome)
npm run web-local

# Mobile tests (Android emulator)
npm run wdio

# API tests with Allure reporting
npm run api-allure-local
```

### Generating Allure Report

```bash
npx allure generate allure-results --clean
npx allure open
```

## Test Coverage

| Domain         | Tests                                                        |
|----------------|--------------------------------------------------------------|
| Authentication | Sign-up, login, schema validation                           |
| Cart           | Create, get, delete cart                                     |
| Cart Items     | Add item, update item quantity                               |
| Products       | Get all products, get by ID, pagination                      |
| Profile        | Create profile, update profile fields                        |
| Payments       | End-to-end payment flow                                      |
| Web Login      | Register new user, login, logout                             |
| Mobile         | Login, home screen, search, filter by price, checkout (e2e)  |

## Author

**Gulshan Gupta**
- GitHub: [@gulshangupta003](https://github.com/gulshangupta003)
- LinkedIn: [gulshangupta003](https://www.linkedin.com/in/gulshangupta003/)
