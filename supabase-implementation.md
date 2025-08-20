# Supabase License Server Implementation Guide

## Overview
This guide provides step-by-step instructions for setting up a complete Supabase backend to handle license key management, trial tracking, and activation for the MatchMate Chrome extension. Supabase offers a generous free tier and PostgreSQL-based backend that's perfect for Chrome extension licensing.

## Prerequisites
- Supabase account (free tier available)
- Node.js 16+ installed
- Basic knowledge of SQL and JavaScript

## Step 1: Supabase Project Setup

### 1.1 Create Supabase Project
1. Visit [supabase.com](https://supabase.com)
2. Click "Start your project" 
3. Create new project: `matchmate-license-server`
4. Note down your project URL and anon key

### 1.2 Install Supabase CLI
```bash
npm install -g supabase
supabase login
```

### 1.3 Initialize Supabase in Project
```bash
mkdir matchmate-supabase-server
cd matchmate-supabase-server
supabase init
```

## Step 2: Database Schema Setup

### 2.1 Create Tables via SQL Editor
Navigate to Supabase Dashboard > SQL Editor and run:

```sql
-- Licenses table
CREATE TABLE licenses (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  license_key VARCHAR(32) UNIQUE NOT NULL,
  user_email VARCHAR(255),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  device_limit INTEGER DEFAULT 3,
  activated_devices TEXT[] DEFAULT '{}',
  features TEXT[] DEFAULT '{"all"}',
  created_by UUID REFERENCES auth.users(id)
);

-- Trials table
CREATE TABLE trials (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  device_id VARCHAR(255) UNIQUE NOT NULL,
  started_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
  is_expired BOOLEAN DEFAULT FALSE,
  usage_count INTEGER DEFAULT 0,
  last_used TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Usage stats table
CREATE TABLE usage_stats (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  device_id VARCHAR(255) NOT NULL,
  last_used TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  total_keywords INTEGER DEFAULT 0,
  features_used JSONB DEFAULT '{}',
  last_feature VARCHAR(100),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(device_id)
);

-- Indexes for performance
CREATE INDEX idx_licenses_key ON licenses(license_key);
CREATE INDEX idx_licenses_expires ON licenses(expires_at);
CREATE INDEX idx_trials_device ON trials(device_id);
CREATE INDEX idx_trials_expires ON trials(expires_at);
CREATE INDEX idx_usage_device ON usage_stats(device_id);
```

### 2.2 Enable Row Level Security (RLS)
```sql
-- Enable RLS on all tables
ALTER TABLE licenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE trials ENABLE ROW LEVEL SECURITY;
ALTER TABLE usage_stats ENABLE ROW LEVEL SECURITY;

-- License policies
CREATE POLICY "licenses_read_only" ON licenses FOR SELECT USING (true);
CREATE POLICY "licenses_admin_only" ON licenses FOR INSERT, UPDATE, DELETE USING (
  auth.uid() IN (SELECT id FROM auth.users WHERE email = 'admin@matchmate.com')
);

-- Trial policies
CREATE POLICY "trials_device_access" ON trials FOR SELECT USING (
  auth.uid()::text = device_id
);
CREATE POLICY "trials_device_create" ON trials FOR INSERT WITH CHECK (
  auth.uid()::text = device_id
);
CREATE POLICY "trials_device_update" ON trials FOR UPDATE USING (
  auth.uid()::text = device_id
);

-- Usage stats policies
CREATE POLICY "usage_device_write" ON usage_stats FOR INSERT, UPDATE USING (
  auth.uid()::text = device_id
);
CREATE POLICY "usage_read_only" ON usage_stats FOR SELECT USING (false);
```

## Step 3: Edge Functions Setup

### 3.1 Create Edge Functions Directory
```bash
mkdir supabase/functions
cd supabase/functions
```

### 3.2 Generate License Function (`supabase/functions/generate-license/index.ts`)
```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { email, duration = 365, deviceLimit = 3, features = ['all'] } = await req.json()
    
    // Generate license key
    const licenseKey = Array.from(crypto.getRandomValues(new Uint8Array(16)))
      .map(b => b.toString(16).padStart(2, '0'))
      .join('')
      .toUpperCase()

    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_SERVICE_ROLE_KEY") ?? ""
    )

    const { data, error } = await supabase
      .from('licenses')
      .insert({
        license_key: licenseKey,
        user_email: email,
        expires_at: new Date(Date.now() + duration * 24 * 60 * 60 * 1000).toISOString(),
        device_limit: deviceLimit,
        features
      })
      .select()

    if (error) throw error

    return new Response(JSON.stringify({ licenseKey, ...data[0] }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 400,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

### 3.3 Validate License Function (`supabase/functions/validate-license/index.ts`)
```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { licenseKey, deviceId } = await req.json()
    
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? ""
    )

    const { data: license, error } = await supabase
      .from('licenses')
      .select('*')
      .eq('license_key', licenseKey)
      .single()

    if (error || !license) {
      return new Response(JSON.stringify({ valid: false, error: 'License not found' }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    // Check expiration
    const now = new Date()
    const expiresAt = new Date(license.expires_at)
    if (expiresAt < now) {
      return new Response(JSON.stringify({ valid: false, error: 'License expired' }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    // Check device limit
    if (license.activated_devices.length >= license.device_limit && 
        !license.activated_devices.includes(deviceId)) {
      return new Response(JSON.stringify({ valid: false, error: 'Device limit reached' }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    // Add device if not already activated
    if (!license.activated_devices.includes(deviceId)) {
      await supabase
        .from('licenses')
        .update({
          activated_devices: [...license.activated_devices, deviceId]
        })
        .eq('license_key', licenseKey)
    }

    return new Response(JSON.stringify({
      valid: true,
      expiresAt: license.expires_at,
      features: license.features,
      deviceLimit: license.device_limit,
      activatedDevices: [...license.activated_devices, deviceId]
    }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 400,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

### 3.4 Trial Management Functions

#### Start Trial Function (`supabase/functions/start-trial/index.ts`)
```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { deviceId } = await req.json()
    
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? ""
    )

    // Check existing trial
    const { data: existingTrial, error: fetchError } = await supabase
      .from('trials')
      .select('*')
      .eq('device_id', deviceId)
      .single()

    if (existingTrial) {
      const daysLeft = Math.max(0, 7 - Math.floor((Date.now() - new Date(existingTrial.started_at).getTime()) / (1000 * 60 * 60 * 24)))
      return new Response(JSON.stringify({
        trialActive: !existingTrial.is_expired,
        daysLeft,
        startedAt: existingTrial.started_at
      }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    // Create new trial
    const { data: trial, error } = await supabase
      .from('trials')
      .insert({
        device_id: deviceId,
        expires_at: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toISOString()
      })
      .select()
      .single()

    if (error) throw error

    return new Response(JSON.stringify({
      trialActive: true,
      daysLeft: 7,
      startedAt: trial.started_at
    }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 400,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

#### Check Trial Status Function (`supabase/functions/check-trial-status/index.ts`)
```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from "https://esm.sh/@supabase/supabase-js@2"

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { deviceId } = await req.json()
    
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_ANON_KEY") ?? ""
    )

    const { data: trial, error } = await supabase
      .from('trials')
      .select('*')
      .eq('device_id', deviceId)
      .single()

    if (error || !trial) {
      return new Response(JSON.stringify({ trialActive: false, error: 'Trial not started' }), {
        headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      })
    }

    const now = new Date()
    const expiresAt = new Date(trial.expires_at)
    const isExpired = expiresAt < now

    if (isExpired && !trial.is_expired) {
      await supabase
        .from('trials')
        .update({ is_expired: true })
        .eq('device_id', deviceId)
    }

    const daysLeft = Math.max(0, Math.floor((expiresAt.getTime() - now.getTime()) / (1000 * 60 * 60 * 24)))

    return new Response(JSON.stringify({
      trialActive: !isExpired,
      daysLeft,
      usageCount: trial.usage_count || 0,
      expiresAt: trial.expires_at
    }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 400,
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
    })
  }
})
```

## Step 4: Environment Configuration

### 4.1 Create `.env` file
```bash
# Create .env file for local development
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### 4.2 Deploy Functions
```bash
# Deploy all functions
supabase functions deploy generate-license
supabase functions deploy validate-license
supabase functions deploy start-trial
supabase functions deploy check-trial-status

# Deploy with secrets
supabase secrets set SUPABASE_URL=https://your-project.supabase.co
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

## Step 5: Chrome Extension Integration

### 5.1 Background Script Integration
```javascript
// background.js - Supabase integration
class SupabaseLicenseService {
  constructor() {
    this.baseUrl = 'https://your-project.supabase.co'
    this.anonKey = 'your-anon-key'
    this.deviceId = this.generateDeviceId()
  }

  generateDeviceId() {
    return 'device_' + Math.random().toString(36).substr(2, 9) + '_' + Date.now()
  }

  async startTrial() {
    const response = await fetch(`${this.baseUrl}/functions/v1/start-trial`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'apikey': this.anonKey,
        'Authorization': `Bearer ${this.anonKey}`
      },
      body: JSON.stringify({ deviceId: this.deviceId })
    })
    return response.json()
  }

  async validateLicense(licenseKey) {
    const response = await fetch(`${this.baseUrl}/functions/v1/validate-license`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'apikey': this.anonKey,
        'Authorization': `Bearer ${this.anonKey}`
      },
      body: JSON.stringify({ 
        licenseKey, 
        deviceId: this.deviceId 
      })
    })
    return response.json()
  }

  async checkTrialStatus() {
    const response = await fetch(`${this.baseUrl}/functions/v1/check-trial-status`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'apikey': this.anonKey,
        'Authorization': `Bearer ${this.anonKey}`
      },
      body: JSON.stringify({ deviceId: this.deviceId })
    })
    return response.json()
  }

  async updateUsageStats(keywordCount, featureUsed) {
    const response = await fetch(`${this.baseUrl}/rest/v1/usage_stats`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'apikey': this.anonKey,
        'Authorization': `Bearer ${this.anonKey}`
      },
      body: JSON.stringify({
        device_id: this.deviceId,
        total_keywords: keywordCount,
        last_feature: featureUsed,
        last_used: new Date().toISOString()
      })
    })
    return response.json()
  }
}
```

### 5.2 Popup Integration Example
```javascript
// popup.js - License management UI
class LicenseManager {
  constructor() {
    this.licenseService = new SupabaseLicenseService()
    this.init()
  }

