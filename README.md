# ChainAegis 🛡️

**ChainAegis** is a premium, high-fidelity Web3 Security Audit & Risk Analytics Dashboard designed for smart contract compliance checking and real-time threat intelligence.

---

## 🌟 Key Features

*   **Executive Risk Overview**: Visual stats showing audited deployments, open vulnerability allocations (Critical, High, Medium, Low), and weekly code analysis metrics mapped in custom SVG charts.
*   **Interactive Audit Report Explorer**: Modular reports for core blockchain assets (e.g. *MiniDEX*, *Nexora NFT*, *LendingVault*). Features a filterable severity index and side-by-side vulnerable vs. secured code comparisons.
*   **Live Contract Risk Simulator**: Static analysis playground allowing developers to paste draft Solidity contracts, compile them on mock VMs, run static signature detectors (such as reentrancy detectors), and apply auto-patch mitigations.
*   **Web3 Compliance Center**: Persistent checking interface to verify that protocols meet essential safety guidelines (e.g., access controls, oracle protection, reentrancy guards) with progress state saved in local cache.

---

## ⚙️ Tech Stack

*   **Frontend**: React 18, TypeScript, Vite.
*   **Icons**: Lucide React.
*   **Styling**: Custom HSL dark-theme variable styling with micro-animations and glassmorphism.
*   **Analytics**: Pure SVG components (no external graphing libraries).

---

## 🚀 Getting Started

1.  **Install dependencies**:
    ```bash
    npm install
    ```
2.  **Start development server**:
    ```bash
    npm run dev
    ```
3.  **Build production package**:
    ```bash
    npm run build
    ```
