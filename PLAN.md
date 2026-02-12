# School Zone Finder — Project Plan

## Problem Statement

When you search for schools zoned to a specific address, the experience is fragmented:
- Google shows scattered results across multiple sites
- School district websites are outdated and hard to navigate
- Zillow/Realtor.com show school info but it's secondary to real estate
- No single tool focuses on **"what schools serve THIS address?"** as the primary experience

Parents moving to a new area, realtors showing properties, and families evaluating neighborhoods all need this answer — fast and accurate.

## Solution

A clean, fast web application where you:
1. **Enter any US address**
2. **Instantly see all zoned schools** (elementary, middle, high)
3. **Get rich details** — ratings, test scores, programs, demographics, reviews
4. **AI-powered insights** — natural language questions like "Which nearby schools have strong STEM programs?"

## Target Users

| User | Need | Frequency |
|------|------|-----------|
| **Parents (relocating)** | "What schools will my kids attend at this address?" | During home search (high intent) |
| **Parents (existing)** | "What are my school options?" | Periodic (enrollment season) |
| **Realtors** | "Show clients school info for listings" | Daily (professional tool) |
| **Renters** | "Which apartment puts me in a good school zone?" | During apartment search |

## Core Features (MVP)

### 1. Address Lookup
- Enter any US street address
- Geocode to lat/lng
- Determine school district and attendance zones
- Display zoned schools (elementary, middle, high)

### 2. School Profiles
- School name, address, phone, website
- Grade levels served
- GreatSchools rating (1-10)
- Student-teacher ratio
- Enrollment numbers
- School type (public, charter, magnet, private)

### 3. Map View
- Address pin on map
- School locations marked
- School zone boundaries overlaid (where available)
- Distance/drive time to each school

### 4. AI Insights (Differentiator)
- Natural language Q&A about schools
- "Compare these two schools"
- "What magnet programs are available near me?"
- "Which schools have the best test scores in this district?"
- Summary cards with AI-generated school overviews

## Data Sources

