# منصة إدارة المراجعات النهائية

## Overview

A free educational review platform (مبادرة المراجعات المجانية) designed for Egyptian students in 6th grade primary and 3rd grade preparatory. The platform enables students to register for free review sessions, select their preferred schedule, and retrieve their personalized timetables. Administrators can manage teachers, sessions, students, and attendance through a comprehensive dashboard.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18+ with TypeScript, using Vite as the build tool

**Routing**: Wouter for client-side routing with the following page structure:
- Student-facing pages: Home, Registration, Schedule Retrieval
- Admin pages: Dashboard, Teachers, Sessions, Students, Attendance, Settings

**State Management**: TanStack Query (React Query) for server state management with custom query client configuration that handles authentication and error states

**UI Component System**: 
- shadcn/ui components (New York style variant) with Radix UI primitives
- Tailwind CSS for styling with custom design tokens
- RTL-first design for Arabic language support
- Cairo and Tajawal fonts from Google Fonts for Arabic typography

**Design System Decisions**:
- Material Design principles adapted for Arabic educational context
- Custom color scheme with HSL-based theming supporting light/dark modes
- Consistent spacing scale using Tailwind units (2, 4, 6, 8, 12, 16, 20)
- Mobile-first responsive design (60%+ mobile users expected)

### Backend Architecture

**Server Framework**: Express.js with TypeScript running on Node.js

**Build Process**: 
- Custom build script using esbuild for server bundling
- Vite for client-side bundling
- Selected dependencies are bundled to reduce syscalls and improve cold start times

**Storage Layer**: 
- Abstracted storage interface (IStorage) with PostgreSQL implementation (DatabaseStorage)
- Full CRUD operations for all entities via Drizzle ORM
- Student code generation with uniqueness validation

**Session Management**: Express session middleware with configurable storage (supports both memory and PostgreSQL via connect-pg-simple)

**Development Environment**:
- Vite dev server with HMR for development
- Custom error overlay and development tooling for Replit environment
- Automatic module reloading during development

### Data Storage Solutions

**Database**: PostgreSQL configured via Drizzle ORM

**Schema Management**:
- Drizzle Kit for migrations (stored in /migrations directory)
- Schema definitions in shared/schema.ts for code sharing between client and server
- Zod integration via drizzle-zod for runtime validation

**Current Schema**:
- **site_settings**: Initiative name, academy name, start/end dates, descriptions (singleton pattern)
- **sponsors**: Sponsor logos and links for the homepage
- **admins**: Admin users with bcrypt-hashed passwords
- **teachers**: Teacher profiles with subject, gradeLevelId, attendanceType (حضوري/أونلاين), and schedule fields
- **students**: Student registrations with unique codes and grade level reference
- **student_teachers**: Junction table linking students to their chosen teachers (many-to-many)
- **sessions**: Review session schedules (legacy)
- **student_sessions**: Legacy junction for students-sessions (maintained for backwards compatibility)
- **attendance**: Student attendance tracking
- **grade_levels**: Grade level definitions
- **subjects**: Subject definitions
- **announcements**: Admin announcements with types (info/success/warning/error), display locations (homepage/registration), and active status

**Registration Flow**:
1. Step 1: Personal data (name, phone, school)
2. Step 2: Grade level selection
3. Step 3: Teacher selection (shows teachers for selected grade with subject, schedule, attendance type)
4. Step 4: Confirmation and submit

**Phone Validation**: Phone numbers must be unique - duplicate registrations are blocked with message directing to code retrieval

**Design Decisions**:
- Shared schema between frontend and backend ensures type safety
- UUID generation using PostgreSQL's gen_random_uuid()
- Zod schemas for validation aligned with database schema

### Authentication and Authorization

**Implementation**: 
- Session-based authentication with express-session
- Role-based access control distinguishing between students and administrators
- Password hashing using bcrypt for secure password storage
- Default admin account seeded on first startup (admin/admin123) - should be changed after deployment

**Admin Dashboard Features**:
- Settings management (initiative name, academy name, dates, descriptions)
- Sponsor management (CRUD operations)
- Announcements management (create, edit, delete, toggle active status, target homepage/registration pages)
- Protected routes with isAdminAuthenticated middleware and Zod request validation

### Module Resolution and Path Aliases

**TypeScript Paths**:
- `@/*` → client/src/*
- `@shared/*` → shared/*
- `@assets/*` → attached_assets/*

**Rationale**: Clean imports, easier refactoring, and clear separation between client and shared code

## External Dependencies

### Third-Party UI Libraries
- **Radix UI**: Unstyled, accessible component primitives (accordion, dialog, dropdown, select, etc.)
- **shadcn/ui**: Pre-styled components built on Radix UI
- **Lucide React**: Icon library for consistent iconography

### Data Management
- **TanStack Query**: Server state management with caching and synchronization
- **React Hook Form**: Form state management with Zod resolver for validation
- **Zod**: Schema validation library used across client and server

### Database & ORM
- **PostgreSQL**: Primary database (configured but may need provisioning)
- **Drizzle ORM**: Type-safe ORM with excellent TypeScript support
- **node-postgres (pg)**: PostgreSQL client for Node.js

### Styling & UI Utilities
- **Tailwind CSS**: Utility-first CSS framework
- **class-variance-authority**: Type-safe variant handling for components
- **tailwind-merge**: Intelligent Tailwind class merging
- **clsx**: Conditional class name utility

### Development Tools
- **Vite**: Fast build tool and dev server
- **esbuild**: JavaScript bundler for production server builds
- **tsx**: TypeScript execution engine for development

### Date Handling
- **date-fns**: Date utility library (v3.6.0)

### Replit-Specific Integrations
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay
- **@replit/vite-plugin-cartographer**: Code exploration tool
- **@replit/vite-plugin-dev-banner**: Development environment indicator

### Additional Libraries (Package.json indicates presence)
- **express-session**: Session middleware
- **connect-pg-simple**: PostgreSQL session store
- **wouter**: Lightweight routing library
- **embla-carousel-react**: Carousel component

### Arabic Language Support
- Google Fonts API for Cairo and Tajawal typefaces
- RTL CSS utilities via Tailwind