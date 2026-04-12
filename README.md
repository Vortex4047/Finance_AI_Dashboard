<div align="center">
  <h1>🚀 Finance Mentor AI</h1>
  <p>A comprehensive, client-side personal finance management web application built for Indian users, featuring real-time tracking, beautiful UI, and an AI-powered local chat assistant.</p>

  [![React](https://img.shields.io/badge/React-19.2.3-blue.svg?style=for-the-badge&logo=react)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.8.2-blue.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
  [![Vite](https://img.shields.io/badge/Vite-6.2.0-purple.svg?style=for-the-badge&logo=vite)](https://vitejs.dev/)
  [![Ollama](https://img.shields.io/badge/AI-Ollama-black.svg?style=for-the-badge&logo=ollama)](https://ollama.ai/)
</div>

---

## ✨ Overview

**Finance Mentor AI** is a fully functional, production-ready personal finance app with a focus on data privacy and holistic financial management. 
- **Zero Privacy Risk**: All data stays entirely in your browser using `localStorage`.
- **Local AI Context**: Chat with an AI Mentor regarding your personal spending seamlessly, backed by local LLMs via Ollama. No expensive API keys!
- **Indian Financial Ecosystem**: Tailored for the Indian market—incorporating INR formatting, tax comparisons (Old vs. New regimes), and common Indian merchants.

## 🌟 Key Features
- 📊 **Dashboard & Analytics**: Recharts integrated AreaCharts, BarCharts, and radial components.
- 💬 **AI Mentor**: Context-aware chat powered by an integrated local endpoint (`http://localhost:11434/v1`).
- 💰 **Planning & Budgets**: Create savings goals, establish budgets, monitor contributions, and get smart alerts.
- 📈 **Investments & Net Worth**: Keep a close eye on stocks, crypto, ETFs, your debt tracker, and EMI schedules.
- 📄 **Export / Import**: Generate fully standalone HTML reports of your finances and seamlessly export CSV details.
- 🎨 **Premium UI**: Framer Motion transitions, responsive Glassmorphism design, floating parallax blobs, and dark/light modes.

## 🏗 System Architecture

The following graph outlines the client-side data flow and integration inside **Finance Mentor AI**:

```mermaid
graph TD
    classDef ui fill:#1e5a8e,stroke:#fff,stroke-width:2px,color:#fff
    classDef context fill:#06b6d4,stroke:#fff,stroke-width:2px,color:#fff
    classDef ai fill:#a855f7,stroke:#fff,stroke-width:2px,color:#fff
    classDef storage fill:#22c55e,stroke:#fff,stroke-width:2px,color:#fff

    User((User)) -->|Interacts with| App[React Frontend App]:::ui
    App -->|Requests Insights| AIChat[AI Chat Component]:::ai
    App -->|Reads/Writes| Context[React Context Providers]:::context
    Context -->|Persists Data| LocalStorage[(Browser LocalStorage)]:::storage
    
    subgraph Data Flow
        Context -->|FinanceContext| FinanceState(Budgets & Txns)
        Context -->|CurrencyContext| CurrencyState(INR formatting)
        Context -->|ThemeContext| ThemeState(Dark/Light)
    end
    
    subgraph AI Integration
        AIChat -->|Generates prompt w/ Context| GeminiService[Gemini/Ollama Service]:::ai
        GeminiService -.->|POST /api/chat| Ollama[Local Ollama LLM]:::ai
    end

    FinanceState --> LocalStorage
    ThemeState --> LocalStorage
```

## 💻 Tech Stack

| Domain | Technology |
|---|---|
| **Core** | React 19.2.3, TypeScript 5.8 |
| **Styling** | Tailwind CSS 3.4.17 (Glassmorphism, Neumorphism) |
| **Animation/Charts** | Framer Motion & Recharts |
| **State Management** | Context API |
| **Routing** | React Router v7 |
| **AI Integration** | Ollama local endpoint integration |

## 🚀 Getting Started

### Prerequisites
- **Node.js** >= 18.0.0
- **npm** >= 9.0.0
- *(Optional)* **Ollama**: [Download here](https://ollama.ai) (Run `ollama pull llama3.2` to get the default model).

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

## 🤝 Contributing
Contributions are absolutely welcome. Make sure to check out `CONTRIBUTING.md` before making pull requests.

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.