  async init() {
    // Check trial status on popup open
    const trialStatus = await this.licenseService.checkTrialStatus()
    this.updateTrialUI(trialStatus)
    
    // Setup license key validation
    document.getElementById('validate-license').addEventListener('click', async () => {
      const licenseKey = document.getElementById('license-key').value
      const result = await this.licenseService.validateLicense(licenseKey)
      this.updateLicenseUI(result)
    })
  }

  updateTrialUI(status) {
    const trialInfo = document.getElementById('trial-info')
    if (status.trialActive) {
      trialInfo.innerHTML = `
        <p>Trial active: ${status.daysLeft} days remaining</p>
        <p>Usage: ${status.usageCount} keywords processed</p>
      `
    } else {
      trialInfo.innerHTML = `
        <p>Trial expired or not started</p>
        <button id="start-trial">Start 7-day trial</button>
      `
      document.getElementById('start-trial').addEventListener('click', async () => {
        await this.licenseService.startTrial()
        location.reload()
      })
    }
  }

  updateLicenseUI(result) {
    const licenseInfo = document.getElementById('license-info')
    if (result.valid) {
      licenseInfo.innerHTML = `
        <p>License valid until: ${new Date(result.expiresAt).toLocaleDateString()}</p>
        <p>Features: ${result.features.join(', ')}</p>
        <p>Devices: ${result.activatedDevices.length}/${result.deviceLimit}</p>
      `
    } else {
      licenseInfo.innerHTML = `<p>Invalid license: ${result.error}</p>`
    }
  }
}
```

## Step 6: Testing & Deployment

### 6.1 Local Testing
```bash
# Start Supabase locally
supabase start

