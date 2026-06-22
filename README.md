# PickaBook - AI-Powered Personalized Children's Storybooks

A production-ready SaaS platform where parents can upload a child's photo and generate personalized illustrated storybooks using AI. Built with Next.js 15, TypeScript, Tailwind CSS, Firebase, and Stripe.

## 🎯 Project Overview

PickaBook is a premium, Disney-quality web application that combines AI-generated personalized illustrations with interactive storybook creation. The platform enables parents to create magical, custom storybooks where their child becomes the hero of the story.

### Key Features

- ✨ **AI-Powered Personalization**: Face detection and instant character generation
- 📚 **50+ Story Themes**: Adventure, Fantasy, Space, Animals, Educational, and more
- 🎨 **Story Editor**: Canva-like editor with drag-and-drop functionality
- 🖼️ **Premium Illustrations**: Stable Diffusion XL with Instant-ID for consistent character faces
- 🛒 **E-commerce Integration**: Stripe checkout and payment processing
- 📱 **Mobile-First Design**: Fully responsive and optimized for all devices
- 🌓 **Dark Mode**: Built-in theme switching
- 📊 **Admin Dashboard**: Analytics, user management, and book management
- 🎁 **Print on Demand**: Optional hardcover book printing and delivery

## 📁 Project Structure

```
pickabook/
├── src/
│   ├── app/
│   │   ├── (auth)/          # Authentication pages
│   │   ├── api/             # Next.js API routes
│   │   │   ├── ai/          # AI generation endpoints
│   │   │   ├── payments/    # Stripe integration
│   │   │   ├── books/       # Book management
│   │   │   └── users/       # User management
│   │   ├── dashboard/       # User dashboard
│   │   ├── create/          # Book creation workflow
│   │   ├── marketplace/     # Story themes marketplace
│   │   ├── admin/           # Admin panel
│   │   ├── layout.tsx       # Root layout
│   │   ├── page.tsx         # Landing page
│   │   └── globals.css      # Global styles
│   ├── components/
│   │   ├── navigation/      # Navbar, Footer
│   │   ├── sections/        # Landing page sections
│   │   ├── workflow/        # Book creation workflow steps
│   │   ├── ui/              # Reusable UI components
│   │   └── editor/          # Story editor components
│   ├── hooks/               # Custom React hooks
│   ├── lib/
│   │   ├── firebase.ts      # Firebase configuration
│   │   ├── database-schema.ts # Firestore schema
│   │   └── utils.ts         # Utility functions
│   ├── services/            # API services
│   ├── store/               # Zustand stores
│   ├── types/               # TypeScript types
│   └── utils/               # Utility functions
├── public/                  # Static assets
├── node_modules/            # Dependencies
├── .env.example             # Environment variables template
├── next.config.js           # Next.js configuration
├── tailwind.config.ts       # Tailwind CSS configuration
├── tsconfig.json            # TypeScript configuration
├── package.json             # Project dependencies
└── README.md                # This file
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Firebase account
- Stripe account
- Replicate API account (for AI image generation)

### Installation

1. **Clone the repository**
```bash
cd "d:/Website - PickABook"
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env.local
```

Fill in your credentials:
```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_domain
# ... other Firebase variables

# Stripe
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=your_key
STRIPE_SECRET_KEY=your_key
STRIPE_WEBHOOK_SECRET=your_secret

# NextAuth
NEXTAUTH_SECRET=your_secret
NEXTAUTH_URL=http://localhost:3000

# Replicate (AI)
NEXT_PUBLIC_REPLICATE_API_TOKEN=your_token
```

4. **Run development server**
```bash
npm run dev
```

Visit `http://localhost:3000` to see the application.

## 🏗️ Architecture

### Frontend Stack
- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + CSS-in-JS
- **Animations**: Framer Motion
- **Form Management**: React Hook Form
- **State Management**: Zustand
- **UI Components**: shadcn/ui
- **HTTP Client**: Axios

### Backend Stack
- **API**: Next.js API Routes
- **Authentication**: Firebase Auth + NextAuth.js
- **Database**: Firestore
- **File Storage**: Firebase Storage
- **Payments**: Stripe API
- **AI Services**: Replicate API (Stable Diffusion XL)

### Infrastructure
- **Hosting**: Vercel (frontend)
- **Database**: Firebase Firestore
- **File Storage**: Firebase Storage
- **AI Processing**: Replicate.com
- **CDN**: Vercel Edge Network

## 🔑 Key Features Implementation

### 1. **Landing Page**
- Hero section with floating book animations
- Features showcase with smooth transitions
- How-it-works step-by-step guide
- Social proof with testimonials
- Dynamic pricing plans
- FAQ accordion
- Call-to-action sections

### 2. **Authentication**
- Google OAuth login
- Email/password signup
- Forgot password flow
- User profile management
- Session persistence
- Protected routes

