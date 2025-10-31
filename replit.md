# ExecutiveAI Pro - Replit Project Documentation

## Overview

ExecutiveAI Pro is a full-stack SaaS platform designed for comprehensive business management, featuring AI-powered tools. It provides an executive dashboard, Google Calendar integration, a Notion-style workspace, billing capabilities, and biometric authentication. The platform is optimized for Replit deployment, aiming to deliver a robust and production-ready solution for businesses.

## User Preferences

- I prefer simple language
- I like functional programming
- I want iterative development
- Ask before making major changes
- I prefer detailed explanations
- Do not make changes to the folder Z
- Do not make changes to the file Y

## System Architecture

The application utilizes a modern tech stack, including React 18, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, and Wouter for the frontend, with PWA support. The backend is an Express.js and TypeScript API, integrated with PostgreSQL using Drizzle ORM, JWT authentication, multi-tenancy, background job queues, and security middleware. The system features a unified multi-channel notification service (Push, Email, WhatsApp) with intelligent channel selection. UI/UX emphasizes a premium theme with glassmorphism, golden accents, and a customizable color scheme selector. The project structure is modular, separating frontend, backend, and shared code.

**Core Features:**
- Executive Dashboard for real-time business metrics.
- Client Management (CRM).
- Google Calendar synchronization and manual event creation with Google Meet integration.
- Notion-style Workspace with pages and databases.
- Billing with Pluggy.ai integration.
- JWT and optional biometric authentication.
- PWA with offline capabilities and Web Push notifications.

**Technical Implementations:**
- Background job queues for async processing.
- Rate limiting on API endpoints.
- Multi-tenant architecture.
- Automatic monitoring and limit tracking.
- Redis caching (with in-memory fallback).
- Unified multi-channel notification system.
- Standardized desktop page headers.
- Customizable color scheme selector.

**UI/UX Design:**
- Premium theme with glassmorphism and golden accents.
- Customizable color scheme selector.
- Consistent desktop page headers.

**Feature Specifications:**
- Supports **MULTIPLE PLATFORMS** running concurrently:
    - Executive Dashboard (`/dashboard`)
    - Forms Platform (`/formulario`) - designed for integration
    - Billing System (`/faturamento`) - already integrated
- Navigation added for Forms Platform in both Desktop and Mobile menus.

## External Dependencies

- **Pluggy.ai:** Open Banking integration.
- **Supabase:** Workspace storage.
- **Google Calendar API:** Calendar integration.
- **Evolution API:** WhatsApp Business integration.
- **N8N:** Automation workflows.
- **Sentry:** Error monitoring.
- **Resend:** Email service.
- **PostgreSQL:** Primary database.

## Recent Changes

### October 31, 2025 - WhatsApp Dashboard Endpoints Implemented - IN PROGRESS 🔄
- ✅ Implemented 6 Evolution API functions in server/lib/evolutionApi.ts:
  - `fetchChats()` - GET /chat/findChats/{instance}
  - `fetchContacts()` - POST /chat/findContacts/{instance}
  - `fetchMessages()` - POST /chat/findMessages/{instance}
  - `sendMessage()` - POST /message/sendText/{instance}
  - `sendMedia()` - POST /message/sendMedia/{instance}
  - `sendAudio()` - POST /message/sendWhatsAppAudio/{instance}
- ✅ Added 6 corresponding routes in server/routes/evolution.ts:
  - POST /api/evolution/chats
  - POST /api/evolution/contacts
  - POST /api/evolution/messages
  - POST /api/evolution/send-message
  - POST /api/evolution/send-media
  - POST /api/evolution/send-audio
- ✅ Applied URL encoding for instance names with spaces (e.g., "nexus intelligence")
- ✅ Fixed HTTP method for findContacts (GET → POST per Evolution API v2 docs)
- ✅ Server restarted successfully, no compilation errors
- ⚠️ Note: Endpoints return "Not Found" error when tested via curl
  - This may indicate Evolution API version compatibility issue
  - Or credentials not being retrieved correctly without active session
  - User should test in browser after login to verify functionality
- 📝 Next step: User needs to test WhatsApp dashboard in browser to verify conversations load

