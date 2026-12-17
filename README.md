# TokenWise
**AI Workload Analysis and Cost Optimization Platform**

TokenWise is a React and TypeScript web app for organizing AI/LLM workloads and understanding their monthly token usage. Describe the models and workloads you use, then review a local summary of requests and input/output token volume.

> **Current scope:** The app provides workload intake, browser-based persistence, validation, and token-usage summaries. Provider pricing comparisons and cost-saving recommendations are not yet connected to the interface.

## Problem statement

AI workloads can span multiple providers, models, and task types, making usage difficult to understand and optimize. TokenWise provides a single place to describe those workloads and see their combined monthly request and token volumes, as a foundation for informed cost analysis.

## Key features

- Add, edit, remove, reset, or load example AI workloads.
- Record a workload's provider, model, task type, quality requirement, monthly requests, and average input/output tokens.
- Capture repeated-input and batch-eligible percentages for each workload.
- Validate workload inputs before generating a report.
- Review monthly request totals, input/output token totals, overall token volume, and per-workload usage.
- Save workload details in the current browser using `localStorage`.
- Choose from providers including OpenAI, Anthropic, Google Gemini, Mistral, DeepSeek, and hosted open-weight models.

## Technologies

- React 19
- TypeScript 6
- Vite 8
- Lucide React
- CSS
- npm

## Project structure

```text
tokenwise/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   ├── components/
│   │   └── Navbar.tsx
│   ├── data/
│   │   └── providers.ts
│   ├── types/
│   │   ├── pricing.ts
│   │   └── workload.ts
│   ├── utils/
│   │   └── costEngine.ts
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Installation

Requirements: [Node.js](https://nodejs.org/) and npm.

From the project directory, install the locked dependencies:

```bash
npm ci
```

## Run locally

Start the Vite development server:

```bash
npm run dev
```

Open the local URL printed by Vite (by default, <http://localhost:5173>).

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Screenshots

Screenshots are not included yet. Add captures to a `screenshots/` directory and replace these placeholders:

- **Landing page:** _Screenshot to be added._
- **Workload workspace and analysis report:** _Screenshot to be added._
