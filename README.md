---
author: Lektion 3 - Mer om Sprint Planning
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 3

God dag!

## Agenda

1. Frågor och repetition
2. Mer om Sprint Planning
   1. Agile Planning Hierarchy
   2. Product Backlog
   3. User Stories och Task Types
   4. Estimation Techniques
   5. Sprint-koncept
   6. Sprint Planning Meeting
   7. Daily Scrum
   8. Verktyg och Best Practices
3. Kahoot quiz
4. Grupparbete med handledning

---

# Vad är Project Planning?

**Project Planning** = processen att definiera mål, scope och hur projektet ska genomföras

**Traditional (Waterfall) Planning:**
- Detaljerad planering i början
- Alla requirements fastställda
- Strikta deadlines
- Svårt att ändra

**Agile Planning:**
- Iterativ och adaptiv
- Planering sker kontinuerligt
- Flexibel för ändringar
- Fokus på värde

**Varför planera i Agile?**
Även om vi är flexibla behöver vi riktning och struktur!

---

# Traditional vs Agile Planning

```
WATERFALL                        AGILE
┌──────────────────┐            ┌──────────────┐
│ Requirements     │            │ Product      │
│ (3 månader)      │            │ Vision       │
└────────┬─────────┘            └──────┬───────┘
         │                             │
┌────────▼─────────┐            ┌──────▼───────┐  ┌─────────┐
│ Design           │            │ Release      │  │ Sprint  │
│ (2 månader)      │            │ Planning     │  │ 1       │
└────────┬─────────┘            └──────┬───────┘  └────┬────┘
         │                             │               │
┌────────▼─────────┐                   │          ┌────▼────┐
│ Implementation   │                   │          │ Sprint  │
│ (6 månader)      │                   │          │ 2       │
└────────┬─────────┘                   │          └────┬────┘
         │                             │               │
┌────────▼─────────┐                   │          ┌────▼────┐
│ Testing          │                   └─────────▶│ Sprint  │
│ (2 månader)      │                              │ 3       │
└────────┬─────────┘                              └─────────┘
         │
┌────────▼─────────┐            Kontinuerlig feedback och anpassning
│ Deployment       │            Levererar värde varje sprint
└──────────────────┘
```

---

# Agile Planning Hierarchy

**Olika nivåer av planering:**

```
┌─────────────────────────────────────┐
│         PRODUCT VISION              │  Varför? (1-5 år)
│  "Bli Nordens ledande e-handel"    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        PRODUCT ROADMAP              │  Vad? (6-12 mån)
│  Q1: Mobile app, Q2: AI search...   │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│        RELEASE PLANNING             │  När? (1-3 mån)
│  Release 2.0: Checkout redesign     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│         SPRINT PLANNING             │  Hur? (1-4 veckor)
│  Sprint 15: User login stories      │
└─────────────────────────────────────┘
```

**Varje nivå informerar nästa**

---

# Product Vision

**Vision** = långsiktig målbild

**Exempel:**
- "Göra teknikinköp enkelt och tillgängligt för alla"
- "Världens bästa användarupplevelse för e-handel"
- "Demokratisera tillgång till elektronik"

**Visions-statement innehåller:**
- För vem? (målgrupp)
- Vad? (produktkategori)
- Varför? (unik värde)
- Hur skiljer vi oss? (differentiering)

**Exempel för TechStore:**
```
För teknikentusiaster som värdesätter kvalitet och service,
är TechStore den e-handelsplattform som kombinerar
kurerad produktselektion med expertrådgivning,
till skillnad från massmarknadskedjor.
```

---

# Product Roadmap

**Roadmap** = översikt av planerade funktioner över tid

```
Q1 2025              Q2 2025              Q3 2025
┌────────────┐      ┌────────────┐      ┌────────────┐
│ Mobile App │      │ AI Search  │      │ AR Preview │
│ Checkout   │      │ Reviews    │      │ Loyalty    │
│ Payment    │      │ Wishlist   │      │ Chat       │
└────────────┘      └────────────┘      └────────────┘
```

