# Mortgage & Financial Planning Simulator

# Section I — Roadmap, objectives and hints

### Step-by-step development guide — Stage 1 and full project roadmap

This document collects the project roadmap, architectural decisions, complete Stage 1 implementation, and the hints/testing guidance.

The goal is to build a polished React and TypeScript financial simulator suitable for a junior frontend developer portfolio.

### 1. Technology stack

- React
- TypeScript
- Vite
- CSS (no Tailwind or component library)
- Recharts
- React Router
- Lucide React
- React Hook Form
- Zod
- Zustand (introduced when useful)
- Vitest and React Testing Library
- Playwright (later)
- date-fns

The initial implementation is frontend-only. Do not introduce PHP, Node.js, a database, authentication, or cloud persistence until the core simulator works.

### 2. Overall development roadmap

1. **Project setup and dashboard foundation** — Vite, TypeScript, folder structure, CSS, navigation and dashboard layout.
2. **Financial profile and employment** — multiple employment sources, salary calculations, employment frequencies and income growth.
3. **Australian tax calculator** — progressive tax brackets, Medicare levy, combined income, HELP repayments and employer super.
4. **Mortgage and offset engine** — multiple mortgages, offset accounts, repayments, interest calculations and amortisation schedules.
5. **Income, expenses and cash flow** — rental income, living expenses, mortgage payments, monthly surplus and automatic offset contributions.
6. **Financial projections and scenarios** — interest rate changes, employment changes, redundancy, salary increases and what-if modelling.
7. **Dashboard visualisations and testing** — Recharts, scenario comparisons, financial milestones, Vitest and Playwright.
8. **Persistence and deployment** — local storage, CSV export, responsive polish, GitHub and Cloudflare Pages deployment. Backend integration can follow separately.

**Recommendation:** Complete Stages 1–7 before introducing a backend. A fully functional frontend-only simulator is already a substantial portfolio project.

### 3. Architectural decisions

#### 3.1 Separate calculations from React

Keep financial calculations in independent TypeScript modules, not inside React components.

```text
calculations/
├── mortgage.ts
├── offset.ts
├── tax.ts
├── income.ts
├── expenses.ts
└── projections.ts
```

A React component should display calculation results, not implement the calculation itself.

#### 3.2 Currency, dates and precision

- Use AUD ($) for all financial amounts.
- Use Australian financial years for tax calculations.
- Use monthly periods for long-term projections.
- Use daily interest accrual where required for mortgage accuracy.
- Make dates, interest rates and repayment frequencies configurable.
- Store monetary amounts in integer cents where practical to reduce floating-point rounding errors.

#### 3.3 Support multiple financial entities

Do not design the data model around a single job or mortgage.

```typescript
interface FinancialProfile {
  employment: Employment[];
  mortgages: Mortgage[];
  offsetAccounts: OffsetAccount[];
  expenses: Expense[];
  otherIncome: OtherIncome[];
}
```

This supports multiple jobs, investment properties and offset accounts.

#### 3.4 Work in increments

At the end of each stage, the application should remain functional. Commit each completed stage to GitHub to preserve a useful development history.

---

## Stage 1 — Project setup and dashboard foundation

**Objective:** Build the initial application, establish its architecture and create the dashboard interface.

At the end of this stage, the application should have:

- A working React and TypeScript application.
- Sidebar navigation.
- A dashboard page.
- Financial summary cards.
- A mortgage overview.
- A responsive layout.
- A foundation for the remaining modules.

### Step 1.1 — Create the Vite project

**Hint:** Vite provides a lightweight development environment for React applications. TypeScript lets us define financial data structures and catch many mistakes before runtime.

### Step 1.2 — Configure package scripts

Attempt this step before consulting the corresponding implementation in Section II.

### Step 1.3 — Create the folder structure

**Hint:** Do not implement every page immediately. Create placeholders for pages belonging to later stages.

### Step 1.4 — Create the application entry point

**File: `src/main.tsx`**

**Hints:**
- `BrowserRouter` enables client-side navigation.
- Users can move between dashboard, mortgages and financial profile pages without reloading the entire application.

### Step 1.5 — Create the navigation sidebar

**File: `src/components/layout/Sidebar.tsx`**

**Hints:**
1. `NavLink` is useful because it automatically tracks the active route.
2. `map()` generates navigation links from an array rather than requiring each link to be written individually.
3. `key` gives React a stable identifier for each rendered item.
4. The icon component is assigned to a variable before being rendered. This is a pattern used frequently in React.

### Step 1.6 — Create the header

**File: `src/components/layout/Header.tsx`**

### Step 1.7 — Create the main layout

**File: `src/components/layout/MainLayout.tsx`**

