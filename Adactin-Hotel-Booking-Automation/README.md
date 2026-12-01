# 🏨 Adactin Hotel Booking Automation

<p align="center">

**End-to-End Web UI Automation Testing using Playwright & JavaScript**

Building reliable, reusable and maintainable automation tests with the Page Object Model (POM) design pattern.

</p>

<p align="center">

![Playwright](https://img.shields.io/badge/Playwright-Automation-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Runtime-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Testing](https://img.shields.io/badge/Testing-Web%20UI-blue?style=for-the-badge)

</p>

---

## 📌 Project Overview

The **Adactin Hotel Booking Automation** project is designed to automate the end-to-end hotel booking workflow using Playwright with JavaScript.

The framework follows the **Page Object Model (POM)** architecture to improve code reusability, maintainability and test organisation.

The automation covers essential user workflows, starting from authentication and hotel search to the booking process.

## 🎯 Project Objectives

- Automate real-world hotel booking workflows.
- Validate login functionality.
- Verify hotel search functionality.
- Automate the hotel booking process.
- Implement reusable page classes using POM.
- Improve test reliability through Playwright automation.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| JavaScript | Programming language |
| Playwright | Browser automation |
| Node.js | JavaScript runtime |
| Page Object Model | Framework architecture |
| VS Code | Development environment |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Adactin-Hotel-Booking-Automation/
│
├── tests/
│   ├── loginpage.js
│   ├── searchhotel.js
│   └── bookhotel.js
│
├── miniproject2.spec.js
│
└── README.md
```

### 📁 Folder Description

| File / Folder | Description |
|---|---|
| `tests/` | Contains reusable page classes |
| `loginpage.js` | Login page interactions |
| `searchhotel.js` | Hotel search functionality |
| `bookhotel.js` | Hotel booking interactions |
| `miniproject2.spec.js` | Main automation test specification |
| `README.md` | Project documentation |

## 🧪 Test Scenarios

### 1. Login Module
- Navigate to the Adactin application.
- Enter valid login credentials.
- Verify successful login.

### 2. Hotel Search Module
- Select location.
- Select hotel.
- Choose room type.
- Enter check-in and check-out dates.
- Select number of rooms and adults.
- Verify search results.

### 3. Hotel Booking Module
- Select the available hotel.
- Enter booking information.
- Submit the booking.
- Validate the booking confirmation.

*Note: These scenarios describe the intended workflow; actual execution results should be verified through the test reports.*

## ⚙️ Installation & Setup

**Prerequisites**
- Node.js installed
- Visual Studio Code
- Git installed

**Step 1: Clone the repository**

```bash
git clone https://github.com/Naveenkumarpc30/Playwright-Projects-.git
```

**Step 2: Navigate to the project**

```bash
cd Playwright-Projects-/Adactin-Hotel-Booking-Automation
```

**Step 3: Install Playwright**

```bash
npm install -D @playwright/test
```

**Step 4: Install Chromium**

```bash
npx playwright install chromium
```

## ▶️ Running Tests

Run all test cases:

```bash
npx playwright test
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

Run a specific test file:

```bash
npx playwright test miniproject2.spec.js
```

View the HTML report:

```bash
npx playwright show-report
```

## 🏗️ Automation Architecture

This project uses the Page Object Model design pattern.

**How it works:**

1. Page classes contain reusable locators and actions.
2. The main test specification calls page methods.
3. Playwright performs browser interactions.
4. Assertions validate expected application behaviour.

## 📊 Key Automation Concepts

- Browser automation
- Locators and element interactions
- Assertions and validations
- Page Object Model (POM)
- Reusable methods
- Test execution and reporting

## 🚀 Future Enhancements

- Add API testing using Playwright APIRequestContext.
- Integrate automated execution with GitHub Actions.
- Implement advanced test reporting using Allure.
- Add data-driven testing.
- Improve test coverage with negative scenarios.

👨‍💻 Author
Naveen Kumar S

QA Automation Engineer | Playwright | JavaScript | Manual Testing

<p align="center">

**⭐ If you find this project useful, consider giving it a star!**

*Learning, building and improving automation testing skills through real-world projects.*

</p>