**Viktigt:**
- Inte en fast plan
- Kan ändras baserat på feedback
- Visar riktning, inte exakta deadlines
- Kommunicerar prioriteringar till stakeholders

**Format:**
- Now / Next / Later
- Timeline-baserad
- Theme-baserad (t.ex. "Customer Experience", "Performance")

---

# Product Backlog

**Product Backlog** = prioriterad lista över allt arbete som kan göras

**Innehåll:**
- User stories
- Features
- Bug fixes
- Technical debt
- Research/spikes

**Egenskaper:**
- Levande dokument (ändras hela tiden)
- Prioriterat (viktigaste överst)
- Estimerat (minst för top items)
- Aldrig "färdig"

**Product Owner ansvarar för:**
- Prioritering
- Förtydligande
- Acceptanskriterier

---

# Backlog Structure

```
PRODUCT BACKLOG
┌───────────────────────────────────────┐
│ PRIORITY 1 - Must Have (Sprint Ready) │
├───────────────────────────────────────┤
│ [Story] User login with OAuth         │ 8 points
│ [Bug] Cart items disappear on refresh │ 3 points
│ [Story] Password reset flow           │ 5 points
├───────────────────────────────────────┤
│ PRIORITY 2 - Should Have              │
├───────────────────────────────────────┤
│ [Feature] Wishlist functionality      │ 13 points
│ [Story] Product recommendations       │ 8 points
│ [Tech Debt] Refactor payment service  │ 5 points
├───────────────────────────────────────┤
│ PRIORITY 3 - Could Have               │
├───────────────────────────────────────┤
│ [Feature] Gift wrapping option        │ Not estimated
│ [Story] Dark mode theme               │ Not estimated
├───────────────────────────────────────┤
│ PRIORITY 4 - Won't Have (This Release)│
├───────────────────────────────────────┤
│ [Feature] Cryptocurrency payment      │ Future
│ [Feature] VR showroom                 │ Future
└───────────────────────────────────────┘
```

---

# User Story - Mall och Format

**User Story** = beskrivning av funktionalitet från användarens perspektiv

**Standard-mall:**
```
As a [type of user]
I want [some goal]
So that [some reason/value]
```

**Exempel:**
```
Title: User Registration with Email

As a new customer
I want to register an account using my email
So that I can save my preferences and track my orders

Acceptance Criteria:
- User can enter email, password, and name
- Password must be at least 8 characters
- Confirmation email is sent
- User is redirected to profile page after registration
- Error messages shown for invalid input

Story Points: 5
Priority: High
Sprint: 15
```

---

# User Story - INVEST Criteria

**Bra user stories följer INVEST:**

**I - Independent**
- Kan utvecklas oberoende av andra stories
- Minimal koppling till andra stories

**N - Negotiable**
- Inte ett kontrakt, utan en diskussionsstart
- Detaljer kan förhandlas

**V - Valuable**
- Levererar värde till användaren
- Tydlig nytta

**E - Estimable**
- Teamet kan uppskatta storleken
- Tillräckligt tydlig

**S - Small**
- Kan färdigställas inom en sprint
- Inte för stor

**T - Testable**
- Tydliga acceptanskriterier
- Går att verifiera

---

# Task Types - User Story

**TYPE: User Story**

```markdown
## User Story: Add Product to Cart

**As a** customer
**I want** to add products to my shopping cart
**So that** I can purchase multiple items at once

### Acceptance Criteria
- [ ] User can click "Add to Cart" button on product page
- [ ] Cart icon shows number of items
- [ ] Product quantity can be adjusted
- [ ] Cart persists across sessions
- [ ] User sees confirmation message

### Technical Notes
- Store cart in Redis for logged-in users
- Use localStorage for guest users
- Emit event to analytics service

### Story Points: 8
### Priority: High
### Labels: feature, e-commerce, frontend
```

