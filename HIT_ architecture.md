# HIT Expense Tracker – System Architecture

## 1. Project Overview

HIT Expense Tracker is a web-based application developed to manage personal expenses and income. It helps users track their daily transactions, manage budgets, view financial reports and understand their spending habits.

The application also includes AI-based features such as receipt scanning, quick transaction entry and monthly financial insights.

## 2. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Vite |
| UI Design | Tailwind CSS, shadcn/ui |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT, bcrypt |
| AI Integration | AI API |
| File Storage | Cloudinary |
| Charts | Recharts |
| Version Control | Git, GitHub |
| Deployment | Vercel, Render |

## 3. System Architecture

The HIT Expense Tracker follows a three-tier architecture.

### Presentation Layer
- User interface
- Login and registration
- Dashboard
- Transaction management
- Budget management
- Reports and charts
- AI assistant

### Application Layer
- API handling
- User authentication
- Transaction processing
- Budget calculations
- AI service integration
- Business logic

### Data Layer
- PostgreSQL database
- User information
- Wallet details
- Transaction records
- Budget information
- Group expenses

## 4. Architecture Diagram

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Node.js and Express Backend]
    C --> D[Authentication]
    C --> E[Business Logic]
    E --> F[Prisma ORM]
    F --> G[(PostgreSQL Database)]
    E --> H[AI API]
    E --> I[Cloudinary Storage]
```

## 5. Frontend Architecture

The frontend is developed using React.js and TypeScript.

Main modules:

- Authentication Module
- Dashboard Module
- Wallet Management
- Transaction Management
- Category Management
- Budget Management
- Reports and Analytics
- AI Assistant
- Group Expense Management

The frontend communicates with the backend through REST APIs.

## 6. Backend Architecture

The backend is developed using Node.js and Express.js.

Main modules:

- Authentication and Authorization
- User Management
- Wallet Management
- Transaction Management
- Budget Management
- AI Integration
- Group Expense Management
- Report Generation

The backend validates user requests, processes business logic and communicates with the database.

## 7. Database Architecture

PostgreSQL is used to store application data. Prisma ORM is used to communicate with the database.

Main database entities:

- User
- Wallet
- Transaction
- Category
- Budget
- Group
- Group Member
- Shared Expense

Each user's financial information is managed separately using user-based access control.

## 8. AI Integration Architecture

AI features are integrated through an external AI API.

Main AI features:

1. **Receipt Scanning:** Extracts transaction information from receipt images.
2. **AI Quick Add:** Converts natural-language input into transaction details.
3. **Category Suggestion:** Suggests suitable transaction categories.
4. **Monthly Insights:** Provides a summary of spending patterns.
5. **AI Chatbot:** Answers questions about the user's financial information.

AI-generated transaction details are reviewed by the user before saving.

## 9. Authentication and Security

The application uses JWT-based authentication.

Security features:

- Password hashing using bcrypt.
- Access token and refresh token.
- Protected API routes.
- User-based data access.
- Input validation.
- Environment variables for sensitive credentials.

## 10. Deployment Architecture

The project uses GitHub for source code management.

- Frontend: Vercel
- Backend: Render
- Database: PostgreSQL hosted on Neon or Supabase
- Image Storage: Cloudinary
- AI Service: External AI API

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Vercel]
    B --> D[Render]
    C --> D
    D --> E[(PostgreSQL)]
    D --> F[AI API]
    D --> G[Cloudinary]
```

## 11. Conclusion

The HIT Expense Tracker is designed to provide a simple and efficient way to manage personal finances. By combining React.js, Node.js, PostgreSQL and AI integration, the application helps users manage transactions, monitor budgets and understand their spending activities through a single platform.