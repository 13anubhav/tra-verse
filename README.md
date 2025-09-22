🌍 Tra-verse: Your Trip, Your Way

Tra-verse is a premium AI-powered travel planning platform that creates personalized, optimized itineraries tailored to your style and interests.
Built with Next.js 15, TypeScript, and modern web technologies, Tra-verse combines sleek design, powerful AI, and seamless performance.

🔗 Live Demo: https://tra-verse-ai.vercel.app/

✨ Features
🎯 Core Functionality

AI-Powered Itineraries: Google Gemini integration for intelligent trip planning

Mobile-First Design: Responsive UI with cosmic gradient themes

Multi-Step Onboarding: Intuitive form wizard for trip preferences

Real-Time Status: Async job processing with progress tracking

Interactive Components: Smooth animations powered by Framer Motion

🛠 Technical Stack

Frontend: Next.js 15, React 19, TypeScript, Tailwind CSS v4

Backend: Next.js API Routes, Node.js

AI: Google Gemini API with retry logic and validation

Database: PostgreSQL + Prisma ORM

Queue: BullMQ + Redis for async processing

UI: Framer Motion, Heroicons, and custom animations

🚀 Getting Started
Prerequisites

Node.js 18+

PostgreSQL database

Redis (for job queue)

Google Gemini API key

Installation

Clone and install dependencies

npm install


Set up environment variables
Create a .env.local file with:

# Database
DATABASE_URL="postgresql://username:password@localhost:5432/traverse"

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password

# Google Gemini
GEMINI_API_KEY=your_gemini_api_key

# Next.js
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:3000


Set up the database

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma db push


Start the development server

npm run dev


Open http://localhost:3000
 to view the application.

📁 Project Structure
tra-verse/
├── src/
│   ├── app/                  # Next.js App Router
│   │   ├── api/              # API routes
│   │   │   └── trips/        # Trip-related endpoints
│   │   ├── globals.css       # Global styles & animations
│   │   ├── layout.tsx        # Root layout
│   │   ├── page.tsx          # Landing page
│   │   └── plan/             # Onboarding form
│   ├── lib/                  # Utility libraries
│   │   ├── database.ts       # Prisma database operations
│   │   ├── gemini-service.ts # Gemini AI integration
│   │   ├── job-queue.ts      # BullMQ queue management
│   │   ├── validation.ts     # Zod validation schemas
│   │   └── gemini-prompts.ts # AI prompt templates
│   └── types/                # TypeScript type definitions
│       └── index.ts
├── prisma/
│   └── schema.prisma         # Database schema
└── public/                   # Static assets

🎨 Design System
Color Palette

Primary: Deep navy/indigo gradients

Accent A: Teal #00c2a8 (CTAs)

Accent B: Galactic purple #7c5cff (highlights)

Cosmic Theme: Subtle gradients + glassmorphism effects

Typography

Headings: Inter/Poppins with gradient text effects

Body: Geist font family (optimized for performance)

Animations

Framer Motion: Page transitions & micro-interactions

Custom CSS: Blob animations & gradient shifts

Loading States: Skeleton animations & progress indicators

🔧 API Endpoints
Trip Management

POST /api/trips → Create new trip request

GET /api/trips/[id] → Retrieve completed itinerary

GET /api/trips/[id]/status → Check itinerary generation progress

PUT /api/trips/[id] → Regenerate/update itinerary

Current Implementation Status

✅ Everything is completed and live at https://tra-verse-ai.vercel.app/

🚧 Development Roadmap
✅ Phase 1 – Foundation & Core Features

 Project setup with modern dependencies

 TypeScript type definitions

 Database schema design

 Gemini AI integration

 Job queue implementation

 Landing page with cosmic design

 Multi-step onboarding form

 Itinerary display components

 Interactive map integration

 Drag-and-drop editing

 User authentication

 Booking integrations

 Real-time collaboration

 Social features

 Advanced personalization

 Mobile app readiness

🔒 Security & Best Practices
Implemented

Input Validation: Zod schemas for all API inputs

Rate Limiting: Integrated into Gemini service

Error Handling: Comprehensive error boundaries

Type Safety: Full TypeScript coverage

Authentication: JWT-based user sessions

API Security: Request signing & validation

Data Privacy: PII masking & GDPR compliance

Monitoring: Sentry integration & logging

🧪 Testing
npm test             # Unit tests
npm run test:e2e     # End-to-end tests
npm run test:visual  # Visual regression tests

🚀 Deployment
Vercel (Recommended)
npm run build
# Deploy to Vercel with environment variables

Self-Hosted
npm run build
npm start

Environment Setup

Database: Vercel Postgres / self-hosted PostgreSQL

Redis: Upstash Redis / self-hosted Redis

File Storage: Vercel Blob / AWS S3

🤝 Contributing

Fork the repository

Create a feature branch

Implement your changes

Add tests if applicable

Submit a pull request

📄 License

This project is licensed under the MIT License.

🙏 Acknowledgments

Google Gemini – AI-powered itinerary generation

Vercel – Next.js platform

Tailwind CSS – Utility-first styling approach

Framer Motion – Beautiful animations

🚀 SEO Optimization

Tra-verse is fully optimized for search engines with robust SEO setup.

✅ Implemented Features

Complete SEO Metadata (title, description, keywords, canonical URLs, robots meta)

Social Media Sharing: OG tags, Twitter cards, 1200×630 images, rich previews

Technical SEO: JSON-LD schema, mobile optimization, performance improvements, accessibility best practices

Favicon Implementation: Multi-format favicons, device-specific icons, PWA manifest

🛠️ Setup Instructions

Favicon generation with npm run seo:generate-favicons

Image optimization with imagemin

SEO verification with Lighthouse & custom scripts

Search Console integration (Google & Bing)

Analytics setup (Google Analytics, Microsoft Clarity)

📊 Performance Targets

Lighthouse > 90 across all categories

Core Web Vitals: All green

Mobile usability: 100/100

Page load < 3s

Top 10 search ranking for AI travel planning

Built with ❤️ for travel enthusiasts worldwide.

#tra-verse
