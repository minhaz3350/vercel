# Free Fire Top-Up Website Specification

## Project Overview
- **Project Name**: FireTop - Free Fire Diamond Top-Up Platform
- **Type**: Full-stack webapp (Next.js)
- **Core Functionality**: Free Fire diamond top-up with manual & automatic payment processing, UID verification, user/admin dashboards
- **Target Users**: Bangladeshi Free Fire players, admins

## Tech Stack
- Next.js 14 (App Router)
- React 18
- Tailwind CSS
- Framer Motion
- Firebase Auth + Firestore
- Node.js API Routes

## UI/UX Specification

### Color Palette
- **Primary Dark**: #0a0a0f (background)
- **Secondary Dark**: #12121a (cards)
- **Primary Accent**: #00d4ff (neon blue)
- **Secondary Accent**: #8b5cf6 (purple)
- **Tertiary Accent**: #f97316 (orange)
- **Success**: #10b981
- **Error**: #ef4444
- **Glass**: rgba(255,255,255,0.05)
- **Text Primary**: #ffffff
- **Text Secondary**: #94a3b8

### Typography
- **Headings**: "Orbitron", sans-serif (gaming font)
- **Body**: "Inter", sans-serif
- **Sizes**: h1: 3rem, h2: 2.25rem, h3: 1.5rem, body: 1rem, small: 0.875rem

### Visual Effects
- Glassmorphism cards with blur(20px), rgba backgrounds
- Neon glow shadows: 0 0 20px rgba(0,212,255,0.5)
- Gradient borders using pseudo-elements
- Animated gradient backgrounds
- Smooth transitions: 300ms ease

### Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## Pages Structure

### Public Pages
1. **Home** - Hero, featured packages, banners, testimonials
2. **Top Up** - Diamond packages, membership cards
3. **UID Verification** - Input field + player profile card
4. **Payment** - Method selection, screenshot upload
5. **Order Tracking** - Status display by order ID
6. **Login/Register** - Auth forms
7. **About, Contact, FAQ, Terms, Privacy** - Static pages

### User Dashboard
- Profile management
- Order history
- Saved UIDs
- Referral system

### Admin Panel
- Dashboard with stats
- User management
- Order management
- Package management
- Payment method management
- Banner management
- Reports export

## Functionality Specification

### Diamond Packages
- 100 Diamonds - 40₹
- 210 Diamonds - 80₹
- 530 Diamonds - 190₹
- 1080 Diamonds - 370₹
- 2200 Diamonds - 740₹
- 5600 Diamonds - 1850₹

### Memberships
- Weekly Member - 60₹/week
- Monthly Member - 250₹/month
- Level Up Pass - 190₹
- Evo Access - 320₹

### Payment Methods (Bangladesh)
- bKash (+1.5% fee)
- Nagad (+1.5% fee)
- Rocket (+1.5% fee)
- Bank Transfer
- Manual screenshot upload

### API Integration
- UID Lookup: Free Fire API endpoint
- Diamond Delivery: Simulated marketplace API
- Order Status Webhooks

## Components

### Core Components
- NeonButton, GlassCard, GradientText
- Navbar, MobileBottomNav
- PackageCard, MembershipCard
- PlayerProfileCard
- PaymentMethodCard
- OrderStatusBadge
- StatsCard (admin)
- DataTable (admin)

### Animations
- Framer Motion Page transitions
- Stagger children on lists
- Hover scale/glow effects
- Floating particles background
- Countdown timers

## Acceptance Criteria
1. All pages responsive on mobile/tablet/desktop
2. Dark theme with neon accents visible
3. UID verification returns player name
4. Payment flow completes with screenshot
5. Admin can view/process orders
6. User dashboard shows order history
7. All animations smooth (60fps)
8. SEO meta tags on all pages