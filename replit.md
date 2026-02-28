# TurniManager - Employee Shift Management System

## Overview

TurniManager is a comprehensive employee shift management application built for managing work schedules across multiple locations. The system enables administrators to manage employees, assign shifts, and calculate monthly salaries based on different shift types and hourly rates. The application features a modern Italian interface with support for three shift types (morning, afternoon, night) across five different locations.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Updates (August 18, 2025)

### Completed Features
1. **Dark Mode System**: Full dark/light theme implementation with user toggle and system preference detection
2. **Push Notifications**: Complete notification system with Service Worker, desktop notifications, and PWA support
3. **Analytics Dashboard**: Interactive dashboard with charts, KPIs, and business insights using Recharts
4. **Vacation Management**: Full vacation/leave request system with approval workflow and calendar integration
5. **Email System Enhancement**: SendGrid integration with error handling and test capabilities
6. **Navigation Update**: Enhanced navigation with theme toggle and new section links
7. **PWA Configuration**: Manifest.json and Service Worker for app-like experience

### Technical Improvements
- TypeScript error resolution across all components
- Enhanced error handling for API integrations
- Responsive design improvements for mobile devices
- Component architecture refinements for better maintainability
- Service Worker registration for offline capabilities

## System Architecture

### Frontend Architecture

The frontend is built using **React** with **TypeScript** and **Vite** as the build tool. The application follows a component-based architecture with:

- **UI Framework**: Radix UI components with shadcn/ui styling system
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Form Handling**: React Hook Form with Zod validation
- **Date Handling**: date-fns library with Italian locale support

The component structure separates UI components, pages, and modals for maintainability. Path aliases are configured for clean imports (`@/` for client components, `@shared/` for shared types).

### Backend Architecture

The backend uses **Node.js** with **Express.js** in ESM format, providing a RESTful API architecture:

- **Database Layer**: Drizzle ORM with PostgreSQL (configured for Neon serverless)
- **API Structure**: RESTful endpoints for employees, shifts, and salary calculations
- **Schema Validation**: Zod schemas shared between frontend and backend
- **Session Management**: Express sessions with PostgreSQL storage
- **Error Handling**: Centralized error middleware with structured responses

The server implements a clean separation between routes, storage layer, and database configuration.

### Database Design

The database schema supports the core business logic with three main entities:

- **Employees**: Basic employee information (name, email, phone)
- **Shifts**: Individual shift assignments with date, type, location, and employee association
- **Shift Rates**: Configurable hourly rates per employee and shift type

The schema uses PostgreSQL enums for shift types (`mattina`, `pomeriggio`, `notte`) and locations (`saturnia_terme`, `la_cpn`, `saragiolo`, `mare`, `saturnia_2`), ensuring data consistency.

### Key Features

- **Employee Management**: CRUD operations for employee records with availability tracking
- **Shift Scheduling**: Weekly calendar view with drag-and-drop shift assignment
- **Salary Calculation**: Monthly salary computation based on shift hours and configurable rates
- **Weekly Limits**: Built-in constraint of maximum 5 shifts per employee per week
- **Multi-location Support**: Shift assignment across five different work locations
- **Email Notifications**: Automated email notifications for shift assignments using SendGrid
- **Push Notifications**: Desktop and mobile push notifications with Service Worker support
- **Role-based Access**: Master (administrator) and Employee roles with different permission levels
- **Time Tracking**: Clock-in/clock-out functionality for accurate hour tracking
- **Dark Mode**: Complete dark/light theme system with user preference persistence
- **Analytics Dashboard**: Interactive charts and KPI monitoring with Recharts
- **Vacation Management**: Complete system for managing employee vacation requests and approvals
- **PWA Support**: Progressive Web App capabilities with offline support and app installation

### Development Environment

The application is configured for development in Replit with:

- **Hot Module Replacement**: Vite development server with HMR
- **TypeScript**: Full type safety across the entire stack
- **Database Migrations**: Drizzle Kit for schema management
- **Build Process**: Vite for frontend bundling, esbuild for backend compilation

The monorepo structure keeps frontend, backend, and shared code organized while maintaining clear boundaries between concerns.

## External Dependencies

### Database
- **Neon Database**: Serverless PostgreSQL database with connection pooling
- **Drizzle ORM**: Type-safe database toolkit with migration support

### UI and Styling
- **Radix UI**: Headless UI components for accessibility and functionality
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography
- **Recharts**: Data visualization library for analytics charts
- **Theme System**: Complete dark/light mode support with system preference detection

### Email Services
- **SendGrid**: Email delivery service for shift assignment notifications
- **Custom Email Templates**: HTML email templates with Italian localization

### Development Tools
- **Vite**: Frontend build tool with development server
- **TanStack Query**: Data fetching and caching library
- **Zod**: Schema validation for type-safe data handling
- **date-fns**: Date manipulation library with internationalization

### Runtime Environment
- **Node.js**: JavaScript runtime for backend services
- **Express.js**: Web framework for API development
- **TypeScript**: Static type checking for enhanced developer experience