---

# Task Types - Bug

**TYPE: Bug**

```markdown
## Bug: Cart Items Disappear on Page Refresh

**Description**
When a user adds items to cart and refreshes the page,
all cart items are lost.

### Steps to Reproduce
1. Navigate to product page
2. Click "Add to Cart"
3. Refresh the page (F5)
4. Cart is now empty

### Expected Behavior
Cart items should persist after page refresh

### Actual Behavior
Cart is cleared and shows as empty

### Environment
- Browser: Chrome 120
- OS: Windows 11
- Version: 2.3.1

### Priority: Critical
### Severity: High
### Labels: bug, cart, p1
### Assigned to: @developer-name
```

---

# Task Types - Feature

**TYPE: Feature (Epic)**

```markdown
## Feature: Wishlist Functionality

**Description**
Allow users to save products to a wishlist for future purchase

### User Stories Included
- [ ] User can add product to wishlist
- [ ] User can view all wishlist items
- [ ] User can remove items from wishlist
- [ ] User can move wishlist item to cart
- [ ] User receives notification when wishlist item goes on sale

### Business Value
- Increase return visits (40% increase expected)
- Capture purchase intent
- Enable targeted marketing campaigns

### Effort Estimate: 34 points
### Priority: Medium
### Target Release: 2.5.0
### Labels: feature, enhancement, wishlist
```

---

# Task Types - Technical Debt

**TYPE: Technical Debt**

```markdown
## Tech Debt: Refactor Payment Service

**Problem**
Payment service has grown to 3000+ lines in single class.
Difficult to maintain and test. Violates SRP.

### Proposed Solution
- Split into separate services:
  - PaymentProcessor
  - PaymentValidator
  - PaymentLogger
  - RefundHandler
- Add unit tests (currently 30% coverage)
- Implement retry logic with exponential backoff

### Benefits
- Easier to maintain
- Better testability
- Reduced bug risk
- Improved performance

### Risk if Not Addressed
- Increasing bug rate
- Slow feature development
- Developer frustration

### Effort: 13 points
### Priority: Medium
### Labels: tech-debt, refactoring, payment
```

---

# Task Types - Spike

**TYPE: Spike (Research/Investigation)**

```markdown
## Spike: Evaluate Real-Time Notification Solutions

**Goal**
Determine best technology for real-time notifications
(order updates, stock alerts, price changes)

### Questions to Answer
- [ ] WebSockets vs Server-Sent Events vs Polling?
- [ ] Self-hosted vs managed service (Pusher, Ably)?
- [ ] Cost comparison at 100k users
- [ ] Integration complexity with existing stack
- [ ] Mobile app support

### Deliverables
- Technical comparison document
- Proof-of-concept implementation
- Cost analysis
- Recommendation with rationale

### Time-box: 2 days
### Priority: Medium
### Labels: spike, research, real-time
```

---

# Task Types - Chore

**TYPE: Chore**

```markdown
## Chore: Update Dependencies

**Description**
Update all npm packages to latest stable versions

### Tasks
- [ ] Update package.json
- [ ] Run npm audit fix
- [ ] Test all critical user flows
- [ ] Update CHANGELOG.md
- [ ] Deploy to staging for verification

### Security Updates Included
- axios: 0.21.1 → 1.6.2 (CVE-2021-3749)
- lodash: 4.17.20 → 4.17.21 (CVE-2021-23337)

### Effort: 3 points
### Priority: High
### Labels: chore, maintenance, security
```

---

# Task Types - Improvement

**TYPE: Improvement (Enhancement)**

```markdown
## Improvement: Optimize Product Image Loading

**Current State**
Product images load slowly on mobile (3-5 seconds)
Affecting user experience and conversion rate

### Proposed Changes
- Implement lazy loading
- Use WebP format with fallback
- Add responsive image sizes
- Implement CDN caching
- Compress images on upload

### Expected Impact
- 60% faster page load
- Improved mobile experience
- Better SEO ranking
- Reduced bandwidth costs

### Metrics to Track
- Page load time
- Bounce rate
- Conversion rate

### Effort: 5 points
### Priority: High
### Labels: improvement, performance, images
```