**Hint:** `Outlet` is a React Router component that renders the page associated with the currently selected nested route. This allows one shared sidebar and header to be used across all pages.

### Step 1.8 — Create the page title component

**File: `src/components/common/PageTitle.tsx`**

**Hint:** The interface defines the properties expected by the component. Try temporarily removing `description` from a component that uses `PageTitle`. TypeScript should identify the missing required property.

### Step 1.9 — Create the dashboard summary card

**File: `src/components/dashboard/SummaryCard.tsx`**

**Hint:** This demonstrates component reusability. Instead of creating four separate cards with nearly identical JSX, create one component and pass different properties to it.

### Step 1.10 — Create the mortgage overview

**File: `src/components/dashboard/MortgageOverview.tsx`**

**Hints:**
- `Intl.NumberFormat` handles Australian currency formatting.
- `Math.max()` prevents the illustrative interest-bearing balance from becoming negative.
- The example uses static data for now. Later, mortgage details will come from application state.
- The offset balance and mortgage balance remain separate.

### Step 1.11 — Create the cash flow overview

**File: `src/components/dashboard/CashFlowOverview.tsx`**

**Hint:** This is a good opportunity to practise `reduce()`. It accumulates all income and expenditure amounts into a single monthly surplus.

### Step 1.12 — Build the dashboard page

**File: `src/pages/Dashboard.tsx`**

### Step 1.13 — Create placeholder pages

**File: `src/pages/FinancialProfile.tsx`**

**File: `src/pages/Mortgages.tsx`**

**File: `src/pages/Income.tsx`**

**File: `src/pages/Expenses.tsx`**

**File: `src/pages/Scenarios.tsx`**

### Step 1.14 — Configure application routing

**File: `src/App.tsx`**

### Step 1.15 — Add global styling

**File: `src/styles/global.css`**

### Step 1.16 — Style the application layout

**File: `src/styles/layout.css`**

### Step 1.17 — Test the application

Check that:

- The dashboard loads.
- The sidebar appears.
- All six navigation links work.
- The active navigation item changes.
- The summary cards display correctly.
- Mortgage information appears.
- Monthly cash flow calculates correctly.
- The layout adapts to narrower screens.

The expected illustrative monthly surplus is **$7,206**.

## 4. Remaining stages — Detailed implementation requirements and hints

The following is the development specification for the remaining stages. Each stage should be implemented with the same workflow as Stage 1: objective, hints, complete code for each new or modified file, explanation, and tests.

### Stage 2 — Financial profile and employment management

**Objective:** Allow users to add, edit and delete multiple employment sources.

#### Functionality

- Full-time annual salary.
- Part-time annual salary.
- Casual hourly employment.
- Daily contract rates.
- Freelance income.
- Employment frequency and hours.
- Employment start and end dates.
- Annual salary increases.
- Bonuses and irregular income.
- Gross monthly and annual income summaries.

#### Suggested files

```text
src/
├── types/
│   └── employment.ts
├── components/
│   └── employment/
│       ├── EmploymentForm.tsx
│       ├── EmploymentList.tsx
│       └── EmploymentCard.tsx
├── calculations/
│   └── income.ts
└── stores/
    └── financialStore.ts
```

#### Hints

1. Define a TypeScript union for employment types rather than using arbitrary strings.
2. Use React Hook Form to manage form values.
3. Use Zod to validate required fields and numeric ranges.
4. Use a stable ID for each employment source.
5. Implement create, read, update and delete operations.
6. Keep calculations such as annualising hourly or daily rates outside the form component.
7. Test different pay frequencies and part-time arrangements.

**Important design decision:** Distinguish annual salary from annualised earnings. A casual worker's estimated annual income depends on hours and weeks worked; it is not necessarily a guaranteed salary.

### Stage 3 — Australian tax calculator

**Objective:** Estimate annual income tax and take-home income using combined taxable income.

#### Functionality

- Progressive marginal tax brackets.
- Medicare levy.
- HELP/HECS repayments.
- Multiple employment sources.
- Freelance and other taxable income.
- Salary sacrifice assumptions.
- Employer superannuation contributions.
- Financial-year selection.
- Estimated withholding versus estimated annual tax liability.

#### Suggested files

```text
src/
├── calculations/
│   ├── tax.ts
│   ├── medicare.ts
│   ├── help.ts
│   └── super.ts
├── data/
│   └── taxBrackets.ts
└── types/
    └── tax.ts
```

#### Hints

1. Store tax brackets as configurable data, not as conditions scattered throughout components.
2. Apply marginal rates progressively to portions of taxable income.
3. Calculate tax on combined taxable income, not separately for each job.
4. Keep Medicare levy and HELP repayment calculations as separate functions.
5. Distinguish gross income, taxable income, tax liability, withholding and take-home income.
6. Treat employer super as separate from take-home pay.
7. Include tax-year assumptions and document them clearly.
8. Write tests for incomes just below, at and above each tax threshold.

