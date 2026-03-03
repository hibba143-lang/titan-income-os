# Titan Income OS

A modern SaaS web application designed for freelancers, AI entrepreneurs, online business owners, and crypto earners to track their income, expenses, crypto portfolio, and project productivity in one centralized dashboard.

## Features

### 🎯 Core Functionality
- **Smart Dashboard**: Real-time analytics with income, expenses, net profit, and growth tracking
- **Income Tracker**: Multi-source income tracking (AI Tools, Freelancing, Affiliate, Crypto, E-commerce)
- **Expense Tracker**: Business expense management with recurring expense support
- **Crypto Portfolio**: Cryptocurrency holdings tracking with P&L calculations
- **Project Manager**: Task and project management with priority levels and progress tracking

### 📊 Analytics & Visualization
- Monthly income vs expense charts
- Growth percentage calculations
- Portfolio performance metrics
- Project progress tracking
- CSV export functionality

### 🎨 Design & UX
- Clean, minimalist blue-and-white theme
- Responsive design (mobile + desktop)
- Modern SaaS UI components
- WordPress iframe embeddable

### 🔐 Authentication & Security
- Secure Google OAuth authentication
- User-specific data isolation
- Session management with NextAuth.js

## Tech Stack

- **Frontend**: Next.js 14, TypeScript, TailwindCSS
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL
- **Authentication**: NextAuth.js with Google OAuth
- **UI Components**: Radix UI, shadcn/ui
- **Charts**: Recharts
- **Icons**: Lucide React

## Getting Started

### Prerequisites
- Node.js 18+ 
- PostgreSQL database
- Google OAuth credentials

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd titan-income-os
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

4. Configure your environment variables in `.env.local`:
```env
DATABASE_URL="postgresql://username:password@localhost:5432/titan_income_os"
NEXTAUTH_SECRET="your-secret-key-here"
NEXTAUTH_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

5. Set up the database:
```bash
npx prisma migrate dev
npx prisma generate
```

6. Run the development server:
```bash
npm run dev
```

7. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database Schema

The application uses PostgreSQL with the following main entities:
- **Users**: Authentication and user management
- **Incomes**: Income source tracking
- **Expenses**: Business expense tracking
- **CryptoHoldings**: Cryptocurrency portfolio
- **Projects**: Project management
- **Tasks**: Task tracking within projects
- **Subscriptions**: User subscription plans

## Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Configure environment variables in Vercel dashboard
4. Deploy automatically

### Docker
```bash
docker build -t titan-income-os .
docker run -p 3000:3000 titan-income-os
```

## Business Model

### Free Plan
- Limited income/expense entries
- Basic dashboard features
- Single project management

### Pro Plan
- Unlimited income/expense tracking
- Advanced analytics and charts
- Unlimited projects and tasks
- CSV export functionality
- Priority support

## WordPress Integration

The application is designed to be embeddable into WordPress via iframe:

```html
<iframe 
  src="https://your-domain.com/dashboard" 
  width="100%" 
  height="800px"
  frameborder="0">
</iframe>
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, please contact [your-email@example.com] or create an issue in the GitHub repository.
