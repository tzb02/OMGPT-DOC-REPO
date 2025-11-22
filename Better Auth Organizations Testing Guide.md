# Better Auth Organizations - Testing Guide

## Implementation Complete ✅

All 15/15 development tasks have been completed. The Better Auth organization integration is fully implemented with:

- ✅ Organization creation with payment webhook integration
- ✅ Member invitation system (email-based with 7-day expiry)
- ✅ MCP server sharing between organization members
- ✅ Plan-based member limits (Starter: 3, Pro: 10, Enterprise: 50)
- ✅ Complete UI components for organization management
- ✅ Database migrations and schema updates
- ✅ Type definitions and permission system

## Testing Tasks Remaining

### Task 14: Test Organization Creation Flow with Payment Integration

**Test Scenario:** Verify that organizations are automatically created after successful Stripe payment for Starter plan users.

**Prerequisites:**
- Stripe webhook endpoint configured: `/api/payment/webhooks`
- Stripe webhook secret in environment variables
- Test user with Individual plan

**Test Steps:**
1. **Setup Test User:**
   ```sql
   -- Create test user with Individual plan
   INSERT INTO users (email, name, plan_type, payment_status) 
   VALUES ('test@example.com', 'Test User', 'individual', 'pending');
   ```

2. **Simulate Stripe Payment:**
   - Use Stripe CLI to forward webhooks: `stripe listen --forward-to localhost:3000/api/payment/webhooks`
   - Create test subscription with starter plan metadata
   - Trigger `customer.subscription.created` webhook

3. **Verify Organization Creation:**
   ```sql
   -- Check organization was created
   SELECT o.*, m.role, m.user_id 
   FROM organization o 
   JOIN member m ON o.id = m.organization_id 
   WHERE EXISTS (
     SELECT 1 FROM users u 
     WHERE u.id = m.user_id AND u.email = 'test@example.com'
   );
   ```

4. **Expected Results:**
   - Organization created with name: "{User Name}'s Organization"
   - User added as owner member
   - User's plan_type updated to "starter"
   - Payment status updated to "subscribed"

**Test Command:**
```bash
# Test webhook locally
stripe trigger customer.subscription.created --add customer:metadata[planType]=starter
```

---

### Task 15: Test MCP Server Sharing Between Organization Members

**Test Scenario:** Verify that MCP servers created by organization owners are accessible to all organization members.

**Prerequisites:**
- Organization with owner and at least one member
- Test MCP server created by organization owner

**Test Steps:**
1. **Setup Test Organization:**
   ```sql
   -- Create test organization and members
   INSERT INTO organization (name, slug) VALUES ('Test Org', 'test-org');
   INSERT INTO member (organization_id, user_id, role) VALUES 
     ('org-id', 'owner-user-id', 'owner'),
     ('org-id', 'member-user-id', 'member');
   ```

2. **Create MCP Server as Owner:**
   - Login as organization owner (Starter plan user)
   - Navigate to MCP server creation
   - Create new GHL server
   - Verify organizationId is set in database

3. **Test Member Access:**
   - Login as organization member
   - Navigate to MCP servers list (`/api/mcp/list`)
   - Verify shared servers appear in response

4. **Database Verification:**
   ```sql
   -- Verify MCP server has organizationId
   SELECT * FROM mcp_server WHERE organization_id = 'org-id';
   
   -- Test selectAllAccessibleByUser method
   SELECT ms.* FROM mcp_server ms
   LEFT JOIN member m ON ms.organization_id = m.organization_id
   WHERE ms.user_id = 'user-id' OR m.user_id = 'user-id';
   ```

**Expected Results:**
- Owner can see all organization MCP servers
- Members can see organization MCP servers (shared badge displayed)
- Individual plan users see only their personal servers
- MCP servers show organization context in UI

---

### Task 16: Test Organization Member Invitation and Acceptance Flow

**Test Scenario:** Complete end-to-end invitation workflow from sending to acceptance.

**Prerequisites:**
- Organization owner account (Starter plan)
- Valid email service configured
- Test email addresses for invitations

**Test Steps:**

#### A. Send Invitation (Owner)
1. **Login as Organization Owner:**
   - Navigate to Settings > Organization
   - Click "Invite Member"
   - Enter test email address
   - Submit invitation

