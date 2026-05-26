# School Management System

A modern, secure, responsive, and professional School Management System with separate dashboards and access levels for Principal, Teachers, Registrar, and Students.

## Features

### 1. Authentication & Registration System
- User registration with email verification
- Secure login authentication
- Password encryption
- Role-based access control

### 2. Principal Dashboard
- Register and manage teachers
- Approve/reject teacher applications
- Manage students
- View school reports
- Manage academic sessions
- Manage classes and subjects
- View payment records

### 3. Teacher Application Portal
- Submit teaching position applications
- Upload CV and passport photo
- Principal approval workflow
- Teacher ID assignment

### 4. Registrar Dashboard
- Register new students
- Assign student IDs
- Manage student information
- Print admission slips
- Upload student documents

### 5. Student Dashboard
- View subjects and results
- Download academic records
- Print result slips
- View school notices

### 6. Examination Management System
- Register students for exams
- Enter scores (continuous assessment + exams)
- Auto-calculate grades and positions
- Generate professional report sheets
- Export to PDF and Word

### 7. Payment Integration
- Paystack payment gateway
- Payment verification
- Receipt generation and PDF download

## Technology Stack

### Frontend
- **Framework**: Next.js 14 with TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Headless UI, Radix UI
- **PDF Generation**: pdfkit, jsPDF
- **Word Export**: docx
- **State Management**: React Context API / Zustand
- **HTTP Client**: Axios
- **Deployment**: Vercel

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Authentication**: JWT
- **Database ORM**: Prisma
- **Validation**: Zod
- **Payment**: Paystack API
- **Email**: Nodemailer
- **Deployment**: Heroku

### Database
- **Platform**: Supabase (PostgreSQL)
- **Migrations**: Prisma Migrations
- **Backup**: Supabase automated backups

## Project Structure

```
School-management-system/
├── frontend/              # Next.js frontend application
│   ├── app/              # Next.js app directory
│   ├── components/       # Reusable components
│   ├── pages/            # API routes
│   ├── styles/           # Global styles
│   ├── lib/              # Utilities and helpers
│   ├── public/           # Static assets
│   └── package.json
├── backend/              # Express backend API
│   ├── src/
│   │   ├── routes/       # API routes
│   │   ├── controllers/  # Request handlers
│   │   ├── middleware/   # Custom middleware
│   │   ├── models/       # Database models
│   │   ├── services/     # Business logic
│   │   ├── utils/        # Helper functions
│   │   └── server.ts     # Entry point
│   ├── prisma/           # Database schema
│   └── package.json
├── docker-compose.yml    # Local development
└── README.md
```

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Git
- Supabase account
- Paystack account
- Vercel account (for frontend deployment)
- Heroku account (for backend deployment)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ibrahim-Usman/School-management-system.git
   cd School-management-system
   ```

2. **Setup Frontend**
   ```bash
   cd frontend
   npm install
   cp .env.example .env.local
   npm run dev
   ```

3. **Setup Backend**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run dev
   ```

4. **Setup Database**
   - Create a Supabase project
   - Copy connection string to `.env`
   - Run migrations: `npx prisma migrate dev`

## Environment Variables

See `.env.example` files in frontend and backend directories.

## Deployment

### Frontend (Vercel)
1. Push to GitHub
2. Connect repository to Vercel
3. Set environment variables
4. Deploy automatically

### Backend (Heroku)
1. Create Heroku app
2. Add PostgreSQL add-on
3. Set environment variables
4. Deploy: `git push heroku main`

### Database (Supabase)
- Already hosted on Supabase
- Automatic backups enabled
- SSL connection secured

## API Documentation

API endpoints documentation is available in `backend/API.md`

## Security Features

- ✅ Secure JWT authentication
- ✅ Password encryption (bcrypt)
- ✅ Role-based access control (RBAC)
- ✅ Session management
- ✅ CORS protection
- ✅ Input validation & sanitization
- ✅ SQL injection prevention (Prisma ORM)
- ✅ XSS protection
- ✅ HTTPS enforcement
- ✅ Rate limiting

## Design

- **Theme**: Blue and White school theme
- **Responsive**: Mobile-first design
- **UI Components**: Sidebar navigation, dashboard cards, data tables, modals
- **Animations**: Smooth transitions and interactions
- **Icons**: Professional iconography

## License

MIT License - see LICENSE file for details

## Support

For issues and feature requests, please create an issue on GitHub.

## Authors

- Ibrahim Usman
