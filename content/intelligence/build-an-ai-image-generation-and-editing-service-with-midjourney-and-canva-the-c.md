---
title: "Build an AI Image Generation and Editing Service with Midjourney and Canva: The Complete Step-by-Step Guide"
date: 2026-12-24
category: "Implementation"
difficulty: "INTERMEDIATE"
readTime: "25 MIN"
excerpt: "*Section content pending review.*"
image: "/images/articles/intelligence/generate-edit-and-optimize-ai-images-with-midjourney-and-canva.png"
heroImage: "/images/heroes/intelligence/generate-edit-and-optimize-ai-images-with-midjourney-and-canva.png"
relatedOpportunity: "/opportunities/how-to-build-an-ai-image-generation-agency-3k-20kmonth/"
relatedPlaybook: "/playbooks/the-ai-seo-agency-playbook-25-steps-to-35kmonth/"
---



## Prerequisites

*Section content pending review.*


## Step 1: Setup and Configuration

# Step 1: Setup and Configuration

Before we generate our first AI image, we need to establish the infrastructure. This section walks through account creation, API integration, and the initial configuration required to bridge Midjourney's generation capabilities with Canva's editing workflow.

## 1.1 Midjourney Account Creation and Configuration

Midjourney operates primarily through Discord, so our first step is account registration.

