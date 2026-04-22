# FireTop - Free Fire Diamond Top-Up Platform

A premium, modern Free Fire diamond top-up website with dark gaming theme, neon accents, and glassmorphism UI.

## Features

- **Instant Diamond Delivery** - Fast and reliable diamond top-up
- **UID Verification** - Automatic player profile fetch
- **Multiple Payment Methods** - bKash, Nagad, Rocket, Bank Transfer
- **User Dashboard** - Order history, saved UIDs, referral system
- **Admin Panel** - Order management, statistics, user management
- **Responsive Design** - Mobile-first, works on all devices

## Tech Stack

- Next.js 14 (App Router)
- React 18
- Tailwind CSS
- Framer Motion
- Firebase (Auth + Firestore)
- TypeScript

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

### Environment Variables

Copy `.env.example` to `.env.local` and add your Firebase credentials:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```

## Deployment

### Vercel (Recommended)

1. Push your code to GitHub
2. Import project on Vercel
3. Add environment variables
4. Deploy

### Manual Deploy

```bash
npm run build
npm run start
```

## Project Structure

```
src/
├── app/               # Next.js pages
│   ├── api/          # API routes
│   ├── admin/        # Admin pages
│   └── *.tsx       # Public pages
├── components/
│   ├── ui/         # Reusable UI components
│   └── layout/     # Layout components
├── data/            # Static data
├── lib/              # Utilities
└── types/            # TypeScript types
```

## API Integration

- **UID Verification**: Update `/src/app/api/verify/route.ts` with real Free Fire API
- **Diamond Delivery**: Update `/src/app/api/orders/route.ts` with marketplace API

## License

MIT