Tax rates and thresholds change. Use the correct Australian tax-year rules when implementing this stage, and make the assumptions visible in the application. Do not present estimates as an official tax assessment.

### Stage 4 — Mortgage and offset calculation engine

**Objective:** Build the core financial calculation engine.

#### Functionality

- Multiple properties and mortgages.
- Multiple offset accounts.
- Principal and interest repayments.
- Daily interest accrual.
- Monthly, fortnightly and weekly repayment frequencies.
- Additional repayments.
- Variable interest rates.
- Fixed interest periods.
- Offset savings.
- Principal and interest breakdown.
- Amortisation schedules.
- Estimated mortgage-free date.

#### Suggested files

```text
src/
├── calculations/
│   ├── mortgage.ts
│   ├── offset.ts
│   └── amortisation.ts
├── types/
│   ├── mortgage.ts
│   ├── property.ts
│   └── offset.ts
└── components/
    └── mortgages/
        ├── MortgageForm.tsx
        ├── MortgageList.tsx
        └── MortgageDetails.tsx
```

#### Hints

1. Keep the outstanding loan principal separate from the offset balance.
2. Interest is calculated on the eligible interest-bearing balance, not by reducing the principal with the offset.
3. For daily interest, calculate interest using the applicable daily balance and rate.
4. Account for dates when rates change and payments occur.
5. Make repayment frequency explicit.
6. Consider rounding rules and when the lender applies interest.
7. Test zero interest, full offset, partial offset, insufficient repayment and early repayment cases.
8. Keep the financial calculation functions independent of React.

A simplified interest calculation is:

\[
I_t = \frac{r_t}{m}\max(0,L_t-O_t)
\]

Where:

- \(I_t\) = interest charged during the period.
- \(r_t\) = annual interest rate.
- \(m\) = number of interest periods per year.
- \(L_t\) = outstanding loan balance.
- \(O_t\) = eligible offset balance.

Principal reduction:

\[
P_t=R_t-I_t
\]

Updated loan balance:

\[
L_{t+1}=L_t-P_t
\]

Here, \(R_t\) is the repayment.

These are simplified periodic equations. The eventual daily-interest model should account for actual calendar days, payment dates, rate changes, rounding and lender-specific conventions.

### Stage 5 — Income, expenses and cash flow

**Objective:** Combine income, expenditure and mortgage commitments to determine available cash flow.

#### Functionality

- Employment income.
- Freelance income.
- Rental income.
- Investment income.
- Recurring living expenses.
- Irregular expenses.
- Mortgage repayments.
- Rental property expenses.
- Rental vacancies.
- Monthly surplus or deficit.
- Automatic surplus allocation to nominated offset accounts.

#### Suggested files

```text
src/
├── calculations/
│   ├── income.ts
│   ├── expenses.ts
│   └── cashFlow.ts
├── components/
│   ├── income/
│   ├── expenses/
│   └── cashflow/
└── types/
    ├── expenses.ts
    └── otherIncome.ts
```

#### Hints

1. Give each expense a frequency, such as weekly, fortnightly, monthly or annually.
2. Convert recurring values to a common monthly or annual basis before aggregating them.
3. Distinguish gross income from net income.
4. Avoid double-counting mortgage repayments as both expenses and principal reduction in net-worth calculations.
5. Allow users to choose how monthly surplus is allocated.
6. Account for timing differences between income and expenses.

Example monthly cash flow:

| Item | Amount |
|---|---:|
| Net employment income | $11,000 |
| Freelance income | $2,000 |
| Rental income | $3,000 |
| Living expenses | -$3,500 |
| Mortgage repayments | -$4,294 |
| Other expenses | -$1,000 |
| **Monthly surplus** | **$7,206** |

### Stage 6 — Financial projections and scenario modelling

**Objective:** Project financial outcomes under different assumptions.

#### Functionality

- Baseline, optimistic and pessimistic scenarios.
- Interest rate changes.
- Salary increases.
- Additional employment.
- Periods of unemployment.
- Redundancy payments.
- Changes in expenses.
- Rental vacancies.
- Changes in rental income.
- Additional mortgage repayments.
- Offset contributions.
- Mortgage-free date.
- Financial milestones.

#### Suggested files

```text
src/
├── calculations/
│   └── projections.ts
├── types/
│   └── scenario.ts
├── stores/
│   └── scenarioStore.ts
└── components/
    └── scenarios/
        ├── ScenarioForm.tsx
        ├── ScenarioList.tsx
        ├── ScenarioComparison.tsx
        └── ScenarioControls.tsx
```