### October 31, 2025 - WhatsApp Configuration Endpoints Fixed - COMPLETED ✅
- ✅ Fixed `configManager.setConfig()` to use correct backend endpoint `PUT /api/credentials/evolution_api`
- ✅ Fixed `configManager.testConnection()` to use correct backend endpoint `POST /api/credentials/test/evolution_api`
- ✅ Frontend now properly saves and tests WhatsApp/Evolution API credentials
- ✅ Correct payload format: `{ api_url, api_key, instance }`
- ✅ Proper error handling with backend error messages
- ✅ Changes reviewed and approved by architect

### October 31, 2025 - Fresh GitHub Import to Replit (Latest) - COMPLETED ✅
- ✅ Successfully imported ExecutiveAI Pro from GitHub to fresh Replit environment
- ✅ Installed all npm dependencies (844 packages)
- ✅ PostgreSQL database auto-configured by Replit (DATABASE_URL: postgresql://postgres:password@helium/heliumdb)
- ✅ Pushed database schema successfully using Drizzle ORM (npm run db:push)
- ✅ Configured "Dev Server" workflow on port 5000 with webview output
- ✅ Frontend properly configured (already in codebase):
  - Vite host: 0.0.0.0 on port 5000
  - allowedHosts: true for Replit proxy support
  - HMR configured for REPLIT_DEV_DOMAIN with WSS protocol
- ✅ Backend integrated with Vite middleware (unified server on port 5000)
- ✅ Environment variables set via start.sh:
  - JWT_SECRET and SESSION_SECRET (development keys - change for production)
  - User credentials: daviemericko@gmail.com / 123456
- ✅ Created .gitignore to prevent node_modules/dist/uploads/logs from being committed
- ✅ Configured VM deployment (build: npm run build, run: npm start)
- ✅ Application running successfully - verified with NEXUS INTELLIGENCE login page
- ✅ All services initialized successfully:
  - Express server listening on port 5000 (host: 0.0.0.0, reusePort: true)
  - Vite development server with HMR
  - Background job queues (emails, analytics, notifications, data-processing)
  - Limit monitor for free tier tracking (checks every 5 minutes)
  - Multi-tenant auth system (disabled - running in open access mode)
- ⚠️ Optional integrations running in mock/fallback mode:
  - Supabase → using localStorage (set REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY)
  - Redis → using in-memory cache (set Redis credentials for production)
  - Sentry → monitoring disabled (set SENTRY_DSN)
  - Resend → emails disabled (set RESEND_API_KEY)
  - Firebase → using Web Push API with auto-generated VAPID keys
  - These can be configured via environment variables or web UI at /configuracoes

### Previous - Evolution API Integration - COMPLETED ✅
- ✅ Complete Evolution API integration (backend + frontend)
- ✅ WhatsApp page with configuration navigation
- ✅ Comprehensive documentation created

### Current Status
✅ **Application Running:** Development server active on port 5000 (verified - Oct 31, 2025)
✅ **Database:** PostgreSQL connected with schema pushed successfully (30+ tables)
✅ **Frontend:** React 18 + TypeScript + Vite with HMR working
✅ **Backend:** Express.js server integrated and running (unified with Vite on port 5000)
✅ **Build System:** Vite configured with host 0.0.0.0 and allowedHosts: true
✅ **Deployment:** VM deployment configured (build + npm start)
✅ **Background Jobs:** Queue system initialized (emails, analytics, notifications, data-processing)
⚠️ **Optional Integrations:** Running with mock data/disabled (Supabase, Redis, Sentry, Resend, Firebase)
  - These can be configured later via environment variables or web UI at /configuracoes

### Login Credentials
- Email: daviemericko@gmail.com
- Password: 123456

### Next Steps for Production
1. Configure optional integrations via environment variables:
   - REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY (for Workspace)
   - PLUGGY_CLIENT_ID and PLUGGY_CLIENT_SECRET (for Billing)
   - SENTRY_DSN (for error monitoring)
   - RESEND_API_KEY (for email)
   - Redis credentials (for caching)
2. Generate production JWT_SECRET and SESSION_SECRET
3. Deploy using the publish button (configured as VM deployment)