2. **Verify Invitation Created:**
   ```sql
   SELECT * FROM invitation 
   WHERE organization_id = 'org-id' 
   AND email = 'invitee@example.com' 
   AND status = 'pending';
   ```

3. **Check Email Sent:**
   - Verify email service logs
   - Check invitation email content and link format
   - Confirm 7-day expiry date

#### B. Accept Invitation (Invitee)
1. **User Registration/Login:**
   - Register new user with invited email OR
   - Login existing user with matching email

2. **Accept Invitation:**
   - Click invitation link: `/invite/{invitation-id}`
   - Verify email match validation
   - Accept invitation

3. **Verify Membership:**
   ```sql
   SELECT m.*, u.email, u.name 
   FROM member m 
   JOIN users u ON m.user_id = u.id 
   WHERE m.organization_id = 'org-id';
   ```

#### C. Member Limits Testing
1. **Test Starter Plan Limit (3 members):**
   - Send 3 invitations (owner + 2 members = limit)
   - Attempt 4th invitation
   - Verify error: "Organization has reached maximum of 3 members"

2. **Test Upgrade Scenario:**
   - Upgrade owner to Pro plan
   - Verify new member limit (10 members)
   - Send additional invitations

**Expected Results:**
- Invitation email sent successfully
- Invitation acceptance creates member record
- Member appears in organization member list
- Plan limits enforced correctly
- Invitation status updates to "accepted"

---

## Test Data Setup Scripts

### Create Test Organization
```sql
-- Test organization with owner
INSERT INTO organization (id, name, slug, created_at) 
VALUES ('test-org-id', 'Test Organization', 'test-org', NOW());

INSERT INTO member (organization_id, user_id, role, created_at) 
VALUES ('test-org-id', 'owner-user-id', 'owner', NOW());
```

### Create Test Users
```sql
-- Owner user (Starter plan)
INSERT INTO users (id, email, name, plan_type, payment_status) 
VALUES ('owner-user-id', 'owner@test.com', 'Org Owner', 'starter', 'subscribed');

-- Member user
INSERT INTO users (id, email, name, plan_type, payment_status) 
VALUES ('member-user-id', 'member@test.com', 'Org Member', 'individual', 'completed');
```

## UI Testing Checklist

### Organization Management UI
- [ ] Settings page shows organization details
- [ ] Member list displays correctly
- [ ] Invitation form works
- [ ] Pending invitations list
- [ ] Remove member functionality
- [ ] Plan upgrade prompts

### MCP Server UI
- [ ] Shared servers show organization badge
- [ ] Owner context displayed
- [ ] Filtering works correctly
- [ ] Creation flow assigns organizationId

### Navigation & Access Control
- [ ] Organization settings only for owners
- [ ] Member permissions respected
- [ ] Individual users don't see org features

## Performance & Error Testing

### Edge Cases
- [ ] Expired invitation handling
- [ ] Duplicate invitations prevention
- [ ] Non-existent user invitations
- [ ] Plan downgrade scenarios
- [ ] Organization deletion cleanup

### Error Handling
- [ ] Invalid invitation IDs
- [ ] Member limit exceeded
- [ ] Email service failures
- [ ] Database transaction rollbacks

## Production Readiness Checklist

- [ ] Stripe webhook endpoint secured
- [ ] Email service configured
- [ ] Database migrations applied
- [ ] Environment variables set
- [ ] Error monitoring enabled
- [ ] Rate limiting implemented
- [ ] Backup procedures tested

---

## Quick Test Commands

```bash
# Run database migration
npm run db:migrate

# Test email service
npm run test:email

# Validate webhook endpoint
curl -X POST localhost:3000/api/payment/webhooks \
  -H "Content-Type: application/json" \
  -d '{"type": "test"}'

# Check organization permissions
npm run test:permissions
```

## Success Criteria

All three testing tasks are considered complete when:

1. **Organization Creation:** Webhook successfully creates organizations for Starter plan users
2. **MCP Sharing:** Members can access and view organization MCP servers  
3. **Invitation Flow:** Complete invitation cycle works from sending to acceptance

The Better Auth organization integration will then be fully tested and production-ready.