---

# Prioriteringstekniker

**1. MoSCoW Method**
- **Must Have** - Kritiskt för release
- **Should Have** - Viktigt men inte kritiskt
- **Could Have** - Önskvärt om tid finns
- **Won't Have** - Inte denna release

**2. Value vs Effort Matrix**
```
      High Value
           │
     Quick │ Strategic
     Wins  │ Projects
   ────────┼──────────
     Fill  │ Money
     Ins   │ Pit
           │
      Low Value

Quick Wins → Gör först
Strategic → Planera noggrant
Fill Ins → Gör om tid finns
Money Pit → Skippa
```

---

# Prioriteringstekniker (fortsättning)

**3. RICE Score**

```
RICE = (Reach × Impact × Confidence) / Effort

Reach: Hur många användare påverkas?
Impact: Hur stor påverkan? (3=massive, 2=high, 1=medium, 0.5=low)
Confidence: Hur säkra är vi? (100%=high, 80%=medium, 50%=low)
Effort: Person-månader
```

**Exempel:**
```
Feature: AI Product Recommendations
Reach: 10000 users/month
Impact: 2 (high)
Confidence: 80%
Effort: 2 person-months

RICE = (10000 × 2 × 0.8) / 2 = 8000
```

**Högre RICE = Högre prioritet**

---

# Backlog Refinement

**Backlog Refinement** (tidigare Grooming) = kontinuerlig process att förbättra backlog

**Aktiviteter:**
- Bryt ner stora stories
- Lägg till detaljer och acceptanskriterier
- Estimera stories
- Prioritera om baserat på ny info
- Ta bort obsoleta items

**När:**
- Löpande under sprinten
- Dedikerad refinement-session (1-2h/vecka)
- Före sprint planning

**Mål:**
- Top items i backlog är "sprint ready"
- Teamet förstår upcoming work
- Ingen tid slösas i sprint planning

---

# Definition of Ready (DoR)

**Definition of Ready** = kriterier för när en story är redo att tas in i sprint

**Exempel DoR-checklist:**
```
[ ] User story följer INVEST-kriterierna
[ ] Tydliga acceptanskriterier definierade
[ ] Story är estimerad av teamet
[ ] Inga blockerande dependencies
[ ] UI/UX-design finns om relevant
[ ] Teknisk approach diskuterad
[ ] Testbara kriterier definierade
[ ] Product Owner har godkänt
```

**Varför viktigt?**
- Undviker förvirring i sprint
- Minskar risk för blockers
- Team kan börja jobba direkt

---

# Estimation Techniques - Story Points

**Story Points** = relativ uppskattning av komplexitet

**Inte timmar!**
- Points mäter: komplexitet + osäkerhet + effort
- Fokus på relativa skillnader
- Blir mer konsekventa över tid

**Fibonacci-skala:** 1, 2, 3, 5, 8, 13, 21
- Större stories = mer osäkerhet
- Större gap tvingar diskussion

**Vad påverkar points?**
- Teknisk komplexitet
- Osäkerhet/risk
- Mängd arbete
- Dependencies

**Exempel:**
- 1 point: Ändra text på knapp
- 3 points: Lägg till validering i formulär
- 8 points: Implementera ny betalmetod
- 13 points: Bygga nytt dashboard

---

# Planning Poker

**Planning Poker** = estimeringsteknik där teamet röstar simultant

**Process:**
```
1. Product Owner beskriver story
   │
2. Team ställer frågor
   │
3. Alla väljer ett kort (1,2,3,5,8,13,21)
   │
4. Alla visar kort samtidigt
   │
5. Om överens → Klart!
   Om inte → Diskussion
   │
6. Högsta och lägsta förklarar sitt val
   │
7. Rösta igen
   │
8. Fortsätt tills konsensus
```