#### Hints

1. Define a scenario as a set of assumptions and changes to a baseline financial profile.
2. Avoid duplicating the entire calculation engine for each scenario.
3. Reuse the same projection functions with different inputs.
4. Keep scenario data separate from the user's baseline profile.
5. Use controlled inputs and sliders for interactive assumptions.
6. Ensure changing an assumption recalculates dependent projections.
7. Test scenarios with no changes to confirm they reproduce the baseline.
8. Consider the order in which income, expenses, repayments, interest and offset contributions are applied each month.

Example what-if questions:

- What if I lose one of my jobs?
- What if I receive a $30,000 redundancy payment?
- What if interest rates increase by 1%?
- What if my salary increases by $10,000?
- What if I purchase another investment property?
- What if I increase offset contributions by $500 per month?

### Stage 7 — Dashboard visualisations and testing

**Objective:** Replace demonstration values with live calculations and make the dashboard useful for understanding financial outcomes.

#### Visualisations

- Mortgage balance over time.
- Offset balance over time.
- Net mortgage debt.
- Cumulative interest paid.
- Monthly income versus expenses.
- Scenario comparison.
- Estimated mortgage-free date.

Use Recharts for the visualisations.

#### Testing

Use Vitest for unit tests of:

- Mortgage repayments.
- Daily and periodic interest.
- Offset savings.
- Income annualisation.
- Australian tax calculations.
- Monthly surplus.
- Projection calculations.
- Scenario comparisons.

Use Playwright later for end-to-end tests such as:

- Adding an employment source.
- Editing a mortgage.
- Creating a scenario.
- Changing an interest rate.
- Verifying that dashboard results update.

#### Hints

1. Test calculation functions independently of React.
2. Use known numerical examples as test cases.
3. Include boundary conditions and invalid inputs.
4. Test that the baseline scenario matches the baseline projection.
5. Use accessible labels and meaningful chart tooltips.
6. Ensure charts remain usable on smaller screens.

### Stage 8 — Persistence and deployment

**Objective:** Make the application usable across sessions and deploy it publicly.

#### Functionality

- Local storage persistence.
- Saved financial profiles.
- Saved and duplicated scenarios.
- CSV export.
- Responsive interface polish.
- GitHub repository.
- Cloudflare Pages deployment.

#### Hints

1. Start with local storage before introducing a backend.
2. Validate persisted data when loading it.
3. Consider a version field in the saved data structure to support future migrations.
4. Do not store sensitive financial data in a public repository.
5. If adding accounts and cloud persistence later, consider PHP + MySQL or Node.js + PostgreSQL.
6. Keep authentication and database work separate from the core calculation engine.

---

## 5. Suggested workflow for every implementation step

For each feature, follow this sequence:

1. **Objective:** Understand what the feature needs to do.
2. **Hints:** Review the relevant React, TypeScript, JavaScript or mathematical concepts.
3. **Implementation:** Create or modify the specified files.
4. **Explanation:** Understand the important functions, components, types and calculations.
5. **Testing:** Run the code, compare expected results and investigate errors.
6. **Git commit:** Commit the completed feature before moving on.

Use three levels of implementation guidance:

- **Essential:** Code required to complete the application.
- **Optional:** Additional functionality that improves the project.
- **Challenge:** An opportunity to implement something independently before reviewing the solution.

## 6. Portfolio positioning

**Project title:** Mortgage & Financial Planning Simulator

**Suggested description:**

*A React and TypeScript financial modelling application that projects mortgage repayments, offset account balances, household cash flow and long-term financial outcomes under configurable income, expenditure and interest rate scenarios.*

This project complements a Personal Finance Dashboard and an Australian Property Market Explorer by combining financial analysis, property-related data visualisation and a more sophisticated calculation engine.

It can demonstrate:

| Skill | Portfolio value |
|---|---|
| React and TypeScript | Very high |
| Component architecture | Very high |
| State management | High |
| Data visualisation | Very high |
| Mathematical calculations | High |
| Form handling and validation | High |
| Responsive design | High |
| Unit testing | Very high |
| API integration | Medium–high |
| Backend development | Additional advantage |

### 7. Final development recommendations

1. Prioritise the frontend and calculation engine. Do not get distracted by PHP, authentication or database development initially.
2. Make accuracy a selling point. Include unit tests for mortgage repayments, offset calculations, tax calculations and scenario projections. Document assumptions and limitations.
3. Make the interface polished. A sophisticated financial dashboard with intuitive forms, interactive charts and responsive layouts will be more impressive than a technically complex application with an awkward interface.
4. Use Git from the beginning and commit each completed feature.
5. Introduce Zustand, React Hook Form and Zod when their functionality becomes useful, rather than forcing every dependency into the first stage.
6. Distinguish estimates from actual bank calculations and tax assessments. Do not present projections as financial or tax advice.