### Primary
| Source | Data | Access |
|--------|------|--------|
| **GreatSchools API** | Ratings, reviews, school details | Free API (with key) |
| **NCES (Nat'l Center for Ed Statistics)** | School locations, demographics, enrollment | Public data (free) |
| **US Census TIGER/Line** | Geographic boundaries, school districts | Public shapefiles (free) |
| **Google Maps / Geocoding API** | Address → coordinates, maps | Paid API (generous free tier) |

### Secondary / Enrichment
| Source | Data | Access |
|--------|------|--------|
| **State DOE websites** | Test scores, accountability ratings | Scraping / public downloads |
| **School district GIS portals** | Attendance zone boundaries | Varies by district |
| **Zillow API** (if available) | Home values in school zones | API / scraping |

### Data Challenge: Attendance Zone Boundaries
This is the hardest part. School attendance zones are managed at the **individual district level** and there's no single national dataset. Approaches:

1. **SchoolDigger / GreatSchools boundary data** — Some aggregation exists
2. **Build incrementally** — Start with major metro areas (Charlotte, NYC, LA, etc.), expand
3. **Fallback: proximity-based** — When exact boundaries aren't available, show nearest schools by distance with a disclaimer
4. **Community-contributed** — Allow districts/parents to submit boundary data

## Tech Stack (Proposed)

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js (React) | SEO-friendly, fast, modern |
| **Backend** | Next.js API routes | Keep it simple, one deployment |
| **Database** | PostgreSQL + PostGIS | Geospatial queries for zone boundaries |
| **Maps** | Mapbox or Google Maps | Interactive map with boundary overlays |
| **AI** | OpenAI API | Natural language insights, summaries |
| **Hosting** | Vercel | Easy deployment, great for Next.js |
| **Search** | Algolia or Typesense | Fast school/address autocomplete |

## Monetization Strategy

### Short-term (Launch)
- **Free for parents** — build traffic and trust
- **Google AdSense** — education and real estate ads pay well ($5-20 CPM)
- **Affiliate links** — link to Zillow/Realtor.com listings near schools

### Medium-term (Growth)
- **Realtor Pro Plan** ($29-99/month) — embed school info in listings, branded reports, API access
- **Premium Reports** ($4.99 one-time) — downloadable school comparison PDF for an address
- **School District Partnerships** — white-label the tool for district websites

### Long-term (Scale)
- **API as a Service** — charge developers/apps per lookup
- **National expansion** — cover every US address
- **Data licensing** — sell aggregated (anonymized) search trend data to EdTech companies

### Revenue Math
| Channel | Conservative | Moderate |
|---------|-------------|----------|
| Ad revenue (50K monthly visits) | $250/mo | $750/mo |
| Affiliate commissions | $200/mo | $500/mo |
| Premium reports (10/day @ $5) | $1,500/mo | $1,500/mo |
| Realtor subscriptions (20 @ $49) | $980/mo | $980/mo |
| **Total** | **$2,930/mo** | **$3,730/mo** |

$100/day = $3,000/month — achievable with moderate traction.

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│                    Frontend                       │
│              Next.js (React + SSR)                │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Address   │  │  Map     │  │  AI Chat      │  │
│  │ Search    │  │  View    │  │  Interface    │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│                  API Layer                        │
│              Next.js API Routes                   │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Geocoding │  │ School   │  │  AI           │  │
│  │ Service   │  │ Lookup   │  │  Insights     │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│                 Data Layer                        │
│  ┌──────────────────────────────────────┐        │
│  │     PostgreSQL + PostGIS              │        │
│  │  • School records                     │        │
│  │  • Attendance zone polygons           │        │
│  │  • District boundaries                │        │
│  │  • Cached ratings/details             │        │
│  └──────────────────────────────────────┘        │
│  ┌──────────────────────────────────────┐        │
│  │     External APIs                     │        │
│  │  • GreatSchools (ratings)             │        │
│  │  • Google Maps (geocoding)            │        │
│  │  • NCES (school data)                 │        │
│  │  • OpenAI (AI insights)               │        │
│  └──────────────────────────────────────┘        │
└─────────────────────────────────────────────────┘
```

## Phased Roadmap

### Phase 1: Foundation (Week 1-2)
- [ ] Set up Next.js project with TypeScript
- [ ] Integrate Google Maps geocoding API
- [ ] Integrate GreatSchools API
- [ ] Build address search → school results flow
- [ ] Basic school profile cards
- [ ] Deploy to Vercel

### Phase 2: Maps & Boundaries (Week 3-4)
- [ ] Add interactive map with school pins
- [ ] Import NCES school location data into PostGIS
- [ ] Import district boundary shapefiles
- [ ] Overlay boundaries on map
- [ ] Distance/drive time calculations

### Phase 3: AI Features (Week 5-6)
- [ ] Natural language school Q&A
- [ ] AI-generated school summaries
- [ ] School comparison tool
- [ ] "Best schools for [criteria]" queries

### Phase 4: Monetization (Week 7-8)
- [ ] Google AdSense integration
- [ ] Premium report generation (PDF)
- [ ] Realtor embed widget
- [ ] Affiliate link integration

### Phase 5: Scale (Ongoing)
- [ ] Expand attendance zone coverage
- [ ] SEO optimization (city/state landing pages)
- [ ] Mobile app (React Native or PWA)
- [ ] API for third-party developers
- [ ] Community boundary contributions

## Competitive Landscape

| Competitor | Strengths | Weaknesses |
|-----------|-----------|------------|
| **GreatSchools.org** | Huge database, trusted ratings | Clunky UX, not address-first |
| **Zillow** | Great data, huge traffic | Schools are secondary to real estate |
| **Niche.com** | Good rankings, reviews | Not focused on "my address" lookup |
| **SchoolDigger** | Detailed data | Outdated UI, poor mobile experience |
| **Realtor.com** | School boundaries on map | Buried in real estate flow |

**Our advantage:** Address-first experience + AI insights + clean modern UX. Nobody does "enter address → here are your schools" as the *primary* product.

## Open Questions

- [ ] Which metro areas to launch with first? (Charlotte makes sense as home base)
- [ ] GreatSchools API — confirm access and rate limits
- [ ] Attendance zone boundary data — what's available for Charlotte-Mecklenburg?
- [ ] Domain name? (schoolzonefinder.com, myschoolzone.com, zonedschools.com, etc.)
- [ ] Mobile-first or desktop-first design?

---

*Created: 2026-02-11*
*Status: Planning*
*Next step: Review and refine this plan, then start building Phase 1*
