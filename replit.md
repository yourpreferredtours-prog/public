# HEBC Church Website

## Overview

This is a modern, multilingual church website for the Haitian Evangelical Baptist Church (HEBC) of Homestead, Florida. The application serves as a digital presence for the church community, providing information about services, ministries, events, and leadership in three languages: English, French, and Haitian Kreyol.

## System Architecture

### Frontend Architecture
- **React 18** with TypeScript for the user interface
- **Vite** as the build tool and development server
- **Tailwind CSS** with Shadcn/ui components for styling
- **Wouter** for client-side routing
- **TanStack React Query** for server state management
- **React Hook Form** with Zod validation for form handling

### Backend Architecture  
- **Express.js** server with TypeScript
- **Drizzle ORM** with PostgreSQL for database operations
- **RESTful API** endpoints for content management
- **In-memory storage** with fallback to database integration

### Component Architecture
- Modular component structure with clear separation of concerns
- Custom UI components built on Radix UI primitives
- Internationalization support with language switching
- Responsive design optimized for mobile and desktop

## Key Components

### Core Pages and Components
- **Home Page**: Main landing page with hero section, latest messages, and event highlights
- **Language Support**: Full trilingual support (English, French, Haitian Kreyol)
- **Church Sections**: New visitor information, ministries, leadership, service times
- **Mission Work**: Information about Haitian missionary churches and orphanage
- **Contact Information**: Location details, transportation, and social media links

### Ministry Management
- Dynamic ministry listing with detailed information
- Service times and scheduling
- Event management and announcements
- Leadership profiles and contact information

### Content Management
- Multilingual content system with translation keys
- Static content configuration for church information
- Dynamic event and ministry data from API
- Image assets and branding integration

## Data Flow

### Client-Side Flow
1. User visits website and selects preferred language
2. Language context propagates through all components
3. Content is rendered with appropriate translations
4. API calls fetch dynamic data (events, ministries)
5. Forms handle user interactions with validation

### Server-Side Flow
1. Express server serves static assets and API endpoints
2. Drizzle ORM handles database queries and migrations
3. In-memory storage provides fallback data management
4. API endpoints return JSON data for client consumption

### Database Schema
- **Users**: Basic user management (currently minimal)
- **Events**: Church events with scheduling and details
- **Ministries**: Church ministry information and leadership

## External Dependencies

### Frontend Dependencies
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **React Query**: Server state management
- **Date-fns**: Date manipulation utilities
- **Lucide React**: Icon system

### Backend Dependencies
- **Drizzle ORM**: Type-safe database toolkit
- **Neon Database**: PostgreSQL cloud database
- **Express**: Web application framework
- **Zod**: Schema validation library

### Development Tools
- **Vite**: Build tool with HMR
- **TypeScript**: Type safety and developer experience
- **ESBuild**: Fast JavaScript bundler
- **Replit Integration**: Development environment optimization

## Deployment Strategy

### Build Process
1. Vite builds the client-side React application
2. ESBuild bundles the server-side Express application
3. Static assets are optimized and copied to dist directory
4. Environment variables configure database connections

### Production Setup
- Client files served from `/dist/public`
- Server runs from `/dist/index.js`
- Database migrations managed through Drizzle Kit
- Environment variables handle database URL and configuration

### Development Workflow
- Hot module replacement for rapid development
- TypeScript checking for type safety
- Database schema changes via push commands
- Integrated development server with API proxy

## Changelog

- August 17, 2025: Enhanced Mission Work section with interactive Haiti map, Haitian flag integration, authentic photos, and modern design
- August 17, 2025: Complete gallery redesign with 35+ authentic church photos organized by categories
- July 02, 2025: Initial setup

## User Preferences

Preferred communication style: Simple, everyday language.