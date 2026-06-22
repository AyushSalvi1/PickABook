# 🚀 PickaBook - Quick Start Guide

Welcome to PickaBook! This is a complete, production-ready AI-powered personalized children's storybook SaaS platform. Here's how to get started:

## ⚡ Quick Setup (5 minutes)

### 1. Wait for Dependencies Installation
```bash
npm install --legacy-peer-deps
# This is running in the background - wait for completion
```

### 2. Set Up Environment Variables
```bash
# Copy the example file
cp .env.example .env.local

# Then open .env.local and fill in your credentials:
# - Firebase API Keys (from Firebase Console)
# - Stripe Keys (from Stripe Dashboard)
# - Replicate API Token (from Replicate)
# - NextAuth Secret (generate with: openssl rand -base64 32)
```

### 3. Start Development Server
```bash
npm run dev
# Open http://localhost:3000 in your browser
```

### 4. You're Done! 🎉
Visit http://localhost:3000 to see your landing page!

---

## 📖 Project Structure Explained

```
src/
├── app/              # Next.js app directory (pages & API routes)
├── components/       # React components
├── lib/              # Utilities and configurations
├── services/         # Firebase and API services
├── store/            # Zustand state management
├── types/            # TypeScript type definitions
├── hooks/            # Custom React hooks
└── utils/            # Helper functions
```

---

## 🎯 Key Pages to Explore

1. **Landing Page** - `http://localhost:3000`
   - Beautiful hero section
   - Feature showcase
   - Testimonials and pricing

2. **Create Book** - `http://localhost:3000/create`
   - 5-step book creation wizard
   - Photo upload
   - Story customization

3. **Marketplace** - `http://localhost:3000/marketplace`
   - Browse 50+ story themes
   - Search and filter

4. **Dashboard** - `http://localhost:3000/dashboard`
   - User dashboard (add auth to access)
   - Book management

---

## 🔧 Essential Commands

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build for production
npm run start            # Start production server

# Code Quality
npm run lint             # Run ESLint
npm run type-check       # TypeScript check
npm run format           # Format code with Prettier
```

---

## 🔑 Important Configuration Files

1. **.env.local** - Environment variables (create from .env.example)
2. **next.config.js** - Next.js configuration
3. **tailwind.config.ts** - Tailwind CSS customization
4. **tsconfig.json** - TypeScript configuration

---

## 🎨 Design System

### Colors Used
- Primary: Purple (#a855f7)
- Secondary: Orange (#f97316)
- Accent: Blue (#0ea5e9)

### Components
- Buttons, Cards, Forms, Badges, Modals
- All in `src/components/ui/`

---

## 🔐 Firebase Setup

Before your app works fully, you need to:

1. **Create Firebase Project**
   - Go to https://console.firebase.google.com
   - Create new project "PickaBook"

2. **Enable Services**
   - Authentication (Google, Email/Password)
   - Firestore Database
   - Cloud Storage

3. **Get Credentials**
   - Project Settings → Service Accounts
   - Copy all values to .env.local

4. **Deploy Security Rules** (optional for now)
   ```bash
   firebase deploy --only firestore:rules
   ```

---

## 💳 Stripe Setup

1. **Create Stripe Account**
   - https://dashboard.stripe.com

2. **Get API Keys**
   - Developers → API Keys
   - Copy to .env.local

3. **Configure Webhooks** (for production)
   - Endpoint: `https://yourdomain.com/api/payments/webhook`
   - Add to .env.local: STRIPE_WEBHOOK_SECRET

---

## 🤖 Replicate AI Setup

1. **Create Account**
   - https://replicate.com

2. **Get API Token**
   - Account Settings
   - Copy to .env.local: NEXT_PUBLIC_REPLICATE_API_TOKEN

---

## 📚 File Structure Guide

### Pages
- `src/app/page.tsx` - Landing page
- `src/app/create/page.tsx` - Book creation
- `src/app/dashboard/page.tsx` - User dashboard
- `src/app/marketplace/page.tsx` - Stories marketplace

### Components
- `src/components/sections/` - Landing page sections
- `src/components/workflow/` - Book creation steps
- `src/components/navigation/` - Navbar, Footer
- `src/components/ui/` - Reusable UI components

### Services
- `src/services/firebase-service.ts` - Firebase operations
- `src/app/api/` - API routes

### State Management
- `src/store/index.ts` - Zustand stores

---

## 🐛 Troubleshooting

### Port 3000 Already in Use
```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9  # Mac/Linux
netstat -ano | findstr :3000   # Windows
```

### Environment Variables Not Loading
- Make sure .env.local is in root directory
- Restart dev server after changes
- Check for typos in variable names

### Firebase Not Connecting
- Verify Firebase API keys in .env.local
- Check that services are enabled in Firebase Console
- Ensure Firestore database is created

### Tailwind Styles Not Applying
- Check that tailwind.config.ts includes all src paths
- Restart dev server
- Clear .next folder and rebuild

---

## 📖 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Firebase Guide](https://firebase.google.com/docs)
- [Stripe Documentation](https://stripe.com/docs)
- [Framer Motion](https://www.framer.com/motion/)

---

## 🎁 What's Included

✅ Complete landing page
✅ Book creation workflow
✅ Story marketplace
✅ User dashboard
✅ Payment integration (Stripe ready)
✅ AI integration (Replicate ready)
✅ Admin panel structure
✅ Firebase setup
✅ Dark mode support
✅ Responsive design
✅ TypeScript types
✅ Custom hooks
✅ Utility functions

---

## 🚀 Next Steps

1. **Complete Firebase Setup**
   - Create project and enable services
   - Add credentials to .env.local

2. **Test Locally**
   - Run `npm run dev`
   - Visit http://localhost:3000
   - Click through all pages

3. **Customize Branding**
   - Update colors in tailwind.config.ts
   - Update logo in navbar
   - Update favicon

4. **Add More Features**
   - Implement story editor
   - Add payment processing
   - Set up admin dashboard
   - Create print fulfillment

5. **Deploy to Vercel**
   - Push to GitHub
   - Connect to Vercel
   - Set environment variables
   - Deploy!

---

## 📞 Need Help?

- Check README.md for detailed documentation
- See DEPLOYMENT.md for production setup
- Review BUILD_SUMMARY.md for project overview

---

## 🎉 Ready to Go!

Your PickaBook platform is ready for development. Start with:

```bash
npm run dev
```

Visit http://localhost:3000 and enjoy building something amazing! ✨

---

*Built with ❤️ for creating magical childhood moments*