# Test functions locally
curl -X POST http://localhost:54321/functions/v1/validate-license \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer anon-key" \
  -d '{"licenseKey":"TEST123","deviceId":"test-device"}'
```

### 6.2 Production Deployment
```bash
# Deploy to production
supabase link --project-ref your-project
supabase db push
supabase functions deploy
```

## Step 7: Monitoring & Analytics

### 7.1 Usage Analytics
```sql
-- Create usage analytics view
CREATE VIEW trial_analytics AS
SELECT 
  DATE(started_at) as trial_date,
  COUNT(*) as trials_started,
  COUNT(CASE WHEN is_expired = true THEN 1 END) as trials_expired,
  AVG(usage_count) as avg_usage
FROM trials
GROUP BY DATE(started_at)
ORDER BY trial_date DESC;

-- License usage view
CREATE VIEW license_analytics AS
SELECT 
  DATE(created_at) as license_date,
  COUNT(*) as licenses_created,
  AVG(device_limit) as avg_device_limit,
  COUNT(CASE WHEN expires_at > NOW() THEN 1 END) as active_licenses
FROM licenses
GROUP BY DATE(created_at)
ORDER BY license_date DESC;
```

### 7.2 Rate Limiting Implementation
```typescript
// Add rate limiting to edge functions
const rateLimit = new Map()

