# PurePromise - AI Pre-Wedding Photo Platform

PurePromise is a powerful AI platform that lets you generate stunning pre-wedding photos of couples. Built with cutting-edge technology, it enables couples to create beautiful AI-generated pre-wedding memories and train personalized models on their own image datasets. Whether you're planning your wedding and want unique pre-wedding photos or looking to create romantic couple portraits, PurePromise provides an intuitive interface and robust capabilities for AI-powered pre-wedding photo generation.

## About the Project

PurePromise was a personal venture that I built and launched around **Valentine's Day** to validate an idea. It was a **live product with 500+ users**. The objective was to take an idea to market, test it with real users and learn from the experience.

- 📄 **Pitch deck:** [PurePromise Pitch Deck (PDF)](docs/PurePromise-Pitch-Deck.pdf)
- 📸 **Instagram:** [@purepromise1402](https://www.instagram.com/purepromise1402/)

### The Idea

Traditional pre-wedding shoots in India are expensive (₹30k–₹1L+ for a handful of pictures), logistically painful (travel, permissions, weather), often generic, and out of reach for many couples in Tier-2/3 cities. PurePromise set out to validate whether AI could replace that experience:

- **Full creative control:** couples pick locations (historic palaces, global destinations, local spots), attire and styling, poses and expressions, and time, season and mood.
- **Cinematic output:** album-ready photos plus a pre-wedding film and short reels for Instagram and other social platforms.
- **Cost and speed:** roughly ₹2,000 instead of ₹40,000+ (up to 90% cheaper), with photos delivered within about an hour.
- **Market:** about 10 million weddings a year in India, roughly 35% of which include a pre-wedding shoot.
- **Long-term vision:** an AI memory platform for life's milestones: wedding invitation videos, save-the-date reels, anniversary and maternity shoots, and baby announcements.

The full deck, including the market sizing, competitive landscape and example input/output generations, is [here](docs/PurePromise-Pitch-Deck.pdf).

### Launch & Go-to-Market

I launched PurePromise publicly through a dedicated Instagram page, [@purepromise1402](https://www.instagram.com/purepromise1402/), which I created to attract users and drive awareness. It served as the main acquisition channel and showcased AI-generated couple photos.

### Key Takeaways

- Took an idea from concept to a live, public product.
- Validated demand with real users (500+) during a time-bound launch window around Valentine's Day.
- Used social media (Instagram) as a low-cost distribution and awareness channel.

## Tech Stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS, Shadcn/UI
- **Backend**: Node.js with TypeScript
- **Authentication**: Clerk
- **Package Management**: Bun
- **Monorepo Management**: Turborepo

## Project Structure

### Apps and Packages

- `web`: Next.js frontend application
- `backend`: Node.js backend service
- `@repo/ui`: Shared React component library
- `@repo/typescript-config`: Shared TypeScript configurations
- `@repo/eslint-config`: Shared ESLint configurations

## Getting Started

### Prerequisites

- Bun (for local development)
- Clerk Account (for authentication)

### Environment Setup

1. **Create environment files** using the provided examples:

```bash
# Backend (apps/backend)
cp apps/backend/.env.example apps/backend/.env

# Frontend (apps/web)
cp apps/web/.env.example apps/web/.env.local

# Then edit both new files and fill in real values.
```


### Local Development

```bash
# Install dependencies
bun install

# Run development servers
bun run dev

# Build all packages
bun run build
```

## Features

- AI-powered image generation
- User authentication and authorization
- Image gallery with preview
- Download generated images
- Responsive design

## Environment Files Overview

- `apps/backend/.env.example`: Example config for the Node backend (Fal key, S3, Clerk, webhooks, etc.).
- `apps/web/.env.example`: Example config for the Next.js frontend (Clerk publishable key, backend URL, S3 public URL).
- For local development, copy these to `.env` / `.env.local` as shown above and customize with your own secrets and URLs.

## Development Commands

```bash
# Run frontend only
bun run start:web

# Run backend only
bun run start:backend

# Run both frontend and backend
bun run dev
```


## Project Structure

```
.
├── apps
│   ├── web/                 # Next.js frontend
│   └── backend/            # Node.js backend
├── packages
│   ├── ui/                 # Shared UI components
│   ├── typescript-config/  # Shared TS config
│   └── eslint-config/     # Shared ESLint config
└── package.json
```

