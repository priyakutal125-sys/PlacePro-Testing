# PlacePro – College Placement Management Portal | Software Testing Project

## 📌 Project Overview

PlacePro is a College Placement Management Portal designed to simplify and manage campus placement activities. It provides separate functionalities for students and placement administrators, including student login, job searching, job applications, profile management and placement administration.

This project focuses on testing the functionality, usability and reliability of the web application through manual testing and automated end-to-end testing using Playwright.

## 🎯 Project Objectives

- Verify the functionality of the PlacePro web application.
- Validate student and administrator login processes.
- Test job searching, filtering and application workflows.
- Verify role-based navigation and access restrictions.
- Identify functional defects and unexpected application behavior.
- Automate important test scenarios using Playwright.
- Improve application quality through testing and regression testing.

## 🛠️ Technologies & Tools Used

- **Frontend:** React.js, JavaScript, HTML, CSS
- **Build Tool:** Vite
- **Automation Tool:** Playwright
- **Testing Framework:** Playwright Test
- **Browser:** Google Chrome (Chromium)
- **Package Manager:** npm
- **Version Control:** Git and GitHub

## 🧪 Testing Activities Performed

### Manual Testing
- Functional Testing
- Smoke Testing
- Regression Testing
- UI Testing
- Form Validation Testing
- Positive and Negative Testing
- Role-Based Access Testing

### Automation Testing
- Automated login validation
- Student dashboard verification
- Job searching and job details validation
- Job application workflow testing
- Admin job creation testing
- Application status update testing
- Access restriction and logout verification

## 📋 Automated Test Scenarios

| Test Scenario | Expected Result |
|---|---|
| Landing Page | Application opens successfully |
| Login Validation | Required field errors are displayed |
| Student Login | Student dashboard opens |
| Job Search | Relevant job results are displayed |
| Job Application | Application is submitted successfully |
| Admin Access | Admin can manage job information |
| Application Status | Status updates successfully |
| Role Protection | Unauthorized access is restricted |
| Logout | User is redirected to login |

## 📂 Project Structure

```text
PlacePro-Testing/
│
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── store.js
│   └── styles.css
│
├── tests/
│   └── placepro.spec.js
│
├── index.html
├── package.json
├── playwright.config.js
├── vite.config.js
└── README.md
```

## ⚙️ Installation and Execution

**Step 1: Clone the repository**

```bash
git clone https://github.com/priyakutal125-sys/PlacePro-Testing.git
```

**Step 2: Navigate to the project folder**

```bash
cd PlacePro-Testing
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Install Playwright browser**

```bash
npx playwright install chromium
```

**Step 5: Run the application**

```bash
npm run dev
```

**Step 6: Execute automated test cases**

```bash
npm run test:e2e
```

**Step 7: Run tests with browser visible**

```bash
npm run test:e2e:headed
```

## 📊 Key Learning Outcomes

- Gained practical knowledge of software testing concepts.
- Developed automated end-to-end test scripts using Playwright.
- Learned to validate application functionality and user workflows.
- Improved understanding of test case design and execution.
- Practiced identifying and analyzing application defects.
- Gained experience with Git, GitHub and project documentation.

## 👩‍💻 Developed By

**Priya Kutal**

Computer Engineering Student

GitHub