### 3. **Book Creation Workflow**
- **Step 1**: Photo upload with drag-and-drop
- **Step 2**: Child details (name, age, gender, preferences)
- **Step 3**: Story theme selection
- **Step 4**: AI-powered preview
- **Step 5**: Checkout and payment

### 4. **AI Integration**
- Face detection using InsightFace/MediaPipe
- Character generation with Instant-ID
- Illustration generation with Stable Diffusion XL
- ControlNet for pose/scene consistency
- Image enhancement and background removal

### 5. **Story Editor**
- Konva.js-based drag-and-drop canvas
- Text editing with font/color selection
- Image manipulation (resize, rotate, replace)
- Layer management
- Undo/redo functionality
- Auto-save to Firestore

### 6. **Payment Processing**
- Stripe Checkout integration
- Multiple payment methods
- Webhook handling for payment confirmation
- Order tracking
- Refund processing

### 7. **Admin Dashboard**
- Real-time analytics
- User management
- Book template management
- Order management
- Revenue tracking

## 📊 Database Schema

### Collections

**users**
- User profile information
- Subscription status
- Credits balance
- Preferences

**books**
- Story metadata
- Pages content
- Illustrations
- Generation status
- Visibility settings

**orders**
- Order details
- Payment information
- Shipping address
- Tracking

**payments**
- Payment records
- Transaction status
- Refund information

**storyThemes**
- Theme templates
- Generation prompts
- Popular tags
- Age recommendations

**analytics**
- Daily metrics
- User engagement
- Revenue data
- Popular themes

## 🎨 Design System

### Colors
- **Primary**: Purple (#a855f7)
- **Secondary**: Orange (#f97316)
- **Accent**: Blue (#0ea5e9)

### Typography
- **Display Font**: Poppins (headings)
- **Body Font**: Inter (content)

### Components
- Buttons (Primary, Secondary, Outline, Ghost)
- Cards (Default, Hover, Glass effect)
- Badges
- Forms
- Modals
- Animations

## 🔐 Security

- **Authentication**: Firebase Auth with JWT
- **Authorization**: Role-based access control
- **Data Encryption**: HTTPS only
- **XSS Protection**: Content Security Policy
- **CSRF Protection**: SameSite cookies
- **Rate Limiting**: API rate limiting
- **Input Validation**: Zod schema validation
- **Payment Security**: PCI-DSS compliance via Stripe

## 📈 Performance

- **Lighthouse Score**: Target 95+
- **Core Web Vitals**: Optimized
- **Image Optimization**: Next.js Image component
- **Code Splitting**: Automatic route-based splitting
- **Caching**: ISR and dynamic caching strategies
- **Database**: Firestore indexing for query optimization

## 🚀 Deployment

### Frontend (Vercel)
```bash
npm run build
npm run start
```

### Environment Setup
1. Set environment variables in Vercel dashboard
2. Connect GitHub repository
3. Deploy automatically on push

### Database Migration
```bash
# Set up Firestore indexes
firebase deploy --only firestore:indexes
```

## 📝 API Routes

### AI Generation
- `POST /api/ai/generate-book` - Generate personalized storybook

### Payments
- `POST /api/payments/create-checkout-session` - Create Stripe checkout
- `POST /api/payments/webhook` - Handle Stripe webhooks

### Books
- `GET /api/books` - List user books
- `GET /api/books/:id` - Get book details
- `POST /api/books` - Create new book
- `PUT /api/books/:id` - Update book
- `DELETE /api/books/:id` - Delete book

### Users
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update profile
- `GET /api/users/subscription` - Get subscription info

## 🧪 Testing

```bash
# Run tests
npm run test

# Run with coverage
npm run test:coverage

# Run E2E tests
npm run test:e2e
```

## 📦 Dependencies

### Core
- next@15.0.0
- react@18.3.1
- typescript@5.3.3

### Styling
- tailwindcss@3.4.1
- framer-motion@10.16.16

### Forms & State
- react-hook-form@7.48.0
- zustand@4.4.7
- zod@3.22.4

### Firebase
- firebase@10.7.0

### Payments
- stripe@14.8.0
- @stripe/react-stripe-js@2.4.0

### UI & Components
- @headlessui/react@1.7.17
- lucide-react@latest

### Image & PDF
- sharp@0.33.0
- react-pdf@7.7.0
- pdfkit@0.14.0

### Canvas Editing
- konva@9.2.0
- react-konva@18.2.10

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## 📝 License

This project is proprietary and confidential.

## 📧 Support

For support, email support@pickabook.com

## 🎉 Future Enhancements

- [ ] Multiplayer story co-creation
- [ ] AR preview of books
- [ ] Audio narration generation
- [ ] Social sharing features
- [ ] Subscription management portal
- [ ] Advanced analytics dashboard
- [ ] Mobile app (React Native)
- [ ] International language support
- [ ] Video tutorials and guides
- [ ] Community marketplace for sharing stories

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Stripe Documentation](https://stripe.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Framer Motion](https://www.framer.com/motion/)

---

**Built with ❤️ for magical childhood moments**