**Fördelar:**
- Alla kommer till tals
- Undviker anchor bias
- Snabbt och engagerande
- Hittar kunskapsgap

---

# T-Shirt Sizing

**T-shirt sizing** = grov uppskattning med storlekar

**Storlekar:**
- XS (Extra Small) - Trivialt
- S (Small) - Enkelt
- M (Medium) - Normalt
- L (Large) - Komplext
- XL (Extra Large) - Mycket komplext
- XXL - För stort, behöver brytas ner

**När används det?**
- Tidig roadmap-planering
- Många items att estimera snabbt
- Innan detaljerad refinement

**Konvertering till story points:**
```
XS = 1-2 points
S  = 3-5 points
M  = 8 points
L  = 13 points
XL = 21+ points (bryt ner!)
```

---

# Velocity och Burndown

**Velocity** = antal story points teamet färdigställer per sprint

```
Sprint 1: 18 points
Sprint 2: 22 points
Sprint 3: 20 points
Sprint 4: 24 points
Sprint 5: 21 points

Average Velocity: 21 points/sprint
```

**Användning:**
- Planera hur mycket som får plats i nästa sprint
- Förutse när features blir klara
- Inte för att jämföra team!

**Viktigt:**
- Velocity stabiliseras efter 3-5 sprints
- Bara för planering, inte performance metric
- Varje team har egen velocity

---

# Burndown Chart

**Burndown Chart** = visar återstående arbete över tid

```
Story Points
    │
 40 │●
    │ ●
 30 │  ●
    │   ●●
 20 │     ●
    │      ●●
 10 │        ●
    │         ●
  0 │__________●
    └────────────────
    Day 1  5  10  14
    
● = Återstående arbete
Ideal = Rak linje ner
```

**Insikter:**
- Ligger vi i fas?
- Behövs scope-justering?
- Blockers som saktar ner?

---

# Vad är en Sprint?

**Sprint** = tidslåst iteration där teamet levererar potentiellt releasebar increment

**Egenskaper:**
- Fast längd (1-4 veckor)
- Börjar med sprint planning
- Slutar med demo och retrospective
- Ingen ändring av scope under sprint

**Varför sprints?**
- Regelbunden leverans
- Förutsägbarhet
- Begränsad risk
- Snabb feedback

**Sprint Goal:**
Kort beskrivning av vad sprinten ska uppnå
Exempel: "Användare kan registrera konto och logga in"

---

# Sprint Lifecycle

```
┌─────────────────────────────────────────┐
│          SPRINT (2 veckor)              │
├─────────────────────────────────────────┤
│                                         │
│ DAG 1: Sprint Planning (4h)            │
│   ↓                                     │
│ DAG 2-9: Development                    │
│   - Daily Scrum varje dag (15min)      │
│   - Continuous work on sprint backlog   │
│   - Testing and integration             │
│   ↓                                     │
│ DAG 10: Sprint Review (2h)              │
│   - Demo to stakeholders                │
│   - Gather feedback                     │
│   ↓                                     │
│ DAG 10: Sprint Retrospective (1.5h)     │
│   - What went well?                     │
│   - What to improve?                    │
│   ↓                                     │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│        NÄSTA SPRINT BÖRJAR              │
└─────────────────────────────────────────┘
```

---

# Sprint Planning Meeting

**Sprint Planning** = möte där teamet planerar sprinten

**Deltagare:**
- Scrum Master (facilitator)
- Product Owner (prioritet och förtydliganden)
- Development Team (estimation och commitment)

**Längd:**
- 2 timmar per sprint-vecka
- Exempel: 4 timmar för 2-veckors sprint

**Output:**
- Sprint Goal
- Sprint Backlog
- Plan för leverans

---

# Sprint Planning - Del 1

**Del 1: Vad ska vi leverera? (2h av 4h)**

**Product Owner:**
- Presenterar topp-prioriterade backlog items
- Förklarar business value
- Svarar på frågor

