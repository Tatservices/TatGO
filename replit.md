# Overview

TatGO is a corporate transport management platform operated by TAT Integrated Facility Management Services Pvt Ltd, serving corporate clients and contracted drivers in Bangalore, India. The platform provides a B2B solution for corporate transport bookings, real-time driver tracking, trip management, and driver assignment workflow. Built as a full-stack application with a React frontend and Express backend, it features BMW-inspired design aesthetics and focuses on real-time information integration between customers, drivers, and transport management.

# User Preferences

- **Communication style**: Simple, everyday language
- **App name**: TatGO (changed from CarBook)
- **Currency**: Indian Rupees (INR) - converted from USD at 83.5 exchange rate
- **Design theme**: BMW-inspired vibrant design with premium aesthetics
- **Company branding**: Removed TAT company details for clean, modern experience
- **Target market**: Corporate transport services with B2B focus
- **Business model**: Corporate clients book → TAT assigns drivers → Real-time tracking
- **Vision**: Real-time corporate transport management with driver assignment workflow
- **Key features**: Real-time tracking, driver details visibility, corporate booking management

# System Architecture

## Frontend Architecture

**Framework & UI**: Built with React 18 using TypeScript, featuring a component-based architecture with Vite as the build tool. The UI leverages shadcn/ui components built on top of Radix UI primitives, providing a consistent design system with Tailwind CSS for styling.

**Routing & Navigation**: Uses Wouter for client-side routing with role-based navigation. The application automatically redirects users to appropriate dashboards based on their user type (customer vs driver) and includes a mobile-first bottom navigation system.

**State Management**: Implements TanStack Query (React Query) for server state management, providing automatic caching, background updates, and optimistic updates. Local state is managed through React hooks with form validation handled by React Hook Form with Zod schemas.

**Mobile-First Design**: Designed as a Progressive Web App (PWA) with a mobile-first responsive design. The layout is optimized for mobile devices with a maximum width container and touch-friendly interfaces.

## Backend Architecture

**Server Framework**: Express.js server with TypeScript, featuring middleware for request logging, JSON parsing, and error handling. The server implements a RESTful API design with proper HTTP status codes and error responses.

**Database Layer**: Uses Drizzle ORM with PostgreSQL (via Neon serverless), providing type-safe database operations. The schema includes comprehensive tables for users, bookings, earnings, support tickets, and session management.

**API Structure**: Organized into logical route groups with proper middleware chains. API endpoints follow RESTful conventions with consistent response formats and comprehensive error handling.

## Authentication & Authorization

**Authentication Strategy**: Implements Replit Auth using OpenID Connect with Passport.js. Sessions are stored in PostgreSQL using connect-pg-simple with configurable TTL and secure cookie settings.

**Authorization Model**: Role-based access control with user types (customer/driver) determining available features and UI elements. Middleware ensures proper authentication on protected routes with automatic redirects for unauthorized access.

**Session Management**: Persistent sessions with PostgreSQL storage, supporting secure cookies with HTTPOnly flags and CSRF protection through session secrets.

## Data Storage & Schema

**Database Design**: PostgreSQL database with Drizzle ORM providing type-safe operations. Schema includes users, bookings, earnings, support tickets, and session tables with proper relationships and constraints.

**Data Validation**: Comprehensive validation using Zod schemas for both client and server-side validation. Schemas are shared between frontend and backend ensuring consistency.

**Migration Strategy**: Drizzle Kit handles database migrations with environment-based configuration and automatic schema synchronization.

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL database with connection pooling and automatic scaling
- **Drizzle ORM**: Type-safe database toolkit with migration support

## Authentication Services
- **Replit Auth**: OpenID Connect provider for user authentication and session management

## UI Framework & Components
- **Radix UI**: Headless component library providing accessible UI primitives
- **shadcn/ui**: Pre-built component system with customizable design tokens
- **Tailwind CSS**: Utility-first CSS framework for styling

## Development Tools
- **Vite**: Frontend build tool with hot module replacement and optimized bundling
- **TypeScript**: Static type checking across the entire application
- **ESLint/Prettier**: Code formatting and linting for consistent code quality

## Third-Party Libraries
- **TanStack Query**: Server state management with caching and synchronization
- **React Hook Form**: Form handling with validation integration
- **Zod**: Schema validation for runtime type checking
- **Wouter**: Lightweight client-side routing
- **date-fns**: Date manipulation and formatting utilities

## Development Environment
- **Replit**: Cloud-based development environment with integrated deployment
- **PostCSS**: CSS processing with Tailwind CSS integration

## Current Status (August 2025)
- **Complete Corporate Workflow**: Full implementation matching exact business requirements
- **Backend API**: 30+ endpoints including corporate booking workflow (email/call → driver assignment → PIN authentication → billing)
- **Database Schema**: Enhanced with driver notifications, vehicle tracking, trip communications, and billing tables
- **Admin Features**: Corporate booking form, driver management, real-time tracking, billing overview
- **Driver Workflow**: Booking notifications, acceptance system, PIN-based trip start/end, charge entry
- **Customer Experience**: 60-minute tracking window, PIN authentication, automated notifications
- **Authentication**: Role-based access with admin/driver/customer dashboards - FULLY OPERATIONAL
- **Real-Time Features**: Vehicle tracking, driver notifications, trip status updates
- **Billing Integration**: Complete charge breakdown (tolls, parking, other) for corporate billing
- **Recent Fixes (Aug 9, 2025)**: Resolved authentication strategy errors, race condition issues, routing problems, and database query failures. System is now stable and fully functional.
- **Complete Routing Rebuild (Aug 9, 2025)**: Scrapped complex routing system and built ultra-simple solution. New clean structure: `/customer`, `/driver`, `/admin` with direct window.location navigation and single Switch component. Eliminated all React routing complexity.
- **Routing Success (Aug 9, 2025)**: Final routing implementation working correctly. CustomerDashboard loads properly with authentication and API calls functional. System fully operational with clean URLs.
- **Final Victory (Aug 9, 2025)**: Pure JavaScript routing approach completely successful! CustomerDashboard displaying correctly with user data, BMW-inspired design, booking information, and bottom navigation. All 404 errors eliminated. TatGO platform fully operational.
- **Complete Navigation Fix (Aug 9, 2025)**: Fixed all routing redirect issues. Landing page "Continue as Customer/Driver" now properly routes users to correct dashboards. Added localStorage role tracking, created missing pages (History, Support, Profile, Earnings), fixed bottom navigation routing. Driver earnings page correctly navigates to earnings instead of admin panel. All navigation buttons work properly with role-based routing.
- **Currency & UI Enhancements (Aug 10, 2025)**: Replaced all $ signs with ₹ (rupee) symbols in admin dashboard. Fixed main app navigation redirects using window.location.href instead of pathname. Enhanced driver management with add/delete functionality showing Driver Name, Cab Reg No, Cab Type, and Mobile No. Updated Trip Assignment Center to display Booking ID, Customer Name, and type of trips. Added comprehensive driver management dialog with form validation.
- **Landing Page Branding & Design (Aug 10, 2025)**: Integrated official TAT company logo with white background for maximum visibility. Updated TatGO text to blue color for brand consistency. Applied dark blue color to "Corporate Transport Solutions" subtitle and turquoise color to inspirational quote. Added professional feature cards showcasing Verified Drivers, Live Tracking, 24/7 Service, and Smart Billing. Removed promotional sections to focus on core corporate transport functionality.