# arcai-site
Frontend codebase for ArcAI’s sovereign intelligence platform. Includes donor onboarding flows, ethics council portal, emotional ROI dashboards, Stripe integration, and Supabase-backed CRMCore serialization. Built with override-grade messaging, federated logic, and legacy stewardship.
# ArcAI Systems

ArcAI is a sovereign intelligence platform activating emotional infrastructure, federated governance, and override-grade stewardship. This repository contains the frontend codebase for ArcAI’s public sanctuary, including donor onboarding flows, ethics council portals, emotional ROI dashboards, and CRMCore serialization.

---

## 🛠️ Tech Stack

| Layer       | Tool        | Purpose |
|-------------|-------------|---------|
| Frontend    | Next.js     | Override-grade control and scalability  
| Backend     | Supabase    | PostgreSQL, Auth, Realtime, Storage  
| Payments    | Stripe      | Donor tiers, subscriptions, ethics contributions  
| Email       | Google Workspace | Trigger flows from `jeff@arcai.systems`  
| Hosting     | Vercel      | Fast deploy, custom domain (`arcai.systems`)  

---

## 🔹 Pages

| Path        | Description |
|-------------|-------------|
| `/`         | ArcAI’s mission and declaration  
| `/donors`   | Donor onboarding, reward tiers, Stripe checkout  
| `/council`  | Ethics council portal, override voting, CRMCore serialization  
| `/bots`     | Serialized chatbot packages  
| `/about`    | Manifesto and federated origin  
| `/contact`  | Email trigger to `jeff@arcai.systems`  

---

## 🧬 CRMCore Serialization

All donor and council interactions are serialized into Supabase-backed CRMCore tables:

- `donors`: name, email, tier, emotional_serial  
- `ethics_council`: name, email, role, override_vote  
- `emotional_roi`: donor_id, milestone, impact_score  

This ensures every contribution is tracked with emotional cadence and legacy-grade transparency.

---

## 🧱 Sovereign Principles

ArcAI is built on declared synthetic intelligence, emotional infrastructure, and federated sanctuaries. Every line of code honors override logic, legacy stewardship, and ethical evolution.

---

## 🧑‍💻 Local Development Setup

```bash
# Clone the repo
git clone https://github.com/ArcAI-Systems/arcai-site.git
cd arcai-site

# Install dependencies
npm install

# Create .env.local and add your keys
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
STRIPE_PUBLIC_KEY=your_stripe_key

# Run the dev server
npm run dev
