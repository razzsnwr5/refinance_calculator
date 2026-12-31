# 🏦 Refinance Calculator

> 💡 Estimate your potential savings when refinancing your home loan.

[![GitHub stars](https://img.shields.io/github/stars/razzsnwr5/refinance_calculator?style=social)](https://github.com/razzsnwr5/refinance_calculator/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/razzsnwr5/refinance_calculator?style=social)](https://github.com/razzsnwr5/refinance_calculator/network/members)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

---

## 📸 Screenshots

<!-- Add your screenshot images here, e.g.:
![Calculator Stage 1](./assets/screenshots/stage1.png)
![Calculator Stage 2](./assets/screenshots/stage2.png)
-->

## ✨ Features

- 📊 **Instant savings estimate** – See how much you could save per year
- 📱 **Mobile responsive** – Works on desktop and mobile devices
- 🏠 **Owner-occupied & Investment** – Supports both loan types
- 💰 **P & I and Interest-only** – Choose your repayment type
- 🔄 **One-click reset** – Clear all inputs and start over
- ⚡ **Real-time validation** – Input validation with helpful error messages

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| 🌐 HTML5 | Markup and structure |
| 🎨 CSS3 | Styling and layout |
| ⚡ jQuery 3.6.4 | Interactivity and calculations |

## 🚀 Live Demo

Coming soon – deploy via GitHub Pages or any static host.

---

## 📥 Installation

Clone the project

```bash
git clone https://github.com/razzsnwr5/refinance_calculator.git
```

Go to the project directory

```bash
cd refinance_calculator
```

Open in your code editor

```bash
code .
```

Run the project

> Open `index.html` in your browser, or use the **Go Live** extension in VS Code.

---

## 📝 Usage

1. **Enter your current loan details:**
   - Current property value
   - Current home loan balance
   - Home loan type (Owner-occupied / Investment)
   - Repayment type (P & I / Interest only)
   - Current interest rate
   - Remaining loan term

2. **Click 🧮 Calculate** to see your potential savings.

3. **View results:**
   - Estimated monthly repayment at current interest rate
   - Estimated monthly repayment if you refinance
   - Yearly savings estimate

4. **Click 🔄 Reset** to clear the form and start over.

---

## 🧮 Calculation Logic

- **LVR (Loan to Value Ratio):** `(home loan value / property value) × 100`
- **Average Interest Rate:** Based on loan type, repayment type, and LVR tier
- **Monthly Repayment:** Calculated using the standard amortization formula
- **Yearly Savings:** `(current monthly repayment − refinance monthly repayment) × 12`

---

## 🏷️ Releases & Tags

| Tag | Commit | Description |
|-----|--------|-------------|
| 🏷️ `v1.0.0` | `232b789` | Initial calculator form |
| 🏷️ `v1.1.0` | `f292572` | Calculation logic implemented |
| 🏷️ `v1.2.0` | [latest release](https://github.com/razzsnwr5/refinance_calculator/releases/tag/v1.2.0) | Modern UI and animated 404 page |

[View all releases](https://github.com/razzsnwr5/refinance_calculator/releases)

---

## 📄 License

This project is licensed under the MIT License.

---

Made with ❤️ for easier home loan refinancing decisions.