**Team:**
- Diskuterar varje item
- Ställer förtydligande frågor
- Kollar Definition of Ready

**Output:**
- Lista med stories teamet committar till
- Baserat på velocity och capacity

**Exempel:**
```
Velocity: 21 points
Sprint Backlog:
- User login (8 points)
- Password reset (5 points)
- Profile page (5 points)
- Bug fixes (3 points)
Total: 21 points
```

---

# Sprint Planning - Del 2

**Del 2: Hur ska vi göra det? (2h av 4h)**

**Team:**
- Bryter ner stories till tasks
- Diskuterar teknisk approach
- Identifierar dependencies
- Assignar initial tasks (frivilligt)

**Task breakdown exempel:**

```
Story: User Login (8 points)
Tasks:
[ ] Design database schema for users (2h)
[ ] Create User entity and repository (1h)
[ ] Implement login endpoint (3h)
[ ] Add JWT token generation (2h)
[ ] Create login frontend form (4h)
[ ] Add validation and error handling (2h)
[ ] Write unit tests (3h)
[ ] Write integration tests (2h)
[ ] Update API documentation (1h)

Total: 20h estimated
```

---

# Sprint Goal

**Sprint Goal** = kort statement om sprintens syfte

**Exempel på bra sprint goals:**
- "Users can create and manage their account"
- "Checkout flow is complete and tested"
- "Performance issues in product search resolved"
- "Payment integration with Stripe completed"

**Exempel på dåliga sprint goals:**
- "Complete 21 story points" (för generellt)
- "Work on various bugs" (inget fokus)
- "Implement everything in the backlog" (orealistiskt)

**Varför viktigt?**
- Ger fokus och riktning
- Hjälper vid trade-offs
- Motiverar teamet
- Kommunicerar värde till stakeholders

---

# Sprint Backlog vs Product Backlog

```
PRODUCT BACKLOG              SPRINT BACKLOG
(Product Owner äger)         (Team äger)
┌──────────────────┐        ┌──────────────────┐
│ All future work  │        │ This sprint only │
│                  │        │                  │
│ User stories     │───────▶│ Selected stories │
│ Features         │        │ Broken into tasks│
│ Bugs             │        │                  │
│ Tech debt        │        │ Story: Login     │
│ ...hundreds...   │        │  - Task 1        │
│                  │        │  - Task 2        │
│ Prioritized      │        │  - Task 3        │
│ Estimated (top)  │        │                  │
│ Living document  │        │ Story: Password  │
│                  │        │  - Task 1        │
└──────────────────┘        │  - Task 2        │
                            └──────────────────┘
                            
Product Backlog = "What"    Sprint Backlog = "How"
```

---

# Definition of Done (DoD)

**Definition of Done** = checklist för när en story är färdig

**Exempel DoD:**
```
[ ] Code written and follows style guide
[ ] Code reviewed and approved
[ ] Unit tests written (min 80% coverage)
[ ] Integration tests pass
[ ] No critical bugs
[ ] Documentation updated
[ ] Acceptance criteria met
[ ] Deployed to staging
[ ] Product Owner has accepted
[ ] Merged to main branch
```

**Varför viktigt?**
- Gemensam förståelse av "färdig"
- Säkerställer kvalitet
- Undviker "technical debt"
- Ingen diskussion om story är klar

**Olika DoD för olika nivåer:**
- Story DoD
- Sprint DoD
- Release DoD

---

# Daily Scrum (Stand-up)

**Daily Scrum** = dagligt 15-minuters möte för synkronisering

**Inte:**
- Statusrapport till manager
- Problemlösnings-möte
- Planerings-möte

**Är:**
- Snabb synkronisering för teamet
- Identifiera blockers
- Justera dagens plan

**Format (traditionellt):**
Varje teammedlem svarar på:
1. Vad gjorde jag igår?
2. Vad ska jag göra idag?
3. Har jag några blockers?

