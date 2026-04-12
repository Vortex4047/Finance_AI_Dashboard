<div align="center">
  <h1>🚀 Finance Mentor AI</h1>
  <p>A comprehensive, fully local, client-side personal finance management web application meticulously built for Indian users. Featuring real-time tracking, a stunning glassmorphic UI, and an integrated AI-powered local chat assistant for personalized financial guidance.</p>

  [![React](https://img.shields.io/badge/React-19.2.3-blue.svg?style=for-the-badge&logo=react)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-blue.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
  [![Vite](https://img.shields.io/badge/Vite-6.2.0-purple.svg?style=for-the-badge&logo=vite)](https://vitejs.dev/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.17-38B2AC.svg?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
  [![Ollama](https://img.shields.io/badge/AI-Ollama-black.svg?style=for-the-badge&logo=ollama)](https://ollama.ai/)
</div>

---

## ✨ Overview & Core Philosophy

**Finance Mentor AI** is a fully functional, production-ready personal finance app with a relentless focus on data privacy and holistic financial management. Unlike standard financial apps, it combines traditional money management tools with cutting-edge Local LLM integration.

- 🔒 **Absolute Zero Privacy Risk**: The application operates with a 100% offline, privacy-first mentality. All user data stays entirely and exclusively in your browser using `localStorage`. No cloud syncing, no databases, no data harvesting.
- 🧠 **Local, Free AI Context**: Chat with a highly contextual AI Mentor regarding your personal spending continuously, backed by local LLMs via Ollama. Say goodbye to expensive API keys and privacy policy concerns.
- 🇮🇳 **Tailored for the Indian Financial Ecosystem**: Deeply personalized for the Indian market—incorporating Indian Rupee (INR) formatting, built-in tax comparisons (Old vs. New regimes for FY 2025-26), localized merchants, and contextually accurate AI prompts.

## 🌟 Comprehensive Feature Suite

Finance Mentor AI encompasses over 15 interconnected features spanning the full lifecycle of personal finance management:

### 1. 📊 Main Dashboard & Smart Analytics
- **Financial Pulse Score**: A unique 0–1000 radial scoring gauge reflecting your overall financial health.
- **Visual Trends**: Beautifully mapped spending forecast charts (powered by Recharts) with 7D/30D/3M toggles.
- **Auto-generated Insights**: Get contextual insight cards highlighting top categories and unusual spending behavior based on recent patterns.
- **Daily Spending Widgets & Alerts**: Compact visualization of daily burn rates and alerts when approaching threshold limits.

### 2. 💬 The AI Finance Mentor (Local LLM Integration)
- Context-aware chat powered instantly by your own dynamically generated local endpoint (`http://localhost:11434/v1`).
- The system prompt feeds your real-time snapshot (last 10 transactions, budget health, savings velocity) straight to models like `llama3.2`, ensuring highly personalized and accurate coaching without your data ever leaving the device.

### 3. 💰 Budgeting, Savings & Wallet Management
- **Transactions Management**: Add, sort, group, and actively manage your daily transactions with multi-filter search queries.
- **Responsive Budgets**: Define and visualize your categorized budgets; transactions auto-deduct and trigger visual warnings (Yellow/Red) when crossing thresholds.
- **Goal-oriented Savings**: Assign savings targets with graphical progress bars showing contribution metrics.

### 4. 📈 Advanced Portfolio & Wealth Tracking
- **Multi-Asset Investments**: Log your stocks, crypto, ETFs, and bonds to assess your real-time portfolio distribution and net ROI perfectly aligned.
- **Net Worth Tracker**: Interconnect and map all active assets against your current active liabilities visually.
- **Credit Score Monitor**: Track your CIBIL score trends, complete with factor breakdowns (Payment History, Credit Age, Utility).
- **Comprehensive Debt Strategy**: Implement the avalanche/snowball payoff methods mapping against active loan principals.

### 5. 🛠 Essential Specialized Tools 
- **Indian Tax Planner (FY 2025-26)**: Side-by-side comparison mapping your potential liability under the Old Regime (80C, 80D, HRA deductions) versus the standard New Regime slabs to automatically recommend the optimal path.
- **Interactive EMI Calculator**: Generate deep amortization schedules computing Principal vs. Interest payment breakdowns dynamically.
- **Recurring Transactions & Bills**: Subscription managers highlighting upcoming billing dates.
- **Live Currency Converter**: Global exchange converter built with calculator-like ergonomics.

### 6. 📄 Universal Data Export
- Click-to-generate standalone, printable HTML financial health reports packing your total savings context, transaction summaries, and goals table effortlessly. Raw CSV data exports are also fully supported.

## 🏗 System Architecture

The following graph outlines the client-side data flow and integration inside **Finance Mentor AI**:

```mermaid
graph TD

%% ==== STYLES ====
classDef ui fill:#1e5a8e,stroke:#ffffff,stroke-width:2px,color:#ffffff
classDef context fill:#06b6d4,stroke:#ffffff,stroke-width:2px,color:#ffffff
classDef ai fill:#a855f7,stroke:#ffffff,stroke-width:2px,color:#ffffff
classDef storage fill:#22c55e,stroke:#ffffff,stroke-width:2px,color:#ffffff

%% ==== USER LAYER ====
User((User))

%% ==== FRONTEND LAYER ====
subgraph Frontend Layer
    App[React Frontend Application]:::ui
    UIComp[UI Components (Dashboard, Charts, Forms)]:::ui
    AIChat[AI Chat Interface]:::ai
end

%% ==== STATE MANAGEMENT ====
subgraph State Management Layer
    Context[React Context Providers]:::context
    
    subgraph Context Modules
        FinanceState[Finance Context<br/>(Budgets, Transactions)]
        CurrencyState[Currency Context<br/>(INR Formatting)]
        ThemeState[Theme Context<br/>(Dark / Light Mode)]
    end
end

%% ==== AI LAYER ====
subgraph AI Processing Layer
    PromptEngine[Prompt Builder<br/>(Injects User + Context Data)]:::ai
    OllamaService[Ollama API Service]:::ai
    Ollama[Local LLM via Ollama]:::ai
end

%% ==== STORAGE ====
subgraph Persistence Layer
    LocalStorage[(Browser LocalStorage)]:::storage
end

%% ==== CONNECTIONS ====
User -->|Interacts| App
App --> UIComp
App --> AIChat

App -->|Reads/Writes State| Context
Context --> FinanceState
Context --> CurrencyState
Context --> ThemeState

FinanceState -->|Persist Data| LocalStorage
ThemeState -->|Persist Preferences| LocalStorage

AIChat -->|User Query + Context| PromptEngine
PromptEngine --> OllamaService
OllamaService -->|POST /v1/chat| Ollama
Ollama -->|Response| AIChat
```

### Architecture Highlights
- **State Management**: Three core React Contexts manage global state independently (`FinanceContext`, `CurrencyContext`, `ThemeContext`). Every state mutation actively triggers a persistence call to `localStorage`.
- **Application Routing**: Leveraging React Router v7 with split code loaded through `React.lazy()` + Suspense.
- **Design System**: A striking Glassmorphism + Neumorphism hybrid implemented entirely through Tailwind. Elements feature complex multi-layer parallax scrolling, deep backdrop filtering, and fluid page transitions using Framer Motion. 

## 💻 Technical Stack Overview

| Domain | Technology |
|---|---|
| **Core Framework** | React 19.2.3, TypeScript 5.8, Vite 6.2.0 |
| **Styling & CSS** | Tailwind CSS 3.4.17 (Custom Glassmorphism, Neumorphic variants) |
| **Animation/Charts** | Framer Motion (Page & Parallax interactions) & Recharts (Data Viz) |
| **State Management** | Native React Context API |
| **Routing** | React Router DOM 7.13.0 |
| **AI Integration** | Fetch API to local Ollama Endpoint (`http://localhost:11434/v1`) |
| **Iconography** | Lucide React |

## 🚀 Getting Started

### Prerequisites
- **Node.js**: `>= 18.0.0`
- **npm**: `>= 9.0.0`
- *(Highly Recommended)* **Ollama**: [Download & Install from Ollama.ai](https://ollama.ai) 

If using Ollama, ensure you've pulled a model. We recommend `llama3.2` as a lightweight yet highly capable model.
```bash
ollama pull llama3.2
ollama serve
```

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Vortex4047/pbl-project.git
   cd pbl-project
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser. 

### Building for Production
```bash
npm run build
npm run preview
```
The architecture supports seamless deployment on platforms like Vercel, Netlify, or any static host using the configured settings.

## 🤝 Contributing
Contributions are absolutely welcome! Whether you are squashing bugs or plotting out feature expansions:
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

Make sure to check out `CONTRIBUTING.md` before making pull requests.

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.