**Immediate next step:** After completing Stage 1, implement Stage 2 — Financial Profile and Employment Management. Build the ability to add, edit and delete multiple employment sources, calculate gross monthly and annual income, and configure salary growth. Use fictional data in the public demonstration version.

---

# Section II — Full code and implementation instructions (Stage 1)

### Step 1.1 — Create the Vite project

Run:

```bash
npm create vite@latest mortgage-financial-simulator -- --template react-ts

cd mortgage-financial-simulator

npm install
```

Install application dependencies:

```bash
npm install recharts lucide-react react-router-dom

npm install react-hook-form zod @hookform/resolvers zustand date-fns
```

Install development dependencies:

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

Start the development server:

```bash
npm run dev
```

### Step 1.2 — Configure package scripts

Update the `scripts` section of `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

Keep the other dependencies and configuration generated by Vite.

### Step 1.3 — Create the folder structure

Replace the initial `src` folder structure with:

```text
src/
│
├── assets/
│
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   └── MainLayout.tsx
│   │
│   ├── dashboard/
│   │   ├── SummaryCard.tsx
│   │   ├── MortgageOverview.tsx
│   │   └── CashFlowOverview.tsx
│   │
│   └── common/
│       └── PageTitle.tsx
│
├── pages/
│   ├── Dashboard.tsx
│   ├── FinancialProfile.tsx
│   ├── Mortgages.tsx
│   ├── Income.tsx
│   ├── Expenses.tsx
│   └── Scenarios.tsx
│
├── calculations/
│
├── types/
│
├── data/
│
├── hooks/
│
├── stores/
│
├── utils/
│
├── styles/
│   ├── global.css
│   └── layout.css
│
├── App.tsx
└── main.tsx
```

### Step 1.4 — Create the application entry point

**File: `src/main.tsx`**

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";

import App from "./App";

import "./styles/global.css";
import "./styles/layout.css";

ReactDOM.createRoot(
  document.getElementById("root")!
).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

### Step 1.5 — Create the navigation sidebar

**File: `src/components/layout/Sidebar.tsx`**

```tsx
import { NavLink } from "react-router-dom";

import {
  LayoutDashboard,
  UserRound,
  House,
  Wallet,
  Receipt,
  ChartNoAxesCombined,
} from "lucide-react";

const navigation = [
  {
    label: "Dashboard",
    path: "/",
    icon: LayoutDashboard,
  },
  {
    label: "Financial Profile",
    path: "/profile",
    icon: UserRound,
  },
  {
    label: "Mortgages",
    path: "/mortgages",
    icon: House,
  },
  {
    label: "Income",
    path: "/income",
    icon: Wallet,
  },
  {
    label: "Expenses",
    path: "/expenses",
    icon: Receipt,
  },
  {
    label: "Scenarios",
    path: "/scenarios",
    icon: ChartNoAxesCombined,
  },
];

export default function Sidebar() {
  return (
    <aside className="sidebar">
      <div className="sidebar-brand">
        <div className="brand-icon">M</div>

        <div>
          <h2>Mortgage Planner</h2>
          <span>Financial Simulator</span>
        </div>
      </div>

      <nav className="sidebar-navigation">
        <p className="navigation-heading">
          WORKSPACE
        </p>

        {navigation.map((item) => {
          const Icon = item.icon;

          return (
            <NavLink
              key={item.path}
              to={item.path}
              end={item.path === "/"}
              className={({ isActive }) =>
                isActive
                  ? "navigation-link active"
                  : "navigation-link"
              }
            >
              <Icon size={19} />

              <span>{item.label}</span>
            </NavLink>
          );
        })}
      </nav>

      <div className="sidebar-footer">
        <span>Mortgage & Financial Planning</span>
        <span>Version 1.0</span>
      </div>
    </aside>
  );
}
```

### Step 1.6 — Create the header

**File: `src/components/layout/Header.tsx`**

```tsx
import { Bell, Search } from "lucide-react";

export default function Header() {
  return (
    <header className="header">
      <div className="header-search">
        <Search size={18} />

        <input
          type="text"
          placeholder="Search your finances..."
          aria-label="Search your finances"
        />
      </div>

      <div className="header-actions">
        <button
          className="icon-button"
          aria-label="Notifications"
        >
          <Bell size={19} />
        </button>

        <div className="profile-avatar">
          U
        </div>
      </div>
    </header>
  );
}
```

### Step 1.7 — Create the main layout

**File: `src/components/layout/MainLayout.tsx`**

```tsx
import { Outlet } from "react-router-dom";