**Alternativa format:**
- "Walk the board" (gå igenom varje task)
- Fokusera på sprint goal
- Bara diskutera blockers

---

# Daily Scrum - Best Practices

**Timing:**
- Samma tid varje dag
- Helst på morgonen
- Exakt 15 minuter (timeboxed)

**Plats:**
- Samma plats
- Stå upp (håller det kort)
- Framför kanban/scrum board

**Tips:**
- Prata till teamet, inte till Scrum Master
- Var konkret, inte vag
- Ta djupare diskussioner efter mötet
- Flagga blockers direkt

**Remote teams:**
- Video on
- Synkront om möjligt
- Asynkron update om stora tidsskillnader
- Verktyg: Slack, Discord, Teams

---

# Blockers och Impediments

**Blocker** = något som stoppar framsteg

**Exempel på blockers:**
- Väntar på annat team
- Saknar tillgång till system
- Tekniskt problem ingen kan lösa
- Krav är oklara
- Bug i third-party library

**Scrum Master's roll:**
- Hjälpa ta bort blockers
- Eskalera om nödvändigt
- Följa upp dagligen

**Team's roll:**
- Kommunicera blockers tidigt
- Hjälpa varandra
- Eskalera till Scrum Master om de inte kan lösa själva

---

# Verktyg för Planning och Tracking

**Populära verktyg:**

**Jira**
- Industry standard
- Kraftfullt men komplext
- Scrum och Kanban boards
- Burndown charts
- Velocity tracking

**Trello**
- Enkelt och visuellt
- Bra för små team
- Card-based system
- Power-ups för extra funktionalitet

**GitHub Projects**
- Integrerat med GitHub
- Bra för utvecklingsteam
- Issues som stories
- Automation möjlig

---

# Verktyg för Planning och Tracking (fortsättning)

**Azure DevOps**
- Microsoft-stack
- Komplett DevOps-platform
- Boards, Repos, Pipelines
- Bra för enterprise

**Asana**
- Användar-vänligt
- Bra visualiseringar
- Timeline och Calendar views
- Inte specifikt för Scrum

**Physical Board**
- Post-its på whiteboard
- Mycket visuellt
- Bra för co-located teams
- Ingen digital overhead

**Välj baserat på:**
- Team storlek
- Remote vs co-located
- Existing tools
- Budget

---

# Jira Board Exempel

```
SPRINT BOARD
┌─────────────┬─────────────┬─────────────┬─────────────┐
│   TO DO     │ IN PROGRESS │   REVIEW    │    DONE     │
├─────────────┼─────────────┼─────────────┼─────────────┤
│ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │
│ │ Login   │ │ │ Password│ │ │ Profile │ │ │ Bug#123 │ │
│ │ 8pts    │ │ │ Reset   │ │ │ Page    │ │ │ 2pts    │ │
│ │ @Alice  │ │ │ 5pts    │ │ │ 5pts    │ │ │ @Bob    │ │
│ └─────────┘ │ │ @Bob    │ │ │ @Carol  │ │ └─────────┘ │
│             │ └─────────┘ │ └─────────┘ │             │
│ ┌─────────┐ │             │             │ ┌─────────┐ │
│ │ OAuth   │ │             │             │ │ Navbar  │ │
│ │ 3pts    │ │             │             │ │ 3pts    │ │
│ └─────────┘ │             │             │ └─────────┘ │
└─────────────┴─────────────┴─────────────┴─────────────┘

Sprint Goal: Users can create and manage their account
Sprint 15 | Days remaining: 8 | Velocity: 21 pts | Committed: 21 pts
```

---

# Remote/Distributed Teams

**Utmaningar:**
- Tidszoner
- Kommunikation
- Team cohesion
- Spontan samverkan

**Lösningar för Sprint Planning:**
- Boka på tid som funkar för alla
- Använd video (inte bara röst)
- Dela skärm med backlog
- Digital voting för estimation (PlanningPoker.com)
- Dokumentera extra noggrant

