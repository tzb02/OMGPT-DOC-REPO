# Maileroo Email Service Integration Guide

This guide explains how to set up and use the enhanced Maileroo email service in your Office Manager GPT application.

## 🎯 Overview

The Maileroo email service provides:
- ✅ **Reliable email delivery** via Maileroo API
- ✅ **SMTP fallback support** for redundancy
- ✅ **Beautiful email templates** with modern design
- ✅ **Comprehensive error handling** and retry logic
- ✅ **Multiple email types** (welcome, password reset, account activation)
- ✅ **Testing and verification tools**

## 📋 Prerequisites

1. **Maileroo Account**: Sign up at [maileroo.com](https://maileroo.com)
2. **Domain Verification**: Verify your sending domain in Maileroo dashboard
3. **API Key**: Generate an API key from your Maileroo account
4. **Node.js 18+**: Required for running the application

## ⚙️ Configuration

### 1. Environment Variables

Add these variables to your `.env` file:

```bash
# === Primary Email Service (Maileroo API) ===
MAILEROO_API_KEY=your_maileroo_api_key_here
FROM_EMAIL=contact@your-verified-domain.com
FROM_NAME=Your App Name

# === SMTP Fallback (Optional but Recommended) ===
SMTP_HOST=smtp.maileroo.com
SMTP_PORT=587
SMTP_USER=your_maileroo_smtp_username
SMTP_PASS=your_maileroo_smtp_password

# === Application URLs ===
BETTER_AUTH_URL=https://your-domain.com
NEXT_PUBLIC_BASE_URL=https://your-domain.com

# === Development Settings ===
FORCE_MOCK_EMAIL=false  # Set to true for development/testing
```

### 2. Required Setup Steps

#### Step 1: Domain Verification
1. Log into your Maileroo dashboard
2. Navigate to "Domains" section
3. Add your domain (e.g., `your-domain.com`)
4. Follow the DNS setup instructions:
   - Add SPF record: `v=spf1 include:maileroo.com ~all`
   - Add DKIM records as provided by Maileroo
   - Verify domain ownership

#### Step 2: Email Address Verification
- Ensure your `FROM_EMAIL` uses the verified domain
- Test with a verified sender address initially

#### Step 3: API Key Generation
1. Go to "API Keys" in your Maileroo dashboard
2. Create a new API key with sending permissions
3. Copy the API key to your `.env` file

## 📧 Supported Email Types

### 1. Welcome Email
Sent after user payment/signup completion:

```typescript
import { getEmailService } from '@/lib/services/email-service';

const emailService = getEmailService();
await emailService.sendWelcomeEmail({
  to: 'user@example.com',
  name: 'John Doe',
  activationLink: 'https://yourapp.com/activate?token=abc123'
});
```

### 2. Test Account Email
For development, demo, or testing accounts:

```typescript
await emailService.sendTestAccountEmail({
  to: 'user@example.com',
  name: 'John Doe',
  activationLink: 'https://yourapp.com/activate?token=abc123',
  accountType: 'development', // 'development' | 'demo' | 'testing'
  expirationDate: '2024-12-31'
});
```

### 3. Password Reset Email
For password recovery:

```typescript
await emailService.sendPasswordResetEmail({
  to: 'user@example.com',
  name: 'John Doe',
  resetLink: 'https://yourapp.com/reset-password?token=abc123'
});
```

### 4. Account Activated Email
Confirmation after successful activation:

```typescript
await emailService.sendAccountActivatedEmail({
  to: 'user@example.com',
  name: 'John Doe',
  loginUrl: 'https://yourapp.com/sign-in'
});
```

## 🧪 Testing

### Quick Verification
```bash
# Verify your email setup
pnpm email:verify

# Test Maileroo service
pnpm email:test your-email@example.com

# Test all email types
pnpm email:test:all your-email@example.com
```

### Manual Testing Scripts
```bash
# Test specific email service
npx tsx scripts/test-maileroo-email.ts your-email@example.com "Your Name"

# Comprehensive test suite
npx tsx scripts/test-all-email-types.ts your-email@example.com "Your Name"

# Verify configuration
npx tsx scripts/verify-email-setup.ts
```

## 🏗️ Integration Examples

### Basic Usage in API Route

```typescript
// pages/api/auth/send-welcome.ts
import { getEmailService } from '@/lib/services/email-service';
import type { NextApiRequest, NextApiResponse } from 'next';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  const { email, name, activationToken } = req.body;
  
  const emailService = getEmailService();
  const activationLink = `${process.env.NEXT_PUBLIC_BASE_URL}/activate?token=${activationToken}`;
  
  try {
    const result = await emailService.sendWelcomeEmail({
      to: email,
      name,
      activationLink,
    });
    
    if (result.success) {
      res.status(200).json({ 
        success: true, 
        messageId: result.messageId 
      });
    } else {
      res.status(500).json({ 
        success: false, 
        error: result.error?.message 
      });
    }
  } catch (error) {
    res.status(500).json({ 
      success: false, 
      error: 'Email sending failed' 
    });
  }
}
```

### Integration with Payment Webhook

```typescript
// In your Stripe webhook handler
import { getEmailService } from '@/lib/services/email-service';

// After successful payment
const emailService = getEmailService();
await emailService.sendWelcomeEmail({
  to: customer.email,
  name: customer.name,
  activationLink: generateActivationLink(userId)
});
```

## 🚨 Troubleshooting

### Common Issues

#### 1. "Invalid email address in the FROM field"
**Problem**: FROM_EMAIL domain not verified in Maileroo
**Solution**:
- Verify domain in Maileroo dashboard
- Set up SPF/DKIM records
- Use a pre-verified email for testing

#### 2. "API Key not working"
**Problem**: Incorrect or invalid API key
**Solution**:
- Verify API key in Maileroo dashboard
- Check API key permissions
- Regenerate key if necessary

#### 3. "Connection timeout"
**Problem**: Network or firewall issues
**Solution**:
- Check internet connection
- Verify firewall allows HTTPS connections
- Try SMTP fallback

## 🎉 Quick Start Checklist

- [ ] Create Maileroo account
- [ ] Verify your domain in Maileroo
- [ ] Add MAILEROO_API_KEY to .env
- [ ] Set FROM_EMAIL with verified domain
- [ ] Run: `pnpm email:verify`
- [ ] Test: `pnpm email:test your-email@example.com`
- [ ] Integration: Import and use `getEmailService()`
- [ ] Production: Monitor logs and delivery rates

Your Maileroo email service is now ready! 🚀