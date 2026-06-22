# PickaBook Deployment Guide

This guide covers deploying PickaBook to production environments.

## Prerequisites

- Vercel account
- Firebase project
- Stripe account with webhook configured
- Replicate account with API access
- GitHub repository

## 1. Firebase Setup

### Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Create a new project named "PickaBook"
3. Enable the following services:
   - Authentication (Google, Email/Password)
   - Firestore Database
   - Storage

### Configure Authentication

1. Go to Authentication → Sign-in method
2. Enable: Google, Email/Password
3. Set authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google`
   - `https://yourdomain.com/api/auth/callback/google`

### Create Firestore Database

1. Create a new Firestore Database in **production mode**
2. Choose a region close to your users (recommended: us-central1)
3. Set up security rules (see `firestore.rules` below)

### Create Storage Bucket

1. Create a Cloud Storage bucket
2. Set CORS configuration for image uploads:

```json
[
  {
    "origin": ["http://localhost:3000", "https://yourdomain.com"],
    "method": ["GET", "HEAD", "DELETE", "OPTIONS", "PUT", "POST", "PATCH"],
    "responseHeader": ["Content-Type"],
    "maxAgeSeconds": 3600
  }
]
```

### Get Firebase Credentials

1. Go to Project Settings → Service Accounts
2. Generate a new private key (JSON format)
3. Copy all values to `.env.local`

## 2. Stripe Setup

### Create Stripe Account

1. Go to [Stripe Dashboard](https://dashboard.stripe.com)
2. Create products for each pricing tier:
   - **Starter**: $29.99
   - **Premium**: $59.99
   - **Family**: $99.99

### Configure Webhooks

1. Go to Developers → Webhooks
2. Add endpoint: `https://yourdomain.com/api/payments/webhook`
3. Select events:
   - `checkout.session.completed`
   - `charge.refunded`
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`

4. Get webhook secret and add to `.env.local`

### Get API Keys

1. Go to Developers → API Keys
2. Copy both Public and Secret keys to `.env.local`

## 3. Replicate AI Setup

1. Go to [Replicate](https://replicate.com)
2. Create an account and get API token
3. Add token to `.env.local`

## 4. Prepare Environment Variables

Create `.env.production` with:

```env
# Firebase
NEXT_PUBLIC_FIREBASE_API_KEY=your_production_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
FIREBASE_ADMIN_SDK_KEY=your_admin_key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# NextAuth
NEXTAUTH_SECRET=generate_with_openssl rand -base64 32
NEXTAUTH_URL=https://yourdomain.com

# Google OAuth
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret

# Replicate
NEXT_PUBLIC_REPLICATE_API_TOKEN=your_token

# App Configuration
NEXT_PUBLIC_APP_URL=https://yourdomain.com
NODE_ENV=production
```

## 5. Deploy to Vercel

### Method 1: Using Vercel Dashboard

1. Push code to GitHub
2. Go to [Vercel Dashboard](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Configure environment variables in Project Settings
6. Click "Deploy"

### Method 2: Using Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel --prod
```

### Post-Deployment

1. Configure custom domain in Vercel settings
2. Update Firebase authorized URLs
3. Update Stripe webhook endpoint
4. Test all payment flows

## 6. Database Security Rules

### Firestore Rules

Create `firestore.rules`:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId;
    }
    
    // Books collection
    match /books/{bookId} {
      allow read: if request.auth.uid == resource.data.userId ||
                     resource.data.visibility == 'public';
      allow create: if request.auth.uid != null;
      allow update: if request.auth.uid == resource.data.userId;
      allow delete: if request.auth.uid == resource.data.userId;
    }
    
    // Orders collection
    match /orders/{orderId} {
      allow read: if request.auth.uid == resource.data.userId;
      allow create: if request.auth.uid != null;
      allow update: if request.auth.uid == resource.data.userId;
    }
    
    // Payments collection
    match /payments/{paymentId} {
      allow read: if request.auth.uid == resource.data.userId;
    }
    
    // Public story themes
    match /storyThemes/{themeId} {
      allow read: if true;
    }
  }
}
```

Deploy with:
```bash
firebase deploy --only firestore:rules
```

### Storage Rules

Create `storage.rules`:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    
    match /user-photos/{userId}/{allPaths=**} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId && 
                      request.resource.size < 5 * 1024 * 1024;
    }
    
    match /generated-illustrations/{bookId}/{allPaths=**} {
      allow read: if true;
      allow write: if false;
    }
  }
}
```

Deploy with:
```bash
firebase deploy --only storage
```

## 7. Monitoring & Analytics

### Set Up Monitoring

1. **Vercel Analytics**:
   - Dashboard → Analytics
   - Enable Web Vitals monitoring

2. **Firebase Analytics**:
   - Enable Analytics in Firebase console
   - Track custom events for conversions

3. **Stripe Reporting**:
   - Set up automated payout reports
   - Monitor for chargebacks

### Error Tracking

Install Sentry for error tracking:

```bash
npm install @sentry/nextjs
```

Configure in `next.config.js`:

```javascript
const withSentry = require('@sentry/nextjs').withSentry;

module.exports = withSentry({
  // Your Next.js config
  dsn: process.env.SENTRY_DSN,
});
```

## 8. Continuous Deployment

### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Vercel
        uses: vercel/action@master
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
```

## 9. Performance Optimization

### Image Optimization

- Enable Next.js Image optimization
- Use Vercel's Image Optimization API
- Set up image caching

### Database Optimization

- Create Firestore indexes for common queries
- Implement pagination for large datasets
- Use Firestore caching

### API Optimization

- Implement rate limiting
- Add response caching
- Use ISR (Incremental Static Regeneration)

## 10. Backup & Disaster Recovery

### Firebase Backups

```bash
# Export Firestore data
gcloud firestore export gs://your-bucket/backups/$(date +%Y%m%d)
```

### Storage Backups

- Enable Cloud Storage versioning
- Set up automated backup schedules

## Troubleshooting

### Common Issues

1. **Firebase Auth not working**
   - Verify authorized domains
   - Check CORS configuration
   - Verify redirect URLs

2. **Stripe webhooks not received**
   - Check endpoint URL in webhook settings
   - Verify webhook secret
   - Check server logs

3. **Image uploads failing**
   - Verify CORS rules
   - Check Storage permissions
   - Verify file size limits

## Support

For deployment issues, contact:
- Vercel Support: https://vercel.com/support
- Firebase Support: https://firebase.google.com/support
- Stripe Support: https://support.stripe.com
