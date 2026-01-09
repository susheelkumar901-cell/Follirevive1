# Replit.md

## Overview

This is a full-stack web application featuring a browser-based game with a leaderboard system. The project is built with a React frontend and Express backend, using PostgreSQL for data persistence. The application includes a space-themed endless runner game where players can submit their high scores to a global leaderboard.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state caching and synchronization
- **Styling**: Tailwind CSS with CSS variables for theming, using a dark neon/cyberpunk color scheme
- **UI Components**: shadcn/ui component library (New York style) built on Radix UI primitives
- **Animations**: Framer Motion for page transitions and micro-interactions
- **Icons**: Lucide React
- **Build Tool**: Vite with React plugin

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript (ESM modules)
- **API Pattern**: RESTful JSON API with typed route definitions in `shared/routes.ts`
- **Database ORM**: Drizzle ORM with PostgreSQL dialect
- **Schema Validation**: Zod for runtime validation, drizzle-zod for schema-to-validation bridging

### Data Storage
- **Database**: PostgreSQL (connection via `DATABASE_URL` environment variable)
- **Connection**: node-postgres (pg) Pool with Drizzle ORM wrapper
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Drizzle Kit manages database migrations in `./migrations` directory

### Project Structure
```
├── client/           # React frontend application
│   └── src/
│       ├── components/   # Reusable UI components
│       ├── hooks/        # Custom React hooks
│       ├── lib/          # Utilities and query client
│       └── pages/        # Route page components
├── server/           # Express backend
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route handlers
│   ├── storage.ts    # Database access layer
│   └── db.ts         # Database connection
├── shared/           # Shared code between client/server
│   ├── schema.ts     # Drizzle database schema
│   └── routes.ts     # API route type definitions
└── migrations/       # Database migration files
```

### Build System
- **Development**: `npm run dev` runs TSX directly for hot reloading
- **Production Build**: Custom build script using esbuild for server bundling and Vite for client
- **Database Sync**: `npm run db:push` pushes schema changes to database

### API Design
The API uses a typed contract pattern where routes are defined in `shared/routes.ts` with Zod schemas for input validation and response types. This enables type-safe API calls on both client and server.

Current endpoints:
- `GET /api/scores` - Retrieve top 10 high scores
- `POST /api/scores` - Submit a new high score

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, requires `DATABASE_URL` environment variable

### Frontend Libraries
- **@tanstack/react-query**: Server state management
- **@radix-ui/***: Headless UI component primitives
- **framer-motion**: Animation library
- **wouter**: Client-side routing
- **react-day-picker**: Date picker component
- **embla-carousel-react**: Carousel component
- **recharts**: Charting library (via shadcn charts)
- **vaul**: Drawer component
- **cmdk**: Command palette component
- **input-otp**: OTP input component

### Backend Libraries
- **express**: HTTP server framework
- **drizzle-orm**: Database ORM
- **drizzle-zod**: Schema validation bridge
- **pg**: PostgreSQL client
- **zod**: Runtime type validation

### Development Tools
- **vite**: Frontend build tool with HMR
- **esbuild**: Server bundling for production
- **drizzle-kit**: Database migration management
- **typescript**: Type checking
- **tailwindcss**: CSS framework with PostCSS