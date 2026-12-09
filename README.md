# Welth – AI-Powered Personal Finance Management App

Welth is a full-stack personal finance management application for iOS and Android, built with React Native, Expo, and Supabase.

The application aims to simplify personal financial management by bringing account tracking, expense monitoring, budgeting, and AI-powered transaction entry into a single mobile platform.

## Features

- **Account Management** – Manage multiple financial accounts, including cash, bank accounts, savings, and credit cards.
- **Transaction Tracking** – Record income and expenses with categories, descriptions, search, and filtering.
- **AI Receipt Scanning** – Extract transaction details such as amount, category, and description from receipt images using Google Gemini.
- **Voice-Based Transactions** – Convert spoken expense descriptions into structured transaction entries.
- **Monthly Budget Management** – Set monthly spending limits and monitor budget utilization.
- **Financial Dashboard** – Visualize income, expenses, account balances, and spending patterns.
- **CSV Export** – Export transaction records for external analysis.
- **AI Financial Assistant** – Interact with an AI assistant to explore spending patterns.
- **Budget Notifications** – Receive automated budget alerts and personalized weekly financial tips.

## Technology Stack

| Category | Technologies |
|---|---|
| Mobile Development | React Native, Expo SDK 54 |
| Navigation | Expo Router |
| Programming Language | TypeScript |
| Authentication | Clerk |
| Backend & Database | Supabase, PostgreSQL |
| AI Integration | Google Gemini API |
| State Management | Zustand |
| Data Fetching | TanStack Query |
| UI Styling | NativeWind |
| Form Validation | React Hook Form, Zod |

## Application Architecture

The application follows a mobile-first architecture:

1. **Presentation Layer:** React Native components and Expo Router manage the mobile interface and navigation.
2. **Authentication Layer:** Clerk handles user authentication and identity management.
3. **Backend Layer:** Supabase provides database services and Row Level Security.
4. **Data Management:** PostgreSQL stores user profiles, financial accounts, transactions, and budgets.
5. **AI Integration:** Gemini processes receipt images, voice-based transaction inputs, and financial queries.

## Database Design

The application uses PostgreSQL with the following primary entities:

- **Users:** User profiles and currency preferences.
- **Accounts:** Financial accounts and their balances.
- **Transactions:** Income and expense records.
- **Budgets:** Monthly spending limits and alert information.

Row Level Security (RLS) policies help ensure users can access and manage only their own financial records.

## Getting Started

### Prerequisites

- Node.js
- npm
- Expo CLI
- Supabase account
- Clerk account
- Google Gemini API key

### Installation

Clone the repository:

```bash
git clone https://github.com/raja-genai/welth-finance-platform.git
cd welth-finance-platform
```


Configure the Supabase database schema and Clerk third-party authentication integration before running the application.

### Run the Application

```bash
npx expo start -c
```

Use Expo Go, an Android emulator, or an iOS simulator to launch the application, subject to native dependency compatibility.

## Future Enhancements

The following are planned areas for independent development and customization:

- Enhanced financial analytics and interactive visualizations.
- Improved transaction categorization and validation.
- Advanced spending insights and personalized recommendations.
- Additional dashboard customization.
- Improved mobile UI/UX and application performance.



**Project:** Welth – AI-Powered Personal Finance Management App  
**Development Status:** Learning and customization in progress.
