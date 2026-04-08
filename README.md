# StartupPitch - Connect Entrepreneurs & Investors

A modern platform for entrepreneurs to pitch their startup ideas, connect with investors, and get noticed in the startup ecosystem. Built with Next.js 15, Sanity CMS, and NextAuth for seamless authentication.

![Next.js](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Sanity](https://img.shields.io/badge/Sanity-F03E2F?style=for-the-badge&logo=sanity&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

## Features

- **Secure Authentication** - GitHub OAuth integration with NextAuth
- **Startup Pitching** - Create and submit detailed startup pitches with markdown support
- **Advanced Search** - Find startups by title, category, or description
- **User Profiles** - Author profiles with bio and social links
- **Content Management** - Sanity Studio for easy content management
- **Modern UI** - Beautiful, responsive design with Tailwind CSS
- **Performance** - Optimized with Next.js 15 and React 19
- **Mobile-First** - Fully responsive across all devices

## Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **React 19** - Latest React with concurrent features
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **Lucide React** - Beautiful icons

### Backend & CMS
- **Sanity CMS** - Headless CMS for content management
- **NextAuth.js** - Authentication with GitHub OAuth
- **Server Actions** - Server-side form handling

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **TypeScript** - Type checking
- **Sanity TypeGen** - Auto-generated TypeScript types

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm, yarn, pnpm, or bun
- A Sanity account and project
- A GitHub account for OAuth authentication

### Environment Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd nextjstest
   ```

2. **Install dependencies:**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Set up environment variables:**
   ```bash
   cp .env.example .env.local
   ```

   Fill in your actual values in `.env.local`:

   ```env
   # Sanity Configuration
   NEXT_PUBLIC_SANITY_API_VERSION=2025-03-10
   NEXT_PUBLIC_SANITY_DATASET=production
   NEXT_PUBLIC_SANITY_PROJECT_ID=your-sanity-project-id
   SANITY_WRITE_TOKEN=your-sanity-write-token

   # NextAuth Configuration
   NEXTAUTH_SECRET=your-nextauth-secret
   NEXTAUTH_URL=http://localhost:3000

   # GitHub OAuth (for authentication)
   GITHUB_ID=your-github-client-id
   GITHUB_SECRET=your-github-client-secret
   ```

### Sanity Setup

1. **Create a Sanity project:**
   - Go to [sanity.io](https://sanity.io) and create a new project
   - Choose "Clean project with no predefined schemas"

2. **Configure environment variables:**
   - Get your `projectId` from Sanity project settings
   - Set your `dataset` (default is "production")
   - Generate a write token with appropriate permissions

### GitHub OAuth Setup

1. **Create GitHub OAuth App:**
   - Go to GitHub Settings → Developer settings → OAuth Apps
   - Click "New OAuth App"
   - Fill in:
     - **Application name:** StartupPitch (or your choice)
     - **Homepage URL:** `http://localhost:3000`
     - **Authorization callback URL:** `http://localhost:3000/api/auth/callback/github`

2. **Get credentials:**
   - Copy the Client ID and Client Secret
   - Add them to your `.env.local` file

### Development

1. **Generate Sanity types:**
   ```bash
   npm run typegen
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   - Main app: [http://localhost:3000](http://localhost:3000)
   - Sanity Studio: [http://localhost:3000/studio](http://localhost:3000/studio)

## Project Structure

```
nextjstest/
├── app/                          # Next.js App Router
│   ├── (root)/                   # Main application routes
│   │   ├── page.tsx             # Homepage with startup listings
│   │   ├── startup/             # Startup-related pages
│   │   │   ├── [id]/           # Individual startup page
│   │   │   └── create/         # Create new startup page
│   │   └── api/
│   │       └── auth/[...nextauth]/ # NextAuth API routes
│   ├── globals.css              # Global styles
│   ├── layout.tsx               # Root layout
│   └── fonts/                   # Custom fonts
├── components/                   # Reusable React components
│   ├── ui/                      # UI component library
│   ├── Navbar.tsx               # Navigation component
│   ├── SearchForm.tsx           # Search functionality
│   ├── StartupCard.tsx          # Startup display card
│   ├── StartupForm.tsx          # Startup creation form
│   └── ...
├── lib/                         # Utility functions
│   ├── actions.ts               # Server actions
│   ├── utils.ts                 # Helper functions
│   └── validation.ts            # Form validation
├── sanity/                      # Sanity CMS configuration
│   ├── config.ts                # Sanity client config
│   ├── schemaTypes/             # Content schemas
│   │   ├── author.ts           # Author schema
│   │   ├── startup.ts          # Startup schema
│   │   └── index.ts            # Schema exports
│   └── lib/                     # Sanity utilities
├── public/                      # Static assets
├── .env.example                 # Environment variables template
├── tailwind.config.ts           # Tailwind CSS config
├── next.config.ts               # Next.js configuration
└── package.json                 # Dependencies and scripts
```

## Key Components

### Authentication Flow
- GitHub OAuth integration
- Session management with NextAuth
- Protected routes for authenticated users

### Startup Management
- **Create:** Authenticated users can submit startup pitches
- **Read:** Browse and search all submitted startups
- **Display:** Rich startup cards with images, descriptions, and author info

### Content Management
- Sanity Studio for content administration
- Markdown support for pitch content
- Image handling with Sanity's asset pipeline

