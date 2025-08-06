# replit.md

## Overview
RickGo is a comprehensive ride-sharing application specifically designed for auto-rickshaw services. The application provides a complete platform where users can book rides with rickshaw drivers, track their trips in real-time, and manage their ride history. The system includes full-featured interfaces for both passengers and drivers, with drivers able to register their vehicles, go online/offline, accept ride requests, and manage their earnings.

## Recent Changes (August 2025)
- ✅ Complete RickGo platform implemented and tested
- ✅ User authentication system with Replit Auth integration
- ✅ Database setup with PostgreSQL and sample data populated
- ✅ Responsive mobile-first design with bottom navigation
- ✅ Real-time driver matching and location services
- ✅ Comprehensive ride booking and management system
- ✅ Driver profile management with earnings tracking
- ✅ Rating and feedback system for completed rides
- ✅ Project ready for GitHub upload and deployment

## User Preferences
Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The frontend is built as a React Single Page Application (SPA) using modern web technologies:
- **Framework**: React with TypeScript for type safety and better development experience
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Components**: Radix UI primitives with shadcn/ui component system for accessible, customizable components
- **Styling**: Tailwind CSS with CSS custom properties for theming support
- **Form Handling**: React Hook Form with Zod for validation
- **Build Tool**: Vite for fast development and optimized builds

The application follows a mobile-first responsive design approach with a bottom navigation pattern typical of mobile ride-sharing apps.

### Backend Architecture
The backend follows a REST API architecture built on Node.js:
- **Framework**: Express.js for the web server with TypeScript
- **Database ORM**: Drizzle ORM for type-safe database operations
- **API Design**: RESTful endpoints for CRUD operations on users, drivers, rides, and ratings
- **Middleware**: Custom logging middleware for API request tracking
- **Error Handling**: Centralized error handling with proper HTTP status codes

### Database Schema
The database uses PostgreSQL with the following core entities:
- **Sessions**: Stores user session data for authentication
- **Users**: User profiles with basic information (email, name, profile image)
- **Drivers**: Driver profiles linked to users with vehicle information, ratings, and location data
- **Rides**: Trip records with pickup/destination locations, status, and pricing
- **Ride Ratings**: Rating system for completed rides

Key design decisions include using UUIDs for primary keys, storing geolocation data as decimal coordinates, and maintaining referential integrity between entities.

### Authentication System
The application implements Replit's OIDC-based authentication:
- **Provider**: Replit Auth with OpenID Connect
- **Session Management**: PostgreSQL-backed sessions with connect-pg-simple
- **Security**: HTTP-only cookies with secure flags for production
- **Authorization**: Route-level authentication middleware protecting API endpoints

This choice provides seamless integration with the Replit platform while maintaining security best practices.

### Real-time Features
The application includes location-based features for ride matching:
- **Geolocation**: Browser Geolocation API for user positioning
- **Driver Matching**: Distance-based algorithm for finding nearby available drivers
- **Location Updates**: Driver location tracking for real-time positioning
- **Status Management**: Online/offline status for driver availability

## External Dependencies

### Core Dependencies
- **@neondatabase/serverless**: PostgreSQL database connection for serverless environments
- **drizzle-orm**: Type-safe ORM for database operations with PostgreSQL dialect
- **@tanstack/react-query**: Server state management and caching for React
- **@radix-ui/***: Accessible UI component primitives
- **express**: Web server framework
- **passport**: Authentication middleware (via openid-client strategy)

### Development Tools
- **vite**: Build tool and development server
- **typescript**: Type checking and enhanced developer experience
- **tailwindcss**: Utility-first CSS framework
- **zod**: Schema validation library
- **date-fns**: Date manipulation and formatting

### Replit-Specific Integrations
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay
- **@replit/vite-plugin-cartographer**: Development tooling for Replit environment
- **connect-pg-simple**: PostgreSQL session store compatible with Replit's database

The application is optimized for deployment on Replit with specific configuration for the platform's development and production environments.