# DonePaid — Digital Financial Manager

**DonePaid** is a web-based personal finance dashboard prototype designed to help users monitor multiple bank saving accounts, manage a digital e-wallet (`DonePaid Pocket`), and track categorized daily expenses in one unified interface.

---

## Features Included

### 1. Authentication & Interactive Sign-In (`index.html`)
- **Interactive Desk Lamp Toggle**: Pull-cord desk lamp animation that switches the workspace lighting before signing in.
- **Account Access**:
  - **Sign In** using a demo account (with one-click **Auto-Fill**) or a registered user account.
  - **Sign Up** tab to register new accounts stored locally via `localStorage`.
  - **Forgot Password** flow allowing registered users to update their password.
  - Session handling via `sessionStorage` with logout support across all pages.

### 2. Financial Overview Dashboard (`dashboard.html`)
- **Personalized Welcome Header**: Greets the logged-in user based on active session data.
- **Summary Metric Cards**: Displays overview highlights for total bank savings, e-wallet balance, monthly expenses, and savings rate.
- **6-Month Savings Growth vs. Expenses Chart**: Interactive bar chart built with `Chart.js` comparing monthly savings against monthly expenses.
- **Wallets & Accounts Snapshot**: Quick overview of connected bank accounts and the DonePaid E-Wallet with direct navigation shortcuts.

### 3. Savings Accounts & E-Wallet Management (`accounts.html`)
- **View Filter**: Switch between **All**, **3 Saving Banks**, and **E-Wallet Only**.
- **Connected Bank Saving Accounts**:
  - Displays connected saving accounts (Maybank, CIMB Bank, Bank Islam) with target progress bars and direct links to online banking portals.
  - **+ Link Bank Account Modal**: Allows users to link additional bank saving accounts and dynamically render new account cards.
- **DonePaid E-Wallet (`DonePaid Pocket`)**:
  - Supports instant **Quick Top-Up** actions and interactive **Transfer** and **Scan QR** modals.
  - Updates the e-wallet balance, displays status notifications, and logs recent transactions into the activity table.

### 4. Daily Expenses Tracker & Analytics (`expenses.html`)
- **Search & Filter Controls**: Filter expense records by keyword, **Category** (`Food & Dining`, `Transport & Toll`, `Bills & Utilities`, `Groceries & Daily`), and **Payment Source** (`E-Wallet`, `Bank Savings`), with a **Reset** option.
- **Dynamic Summary Badges**: Updates visible item count and filtered expense totals in real time.
- **Spending by Category Pie Chart**: Interactive `Chart.js` pie chart with custom data labels displaying amounts and percentages per category, paired with a highest-spending category indicator.

---

## Instructions to Test Login

1. Open the live GitHub Pages URL (or open `index.html` in a web browser).
2. *(Optional)* Click the **pull cord** on the desk lamp to turn on the workspace light.
3. Sign in using the **Demo Account**:
   - **Email / Username:** `user1234@donepaid.app`
   - **Password:** `donepaid123`
   - *(Tip: Click **Auto-Fill** inside the Demo Account panel to fill in both fields automatically.)*
4. Click **Sign In** to access `dashboard.html`.
5. *(Optional)* To test registration, switch to the **Sign Up** tab, create an account (minimum 6-character password), and sign in with the new credentials.
6. Navigate across **Dashboard**, **Savings & E-Wallet**, and **Expenses** using the top navigation bar, or click **Logout** to return to `index.html`.

---

## Frameworks & Libraries Used

- **HTML5 & CSS3**: Semantic markup, CSS custom properties (`:root`), responsive layout, and dark glassmorphism styling.
- **Bootstrap 5.3.3**: Responsive grid system, sticky navbar, cards, modals, form controls, badges, progress bars, and tables.
- **Chart.js 4.4.3**: Data visualization for the 6-month bar chart (`dashboard.html`) and spending-by-category pie chart    (`expenseshtml`).
- **Google Fonts**: `IBM Plex Sans` and `Inter`.
- **Web Storage API (`sessionStorage` & `localStorage`)**: Client-side session management and user registration persistence.