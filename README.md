# Mortgage & Financial Planning Simulator

A React and TypeScript web application for modelling mortgages, offset accounts, household cash flow and long-term financial scenarios in Australia.

The project is being developed as a portfolio application, with an emphasis on clear financial calculations, reusable frontend architecture and interactive data visualisations.

> **Project status:** Early development. The initial dashboard and application structure are the first implementation milestone. The remaining features are planned and will be added incrementally.

## Overview

The simulator is intended to let users create a financial profile and explore how changes to income, expenses, mortgage interest rates and repayments may affect their financial position over time.

Planned capabilities include:

- Multiple employment and income sources.
- Australian income tax estimates, including the Medicare levy and applicable HELP repayments.
- Employer superannuation estimates.
- Multiple properties, mortgages and offset accounts.
- Mortgage repayment and amortisation calculations.
- Interest savings from offset balances and additional repayments.
- Living expenses, rental income, property expenses and monthly cash flow.
- Automatic allocation of surplus cash to an offset account.
- Scenario modelling for interest-rate, income and employment changes.
- Financial projections, mortgage-free estimates and key milestones.
- Interactive charts and comparisons between scenarios.

## Technology stack

| Technology | Purpose |
| --- | --- |
| React | User interface and component architecture |
| TypeScript | Typed application logic and financial data models |
| Vite | Development server and build tooling |
| CSS | Styling and responsive layouts |
| Recharts | Financial charts and data visualisations |
| React Router | Client-side navigation |
| Lucide React | Interface icons |
| React Hook Form | Form state and validation workflows |
| Zod | Schema validation |
| Zustand | Shared application state, when required |
| date-fns | Date and period utilities |
| Vitest | Unit and component testing |
| React Testing Library | Testing user-facing component behaviour |
| Playwright | End-to-end testing (planned) |

The first version is intended to be frontend-only. A backend, database, authentication and cloud synchronisation may be considered after the core simulator is working.

## Getting started

### Prerequisites

- Node.js (a current LTS release is recommended)
- npm
- Git

### Installation

Create the Vite project with the React and TypeScript template:

```bash
npm create vite@latest mortgage-financial-simulator -- --template react-ts
cd mortgage-financial-simulator
npm install
```

Install the application dependencies:

```bash
npm install recharts lucide-react react-router-dom
npm install react-hook-form zod @hookform/resolvers zustand date-fns
```

Install the testing dependencies:

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

Start the development server:

```bash
npm run dev
```

Vite will print the local development URL in the terminal (usually `http://localhost:5173`).

### Available scripts

The project is intended to use the following scripts in `package.json`:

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

Run a production build with:

```bash
npm run build
```

Run the test suite once with:

```bash
npm run test:run
```

## Planned application structure

The codebase is expected to grow into a structure similar to the following:

```text
src/
├── assets/
├── components/
│   ├── common/
│   ├── dashboard/
│   └── layout/
├── calculations/
├── data/
├── hooks/
├── pages/
├── stores/
├── styles/
├── types/
├── utils/
├── App.tsx
└── main.tsx
```

Financial calculations should live in standalone TypeScript modules under `calculations/`, rather than being embedded in React components. Components should focus on presenting data and collecting user input.

## Development roadmap

The project is planned in the following stages:

1. **Project setup and dashboard foundation** — Vite, TypeScript, application structure, navigation and dashboard layout.
2. **Financial profile and employment** — multiple employment sources, income frequencies, salary calculations and income growth.
3. **Australian tax calculator** — progressive tax brackets, Medicare levy, HELP repayments and employer superannuation estimates.
4. **Mortgage and offset engine** — multiple mortgages, offset accounts, repayments, interest calculations and amortisation schedules.
5. **Income, expenses and cash flow** — rental income, living expenses, mortgage payments, monthly surplus and offset contributions.
6. **Financial projections and scenarios** — interest-rate changes, salary changes, employment interruptions and what-if modelling.
7. **Dashboard visualisations and testing** — charts, scenario comparisons, financial milestones and automated tests.
8. **Persistence and deployment** — local storage, CSV export, responsive refinement and deployment. Backend integration can be considered separately.

## Calculation and modelling principles

- Use Australian dollars (AUD) throughout the application.
- Use Australian financial years for tax calculations.
- Make assumptions such as interest rates, repayment frequencies and projection periods configurable.
- Use monthly periods for long-term projections, while allowing daily interest accrual where mortgage accuracy requires it.
- Store monetary values in integer cents where practical to reduce floating-point rounding errors.
- Keep tax, mortgage, offset, income and projection calculations independently testable.
- Clearly distinguish estimates and assumptions from actual financial or lender figures.

## Testing

Unit tests should cover the calculation modules before they are integrated into the interface. Important cases include:

- Mortgage repayments and amortisation.
- Interest saved through an offset account.
- Additional repayments and changes to interest rates.
- Income calculations across different pay frequencies.
- Tax estimates at and around tax-bracket thresholds.
- Monthly cash-flow totals and surplus allocation.
- Projection behaviour under optimistic, baseline and pessimistic assumptions.

Component tests should verify form behaviour, validation, navigation and the display of calculated results. End-to-end tests can be added once the main user journeys are implemented.

## Financial information disclaimer

This application is an educational and portfolio project. Its outputs are estimates based on user-entered information and configurable assumptions. It is not financial, tax, legal or lending advice, and it does not replace calculations or advice from a qualified professional or lender. Tax rules, thresholds, rates and government policies can change and should be checked against current official sources before relying on any estimate.

## Development guide

A separate development guide contains the staged implementation plan, hints and available source-code examples:

- `Mortgage_Financial_Planning_Simulator_Guide.md`

## License

No licence has been specified yet. Add a licence before permitting reuse, modification or distribution by others.
