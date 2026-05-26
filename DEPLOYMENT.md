# School Management System - Deployment Guide

## Overview

This guide covers deploying the School Management System to:
- **Frontend**: Vercel
- **Backend**: Heroku
- **Database**: Supabase

## Prerequisites

- GitHub account with repository access
- Vercel account (https://vercel.com)
- Heroku account (https://www.heroku.com)
- Supabase account (https://supabase.com)
- Paystack account (https://paystack.com)

## Step 1: Database Setup (Supabase)

### Create Supabase Project

1. Go to https://supabase.com and sign in
2. Click **New Project**
3. Fill in:
   - **Project name**: `school-management-system`
   - **Database password**: Generate strong password
   - **Region**: Choose closest region
4. Click **Create new project**
5. Wait for project initialization (2-5 minutes)

### Get Connection String

1. Go to **Project Settings** → **Database**
2. Copy the connection string under "Connection string"
3. Format: `postgresql://postgres:[PASSWORD]@[HOST]:[PORT]/postgres`
4. Save for later use

### Run Database Migrations

```bash
# In backend directory
cd backend
npm install

# Set DATABASE_URL
export DATABASE_URL="your_supabase_connection_string"

# Run Prisma migrations
npx prisma migrate deploy

# Seed database (optional)
npx prisma db seed
```

## Step 2: Backend Deployment (Heroku)

### Create Heroku App

1. Go to https://www.heroku.com/login
2. Click **New** → **Create new app**
3. Fill in:
   - **App name**: `school-mgmt-api` (must be unique)
   - **Region**: Choose your region
4. Click **Create app**

### Install Heroku CLI

```bash
# macOS
brew tap heroku/brew && brew install heroku

# Windows/Linux
# Download from https://devcenter.heroku.com/articles/heroku-cli
```

### Setup Heroku Deployment

```bash
# Login to Heroku
heroku login

# Add Heroku remote
heroku git:remote -a school-mgmt-api

# Verify remote
git remote -v
```

### Set Environment Variables

```bash
# Set each environment variable
heroku config:set DATABASE_URL="your_supabase_connection_string"
heroku config:set JWT_SECRET="your_jwt_secret_key"
heroku config:set NODE_ENV="production"
heroku config:set PAYSTACK_SECRET_KEY="your_paystack_secret_key"
heroku config:set FRONTEND_URL="https://your-frontend.vercel.app"

# Verify all variables
heroku config
```

### Deploy Backend

```bash
# From root directory
git add .
git commit -m "Deploy backend to Heroku"
git push heroku main:main

# Check logs
heroku logs --tail
```

### Test Backend

```bash
# Your backend API URL
https://school-mgmt-api.herokuapp.com/api/health
```

## Step 3: Frontend Deployment (Vercel)

### Connect GitHub Repository

1. Go to https://vercel.com and sign in
2. Click **New Project**
3. Click **Import Git Repository**
4. Select your GitHub repository: `School-management-system`
5. Click **Import**

### Configure Build Settings

1. **Framework**: Next.js
2. **Root Directory**: `frontend`
3. **Build Command**: `npm run build`
4. **Output Directory**: `.next`
5. Click **Continue**

### Set Environment Variables

In Vercel dashboard, go to **Settings** → **Environment Variables** and add:

```
NEXT_PUBLIC_API_URL=https://school-mgmt-api.herokuapp.com
NEXT_PUBLIC_PAYSTACK_KEY=your_paystack_public_key
```

### Deploy Frontend

1. Click **Deploy**
2. Wait for build to complete (2-5 minutes)
3. Get your frontend URL: `https://your-project.vercel.app`

### Update Backend CORS

Update backend `.env`:
```bash
heroku config:set FRONTEND_URL="https://your-project.vercel.app"
```

## Step 4: Paystack Integration

### Get Paystack Keys

1. Go to https://paystack.com and login
2. Go to **Settings** → **API Keys & Webhooks**
3. Copy:
   - **Public Key** (test/live)
   - **Secret Key** (test/live)

### Update Environment Variables

**Vercel Frontend**:
```bash
NEXT_PUBLIC_PAYSTACK_KEY=your_public_key
```

**Heroku Backend**:
```bash
heroku config:set PAYSTACK_SECRET_KEY="your_secret_key"
```

### Setup Webhook (Optional)

1. In Paystack dashboard, go to **Settings** → **API Keys & Webhooks**
2. Add webhook URL: `https://school-mgmt-api.herokuapp.com/api/webhooks/paystack`
3. Select events: `charge.success`

## Step 5: Domain Setup (Optional)

### Add Custom Domain to Vercel

1. In Vercel dashboard, go to **Settings** → **Domains**
2. Add your custom domain
3. Update DNS records as instructed
4. Wait for SSL certificate (automatic)

### Add Custom Domain to Heroku

```bash
heroku domains:add api.yourdomain.com
```

Update DNS CNAME record to: `school-mgmt-api.herokuapp.com`

## Step 6: Monitoring & Maintenance

### Monitor Backend

```bash
# View logs
heroku logs --tail

# View app info
heroku apps:info

# Restart app
heroku restart
```

### Monitor Database

1. Go to Supabase dashboard
2. Monitor:
   - Database connections
   - Query performance
   - Storage usage

### Monitor Frontend

1. Go to Vercel dashboard
2. Monitor:
   - Deployment status
   - Build logs
   - Performance metrics

## Troubleshooting

### Backend Won't Deploy

```bash
# Check build logs
git push heroku main:main --verbose

# Verify Procfile exists
cat backend/Procfile

# Check package.json in backend
cat backend/package.json
```

### Database Connection Error

```bash
# Test connection
psql your_supabase_connection_string -c "SELECT 1"

# Check environment variable
heroku config:get DATABASE_URL
```

### Frontend Not Connecting to Backend

1. Check `NEXT_PUBLIC_API_URL` in Vercel
2. Check CORS settings in backend
3. Verify backend is running: `curl https://your-api.herokuapp.com/api/health`

## Post-Deployment Checklist

- [ ] Database migrations completed
- [ ] Backend deployed and healthy
- [ ] Frontend deployed and healthy
- [ ] Environment variables set correctly
- [ ] Paystack integration tested
- [ ] CORS configured
- [ ] SSL certificates active
- [ ] Backup strategy implemented
- [ ] Monitoring alerts configured
- [ ] Documentation updated

## Next Steps

1. Test all features in production
2. Set up automated backups
3. Configure monitoring and alerts
4. Plan scalability strategy
5. Set up CI/CD pipelines

## Support

For deployment issues:
- Check Heroku documentation: https://devcenter.heroku.com
- Check Vercel documentation: https://vercel.com/docs
- Check Supabase documentation: https://supabase.com/docs
