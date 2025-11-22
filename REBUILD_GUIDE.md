# REBUILD GUIDE: OM-GPT on Better-Chatbot Foundation

## Executive Summary

**Decision: Start fresh with better-chatbot and systematically add OM-GPT features.**

Your current OM-GPT fork has accumulated too much technical debt. Better-chatbot provides a clean, professional foundation. This guide outlines how to rebuild OM-GPT features on top of better-chatbot while maintaining code quality.

## Phase 1: Project Setup & Foundation

### Step 1: Initialize New Project
```bash
# Create new directory (not in OM-GPT folder)
mkdir om-gpt-v2
cd om-gpt-v2

# Clone better-chatbot as foundation
git clone https://github.com/cgoinglove/better-chatbot.git .
git checkout -b om-gpt-rebuild

# Install dependencies
pnpm install

# Copy your environment configuration
cp ../OM-GPT/.env.example .env.example
# Edit .env.example with your required variables
```

### Step 2: Database Migration
**KEEP** better-chatbot's clean schema as foundation.

**OM-GPT features to ADD:**
- Organization tables (users belong to orgs)
- Subscription/payment tables
- Archive system tables
- Enhanced user management

**Migration Strategy:**
1. Start with better-chatbot schema (376 lines, clean)
2. Add organization tables from OM-GPT (but simplified)
3. Add payment tables (Stripe integration)
4. Add archive tables (but make them optional)

### Step 3: Core Dependencies to Add
```json
{
  "dependencies": {
    "stripe": "^18.4.0",
    "@stripe/react-stripe-js": "^3.9.1",
    "@stripe/stripe-js": "^7.8.0"
  }
}
```

**DO NOT ADD:**
- Any of the bloated dependencies from OM-GPT
- Over-engineered animation libraries
- Unused Radix components

## Phase 2: Organization Management System

### Step 2.1: Database Schema Additions
Add these tables to `src/lib/db/pg/schema.pg.ts`:

```typescript
// Organization table
export const OrganizationTable = pgTable("organization", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: text("name").notNull(),
  slug: text("slug").unique(),
  createdAt: timestamp("created_at").defaultNow(),
  // ... other fields
});

// User organization membership
export const UserOrganizationTable = pgTable("user_organization", {
  userId: uuid("user_id").references(() => UserTable.id),
  organizationId: uuid("organization_id").references(() => OrganizationTable.id),
  role: text("role").$type<"owner" | "admin" | "member">(),
  // ... other fields
});
```

### Step 2.2: Authentication Updates
**MODIFY** `src/app/(auth)/` routes to support organization context.

**ADD** organization selection during signup.

**UPDATE** middleware to handle organization permissions.

### Step 2.3: UI Components to Add
Create `src/components/organization/` directory:

- `organization-selector.tsx` - Switch between orgs
- `organization-settings.tsx` - Manage org details
- `member-management.tsx` - Add/remove members
- `invitation-system.tsx` - Invite new members

## Phase 3: Payment & Subscription System