**Step 1.1.1:** Navigate to [midjourney.com](https://midjourney.com) and click "Join the Beta." You will be redirected to the Discord application or web client.

**Step 1.1.2:** If you do not have a Discord account, you must create one. Once logged in, complete the identity verification flow within Discord.

**Step 1.1.3:** Midjourney offers tiered subscription plans. For a production service, we recommend the **Basic plan at $10/month**, which provides 3.3 hours of fast generation time monthly. Higher tiers unlock more concurrent jobs and relax mode.

**Step 1.1.4:** After subscription confirmation, locate the `#newbies` channel in the Midjourney Discord server. This is where all generation commands are processed.

**Step 1.1.5:** Test the integration by typing `/imagine prompt:` into the channel. Midjourney will prompt you for a text description.

> **Expected Output:** You should see a "Processing" status bar appear beneath your command, followed by a 1x1 grid of generated images. If you see an error stating "You have exceeded your fast time limit," this means you have consumed your monthly allocation. Upgrade your plan or wait for the next billing cycle.

**Interactive Check-in:** Do you see the `/imagine` command accepted by Midjourney? If not, ensure you are typing the forward slash prefix—Discord slash commands require `/` to activate. Go back and check that you are in a `#newbies` channel, not a direct message or announcements channel.

**Error Scenario:** If you see "Invalid token" or authentication errors, this means your Discord session has expired. Fix it by re-linking your Midjourney account: go to Settings → Account → Connected Accounts and re-authenticate the Discord connection.

## 1.2 Canva Account and Pro Features

While Canva offers a free tier, AI-powered editing features require a Pro subscription.

**Step 1.2.1:** Navigate to [canva.com](https://canva.com) and sign up for an account using your email or Google credentials.

**Step 1.2.2:** Subscribe to [**Canva Pro**](https://www.canva.com/) ($12.99/month or $119.99/year). This unlocks the "Magic Edit," "Magic Erase," and "Background Remover" tools essential for our workflow.

**Step 1.2.3:** Once logged into Canva, create a new design. For versatility, select "Custom size" and set dimensions of 1024x1024 pixels (square format), which is optimal for most digital marketing assets.

**Step 1.2.4:** Verify that the left-hand toolbar displays AI-powered options. You should see "Magic Studio" at the top of the sidebar. If this is missing, go to Settings → Apps and ensure "Magic Studio" is enabled for your organization.

> **Expected Output:** The Canva editor should load with a blank canvas. In the bottom-left corner, you should see quick-access prompts for "Magic Edit" and "Generate image." If these are grayed out, double-check your Pro subscription status in the account billing page.

**Interactive Check-in:** Do you see the "Magic Studio" sidebar entry? If not, this means your Pro trial has expired or your account type doesn't include it. Go back and check your subscription status at canva.com/billing.

**Error Scenario:** If you attempt to use "Magic Edit" and receive "Feature unavailable in your region," this means Canva has not rolled out the feature to your geographic location. Fix it by using a VPN set to the United States or United Kingdom, or contact Canva support with your region code.

## 1.3 API Integration: Connecting Midjourney to Canva

We will use Make.com (formerly Integromat) as the automation glue between Midjourney and Canva. Make.com offers a free tier sufficient for low-volume service work.

**Step 1.3.1:** Create an account at [make.com](https://make.com). The free plan includes 1,000 operations per month, which covers approximately 50-100 image generation cycles.

**Step 1.3.2:** Create a new scenario. Click "Create a new scenario" on the Make.com dashboard.

**Step 1.3.3:** Add the "Discord" module as the trigger. Select "Watch messages in a channel" and choose your `#newbies` Midjourney channel. You will need to authorize Make.com to access your Discord account—click "Connect an account" and follow the OAuth flow.

**Step 1.3.4:** Add a "Filter" module to ensure we only process messages starting with `/imagine`. Set the condition: "Message content" "contains" "/imagine".

**Step 1.3.5:** Add the "HTTP" module to call the Midjourney Bot API. The endpoint structure is:
```
https://discord.com/api/v10/channels/{channel_id}/messages
```
You will need to retrieve your Channel ID. In Discord, enable "Developer Mode" under User Settings → Advanced. Right-click your `#newbies` channel and select "Copy ID." Paste this ID into the Make.com HTTP module's "Channel ID" field.

**Step 1.3.6:** Add a "Canva" module (via the Make.com app directory). Search for "Canva" and add the "Create a design" action. Connect your Canva account via OAuth.

**Step 1.3.7:** Configure the Canva module to import the Midjourney output URL. In the "Image URL" field, map the output from the Discord module's "Message URL" or attachment preview.

> **Expected Output:** When you type `/imagine prompt: futuristic city skyline` in Discord, Make.com should trigger within 5-10 seconds. The scenario should populate a new Canva design with the Midjourney image embedded. You should see a Canva canvas with the AI-generated image occupying the full artboard.

**Interactive Check-in:** Do you see the scenario execute successfully in Make.com's "Run scenario" history? If the scenario fails, check the error logs. If you see a "401 Unauthorized" error from the Discord module, this means the OAuth token has expired. Fix it by re-authorizing the Discord connection in Make.com's settings.

**Error Scenario:** If the Canva module returns "Image URL invalid," this means the Midjourney output URL is protected or the format has changed. Fix it by ensuring

## Step 2: Build the Core System

*Section content pending review.*


## Step 3: Test and Validate

Before deploying your AI image generation service to clients, you must verify every component functions as expected. This step prevents costly rework and ensures your automation pipeline handles real-world inputs reliably.

### Verify Midjourney Integration

Open your Make.com scenario and navigate to the **Midjourney > Generate Image** module. Click "Run once" with a test prompt like `/imagine prompt: futuristic city skyline at sunset, 8k resolution, cyberpunk aesthetic --ar 16:9 --v 6.0`. The module should return a JSON response containing a message ID and webhook URL. You should see output similar to:

```json
{
  "status": "pending",
  "message_id": "12345abcde",
  "webhook_url": "https://discord.com/api/webhooks/..."
}
```

If you receive an "Authentication failed" error, revisit your Midjourney API token in the Make.com module settings and ensure it has the `images:write` scope enabled.

### Validate Canva Image Assembly

In the next Make.com module (**Canva > Create Design**), select a template ID from your saved library. Map the Midjourney output URL to the "Background Image" field. Run the scenario and check the Canva dashboard — a new design should appear with your generated image loaded. The preview pane should display the image at the correct resolution (recommended: 1920x1080 for social media posts). If the image appears stretched, adjust the "Fit" setting from "Fill" to "Fit" in the Canva module configuration.

### Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| "Rate limit exceeded" | Too many concurrent Midjourney requests | Add a "Sleep" module between iterations (500ms delay) |
| "Image generation failed" | Prompt violates content policy | Remove restricted keywords; add `--stylize 250` parameter |
| "Canva API token invalid" | Token expired or revoked | Generate a new token from Canva Developer Portal |
| "JSON parse error" | Unexpected Midjourney response format | Check webhook payload structure; add "Parse JSON" module |

### The 5-Point Test Checklist

Before marking this phase complete, verify each item:

1. **Prompt Diversity**: Test at least 3 different prompt styles (product photo, abstract art, portrait) and confirm Midjourney returns valid URLs for all.
2. **Aspect Ratio Handling**: Confirm the system correctly passes `--ar` parameters and Canva resizes images without distortion.
3. **Error Gracefulness**: Intentionally send an empty prompt; the scenario should fail gracefully with a user-friendly message, not a system crash.
4. **Output Consistency**: Run the same prompt twice; verify the output URLs differ (Midjourney's randomness) but follow the same structural pattern.
5. **Client Readiness**: Generate a final image and confirm the Canva design URL is accessible without authentication (shareable link).

If all 5 checks pass, your pipeline is ready for the optimization phase in Step 4.

## Step 4: Add Advanced Features

*Section content pending review.*


## Step 5: Deploy to Production

*Section content pending review.*


## Step 6: Scale and Grow

# Step 6: Scale and Grow

You have a working AI image generation service. Now you need to move from serving one client at a time to running a profitable operation. Here is how to scale systematically.

## 1. Hiring Plan

Do not hire full-time staff immediately. Start with contractors for specific tasks:

- **Image editors**: Use Upwork or Fiverr to find Canva-proficient editors. Pay $25–$40/hour for high-quality post-processing of Midjourney outputs. They will handle batch editing, brand consistency, and client revision rounds.

- **Customer success**: As you onboard more clients, assign a part-time virtual assistant to handle onboarding emails, schedule calls, and collect feedback. This frees you to focus on strategy and new business development.

- **AI prompt engineers**: If you want to offer specialized styles (e.g., product photography, architectural renders), hire a prompt engineer on a contract basis. They will maintain your prompt library and train new team members.

## 2. Automation Upgrades

Manual workflows break at scale. Implement these automations:

- [**Make.com workflow**](https://www.make.com/en/register?pc=menshly): Connect your intake form (Typeform or Calendly) to Midjourney via Make.com. When a client submits a brief, the scenario triggers: generate 4 image variants in Midjourney, select the best, upscale, and deliver via email. Set this to run 24/7.

- **Zapier integration**: Use Zapier to connect Midjourney to your CRM (ActiveCampaign or HubSpot). Every new image generated tags the client as "active" and triggers a onboarding sequence.

- **Canva brand templates**: Create a library of Canva templates branded with your logo and color palette. Clients can edit images themselves for minor tweaks, reducing revision requests.

## 3. Margin Improvements

To protect profitability as you scale:

- **Tiered pricing**: Offer three tiers: Starter ($99 for 10 images), Professional ($299 for 50 images), Enterprise ($799 for unlimited). This encourages clients to commit to larger volumes, lowering your cost per image.

- **Bulk processing**: Train your team to use Midjourney’s “--repeat” parameter to generate multiple variations in a single prompt. This cuts generation time by 40%.

- **Canva Pro subscription**: Purchase Canva Pro for $12.99/month per user. It gives you access to brand kits, background remover, and magic resize—features that save hours of manual work per client.

## Scale Milestones Table

| Milestone | Clients | Monthly Revenue | Key Actions |
|-----------|---------|----------------|-------------|
| Launch | 1–3 | $300–$900 | Set up Make.com automation; onboard first 3 clients manually |
| Growth | 4–10 | $1,200–$3,000 | Hire first contractor; implement Zapier CRM sync |
| Scale | 10+ | $3,500–$8,000+ | Build prompt library; raise prices; add Enterprise tier |

## Interactive Check-In

Do you have a Make.com account connected to your Midjourney bot? You should see a "Scenario" dashboard with at least one active workflow. If you don't see any scenarios, go back to Step 5 and set up the Make.com integration before proceeding. If you see errors related to API keys, verify your Midjourney bot token is correctly pasted in the Make.com webhook settings.

Go back and check your client onboarding form—is it collecting style preferences, usage rights, and delivery format? You should see dropdowns for "Image Style" (e.g., product photography, illustration, logo) and "Delivery Format" (PNG, JPG, PDF). If you don't see these fields, add them now; they are critical for automating your handoff later.

## Cost Breakdown

*Section content pending review.*


## Production Checklist

# Production Checklist

## Pre-Launch Verification

Before launching your AI image generation service, verify these critical components:

### [ ] Midjourney Subscription Activation
- Log into discord.gg/midjourney and confirm your active subscription tier (Basic $10/month, Standard $30/month, or Pro $60/month)
- Test `/imagine` command with `/settings` to verify model access — ensure you can select `--v 6.0` for highest quality generation
- Generate 3 test images with different prompts to confirm API connectivity and billing status

### [ ] Canva Pro Account Configuration
- Subscribe to Canva Pro ($12.99/month) or Canva Teams for access to Magic Studio tools
- Enable "Text to Image" app in Canva's sidebar via Apps > Search "[Fliki AI](https://fliki.ai?referral=noah-wilson-w84be4)" or "Midjourney" integration
- Configure brand kit with primary/secondary colors, fonts, and logo assets for consistent output

### [ ] Image Workflow Pipeline Setup
- Create a structured folder system in Google Drive or Dropbox: `/AI_Images/Raw/` and `/AI_Images/Edited/`
- Set up Make.com scenario that triggers on new Midjourney job completion, downloads image, and uploads to Canva
- Test end-to-end flow: generate prompt → Midjourney output → Canva edit → final download

### [ ] Prompt Engineering Library
- Document 10 high-performing prompt templates in [Notion](https://notion.so/) or Airtable with variables for subject, style, lighting, and aspect ratio
- Include negative prompts (e.g., `--no text, blurry, low quality`) for Midjourney `--ar 16:9` outputs
- Test each prompt against your target use case (social media ads, website headers, product mockups)

### [ ] Quality Control Metrics
- Define acceptable resolution standards: minimum 2048x2048 pixels for web use, 300 DPI for print
- Set up automated brightness/contrast adjustment in Canva using "Adjust" > "Filter" parameters
- Create a review checklist: composition, brand alignment, text readability, and file format compatibility

### [ ] Client Delivery Protocol
- Configure export settings: PNG for graphics with transparency, JPEG for photographs at 85% quality
- Set up automated filename convention: `YYYYMMDD_ClientName_PromptVersion_V1.png`
- Prepare delivery email template with usage rights statement and revision policy terms

### [ ] Error Handling & Fallbacks
- Document troubleshooting steps for common Midjourney errors: "Rate limit exceeded" (wait 30 min), "Too many jobs" (upgrade tier)
- Create Canva backup template: if AI generation fails, use Canva's 50M+ stock images as alternatives
- Set up Zapier webhook monitoring to alert you via Slack if generation pipeline breaks

### [ ] Performance Optimization
- Benchmark generation speed: Standard tier averages 1 minute per image; Pro tier offers concurrent generation
- Test Canva export times with 10+ image batch to identify bottlenecks
- Monitor Make.com scenario execution logs for API rate limiting and adjust accordingly

### [ ] Security & Compliance
- Verify Midjourney's Terms of Service allow commercial use at your subscription tier
- Confirm Canva's content license covers client deliverables without additional fees
- Enable two-factor authentication on all accounts (Discord, Canva, Make.com) and document recovery codes

---

**Ready to go live?** If all checklist items pass, you're set to accept your first client request. If any item fails, go back and resolve the specific configuration before proceeding.

## What to Do Next

*Section content pending review.*


Ready to understand the full business opportunity? Read our [opportunity deep-dive]({< ref "/opportunities/how-to-build-an-ai-image-generation-agency-3k-20kmonth.md" >}).


## Recommended Tools

These are the tools we recommend for building and scaling AI automation businesses:

- **[Make.com](https://www.make.com/en/register?pc=menshly)** — Visual automation platform — connect any app without code
- **[Canva](https://www.canva.com/)** — Design anything — social graphics, presentations, videos with AI