**Lösningar för Daily Scrum:**
- Hitta överlapptid om möjligt
- Annars: asynkron update i Slack/Teams
- Video-on
- Rotera tid om stora tidsskillnader

---

# Remote Tools

**För Sprint Planning:**
- Jira/Trello för backlog
- Zoom/Teams för video
- Miro/Mural för whiteboarding
- Planning Poker Online
- Confluence för dokumentation

**För Daily Scrum:**
- Slack/Discord/Teams
- Zoom quick sync
- Loom för asynkrona updates

**För Collaboration:**
- VS Code Live Share
- GitHub Discussions
- Slack channels per feature
- Intellij Code With Me

---

# Common Pitfalls

**1. Overcommitting**
- Team tar in för mycket i sprinten
- Lösning: Använd historisk velocity, buffra 20%

**2. Ingen Sprint Goal**
- Sprint känns meningslös
- Lösning: Skapa konkreta, inspirerande mål

**3. Ändra Scope Mid-Sprint**
- Nya stories läggs till under sprint
- Lösning: Protect the sprint, nya items → next sprint

**4. Skippa Daily Scrum**
- Team tappar synk
- Lösning: Respektera ceremonierna, hitta rätt format

**5. Stories Inte "Ready"**
- Mycket tid går åt till förtydliganden
- Lösning: Backlog refinement, DoR-checklist

---

# Common Pitfalls (fortsättning)

**6. Micro-management i Daily**
- Manager frågar "varför inte klar än?"
- Lösning: Daily är för teamet, inte statusrapport

**7. Ingen Definition of Done**
- Oklart när stories är färdiga
- Lösning: Skapa och följ DoD

**8. Neglecting Technical Debt**
- Bara nya features, ingen refactoring
- Lösning: Budget för tech debt varje sprint

**9. Poor Estimation**
- Stories över/underskattas ofta
- Lösning: Retrospective on estimation, learning

**10. No Team Collaboration**
- Alla jobbar isolerat
- Lösning: Pair programming, code reviews, knowledge sharing

---

# Best Practices

**Planning:**
- Gör backlog refinement kontinuerligt
- Ha tydlig Definition of Ready
- Använd sprint goal för fokus
- Estimera relativt, inte absolut
- Respektera team capacity (vacation, etc)

**Execution:**
- Daily scrum är heligt
- Visualisera arbetet (board)
- Begränsa Work In Progress
- Testa tidigt och ofta

**Communication:**
- Transparent om blockers
- Justera tasks dagligen
- Code reviews snabbt
- Over-communicate i remote teams

---

# Best Practices (fortsättning)

**Quality:**
- Definition of Done för varje story
- Automated testing
- Continuous Integration
- Refactor continuously
- Technical debt budgeteras

**Improvement:**
- Experiment med process
- Mät vad som spelar roll
- Lär av misslyckanden
- Fira framgångar

---

# Sammanfattning: Project Planning

**Product Vision** → **Roadmap** → **Release Plan** → **Sprint**

**Product Backlog:**
- Prioriterad lista över allt arbete
- User stories, bugs, features, tech debt
- Product Owner ansvarar

**Estimation:**
- Story points (relativt)
- Planning Poker
- T-shirt sizing
- Velocity för planering

**Prioritering:**
- MoSCoW, Value vs Effort
- RICE score
- Continuous refinement

---

# Sammanfattning: Sprint Planning

**Sprint:**
- Tidslåst iteration (1-4 veckor)
- Fast scope under sprint
- Levererar potentiellt releasebar increment

**Sprint Planning:**
- Vad ska vi leverera? (Del 1)
- Hur ska vi göra det? (Del 2)
- Output: Sprint Goal + Sprint Backlog

**Daily Scrum:**
- 15 minuter synkronisering
- Identifiera blockers
- Anpassa dagens plan

**Verktyg:**
- Jira, Trello, GitHub Projects
- Fysiska eller digitala boards
- Remote-friendly tools
