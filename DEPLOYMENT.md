# Quick Deployment Guide

## Option 1: GitHub + Vercel (Easiest)
1. Push to GitHub
2. Import to Vercel
3. Add environment variables
4. Deploy

## Option 2: Manual Upload
1. Zip the project folder
2. Upload to hosting service
3. Set environment variables
4. Run `npm install && npm run build`

## Required Environment Variables
```
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="your-secret"
NEXTAUTH_URL="https://your-domain.com"
GOOGLE_CLIENT_ID="your-google-id"
GOOGLE_CLIENT_SECRET="your-google-secret"
```

## Database Setup
```bash
npx prisma migrate dev
npx prisma generate
```

## Start App
```bash
npm run dev  # Development
npm run build && npm start  # Production
```
