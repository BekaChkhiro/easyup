# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

EasyUp is a React-based social media content management platform for agencies, built with TypeScript and Vite. The application manages multi-organization workflows for creating, approving, and publishing social media content across multiple platforms (Facebook, Instagram, TikTok, LinkedIn, Twitter).

## Key Commands

```bash
# Development
npm install          # Install dependencies
npm run dev         # Start dev server on http://0.0.0.0:3000

# Production
npm run build       # Build for production
npm run preview     # Preview production build
```

## Environment Configuration

The app requires a `GEMINI_API_KEY` environment variable set in `.env.local`:
```
GEMINI_API_KEY=your_api_key_here
```

This is exposed to the app via vite.config.ts as `process.env.GEMINI_API_KEY` and `process.env.API_KEY`.

## Architecture Overview

### Data Layer (Mock Mode)

**CRITICAL**: This application currently runs in **mock mode** - all data is stored in browser localStorage via `lib/mockDb.ts`, NOT in a real database. Supabase is stubbed out in `lib/supabase.ts`.

- **lib/mockDb.ts**: In-memory database with localStorage persistence (key: `easyup_mock_db_v11_single_project_rich`)
- All data operations (CRUD) go through mockDb methods: `find()`, `filter()`, `insert()`, `update()`, `delete()`
- Seed data includes users, organizations, roles, and sample content

### Type System

**types.ts** contains all TypeScript interfaces and type definitions. Key types:

- **User types**: `User`, `CurrentUser`, `UserRoleName` (7 roles: super_admin, account_manager, copywriter, designer, content_creator, advertiser, client)
- **Organization types**: `Organization`, `UserOrganization`, `Invitation`, `TeamMember`
- **Project types**: `Project`, `ProjectStatus`, `ProjectSettings`, `ProjectMember`, `ProjectPermission`
- **Content types**: `Idea`, `IdeaStatus`, `IdeaAsset`, `AssetStatus`, `IdeaComment`, `IdeaApproval`
- **Task types**: `Task`, `TaskStatus`, `TaskPriority`, `TaskChecklistItem`
- **Budget types**: `ProjectBudget`, `PostCampaign`, `CampaignMetric`
- **Platform types**: `Platform`, `PostType`

### Authentication & Context

- **context/AuthContext.tsx**: Manages user authentication state, organization switching, and role-based access
  - Uses localStorage for session persistence (`easyup_session_user_id`, `easyup_last_org_id`)
  - `CurrentUser` includes multi-org membership with current organization context
  - `switchOrganization()` allows switching between user's organizations

- **context/ToastContext.tsx**: Global toast notifications

### Routing & Guards

**App.tsx** defines all routes using react-router-dom v6 with HashRouter:

- **Route Guards**:
  - `ProtectedRoute`: Redirects unauthenticated users to `/login`
  - `PublicRoute`: Redirects authenticated users away from auth pages

- **Route Structure**:
  - Public auth routes: `/login`, `/register`, `/forgot-password`, `/reset-password`
  - Semi-public: `/invite/:token` (team invitations), `/approve/:token` (guest approval)
  - Protected dashboard routes under `/*` with `DashboardLayout`

- **Key Dashboard Routes**:
  - `/` - Dashboard home
  - `/projects` - Projects list
  - `/projects/:id` - Project details
  - `/projects/:id/ideas` - Manage content/ideas (ManageContentPage)
  - `/projects/:id/ideas/:ideaId` - Idea details
  - `/projects/:id/budget` - Project budget
  - `/my-tasks` - User's assigned tasks
  - `/chat` - Team chat
  - `/analytics` - Analytics dashboard
  - `/org-settings` - Organization settings
  - `/settings` - User settings

### Service Layer

All business logic is in **services/** directory:

- **authMock.ts**: Mock authentication
- **userService.ts**: User operations
- **organizationService.ts**: Organization and team management
- **projectService.ts**: Project CRUD
- **ideaService.ts**: Content idea management
- **assetService.ts**: File upload and asset management
- **taskService.ts**: Task management with comments and attachments
- **budgetService.ts**: Budget tracking and campaign metrics
- **chatService.ts**: Messaging and conversations
- **analyticsService.ts**: Activity logs and reports
- **guestLinkService.ts**: Public approval links

### Content Workflow

The platform implements a multi-stage approval workflow for content ideas:

1. **draft** - Initial creation
2. **pending_approval** - Waiting for concept approval
3. **in_production** - Concept approved, creating assets
4. **pending_final_review** - Assets uploaded, waiting for visual approval
5. **scheduled** - Final approved, on calendar
6. **published** - Complete
7. **changes_requested** / **rejected** - Revision states

Project settings (ProjectSettings type) control:
- Workflow requirements (client approval, asset requirements)
- Role-based permissions (create_ideas, edit_content, approve_concept, upload_assets, final_approval, manage_budget)
- Notification preferences

### Component Organization

Components are organized by feature in **components/** directory:

- **ideas/**: Content calendar, idea cards, approval modals, status badges, bulk actions
- **assets/**: Asset upload modal, gallery view
- **tasks/**: Kanban board, task cards, task detail modal, calendar view
- **projects/**: Project creation, settings tabs, activity feed, chat sidebar
- **org/**: Organization switcher, invite member modal
- **analytics/**: Report generation modal
- **budget/**: Campaign and metric modals
- **chat/**: Chat window and sidebar
- **guest/**: Public link generation
- **ui/**: Reusable UI components (Button, Input, Card, SmartDatePicker, etc.)

### Layouts

- **layouts/AuthLayout.tsx**: Layout for authentication pages
- **layouts/DashboardLayout.tsx**: Main app layout with sidebar navigation

### Path Aliases

TypeScript and Vite are configured with `@/*` alias pointing to project root:
```typescript
import { Component } from '@/components/Component'
import { type User } from '@/types'
```

## Development Guidelines

### Working with Mock Data

When adding features that require data:
1. Define types in types.ts first
2. Add seed data to lib/mockDb.ts if needed
3. Create/update service in services/ to handle CRUD
4. Use mockDb methods (`find`, `filter`, `insert`, `update`, `delete`)
5. Remember all data is in localStorage - clearing browser data resets to seed

### Adding New Routes

1. Define page component in pages/dashboard/ or pages/auth/
2. Add route to App.tsx with appropriate guard (ProtectedRoute/PublicRoute)
3. Update DashboardLayout sidebar if adding navigation item

### Working with Permissions

Check user role via `useAuth()` hook:
```typescript
const { user } = useAuth();
const currentRole = user?.currentRole; // UserRoleName
```

Reference `ProjectSettings.permissions` for role-based feature access.

### File Uploads

File uploads use Supabase storage (mocked). The mock returns placeholder URLs:
```typescript
// Mock returns: 'https://via.placeholder.com/300'
```

For real implementation, configure Supabase client in lib/supabase.ts.

## Tech Stack

- **Framework**: React 19.2 with TypeScript 5.8
- **Build Tool**: Vite 6.2
- **Routing**: react-router-dom 6.22
- **Database**: Supabase (currently mocked)
- **Icons**: lucide-react
- **Charts**: recharts
- **Styling**: Utility classes (appears to be Tailwind-like)

## Future Migration Path

To migrate from mock mode to real Supabase:

1. Create `.env.local` with Supabase credentials
2. Update lib/supabase.ts with real Supabase client
3. Replace mockDb calls in services/ with Supabase queries
4. Update AuthContext to use Supabase auth
5. Remove lib/mockDb.ts and seed data