import Sidebar from "./Sidebar";
import Header from "./Header";

export default function MainLayout() {
  return (
    <div className="app-layout">
      <Sidebar />

      <div className="main-container">
        <Header />

        <main className="main-content">
          <Outlet />
        </main>
      </div>
    </div>
  );
}
```

### Step 1.8 — Create the page title component

**File: `src/components/common/PageTitle.tsx`**

```tsx
interface PageTitleProps {
  title: string;
  description: string;
}

export default function PageTitle({
  title,
  description,
}: PageTitleProps) {
  return (
    <div className="page-title">
      <div>
        <h1>{title}</h1>
        <p>{description}</p>
      </div>
    </div>
  );
}
```

### Step 1.9 — Create the dashboard summary card

**File: `src/components/dashboard/SummaryCard.tsx`**

```tsx
interface SummaryCardProps {
  title: string;
  value: string;
  description: string;
  icon: React.ReactNode;
}

export default function SummaryCard({
  title,
  value,
  description,
  icon,
}: SummaryCardProps) {
  return (
    <div className="summary-card">
      <div className="summary-card-top">
        <span>{title}</span>

        <div className="summary-card-icon">
          {icon}
        </div>
      </div>

      <h2>{value}</h2>

      <p>{description}</p>
    </div>
  );
}
```

### Step 1.10 — Create the mortgage overview

**File: `src/components/dashboard/MortgageOverview.tsx`**

```tsx
interface Mortgage {
  property: string;
  balance: number;
  offset: number;
  interestRate: number;
}

const mortgages: Mortgage[] = [
  {
    property: "Property 1",
    balance: 680000,
    offset: 200000,
    interestRate: 6.09,
  },
  {
    property: "Investment Property",
    balance: 700000,
    offset: 50000,
    interestRate: 6.36,
  },
];

const currencyFormatter = new Intl.NumberFormat(
  "en-AU",
  {
    style: "currency",
    currency: "AUD",
    maximumFractionDigits: 0,
  }
);

export default function MortgageOverview() {
  return (
    <section className="dashboard-panel">
      <div className="panel-heading">
        <div>
          <h2>Mortgage Overview</h2>
          <p>Your current mortgage positions</p>
        </div>
      </div>

      <div className="mortgage-list">
        {mortgages.map((mortgage) => (
          <div
            className="mortgage-item"
            key={mortgage.property}
          >
            <div className="mortgage-property">
              <h3>{mortgage.property}</h3>

              <span>
                Interest rate: {mortgage.interestRate}%
              </span>
            </div>

            <div className="mortgage-details">
              <div>
                <span>Loan balance</span>
                <strong>
                  {currencyFormatter.format(
                    mortgage.balance
                  )}
                </strong>
              </div>

              <div>
                <span>Offset balance</span>
                <strong>
                  {currencyFormatter.format(
                    mortgage.offset
                  )}
                </strong>
              </div>

              <div>
                <span>Interest-bearing balance</span>
                <strong>
                  {currencyFormatter.format(
                    Math.max(
                      0,
                      mortgage.balance - mortgage.offset
                    )
                  )}
                </strong>
              </div>
            </div>
          </div>
        ))}
      </div>
    </section>
  );
}
```

### Step 1.11 — Create the cash flow overview

**File: `src/components/dashboard/CashFlowOverview.tsx`**

```tsx
export default function CashFlowOverview() {
  const cashFlow = [
    { label: "Employment income", amount: 11000 },
    { label: "Rental income", amount: 3000 },
    { label: "Living expenses", amount: -3500 },
    { label: "Mortgage repayments", amount: -4294 },
    { label: "Other expenses", amount: -1000 },
  ];

  const formatter = new Intl.NumberFormat("en-AU", {
    style: "currency",
    currency: "AUD",
    maximumFractionDigits: 0,
  });

  const surplus = cashFlow.reduce(
    (total, item) => total + item.amount,
    0
  );

  return (
    <section className="dashboard-panel">
      <div className="panel-heading">
        <div>
          <h2>Monthly Cash Flow</h2>
          <p>Illustrative income and expenditure</p>
        </div>
      </div>

      <div className="cash-flow-list">
        {cashFlow.map((item) => (
          <div
            className="cash-flow-item"
            key={item.label}
          >
            <span>{item.label}</span>

            <strong>
              {formatter.format(item.amount)}
            </strong>
          </div>
        ))}
      </div>

      <div className="cash-flow-total">
        <span>Monthly surplus</span>

        <strong>
          {formatter.format(surplus)}
        </strong>
      </div>
    </section>
  );
}
```

### Step 1.12 — Build the dashboard page

**File: `src/pages/Dashboard.tsx`**

```tsx
import {
  Wallet,
  House,
  PiggyBank,
  TrendingUp,
} from "lucide-react";