### Step 3.1: Stripe Integration
**CREATE** `src/lib/stripe/` directory (clean version of OM-GPT's):

- `client.ts` - Stripe client configuration
- `webhooks.ts` - Webhook handlers
- `utils.ts` - Helper functions

**KEEP SIMPLE:** Start with basic subscription tiers, expand later.

### Step 3.2: Database Additions
```typescript
export const SubscriptionTable = pgTable("subscription", {
  id: text("id").primaryKey(),
  userId: uuid("user_id").references(() => UserTable.id),
  status: text("status").$type<"active" | "canceled" | "past_due">(),
  // ... Stripe fields
});
```

### Step 3.3: UI Components
**CREATE** `src/components/payment/`:

- `subscription-plans.tsx` - Plan selection
- `payment-form.tsx` - Stripe payment UI
- `billing-history.tsx` - Payment history
- `upgrade-prompt.tsx` - Upgrade CTAs

## Phase 4: Enhanced Admin Dashboard

### Step 4.1: Admin Routes
**CREATE** `src/app/admin/` directory:

- `page.tsx` - Main admin dashboard
- `users/page.tsx` - User management
- `analytics/page.tsx` - System analytics
- `system/page.tsx` - System settings

### Step 4.2: Admin Components
**CREATE** `src/components/admin/`:

- `user-management-dashboard.tsx` - User CRUD operations
- `system-analytics-dashboard.tsx` - Usage metrics
- `promo-code-management.tsx` - Discount codes

**KEEP LIGHT:** Don't over-engineer like OM-GPT did.

## Phase 5: Archive System

### Step 5.1: Database Schema
**ADD** simplified archive tables:

```typescript
export const ArchiveTable = pgTable("archive", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: text("name").notNull(),
  userId: uuid("user_id").references(() => UserTable.id),
  // Keep it simple
});

export const ArchiveItemTable = pgTable("archive_item", {
  archiveId: uuid("archive_id").references(() => ArchiveTable.id),
  itemId: uuid("item_id").notNull(), // thread ID or other item
  itemType: text("item_type").$type<"thread" | "agent" | "workflow">(),
});
```

### Step 5.2: UI Components
**CREATE** `src/components/archive/`:

- `archive-list.tsx` - View archives
- `create-archive-dialog.tsx` - Create new archive
- `archive-thread-dialog.tsx` - Move threads to archive

## Phase 6: Dashboard & Navigation

### Step 6.1: Dashboard Route
**CREATE** `src/app/(dashboard)/` route group:

- `layout.tsx` - Dashboard layout
- `page.tsx` - Main dashboard
- `threads/page.tsx` - Thread management
- `agents/page.tsx` - Agent management
- `workflows/page.tsx` - Workflow management

### Step 6.2: Navigation Updates
**MODIFY** existing navigation to include:

- Organization switcher
- Dashboard link
- Admin panel (for admins)
- Archive access

## Phase 7: Advanced Features (Optional)

### Step 7.1: Voice Chat Enhancement
**EXTEND** better-chatbot's voice chat with:

- Organization-wide voice sessions
- Voice chat history
- Better voice model selection

### Step 7.2: Workflow Enhancements
**ADD** OM-GPT's workflow improvements:

- Better visual workflow editor
- Workflow sharing between org members
- Workflow templates

## Phase 8: Migration & Testing

### Step 8.1: Data Migration Script
**CREATE** `scripts/migrate-from-om-gpt.ts`:

- Migrate users and organizations
- Migrate threads and messages
- Migrate agents and workflows
- Handle subscription data

### Step 8.2: Testing Strategy
- Unit tests for new components
- Integration tests for payment flow
- E2E tests for critical user journeys
- Performance testing for dashboard

## Phase 9: Deployment & Launch

### Step 9.1: Environment Configuration
**SETUP** production environment:

- Database migration
- Stripe webhooks
- File storage (Vercel Blob)
- Environment variables

### Step 9.2: Feature Flags
**IMPLEMENT** feature flags for:

- Organization features
- Payment features
- Advanced admin features

## Key Architectural Decisions

### 1. **Keep Better-Chatbot's Clean Structure**
- Don't bloat the main chat component
- Maintain separation of concerns
- Keep components focused and small

### 2. **Simplify Complex OM-GPT Features**
- Organization management: Keep core features, remove over-engineering
- Payment: Start simple, add complexity later
- Admin: Essential features only

### 3. **Progressive Enhancement**
- Start with better-chatbot's feature set
- Add OM-GPT features incrementally
- Test thoroughly at each step

### 4. **Code Quality Standards**
- No console.logs in production
- Proper TypeScript throughout
- Clean component architecture
- Comprehensive testing

## Risk Mitigation

### 1. **Feature Creep Prevention**
- Define clear MVP scope
- Use feature flags for experimental features
- Regular code reviews

### 2. **Technical Debt Control**
- Regular refactoring sessions
- Code quality gates
- Performance monitoring

### 3. **Testing Strategy**
- Automated testing for all new features
- Manual testing for complex flows
- User acceptance testing

## Timeline Estimate

- **Phase 1-2**: 1-2 weeks (Foundation + Organizations)
- **Phase 3**: 1 week (Payments)
- **Phase 4**: 1 week (Admin Dashboard)
- **Phase 5-6**: 1 week (Archive + Dashboard)
- **Phase 7-8**: 1 week (Advanced Features + Testing)
- **Phase 9**: 1 week (Deployment)

**Total: 6-8 weeks** for a clean, maintainable rebuild vs. months fixing the current mess.

## Success Criteria

- ✅ All OM-GPT features implemented
- ✅ Better performance than current version
- ✅ Maintainable codebase
- ✅ Clean architecture
- ✅ Comprehensive test coverage
- ✅ No technical debt accumulation