function checkRateLimit(deviceId: string, limit: number = 100) {
  const now = Date.now()
  const window = 60 * 1000 // 1 minute
  
  if (!rateLimit.has(deviceId)) {
    rateLimit.set(deviceId, { count: 1, resetTime: now + window })
    return true
  }
  
  const record = rateLimit.get(deviceId)
  if (now > record.resetTime) {
    record.count = 1
    record.resetTime = now + window
    return true
  }
  
  if (record.count >= limit) return false
  
  record.count++
  return true
}
```

## Supabase Free Tier Limits
- **Database**: 500MB storage, 2GB bandwidth/month
- **Edge Functions**: 500K function invocations/month
- **Authentication**: 50K MAU (Monthly Active Users)
- **API**: 2GB database bandwidth/month
- **Storage**: 1GB storage, 2GB bandwidth/month

## Security Best Practices

### 8.1 API Key Management
- Use environment variables for sensitive keys
- Implement API key rotation
- Monitor API usage for anomalies
- Use Supabase's built-in rate limiting

### 8.2 Data Encryption
- Enable SSL/TLS for all connections
- Use Supabase's built-in encryption at rest
- Implement client-side encryption for sensitive data
- Regular security audits

### 8.3 Access Control
- Use Row Level Security (RLS) policies
- Implement device fingerprinting
- Monitor failed authentication attempts
- Set up alerts for suspicious activity

## Troubleshooting

### Common Issues
1. **CORS errors**: Ensure proper CORS headers in functions
2. **Authentication failures**: Check Supabase Auth setup
3. **Function timeouts**: Increase timeout settings in Supabase dashboard
4. **Rate limiting**: Implement exponential backoff in extension

### Debug Commands
```bash
# Check function logs
supabase functions logs --function validate-license

# Test database connection
supabase db test

# Monitor API usage
supabase usage
```

## Next Steps
1. Set up monitoring and alerts
2. Implement license key generation admin interface
3. Add usage analytics dashboard
4. Set up automated backups
5. Implement license key distribution system

This Supabase implementation provides a complete, production-ready license server for your Chrome extension with generous free tier limits and PostgreSQL power.