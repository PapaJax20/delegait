# Delegait

**AI Chief of Staff deployment service.** B2B. Customer never sees OpenClaw. Per-customer VPS, Eddie Stack deployed via golden template, branded portal.

## What It Is
White-labeled AI Chief of Staff for professionals and small businesses. Customer gets a branded portal, their own VPS, and a personalized AI assistant that knows their work, their preferences, and their history.

## Architecture
- **Hosting:** Hostinger API (white-label, Plaid model)
- **Portal:** Next.js (onboard.delegait.com, portal.delegait.com)
- **Chat interface:** Custom Telegram wrapper ( Delegait-branded app replacing Telegram)
- **Provisioning:** Hostinger API scripts + Ansible
- **Database:** Supabase (customer data, billing, usage)

## Key Docs
- Business plan: `workspace/spinup/BUSINESS_PLAN_DELEGAIT.md`
- Deployment runbook: `workspace/spinup/DEPLOYMENT_RUNBOOK.md`
- Pilot gap log: `workspace/spinup/PILOT_GAP_LOG.md`
- Pricing: `workspace/spinup/PRICING_TIERS_V1.md`

## Project Structure
```
delegait/
├── portal/          # Next.js app
├── provisioning/   # Hostinger API scripts
├── chat-app/        # Custom Telegram wrapper UI
├── shared/          # Shared configs
└── docs/           # Deployment documentation
```

## Hard Rules
- NEVER mention OpenClaw in customer-facing content
- Brand independently — the product is not OpenClaw
- Privacy-first positioning
- Customer owns their server, we own the relationship
