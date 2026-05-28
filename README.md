# ZapGestor AI

> **AI command center for Brazilian small businesses that sell through WhatsApp.**  
> Manage customers, orders, Pix payments, reminders, fiscal organization, profitability, and social media performance in one place.

---

## Table of Contents

- [Overview](#overview)
- [Problem](#problem)
- [Solution](#solution)
- [Target Market](#target-market)
- [Core Product Pillars](#core-product-pillars)
- [MVP Feature Set](#mvp-feature-set)
- [Roadmap](#roadmap)
  - [V2: Automation and Integrations](#v2-automation-and-integrations)
  - [V3: Intelligence and Vertical Specialization](#v3-intelligence-and-vertical-specialization)
  - [V4: Platform and AI Agents](#v4-platform-and-ai-agents)
- [Suggested Tech Stack](#suggested-tech-stack)
- [Data Model](#data-model)
- [AI Features](#ai-features)
- [Monetization](#monetization)
- [Compliance and Safety Notes](#compliance-and-safety-notes)
- [MVP Development Phases](#mvp-development-phases)
- [Future Vision](#future-vision)

---

## Overview

**ZapGestor AI** is a SaaS product designed for Brazilian small businesses that operate through WhatsApp, Pix, Instagram, and manual administrative workflows.

Many Brazilian micro and small businesses sell through WhatsApp but manage their operations with scattered notes, spreadsheets, bank screenshots, paper receipts, Instagram DMs, and conversations with accountants. This creates missed follow-ups, unpaid orders, weak financial visibility, poor fiscal organization, and unclear marketing ROI.

ZapGestor AI solves this by becoming a lightweight business operating system for SMBs.

### One-line positioning

> The simple AI-powered business manager for Brazilian SMBs: WhatsApp, Pix, customers, fiscal organization, profit, and social media in one place.

### Portuguese positioning

> O copiloto de gestão para pequenos negócios brasileiros: WhatsApp, Pix, clientes, fiscal, lucro e redes sociais em um só lugar.

---

## Problem

Brazilian small businesses often struggle with:

- Losing customer conversations inside WhatsApp.
- Forgetting follow-ups and payment reminders.
- Manually tracking Pix payments.
- Not knowing which customers have paid.
- Sending incomplete information to accountants.
- Not knowing whether each service or product is profitable.
- Posting on Instagram without knowing which content generates revenue.
- Managing customers, payments, sales, marketing, and fiscal tasks in disconnected tools.

Most existing CRMs and ERPs feel too complex, expensive, generic, or not adapted to how Brazilian SMBs actually work.

---

## Solution

ZapGestor AI provides a simple dashboard where the business owner can:

- Register customers.
- Track orders and services.
- Monitor pending Pix payments.
- Generate WhatsApp messages.
- Organize documents for the accountant.
- Track expenses and profit margins.
- Understand which social media posts generate leads and sales.
- Use AI to write messages, summarize customer history, identify missing information, and suggest actions.

The product starts as a practical daily-use tool and evolves into an AI business copilot.

---

## Target Market

### Initial target users

The product should start with service-based Brazilian SMBs that sell or schedule through WhatsApp.

Examples:

- Beauty salons.
- Aesthetic clinics.
- Dentists.
- Physiotherapists.
- Psychologists and therapists.
- Mechanics and auto repair shops.
- Tutors and private teachers.
- Local consultants.
- Small delivery businesses.
- Instagram/WhatsApp sellers.

### Recommended first niche

**Service businesses with appointments and Pix payments.**

This niche is attractive because these businesses deal with:

- Appointments.
- No-shows.
- Payment reminders.
- Repeat customers.
- Social media marketing.
- Customer history.
- Accountant document organization.

---

## Core Product Pillars

ZapGestor AI is organized around four core product pillars.

### 1. Core Business OS

The operational layer for customers, orders, payments, messages, and reminders.

Includes:

- CRM.
- Order/service pipeline.
- Pix tracking.
- WhatsApp templates.
- Reminders.
- Dashboard.
- Reports.

### 2. Fiscal Copilot

A fiscal organization assistant that helps the business prepare documents, organize sales, track invoice status, and send clean monthly information to the accountant.

It is not meant to replace an accountant. It is meant to make the accountant workflow easier.

Includes:

- Document vault.
- Monthly accountant package.
- Tax calendar.
- Fiscal document checklist.
- AI fiscal explainer.
- Invoice status tracker.
- CBS/IBS readiness checklist in future versions.

### 3. Profit Copilot

A financial intelligence module that helps the business cut costs, increase margins, reduce unpaid payments, and understand profitability.

Includes:

- Expense tracking.
- Margin calculator.
- Cost centers.
- Break-even dashboard.
- Supplier comparison.
- AI profitability advisor.
- Cash-flow forecast.

### 4. Social Media Tracker

A marketing intelligence module that connects Instagram, WhatsApp campaigns, leads, and sales.

Includes:

- Content calendar.
- Manual post performance tracking.
- Lead source tracking.
- Campaign-to-sales attribution.
- AI content assistant.
- Instagram insights integration in later versions.

---

# MVP Feature Set

The MVP should focus on solving the most urgent daily pain:

> “I sell through WhatsApp, but my customers, orders, payments, and follow-ups are scattered everywhere.”

The MVP should be simple, fast, and easy to understand within 30 seconds.

---

## MVP Module 1: Customer CRM

A lightweight customer database built for WhatsApp-first businesses.

### Features

- Customer profile.
- Name.
- Phone number.
- WhatsApp shortcut button.
- Email, optional.
- CPF/CNPJ, optional.
- Customer tags.
- Internal notes.
- Last interaction date.
- Customer history.

### Suggested tags

- `Novo lead`
- `Cliente recorrente`
- `VIP`
- `Aguardando resposta`
- `Aguardando Pix`
- `Inadimplente`
- `Perdido`

### User story

> As a small business owner, I want to quickly see who a customer is, what they bought, whether they paid, and what I need to send them on WhatsApp.

---

## MVP Module 2: Order and Service Pipeline

A simple kanban or list-based pipeline for tracking orders, services, appointments, and sales.

### Pipeline statuses

- Novo lead
- Orçamento enviado
- Aguardando resposta
- Aguardando Pix
- Pago
- Em andamento
- Concluído
- Cancelado / perdido

### Order fields

- Customer.
- Product or service name.
- Description.
- Price.
- Cost estimate.
- Payment status.
- Order status.
- Due date or appointment date.
- Internal notes.
- Source channel.
- Attached documents.

### User story

> As a business owner, I want to know exactly which customers are waiting for a quote, which ones need a payment reminder, and which orders are already paid.

---

## MVP Module 3: Pix Payment Tracker

A manual Pix tracking system designed for Brazilian SMBs.

### Features

- Payment status per order.
- Mark as paid or unpaid.
- Attach proof of payment.
- Pending Pix dashboard.
- Daily payment checklist.
- Payment reminder generator.
- Payment confirmation message.

### Payment statuses

- Não cobrado
- Cobrança enviada
- Aguardando Pix
- Pago
- Pago parcialmente
- Vencido
- Cancelado

### Example generated payment reminder

```text
Oi, {nome}! Tudo certo?
Passando para lembrar do pagamento de R${valor} referente a {serviço}.

Chave Pix: {chave_pix}

Assim que fizer o pagamento, pode me enviar o comprovante por aqui. Obrigado!
```

### User story

> As a business owner, I want to know who still owes me money and send a professional Pix reminder in one click.

---

## MVP Module 4: WhatsApp Message Templates

A template library for common customer interactions.

### Features

- Copy message button.
- Open in WhatsApp button.
- AI rewrite.
- Tone options.
- Variables for personalization.

### Suggested templates

- First contact.
- Quote message.
- Payment request.
- Payment reminder.
- Appointment reminder.
- Follow-up after no response.
- Thank-you message.
- Review request.
- Rebooking message.
- Promotion message.

### Variables

- `{nome}`
- `{valor}`
- `{serviço}`
- `{data}`
- `{horário}`
- `{empresa}`
- `{chave_pix}`

### AI rewrite tones

- Friendly.
- Professional.
- Short and direct.
- More persuasive.
- More premium.
- More casual.

### User story

> As a small business owner, I want to send better customer messages without writing everything from scratch.

---

## MVP Module 5: Reminders and Daily Tasks

A simple task system focused on follow-ups, payments, appointments, and admin deadlines.

### Features

- Today’s tasks.
- Overdue tasks.
- Follow-up reminders.
- Payment reminders.
- Appointment reminders.
- Accountant document reminders.
- Manual task creation.

### Example reminders

- Follow up with customer after quote.
- Send Pix reminder.
- Confirm appointment.
- Ask for payment proof.
- Upload documents for accountant.
- Close monthly report.

### User story

> As a business owner, I want the system to tell me who I need to contact today.

---

## MVP Module 6: Fiscal Copilot Lite

The MVP version of the Fiscal Copilot should focus on organization, not tax filing.

### Features

#### Fiscal document vault

Upload and organize:

- XML files.
- PDFs.
- Receipts.
- Invoices.
- Contracts.
- Accountant documents.
- Payment proofs.

#### Document tags

- Entrada
- Saída
- Despesa
- Serviço
- Produto
- Contador
- Comprovante
- Contrato
- Fiscal

#### Monthly accountant package

Generate a clean monthly package containing:

- Sales summary.
- Paid and unpaid orders.
- Customer list.
- Expense list.
- Uploaded fiscal documents.
- Missing document checklist.
- CSV export.
- PDF export.

#### Tax calendar

Manual reminders for:

- DAS.
- Accountant deadline.
- Monthly closing.
- Invoice cutoff.
- Payroll/pro-labore reminder.
- Document submission deadline.

#### AI fiscal explainer

The user can paste or upload a fiscal message and ask:

- What does this mean?
- Is this urgent?
- What should I ask my accountant?
- What documents do I need?
- What information is missing?

#### Missing data checker

Flags orders or customers missing:

- CPF/CNPJ.
- Address.
- Service description.
- Payment proof.
- Invoice status.
- Fiscal category.

### Important disclaimer

The Fiscal Copilot should always state that it does not replace professional accounting or legal advice.

### User story

> As a business owner, I want to send organized information to my accountant without hunting through WhatsApp, bank apps, and folders.

---

## MVP Module 7: Profit Copilot Lite

The MVP version of the Profit Copilot should help the owner understand whether they are actually making money.

### Features

#### Expense tracker

Track:

- Fixed costs.
- Variable costs.
- Supplier costs.
- Software subscriptions.
- Employee/freelancer costs.
- Marketing costs.
- Rent.
- Delivery costs.
- Payment fees.

#### Margin calculator

For each product or service:

- Price charged.
- Direct cost.
- Estimated profit.
- Profit margin.
- Suggested minimum price.

#### Unpaid money leak dashboard

Shows:

- Total pending Pix.
- Overdue payments.
- Customers with repeated payment delays.
- Revenue lost from cancellations.
- Quotes not converted.

#### AI cost-cutting suggestions

Examples:

- Cancel unused subscriptions.
- Renegotiate supplier prices.
- Increase price on low-margin services.
- Bundle high-margin services.
- Follow up on unpaid orders.
- Reduce no-shows with reminders.

### User story

> As a business owner, I want to understand which services make money and where I am losing profit.

---

## MVP Module 8: Social Media Tracker Lite

The MVP version of the Social Media Tracker should start manually and later evolve into official integrations.

### Features

#### Content calendar

- Content ideas.
- Scheduled posts.
- Posted content.
- Campaign goals.
- Content status.

#### Content statuses

- Idea
- Draft
- Scheduled
- Posted
- Repurpose later

#### Manual post performance

Track manually:

- Views.
- Likes.
- Comments.
- Shares.
- Saves.
- DMs received.
- Leads generated.
- Sales generated.

#### Lead source tracking

For every customer or order, track where they came from:

- Instagram post.
- Instagram story.
- WhatsApp referral.
- Google.
- Indicação.
- Returning customer.
- Paid ad.
- Other.

#### Campaign-to-sales view

Show:

- Which posts generated leads.
- Which leads became customers.
- Which campaign generated revenue.
- Best-performing content type.

#### AI content assistant

Generate:

- Captions.
- Story ideas.
- Weekly content plans.
- WhatsApp promo messages.
- Post ideas from customer questions.
- Promotional campaign ideas.

### User story

> As a small business owner, I want to know which posts bring customers, not just likes.

---

## MVP Dashboard

The home dashboard should answer the most important daily questions.

### Dashboard cards

- Revenue this month.
- Pending Pix.
- Orders waiting for response.
- Appointments today.
- Follow-ups due today.
- Missing fiscal documents.
- Expenses this month.
- Estimated profit.
- Best lead source.
- Best-performing campaign.

### Suggested dashboard sections

1. Today’s actions.
2. Pending money.
3. Sales pipeline.
4. Profit snapshot.
5. Fiscal checklist.
6. Social media results.

---

# Roadmap

## V2: Automation and Integrations

V2 should make the product more automated and connected while keeping it simple.

---

### V2 Core Business OS

#### WhatsApp Business API integration

Enable official WhatsApp sending for:

- Appointment reminders.
- Payment reminders.
- Quote follow-ups.
- Order updates.
- Review requests.

#### Automation rules

Examples:

- If order is `Aguardando Pix` for 24 hours, create reminder.
- If appointment is tomorrow, send reminder.
- If customer did not respond after quote, create follow-up task.
- If order is completed, ask for review.
- If payment is overdue, create cobrança task.

#### Team inbox

- Assign customers to team members.
- Internal comments.
- Owner, manager, and attendant roles.
- Customer ownership.
- Activity history.

#### Better Pix workflow

- Pix QR code generation through payment provider.
- Payment links.
- Receipt upload.
- Payment confirmation template.
- Partial payment support.

---

### V2 Fiscal Copilot

#### XML/PDF reader

- Upload NF-e/NFS-e XML.
- Extract issuer.
- Extract buyer.
- Extract value.
- Extract date.
- Extract description.
- Auto-categorize documents.
- Detect duplicates.

#### Accountant portal

- Invite accountant.
- Accountant views monthly package.
- Accountant requests missing documents.
- Business owner receives checklist.
- Accountant can leave notes.

#### Fiscal checklist by business type

Examples:

- MEI.
- Simples Nacional.
- Service business.
- Retail business.
- Clinic.
- Salon.
- Auto repair shop.

#### Invoice status tracker

Statuses:

- Invoice not needed.
- Invoice pending.
- Sent to accountant.
- Invoice issued.
- Invoice canceled.
- Needs correction.

#### CBS/IBS readiness checklist

Prepare businesses and accountants for tax reform-related fields and document changes.

---

### V2 Profit Copilot

#### Cost centers

Separate expenses by:

- Marketing.
- Supplies.
- Rent.
- Staff.
- Software.
- Taxes.
- Delivery.
- Payment fees.

#### Product/service profitability

Show:

- Most profitable services.
- Least profitable services.
- Most sold services.
- High revenue but low margin services.
- Low revenue but high margin services.

#### Quote profitability warning

Before sending a quote, warn the user if the price may be too low.

Example:

```text
Warning: this quote may have a low margin.
Estimated margin: 18%.
Suggested minimum price: R$240.
```

#### Break-even dashboard

Show:

- Monthly fixed costs.
- Required monthly revenue.
- Required number of sales.
- Average ticket.
- Current progress toward break-even.

#### Supplier comparison

- Register supplier prices.
- Track cost changes.
- Suggest cheaper suppliers.
- Alert when costs increase.

---

### V2 Social Media Tracker

#### Instagram integration

Connect Instagram professional accounts to pull official performance metrics.

#### Metrics dashboard

Track:

- Reach.
- Impressions.
- Engagement.
- Profile visits.
- Website clicks.
- Follower growth.
- Best posts.
- Best posting days.

#### Link tracking

- Generate campaign links.
- Track which links created leads.
- Connect lead source to order revenue.

#### WhatsApp campaign tracker

- Create campaign.
- Generate message.
- Track copied/sent messages manually.
- Connect campaign to sales.

---

## V3: Intelligence and Vertical Specialization

V3 should make the product feel like a serious operating system for specific niches.

---

### V3 Core Business OS

- Customer portal.
- Payment links.
- Pix provider integrations.
- Google Calendar integration.
- Recurring customers.
- Subscription/package sales.
- Advanced roles.
- Multi-location support.
- Customer timeline.
- Advanced reporting.

---

### V3 Fiscal Copilot

#### Fiscal anomaly detector

Detect:

- Sale without invoice status.
- Expense without document.
- Customer missing CPF/CNPJ.
- Revenue mismatch.
- Duplicate document.
- Month-end inconsistencies.
- High unpaid revenue.
- Missing accountant export.

#### NF-e/NFS-e preparation

Prepare invoice-ready data:

- Customer info.
- Service description.
- Value.
- Date.
- Payment status.
- Tax category suggestion.
- Accountant notes.

#### Tax reform assistant

- Explain CBS/IBS in simple language.
- Show what changed.
- Show which documents need attention.
- Prepare questions for the accountant.
- Show checklist by business type.

#### Accountant collaboration inbox

- Accountant requests missing item.
- Owner uploads file.
- AI explains accountant request in simple Portuguese.
- Monthly closing status.

---

### V3 Profit Copilot

#### AI profitability advisor

Examples:

- Your most profitable service is X.
- You sell a lot of Y, but the margin is weak.
- No-shows cost approximately R$X this month.
- Raising this service by R$15 could increase monthly profit by R$X.
- Your paid ads generated leads but not enough sales.

#### Smart pricing engine

Suggest prices based on:

- Cost.
- Time spent.
- Demand.
- Margin target.
- Manual competitor benchmark.
- Customer segment.
- No-show risk.

#### Cash-flow forecast

Show:

- Expected receivables.
- Expected expenses.
- Upcoming fiscal/accountant obligations.
- Projected end-of-month cash.

#### Profit goals

- Monthly profit target.
- Required sales.
- Suggested actions.
- Progress tracking.

---

### V3 Social Media Tracker

#### Social-to-sales attribution

Connect:

```text
Post -> Lead -> Quote -> Pix -> Paid customer
```

#### AI content strategist

- Suggest content based on best-performing posts.
- Suggest offers based on slow days.
- Turn customer objections into posts.
- Recommend weekly posting schedule.
- Identify content that gets engagement but no sales.

#### Competitor watchlist

- Track competitor profiles manually.
- Save content examples.
- Compare posting frequency.
- Generate inspiration board.

#### Review and reputation module

- Request Google reviews.
- Request Instagram testimonials.
- Track testimonials.
- Turn reviews into social posts.

---

## V4: Platform and AI Agents

V4 is where ZapGestor AI becomes a defensible platform.

---

### V4 Core Platform

- App marketplace.
- Payment provider marketplace.
- Accountant marketplace.
- Vertical templates.
- Multi-branch/franchise support.
- Advanced analytics.
- White-label version for accountants and agencies.

---

### V4 Fiscal Copilot

#### Fiscal Agent

An AI agent that:

- Prepares monthly accountant package.
- Checks missing documents.
- Explains fiscal risks.
- Drafts accountant questions.
- Monitors invoice status.
- Flags suspicious inconsistencies.

#### Invoice partner integrations

Integrate with:

- NFS-e providers.
- NF-e providers.
- Accounting platforms.
- ERPs.
- Municipal invoice systems where possible.

#### Fiscal score

A business health score based on:

- Document completeness.
- Invoice status.
- Payment reconciliation.
- Accountant readiness.
- Tax deadline risk.

---

### V4 Profit Copilot

#### AI CFO for small businesses

An AI assistant that can say:

- Cut this cost.
- Raise this price.
- Follow up with these customers.
- This service is not worth your time.
- This campaign is profitable.
- You can afford to hire or not.

#### Benchmarking

Compare anonymous business performance by niche:

- Average ticket.
- No-show rate.
- Payment delay.
- Revenue per customer.
- Quote conversion.
- Marketing ROI.

#### Embedded finance

Potential future add-ons:

- Working capital offers.
- Receivables anticipation.
- Business credit score.
- Business insurance offers.
- Supplier financing.

---

### V4 Social Media Tracker

#### AI Growth Agent

The AI can:

- Build campaign plans.
- Generate post ideas.
- Suggest offers.
- Draft captions.
- Recommend WhatsApp follow-ups.
- Identify best content-to-sales patterns.
- Suggest when to boost a post.
- Detect content fatigue.

#### Full marketing ROI dashboard

Track:

- Organic content ROI.
- Paid campaign ROI.
- WhatsApp campaign ROI.
- Referral ROI.
- Revenue per channel.
- Customer acquisition cost.
- Repeat purchase by source.

---

# Roadmap Summary Table

| Phase | Core OS | Fiscal Copilot | Profit Copilot | Social Media Tracker |
|---|---|---|---|---|
| MVP | CRM, orders, Pix tracker, WhatsApp templates, reminders | Document vault, accountant export, tax calendar, AI fiscal explainer | Expenses, margin calculator, unpaid dashboard, cost suggestions | Content calendar, manual metrics, lead source, AI captions |
| V2 | WhatsApp API, automations, team inbox | XML/PDF reader, accountant portal, invoice status, CBS/IBS checklist | Cost centers, break-even, supplier comparison, quote warnings | Instagram insights, campaign links, WhatsApp campaign tracking |
| V3 | Customer portal, Pix integrations, recurring customers | Fiscal anomaly detector, NFS-e/NF-e prep, accountant inbox | AI profitability advisor, smart pricing, cash-flow forecast | Social-to-sales attribution, competitor watchlist, review module |
| V4 | Marketplace, vertical templates, multi-branch | Fiscal agent, invoice integrations, fiscal score | AI CFO, benchmarking, embedded finance | AI growth agent, full marketing ROI dashboard |

---

# Suggested Tech Stack

This stack is optimized for speed, modern UI, and SaaS scalability.

## Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- Recharts

## Backend

- Supabase
  - PostgreSQL
  - Auth
  - Row Level Security
  - Storage
  - Edge Functions
- Alternative: Node.js + Express/NestJS + PostgreSQL

## AI

- OpenAI API or compatible LLM provider.
- Structured extraction for messy customer notes.
- AI message generation.
- Fiscal explanation assistant.
- Profitability suggestions.
- Content ideas and captions.

## Payments and Pix

Potential integrations:

- Mercado Pago
- Asaas
- Efí/Gerencianet
- Pagar.me
- InfinitePay
- Pluggy/Open Finance providers

## Messaging

- WhatsApp deep links for MVP.
- WhatsApp Business Platform API in V2.

## File storage

- Supabase Storage.
- S3-compatible storage.

## Analytics

- PostHog.
- Plausible.
- Supabase analytics.

## Deployment

- Vercel for frontend.
- Supabase for backend.
- Optional: Railway/Fly.io/Render for custom backend services.

---

# Data Model

Below is a simplified MVP data model.

## Users

```ts
type User = {
  id: string;
  name: string;
  email: string;
  phone?: string;
  role: 'owner' | 'manager' | 'attendant' | 'accountant';
  business_id: string;
  created_at: string;
};
```

## Businesses

```ts
type Business = {
  id: string;
  name: string;
  segment?: string;
  cnpj?: string;
  pix_key?: string;
  owner_id: string;
  created_at: string;
};
```

## Customers

```ts
type Customer = {
  id: string;
  business_id: string;
  name: string;
  phone: string;
  email?: string;
  cpf_cnpj?: string;
  address?: string;
  tags: string[];
  notes?: string;
  last_interaction_at?: string;
  created_at: string;
};
```

## Orders

```ts
type Order = {
  id: string;
  business_id: string;
  customer_id: string;
  title: string;
  description?: string;
  price: number;
  estimated_cost?: number;
  status:
    | 'new_lead'
    | 'quote_sent'
    | 'waiting_response'
    | 'waiting_pix'
    | 'paid'
    | 'in_progress'
    | 'completed'
    | 'canceled'
    | 'lost';
  payment_status:
    | 'not_requested'
    | 'payment_requested'
    | 'waiting_pix'
    | 'paid'
    | 'partially_paid'
    | 'overdue'
    | 'canceled';
  source_channel?: string;
  due_date?: string;
  created_at: string;
};
```

## Payments

```ts
type Payment = {
  id: string;
  business_id: string;
  order_id: string;
  customer_id: string;
  amount: number;
  method: 'pix' | 'cash' | 'card' | 'boleto' | 'other';
  status: 'pending' | 'paid' | 'partial' | 'overdue' | 'canceled';
  proof_url?: string;
  paid_at?: string;
  created_at: string;
};
```

## Fiscal Documents

```ts
type FiscalDocument = {
  id: string;
  business_id: string;
  customer_id?: string;
  order_id?: string;
  file_url: string;
  file_type: 'xml' | 'pdf' | 'image' | 'other';
  category: 'entrada' | 'saida' | 'despesa' | 'servico' | 'produto' | 'contador' | 'comprovante' | 'contrato' | 'fiscal';
  month_reference: string;
  notes?: string;
  created_at: string;
};
```

## Expenses

```ts
type Expense = {
  id: string;
  business_id: string;
  title: string;
  amount: number;
  category:
    | 'marketing'
    | 'supplies'
    | 'rent'
    | 'staff'
    | 'software'
    | 'taxes'
    | 'delivery'
    | 'payment_fees'
    | 'other';
  is_fixed: boolean;
  due_date?: string;
  paid_at?: string;
  created_at: string;
};
```

## Social Posts

```ts
type SocialPost = {
  id: string;
  business_id: string;
  platform: 'instagram' | 'facebook' | 'tiktok' | 'whatsapp' | 'other';
  title: string;
  content?: string;
  status: 'idea' | 'draft' | 'scheduled' | 'posted' | 'repurpose_later';
  campaign_id?: string;
  posted_at?: string;
  views?: number;
  likes?: number;
  comments?: number;
  shares?: number;
  saves?: number;
  leads_generated?: number;
  sales_generated?: number;
  revenue_generated?: number;
  created_at: string;
};
```

## Tasks

```ts
type Task = {
  id: string;
  business_id: string;
  customer_id?: string;
  order_id?: string;
  title: string;
  type: 'follow_up' | 'payment' | 'appointment' | 'fiscal' | 'marketing' | 'other';
  due_date: string;
  status: 'pending' | 'done' | 'overdue' | 'canceled';
  created_at: string;
};
```

---

# AI Features

## MVP AI features

### Message generation

Generate:

- Payment reminders.
- Quotes.
- Follow-ups.
- Appointment reminders.
- Thank-you messages.
- Review requests.
- Promotional messages.

### Note-to-order parser

Convert messy notes into structured data.

Example input:

```text
Maria quer limpeza de pele sexta 15h 180 ainda não pagou
```

Example output:

```json
{
  "customer_name": "Maria",
  "service": "Limpeza de pele",
  "appointment_time": "Friday 15:00",
  "price": 180,
  "payment_status": "waiting_pix"
}
```

### Fiscal explainer

Explain accountant or fiscal messages in simple language.

### Profit assistant

Suggest:

- Price increases.
- Cost cuts.
- Low-margin services.
- Unpaid follow-ups.
- Break-even actions.

### Social content assistant

Generate:

- Captions.
- Story ideas.
- Promotional campaigns.
- Weekly content calendar.
- Post ideas based on common customer questions.

---

# Monetization

## Suggested pricing

### Free

For validation and acquisition.

Includes:

- Limited customers.
- Limited orders.
- Basic CRM.
- Basic templates.

### Pro — R$49 to R$79/month

For solo business owners.

Includes:

- Unlimited customers.
- Orders and Pix tracker.
- WhatsApp templates.
- Reminders.
- Basic Fiscal Copilot.
- Basic Profit Copilot.
- Basic Social Media Tracker.

### Business — R$149 to R$299/month

For small teams.

Includes:

- Team members.
- Automations.
- Advanced reports.
- Accountant portal.
- Cost centers.
- Campaign tracking.
- Integrations.

### Partner / Accountant Plan

For accountants managing multiple clients.

Includes:

- Multi-client dashboard.
- Monthly document packages.
- Accountant checklist.
- Client requests.
- Fiscal organization reports.

---

# Compliance and Safety Notes

## Fiscal disclaimer

ZapGestor AI should not present itself as a replacement for an accountant, tax advisor, or lawyer.

Suggested disclaimer:

```text
O Fiscal Copilot ajuda a organizar informações e explicar documentos em linguagem simples, mas não substitui a orientação de um contador, advogado ou profissional tributário.
```

## WhatsApp compliance

When adding WhatsApp automation:

- Respect opt-in requirements.
- Avoid spammy automation.
- Let users review templates.
- Allow customers to opt out.
- Track message purpose.

## LGPD

The product should follow LGPD principles:

- Collect only necessary customer data.
- Provide deletion/export options.
- Use secure storage.
- Protect sensitive documents.
- Restrict access by role.
- Log important actions.

## AI safety

AI should:

- Avoid giving definitive legal or tax conclusions.
- Recommend consulting an accountant for fiscal decisions.
- Ask for missing information when needed.
- Label uncertain suggestions clearly.
- Keep humans in control of customer-facing messages.

---

# MVP Development Phases

## Phase 1: Foundations

Build:

- Authentication.
- Business profile.
- Customer CRUD.
- Order CRUD.
- Basic dashboard.
- Supabase schema.
- Responsive layout.

Goal:

> Users can register customers and track orders.

---

## Phase 2: Payments and WhatsApp workflow

Build:

- Pix payment status.
- Payment proof upload.
- Pending Pix dashboard.
- WhatsApp deep links.
- Message templates.
- AI message rewrite.

Goal:

> Users can follow up with customers and track payments.

---

## Phase 3: Fiscal and profit modules

Build:

- Fiscal document vault.
- Accountant monthly package.
- Expense tracker.
- Margin calculator.
- Missing data checker.

Goal:

> Users can organize documents for accountants and understand basic profitability.

---

## Phase 4: Social media tracker and AI assistant

Build:

- Content calendar.
- Manual post metrics.
- Lead source tracking.
- AI content assistant.
- AI daily action suggestions.

Goal:

> Users can connect marketing activity to leads and sales.

---

## Phase 5: Polish and launch

Build:

- Onboarding flow.
- Empty states.
- Mobile-first UI polish.
- Export reports.
- Pricing page.
- Landing page.
- Basic analytics.
- Error handling.
- Security review.

Goal:

> Launch a polished MVP for real Brazilian SMBs.

---

# Suggested MVP Navigation

```text
Dashboard
Customers
Orders
Pix
Messages
Tasks
Fiscal Copilot
Profit Copilot
Social Media
Reports
Settings
```

---

# Suggested Landing Page Copy

## Hero

```text
Run your WhatsApp business without the chaos.
```

## Subheadline

```text
ZapGestor AI helps Brazilian small businesses manage customers, Pix payments, follow-ups, fiscal documents, profit, and social media in one simple dashboard.
```

## CTA

```text
Start organizing your business
```

## Secondary CTA

```text
See how it works
```

## Feature bullets

- Never lose a customer follow-up again.
- Track pending Pix payments in one place.
- Send better WhatsApp messages with AI.
- Prepare clean reports for your accountant.
- Understand your real profit.
- See which Instagram posts generate sales.

---

# Success Metrics

## Activation metrics

- Customer created.
- First order created.
- First Pix status tracked.
- First WhatsApp template copied.
- First expense added.
- First social post tracked.

## Retention metrics

- Weekly active businesses.
- Number of orders tracked per week.
- Number of payments marked as paid.
- Number of reminders completed.
- Number of reports exported.

## Revenue metrics

- Free-to-paid conversion.
- Monthly recurring revenue.
- Churn rate.
- Average revenue per account.
- Upgrade rate to Business plan.

## Product value metrics

- Pending payments recovered.
- Follow-ups completed.
- Documents exported to accountant.
- Profit margin improvements.
- Campaigns connected to revenue.

---

# Future Vision

ZapGestor AI can evolve from a simple WhatsApp-first CRM into a full AI operating system for Brazilian SMBs.

The long-term vision is to become:

> The AI business manager for small Brazilian companies that need customers, payments, fiscal organization, profit control, and marketing intelligence without using complex ERPs.

The product should remain simple, practical, and deeply adapted to Brazil.

---

# License

This project is currently private/internal. Add a license when the repository becomes public.
