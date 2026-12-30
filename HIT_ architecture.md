                                    HIT Expense Tracker – System Architecture


                                   ┌──────────────────────────┐
                                   │            USER          │
                                   └────────────┬─────────────┘
                                                │
                                                ▼
                                   ┌──────────────────────────┐
                                   │       REACT.JS FRONTEND  │
                                   └────────────┬─────────────┘
                                                │
                                                ▼
                                   ┌──────────────────────────┐
                                   │   NODE.JS + EXPRESS API  │
                                   └────────────┬─────────────┘
                                                │
                                                ▼
                                   ┌──────────────────────────┐
                                   │      AUTHENTICATION &    │
                                   │        VALIDATION        │
                                   └────────────┬─────────────┘
                                                │
                                                ▼
                                   ┌──────────────────────────┐
                                   │    BACKEND PROCESSING    │
                                   └────────────┬─────────────┘
                                                │
                                       ┌────────┴────────┐
                                       ▼                   ▼
                              ┌──────────────────┐  ┌──────────────────┐
                              │    POSTGRESQL    │  │ AI INTEGRATION   │
                              │     DATABASE     │  │                  │
                              │                  │  │ • Receipt Scan   │
                              │                  │  │ • AI Insights    │
                              │                  │  │ • Chatbot        │
                              └────────┬─────────┘  └────────┬─────────┘
                                        │                     │
                                        └──────────┬──────────┘
                                                   ▼
                                        ┌──────────────────────────┐
                                        │       API RESPONSE       │
                                        └────────────┬─────────────┘
                                                     │
                                                     ▼
                                        ┌──────────────────────────┐
                                        │    USER DASHBOARD        │
                                        └──────────────────────────┘



1. Architecture Overview 
HIT Expense Tracker is an AI-powered web application developed to manage personal income and expenses. The system follows a Three-Tier Architecture, which separates the application into Presentation Layer, Application Layer and Data Layer.

2. Presentation Layer (Frontend)
The frontend is developed using React.js, TypeScript and Tailwind CSS.

Responsibilities:
- User registration and login.
- Display dashboard and financial reports.
- Manage income and expenses.
- Manage wallets and budgets.
- Provide AI receipt scanning and chatbot interface.
- 
3. Application Layer (Backend)
The backend is developed using Node.js and Express.js. It handles business logic and communication between frontend and database.

Main Modules:
- Authentication Management
- Wallet and Category Management
- Transaction Management
- Budget Management
- Dashboard Management
- AI Integration
- Group Expense Management
- CSV Export
4. Data Layer (Database)
PostgreSQL is used to store and manage application data. Prisma ORM is used for database communication.

Main Tables:
- User
- Wallet
- Category
- Transaction
- Budget
- RecurringRule
- Group
- GroupMember
- SharedExpense
- ExpenseSplit
5. AI Integration
The system integrates an external AI provider such as OpenAI, Claude or Gemini.

AI functionalities include:
- Receipt scanning and data extraction.
- Natural language expense entry.
- Automatic category suggestions.
- Monthly spending insights.
- AI financial chatbot.
Cloudinary is used to store receipt images.

6. Security
The application uses the following security mechanisms:
- bcrypt for password hashing.
- JWT for user authentication.
- Zod for data validation.
- Rate limiting for API protection.
- User-level authorization for data privacy.
  
7. Deployment
The application uses cloud-based deployment services.
Component	Technology
Frontend	Vercel
Backend	Render
Database	Neon / Supabase
Image Storage	Cloudinary
Source Control	GitHub

9. System Workflow
10. User accesses the application through the frontend.
11. Frontend sends requests to the backend API.
12. Backend validates and processes the requests.
13. Database stores or retrieves the required information.
14. AI services process receipt images and financial queries when required.
15. Backend sends the response to the frontend.
16. Frontend displays the updated financial information.
