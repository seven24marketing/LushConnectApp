# Lush Connect - Live Streaming Social Platform

## Overview

Lush Connect is a live streaming social platform inspired by BIGO.tv, Tango.me, and TikTok Live. The application enables users to broadcast live streams, watch content from creators, interact through real-time chat, send virtual gifts, and build communities through a follow system. The platform emphasizes visual engagement, social interaction, and gamified experiences with a mobile-first, vibrant design approach.

## Current Status

**Production Ready** - All core features implemented and tested:
- User authentication via Replit Auth
- Live stream creation and viewing
- Real-time chat via WebSockets with photo upload support (Object Storage)
- Virtual gift system with coins
- User profiles with follow/unfollow
- Category-based stream discovery
- Mobile-first responsive design with dark mode support
- Multi-language i18n system (11 languages) with browser auto-detection
- Real-time chat message translation via MyMemory API
- Photo sharing in live chat via Object Storage presigned URL uploads
- Broadcaster profile cover photo + Instagram-style media gallery (photos/videos)
- Location/country stream category with country selector in GoLive
- Private broadcast session requests with token pricing and accept/deny
- Private messaging inbox and conversation view (DMs)
- Buy tokens link visible on every page (TopNav + BottomNav)
- Broadcaster Stripe Connect bank with balance display and withdrawal/payout
- Auto Stripe Connect account creation on signup (broadcasters get onboarding link)
- Stripe Issuing virtual card creation for broadcasters (auto-created when Connect is active)
- 75% gift revenue share: gifts automatically transfer 75% of coin value to broadcaster's Stripe account
- Broadcaster earnings tracking (broadcasterBalance in cents)
- Persistent unread message badge on messages icon in nav
- Stripe Checkout for token purchases (inline price_data, no stale price IDs)
- New user onboarding: 100 free tokens + profile completion form
- Contact info collection: email, phone, WhatsApp, Telegram, address, country
- Custom Lush Connect favicon (gradient brand colors)
- All Replit branding removed from user-facing UI
- Admin portal with tabbed interface: Supply Requests, Promotions, Broadcasters, Token Settings
- Admin can view all users, all live streams (including private), and broadcaster profiles
- Promotions system: milestone token bonuses, streaming hour bonuses, purchase discounts, custom promos
- Default promotions: New Model 20K token bonus (at 10K threshold), streaming hour bonuses (10h/20h/50h)
- Token pricing settings: configurable broadcaster token value (cents per token for payouts)
- Global token purchase discount: admin-configurable percentage off all packages (applied at Stripe checkout)
- Home page promotions section: active promotions displayed as cards with icons and badges
- Coins page discount display: strikethrough original prices when discount active
- Milestone auto-crediting: bonuses automatically applied when users hit token/streaming thresholds

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and caching
- Shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens

**Design System:**
- Custom theming with light/dark mode support
- Gradient-based color palette (purple/pink primary, accent colors)
- Mobile-first responsive design with bottom navigation on mobile, top navigation on desktop
- Typography using Inter and Poppins font families
- Component variants through class-variance-authority
- CSS custom properties for dynamic theming

**State Management:**
- React Query for API data fetching, caching, and synchronization
- Local React hooks (useState, useEffect) for component-level state
- Context API for theme management
- WebSocket connections for real-time features (chat, viewer counts, gift animations)

**Key Pages:**
- Landing: Unauthenticated marketing page
- Home: Authenticated dashboard with featured and categorized streams
- Discover: Browse all streams with category filtering and search
- StreamViewer: Live stream viewing with chat, gifts, and follow interactions
- Profile: User profiles with stats, stream history, and edit capabilities
- Following: View followed users and their live streams
- GoLive: Stream creation interface
- Coins: Purchase coins via Stripe checkout
- CoinsSuccess: Post-purchase confirmation and coin crediting

### Backend Architecture

**Technology Stack:**
- Express.js for HTTP server and API routing
- Node.js WebSocket (ws library) for real-time bidirectional communication
- TypeScript for type safety across the stack

**API Design:**
- RESTful API endpoints under `/api` namespace
- Session-based authentication using Replit Auth (OpenID Connect)
- Express middleware for request logging and error handling
- Raw body capture for webhook verification

**Authentication & Authorization:**
- Replit Auth integration via OpenID Connect (passport-openid-client)
- Session management using connect-pg-simple with PostgreSQL storage
- HTTP-only secure cookies for session tokens
- Middleware-based route protection (`isAuthenticated`)

**Real-time Features:**
- WebSocket server for live chat messaging
- Stream-specific client grouping (Map-based connection tracking)
- Real-time viewer count updates
- Live gift animations broadcast to all stream viewers

**API Endpoints:**
- Auth: `/api/auth/user` - Get current authenticated user
- Users: `/api/users/:id` - User profiles with stats, `/api/users/:id/update` - Profile updates
- Streams: CRUD operations, category filtering, host-specific queries, following feed
- Follows: Create/delete follows, follower/following lists, relationship checks
- Gifts: Send gifts, retrieve stream gifts
- Chat: WebSocket-based messaging tied to specific streams

### Data Storage

**Database:**
- PostgreSQL via Neon serverless driver (@neondatabase/serverless)
- Connection pooling for efficient database connections
- WebSocket constructor override for Neon compatibility

**ORM:**
- Drizzle ORM for type-safe database queries
- Schema-first approach with TypeScript types generated from database schema
- Drizzle-Zod integration for runtime validation

**Schema Design:**

*Users Table:*
- Replit Auth integration (email, firstName, lastName, profileImageUrl)
- Username, bio, profile customization
- Coins system for virtual currency
- Streaming status tracking (isStreaming, totalViewers)

*Streams Table:*
- Host reference (foreign key to users)
- Title, category, thumbnail
- Live status and viewer count
- Timestamps for stream lifecycle

*Follows Table:*
- Many-to-many relationship between users
- Follower/following tracking
- Unique constraint on follower-following pairs

*Gifts Table:*
- Stream and sender references
- Gift type with predefined options (rose, heart, diamond, crown, rocket, star)
- Coin value tracking

*Chat Messages Table:*
- Stream and user references
- Message content with timestamps
- Real-time delivery via WebSocket

*Sessions Table:*
- Express session storage
- Session ID, data (JSON), and expiration
- Indexed on expiration for cleanup

**Storage Layer Abstraction:**
- IStorage interface defining all database operations
- Implementation uses Drizzle ORM with PostgreSQL
- Type-safe queries with full TypeScript inference
- Complex joins for enriched data (StreamWithHost, UserWithStats)

### External Dependencies

**Replit Auth:**
- OpenID Connect authentication provider
- User identity management
- Session token issuance and validation
- Environment-based configuration (ISSUER_URL, REPL_ID, SESSION_SECRET)

**Database:**
- Neon PostgreSQL serverless database
- Connection string via DATABASE_URL environment variable
- Automatic connection pooling and scaling

**UI Component Library:**
- Radix UI primitives for accessible, unstyled components
- Comprehensive set: Dialog, Dropdown, Popover, Toast, Avatar, etc.
- Custom styling via Tailwind CSS
- Shadcn/ui configuration for component generation

**Development Tools:**
- Replit-specific Vite plugins for development experience
- Runtime error overlay
- Dev banner and cartographer for debugging
- Custom build script using esbuild for server bundling

**Build & Deployment:**
- Vite for client-side bundling (React, TypeScript, CSS)
- esbuild for server-side bundling with selective dependency externalization
- Production build outputs to `dist/` directory
- Static file serving for SPA routing fallback