import PageTitle from "../components/common/PageTitle";
import SummaryCard from "../components/dashboard/SummaryCard";
import MortgageOverview from "../components/dashboard/MortgageOverview";
import CashFlowOverview from "../components/dashboard/CashFlowOverview";

export default function Dashboard() {
  return (
    <div className="dashboard-page">
      <PageTitle
        title="Financial Dashboard"
        description="An overview of your financial position."
      />

      <div className="summary-grid">
        <SummaryCard
          title="Monthly Income"
          value="$14,000"
          description="Illustrative gross income"
          icon={<Wallet size={20} />}
        />

        <SummaryCard
          title="Mortgage Debt"
          value="$1,380,000"
          description="Total outstanding loans"
          icon={<House size={20} />}
        />

        <SummaryCard
          title="Offset Savings"
          value="$250,000"
          description="Total offset balances"
          icon={<PiggyBank size={20} />}
        />

        <SummaryCard
          title="Monthly Surplus"
          value="$7,206"
          description="Illustrative cash flow"
          icon={<TrendingUp size={20} />}
        />
      </div>

      <div className="dashboard-grid">
        <MortgageOverview />

        <CashFlowOverview />
      </div>
    </div>
  );
}
```

These are demonstration values, not live financial calculations. They will be replaced with actual data as the calculation engine develops.

### Step 1.13 — Create placeholder pages

**File: `src/pages/FinancialProfile.tsx`**

```tsx
import PageTitle from "../components/common/PageTitle";

export default function FinancialProfile() {
  return (
    <PageTitle
      title="Financial Profile"
      description="Manage your employment and financial circumstances."
    />
  );
}
```

**File: `src/pages/Mortgages.tsx`**

```tsx
import PageTitle from "../components/common/PageTitle";

export default function Mortgages() {
  return (
    <PageTitle
      title="Mortgages"
      description="Manage your properties, mortgages and offset accounts."
    />
  );
}
```

**File: `src/pages/Income.tsx`**

```tsx
import PageTitle from "../components/common/PageTitle";

export default function Income() {
  return (
    <PageTitle
      title="Income"
      description="Manage employment, rental and other income."
    />
  );
}
```

**File: `src/pages/Expenses.tsx`**

```tsx
import PageTitle from "../components/common/PageTitle";

export default function Expenses() {
  return (
    <PageTitle
      title="Expenses"
      description="Manage your recurring and irregular expenses."
    />
  );
}
```

**File: `src/pages/Scenarios.tsx`**

```tsx
import PageTitle from "../components/common/PageTitle";

export default function Scenarios() {
  return (
    <PageTitle
      title="Financial Scenarios"
      description="Compare different financial projections."
    />
  );
}
```

### Step 1.14 — Configure application routing

**File: `src/App.tsx`**

```tsx
import { Routes, Route } from "react-router-dom";

import MainLayout from "./components/layout/MainLayout";

import Dashboard from "./pages/Dashboard";
import FinancialProfile from "./pages/FinancialProfile";
import Mortgages from "./pages/Mortgages";
import Income from "./pages/Income";
import Expenses from "./pages/Expenses";
import Scenarios from "./pages/Scenarios";

export default function App() {
  return (
    <Routes>
      <Route element={<MainLayout />}>
        <Route path="/" element={<Dashboard />} />

        <Route
          path="/profile"
          element={<FinancialProfile />}
        />

        <Route
          path="/mortgages"
          element={<Mortgages />}
        />

        <Route path="/income" element={<Income />} />

        <Route
          path="/expenses"
          element={<Expenses />}
        />

        <Route
          path="/scenarios"
          element={<Scenarios />}
        />
      </Route>
    </Routes>
  );
}
```

### Step 1.15 — Add global styling

**File: `src/styles/global.css`**

```css
* {
  box-sizing: border-box;
}

:root {
  font-family: Inter, Arial, sans-serif;
  color: #1e293b;
  background: #f5f7fb;

  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

button,
input,
select,
textarea {
  font: inherit;
}

button {
  cursor: pointer;
}

a {
  color: inherit;
  text-decoration: none;
}

h1,
h2,
h3,
p {
  margin-top: 0;
}
```

### Step 1.16 — Style the application layout

**File: `src/styles/layout.css`**

```css
.app-layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 250px;
  min-width: 250px;
  background: #172033;
  color: white;
  display: flex;
  flex-direction: column;
  padding: 28px 18px;
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 48px;
}

.brand-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: #3478f6;
  display: grid;
  place-items: center;
  font-weight: 700;
  font-size: 20px;
}

.sidebar-brand h2 {
  font-size: 15px;
  margin: 0 0 4px;
}

.sidebar-brand span {
  font-size: 11px;
  color: #aebbd0;
}

.navigation-heading {
  font-size: 10px;
  letter-spacing: 1px;
  color: #8290a8;
  margin: 0 0 14px 10px;
}

.sidebar-navigation {
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.navigation-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 7px;
  color: #c5cedd;
  font-size: 13px;
  transition: background 0.2s ease;
}

.navigation-link:hover {
  background: #27364e;
}

.navigation-link.active {
  background: #3478f6;
  color: white;
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: 7px;
  margin-top: auto;
  padding: 15px 5px 0;
  color: #8290a8;
  font-size: 10px;
}

.main-container {
  flex: 1;
  min-width: 0;
}

.header {
  height: 75px;
  padding: 0 35px;
  background: white;
  border-bottom: 1px solid #e7eaf0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header-search {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #8994a6;
}

.header-search input {
  border: none;
  outline: none;
  width: 250px;
  color: #1e293b;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 20px;
}

.icon-button {
  border: none;
  background: transparent;
  color: #64748b;
}

.profile-avatar {
  width: 36px;
  height: 36px;
  background: #e7efff;
  color: #3478f6;
  display: grid;
  place-items: center;
  border-radius: 50%;
  font-weight: 600;
}

.main-content {
  padding: 35px;
  max-width: 1600px;
  margin: 0 auto;
}

.page-title {
  display: flex;
  justify-content: space-between;
  margin-bottom: 30px;
}

.page-title h1 {
  font-size: 25px;
  margin-bottom: 7px;
}

.page-title p {
  font-size: 13px;
  color: #8490a3;
  margin-bottom: 0;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 25px;
}

.summary-card,
.dashboard-panel {
  background: white;
  border: 1px solid #e8ebf1;
  border-radius: 11px;
  padding: 22px;
}

.summary-card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #778399;
  font-size: 12px;
}

.summary-card-icon {
  display: grid;
  place-items: center;
  color: #3478f6;
  background: #edf3ff;
  border-radius: 9px;
  width: 39px;
  height: 39px;
}

.summary-card h2 {
  font-size: 25px;
  margin: 20px 0 8px;
}

.summary-card p {
  font-size: 11px;
  color: #8994a6;
  margin-bottom: 0;
}

.dashboard-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 20px;
}

.panel-heading {
  margin-bottom: 25px;
}

.panel-heading h2 {
  font-size: 16px;
  margin-bottom: 6px;
}

.panel-heading p {
  font-size: 12px;
  color: #8994a6;
  margin-bottom: 0;
}

.mortgage-list {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.mortgage-item {
  border-bottom: 1px solid #edf0f4;
  padding-bottom: 20px;
}

.mortgage-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.mortgage-property h3 {
  font-size: 13px;
  margin-bottom: 6px;
}

.mortgage-property span {
  color: #8994a6;
  font-size: 11px;
}

.mortgage-details {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 18px;
}

.mortgage-details div {
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.mortgage-details span {
  font-size: 10px;
  color: #8994a6;
}

.mortgage-details strong {
  font-size: 13px;
}

.cash-flow-list {
  display: flex;
  flex-direction: column;
  gap: 17px;
}

.cash-flow-item,
.cash-flow-total {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 12px;
}

.cash-flow-item span {
  color: #778399;
}

.cash-flow-total {
  border-top: 1px solid #e8ebf1;
  margin-top: 22px;
  padding-top: 18px;
  font-weight: 700;
}

@media (max-width: 1100px) {
  .summary-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .dashboard-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 700px) {
  .sidebar {
    width: 65px;
    min-width: 65px;
    padding: 20px 10px;
  }

  .sidebar-brand {
    justify-content: center;
  }

  .sidebar-brand > div:last-child,
  .navigation-heading,
  .navigation-link span,
  .sidebar-footer {
    display: none;
  }

  .navigation-link {
    justify-content: center;
    padding: 12px 5px;
  }

  .header {
    padding: 0 15px;
  }

  .header-search input {
    width: 140px;
  }

  .main-content {
    padding: 20px 14px;
  }

  .summary-grid {
    grid-template-columns: 1fr;
  }

  .mortgage-details {
    grid-template-columns: 1fr;
  }
}
```

### Step 1.17 — Test the application

Run:

```bash
npm run dev
```

Check that:

- The dashboard loads.
- The sidebar appears.
- All six navigation links work.
- The active navigation item changes.
- The summary cards display correctly.
- Mortgage information appears.
- Monthly cash flow calculates correctly.
- The layout adapts to narrower screens.

The expected illustrative monthly surplus is **$7,206**.
