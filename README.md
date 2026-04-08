# Cocoa Beach Health & Fitness — Website Redesign Pipeline

## Quick Reference
- **Owner:** Jim McCormick
- **Contact:** cocoabeachhealthfitness@gmail.com / 321-613-2969
- **Current Site:** https://cocoabeachhealthandfitness.com
- **Recommended Price:** $1,250
- **Site Score:** 2/10
- **Tier:** HIGH

---

## Implementation Plan

### Design Direction

**Color Palette:**
- Primary: Deep Ocean `#0A2540` (replaces the chaotic bamboo-texture green — sophisticated, Cocoa Beach coastal without being kitschy)
- Accent: Surf Blue `#0EA5E9` (bright, energetic — coastal sky/water; replaces the clashing wave backgrounds)
- Energy Orange `#F97316` (motivation, action, fitness energy — replaces yellow; used for key CTAs and section accents)
- Surface: Near-White `#F8FAFC`
- Card: White `#FFFFFF`
- Text: `#0A2540`; Muted: `#64748B`
- Light text on dark: `#E2E8F0`
- Dividers: `#CBD5E1`

**Typography:**
- Display/Headings: **Bebas Neue** (bold, athletic, commanding — instantly reads "gym"; Google Fonts)
- Body: **Inter** (clean, modern, readable — Google Fonts)
- Label/Callout: **Inter 600** or **Bebas Neue** for category tags, class names

**Mood/Vibe:** Energetic, clean, coastal. This is a gym on A1A in Cocoa Beach — it should feel like the best version of its location: active, sun-drenched, community-driven, with enough sophistication to attract serious fitness people AND the spa/BodyWorks clientele. Deep navy + surf blue + orange creates a palette that's simultaneously Florida-coastal and high-energy fitness. No bamboo textures. No wave clipart. Real photography of the equipment, the classes, the team. The "World Famous" tagline is bold and fun — lean into it as personality, not as a grandiose claim.

---

### Sitemap

1. **Home** — Hero with community vibe, class schedule CTA (fixed!), membership CTA, reviews, staff highlights
2. **Classes & Schedule** — Full class schedule with embedded/downloadable schedule, class descriptions
3. **Personal Training** — Trainers, packages, what to expect, booking
4. **Membership** — Membership tiers, current pricing (updated), sign-up form or link
5. **BodyWorks & Spa** — Massage, dermatology, skincare, Massagebook booking link
6. **About & Team** — Jim's story, 18 years, team bios, philosophy
7. **Contact & Hours** — Map, hours, parking, contact form

*Total: 7 pages — Standard tier; complexity factors for class schedule, membership sign-up, spa booking integration, and broken-link remediation*

---

### Page-by-Page Breakdown

#### Page 1: Home

**Section 1 — Navigation Bar**
- Sticky; Deep Ocean `#0A2540`; left: SVG logo (athletic silhouette + "COCOA BEACH" in Bebas Neue + "Health & Fitness"); right: nav links + **"View Class Schedule"** Surf Blue button + "Join Now" Orange CTA
- Links: Classes | Training | Membership | Spa | About | Contact
- Mobile: hamburger; "Join Now" orange button always in header

**Section 2 — Hero**
- Full-width, 90vh; high-quality photo of gym floor — equipment in use, energetic class, or beach-adjacent exterior
- Headline (Bebas Neue, 72px, White): *"WORLD FAMOUS COCOA BEACH FITNESS."*
- Subheadline (Inter, 20px, White/85%): *"Cardio. Strength. Classes. Spa. Community. All on A1A — and all worth it."*
- CTAs: Primary Orange "Join Today" | Secondary Surf Blue outlined "See Class Schedule"
- Trust strip: ⭐ 4.7 Stars / 303 Google Reviews | 18 Years in Cocoa Beach | 6am–9pm Mon–Thu | Spa on-site
- Mobile: 70vh; stack CTAs; trust strip wraps to 2 rows

**Section 3 — ALERT: Class Schedule Fixed**
- This section ONLY exists if the 404 was unresolved at launch — in the new site, there is a real, working class schedule page. Do not put a placeholder here.
- The entire site architecture solves the 404 problem. Page 2 (Classes & Schedule) is the fix.

**Section 4 — Classes Overview**
- Headline: "Find Your Workout"
- 6-card grid: Spin | Yoga | Iron Barre | Drums Alive! | Silver Sneakers | Walk This Way
- Each card: class name, 1-line descriptor, instructor name if known, "See Schedule →" link
- Background: Off-White; cards: White; hover: Orange top-border
- Mobile: 2-column grid; "See Full Schedule →" below

**Section 5 — Gym Features / What's Inside**
- 4-column icons grid: Cardio & Strength Equipment | Personal Training | Group Fitness Classes | Dry Sauna
- Then: BodyWorks & Spa (linked to spa page) featured as a fifth highlight — this is a rare gym feature that should be emphasized
- Background: Deep Ocean; White icons and text; Orange highlights

**Section 6 — Community / Reviews**
- Headline: "The Best Place to Get the Fitness Job Done"
- 3 review cards: "What a GREAT gym — Equipment, staff, cleanliness all tops!" | "Super kind staff, immaculately clean, tons of equipment." | "Best place to get the fitness job done! The entire team is amazing."
- Attribution: Google Reviews; "4.7 Stars / 303 Reviews" with link
- Background: Off-White; cards: White

**Section 7 — Staff Spotlight Row**
- Horizontal scroll on mobile, 3-up on desktop: Jim McCormick (Owner), Crystal (Instructor), Debbie Barnes (Trainer)
- Name, role, 1-sentence personal bio
- "Meet the whole team →" link

**Section 8 — BodyWorks & Spa Feature**
- 2-column: photo of spa space (left) + description (right)
- Headline: "More Than a Gym — Book the Spa Upstairs"
- Subtext: "The 2nd floor is home to Cocoa Beach BodyWorks & Spa — neuromuscular therapy, massage, and Glow Beachside Cosmetic Dermatology. Book on Massagebook.com or call 321-785-3311."
- CTA: "Book a Massage" → Massagebook link

**Section 9 — Membership CTA Block**
- Full-width; Orange background; Bebas Neue headline: "READY TO JOIN COCOA BEACH'S BEST GYM?"
- "Start your membership today. No-pressure, no long-term contracts."
- CTA: "See Membership Options" (White outlined button) | "Contact Us" (Deep Ocean filled button)
- Mobile: stack buttons

**Section 10 — Footer**
- 3-column: Logo + "World Famous Cocoa Beach Health and Fitness" + tagline | Quick links | Hours + address + phone
- Social icons: Facebook, Instagram, YouTube (active ones only; remove empty Twitter widget)
- © 2025; no broken links

---

#### Page 2: Classes & Schedule

**Section 2 — Hero:** "Find Your Class. Own Your Day."

**Section 3 — Class Schedule**
- This is the page that REPLACES the 404 error. Must be working, live, and easily findable.
- Option A: Embedded Google Calendar (free) with class schedule
- Option B: Static HTML schedule table (Mon–Sun × time slots × class names)
- Option C: Link to a scheduling service (MindBody, Pike13) if Jim uses one
- Recommendation: Static HTML/CSS schedule table as the base — always visible, no third-party dependency causing 404s. If Jim uses scheduling software, embed that too as a second resource.
- Design: Clean weekly grid; color-coded by class type; instructor name in each cell

**Section 4 — Class Cards (full descriptions)**
- Individual description section for each class: Spin, Yoga, Iron Barre, Drums Alive!, Silver Sneakers, Walk This Way, Zumba, Cardio Sculpt, Gotta Dance
- Each: name, instructor, difficulty level, duration, what to bring, what to expect

**Section 5 — "Join a Class" CTA**
- "New to Cocoa Beach Health & Fitness? Your first class is free — call 321-613-2969 or stop by."

---

#### Page 3: Personal Training

**Section 2 — Hero:** "Training Built Around You"

**Section 3 — Why Personal Training?**
- Brief benefit copy: consistency, form, accountability, faster results

**Section 4 — Trainer Cards**
- Debbie Barnes, Jim McCormick, Doug, and other listed trainers; each with photo, name, specialties, brief bio

**Section 5 — Training Packages**
- 3-tier cards: Single Session | 10-Session Package | Monthly Ongoing
- Pricing (updated from Jim) or "Contact for Current Pricing" if Jim prefers not to publish rates

**Section 6 — CTA:** "Ready to Start? Contact Us for a Free Consultation"

---

#### Page 4: Membership

**Section 2 — Hero:** "Start Your Membership Today"

**Section 3 — Membership Tiers**
- This page MUST have updated 2025 pricing — the 2013 prices currently visible are a serious conversion problem
- 2–3 tier cards: Monthly | Annual | Couple/Family (Jim provides actual current prices)
- What's included: full gym access, classes, sauna, locker rooms

**Section 4 — Guest & Day Pass Info**
- For snowbirds and vacationers (explicitly mentioned in their philosophy) — this is a revenue opportunity; Cocoa Beach tourists are a real audience

**Section 5 — Registration**
- Option A: Contact form with "I want to join" inquiry
- Option B: Link to any existing digital registration system
- Note: No online registration currently exists — adding a simple inquiry form is the minimum viable fix

**Section 6 — FAQ:** "Are contracts required?" "Can I freeze my membership?" "Do I get guest passes?" etc.

---

#### Page 5: BodyWorks & Spa

**Section 2 — Hero:** "Wellness Beyond the Workout" — spa-appropriate, calm, soft lighting photo

**Section 3 — Services List**
- Neuromuscular Therapy, Swedish & Deep Tissue Massage, Glow Beachside Cosmetic Dermatology, Professional Skincare — each with description

**Section 4 — Booking CTA**
- Prominent: "Book on Massagebook.com" button + phone 321-785-3311
- "Located on the 2nd Floor — same building as the gym"

**Section 5 — Why Spa + Gym Together?**
- Brief copy: "Train hard, recover right. The BodyWorks spa is steps from the gym floor — no separate membership, no separate trip across town."

---

#### Page 6: About & Team

**Section 2 — Hero:** "18 Years of Building a Fitness Community"

**Section 3 — Jim's Story**
- Founding in 2008, philosophy, what "world famous" really means (community reputation, regulars from around the state, snowbirds who come back every year), why Cocoa Beach

**Section 4 — Team Grid**
- Jim, Crystal, Doug, Amy, Jade, Vickie (instructors), Debbie Barnes (trainer) — cards with name, role, brief bio

**Section 5 — Philosophy Statement**
- "An atmosphere that can be enjoyed by all!" — expand this with what it means in practice: welcoming beginners, serious about advanced, the snowbird/vacationer culture

---

#### Page 7: Contact & Hours

**Section 2 — Split layout:** Contact form (left) + info (right)
- Form: Name, Phone, Email, Interest (Membership / Personal Training / Classes / Spa / General), Message, Submit
- Info: Address, phone, email, parking note ("on A1A next to La Quinta"), map embed
**Section 3 — Hours:**
- Visual week grid: Mon–Thu 6am–9pm | Fri 6am–8pm | Sat–Sun 8am–5pm
- "Holiday hours vary — call 321-613-2969 or check our Facebook page"
**Section 4 — Social Links:** Facebook, Instagram, YouTube (active; no Twitter widget)

---

### Component Specifications

**Navigation Bar**
- 68px desktop, 60px mobile; Deep Ocean background; Bebas Neue logo; Inter links; White
- "View Schedule" Surf Blue button (key — the 404 fix is visible in nav)
- "Join Now" Orange CTA button — primary action always accessible
- Mobile: hamburger; Orange "Join Now" always visible

**Footer**
- Background: `#06172A`; light text; Surf Blue accent links
- Facebook, Instagram, YouTube icons; NO Twitter widget (broken/empty)
- "World Famous Cocoa Beach Health & Fitness" tagline
- Hours summary in footer

**Contact Form**
- White card; clean; interest dropdown includes all 5 categories
- "Send Message" orange submit button
- Confirmation: "Thanks! Jim or a team member will respond within 1 business day."

**CTA Buttons**
- Primary (Join/Action): Orange `#F97316`, White text, Bebas Neue, 44px height
- Secondary (Schedule/Info): Surf Blue `#0EA5E9`, White text
- Tertiary: White border/text on dark backgrounds
- Hover: Orange darkens to `#EA6C0A`; Blue darkens to `#0891D4`

**Class Schedule Cards**
- Color-coded: Spin = Orange; Yoga = Teal; Iron Barre = Purple; Silver Sneakers = Green; Drums Alive = Deep Blue; Walk This Way = Gray
- On weekly grid: class name, instructor, duration
- Mobile: stackable; filterable by day

**Review Cards**
- White; Orange star row; Inter Italic quote; reviewer name Inter 600; "via Google" badge

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS v3 + vanilla JS. Class schedule as static HTML table (eliminates the 404 dependency). Hosted on Netlify or SiteGround; auto-HTTPS.

**Critical Fixes (non-negotiable at launch):**
1. **404 class schedule link** → replaced by dedicated, working /classes page
2. **Empty Twitter widget** → removed entirely
3. **Outdated membership pricing (2013)** → Jim provides current prices; placeholder until confirmed
4. **Broken footer links** → all links audited and corrected or removed
5. **Bamboo/skeuomorphic textures** → clean modern design

**Responsive Breakpoints:** 375px / 768px / 1280px mobile-first

**SEO:**
- Title: `Gym Cocoa Beach FL | Cocoa Beach Health & Fitness | Classes, Training & Spa`
- Highly competitive geo: target "gym Cocoa Beach FL", "personal trainer Cocoa Beach", "yoga classes Cocoa Beach"
- LocalBusiness + SportsActivityLocation schema
- Class descriptions on /classes page create natural keyword landing pages
- BodyWorks spa should be indexed separately (separate keywords: "massage Cocoa Beach", "skincare Cocoa Beach")
- Google Business Profile: update URL; add class schedule photos; update hours

**Performance:** 90+ Lighthouse; WebP images; class schedule table is lightweight HTML (no iframe); Massagebook booking is external link (not embedded, avoiding iframe load dependency)

---

## Pricing Analysis

### Recommended Price: $1,250

**Scope Breakdown:**
- 7 pages (Standard tier: $900–$1,200, nudging into Complex given multi-function site)
- Complexity factors justifying upper-Standard price:
  - Class schedule system (must be working, styled, mobile-friendly, maintainable)
  - Membership page with tier pricing and registration form
  - Two distinct audiences: gym members + spa/BodyWorks clients
  - Staff grid across multiple departments (instructors, trainers, spa staff)
  - Broken link remediation (404 audit, dead social widget removal)
  - Massagebook integration link + spa booking flow
  - FAQ sections on both membership and class pages
  - YouTube channel integration (active — embed recent videos)
  - 303-review social proof integration from Google

**Justification:**
This site has one critical failure (broken class schedule 404) that is likely costing Cocoa Beach Health & Fitness real memberships every week. Tourists and new residents click the class schedule, hit a 404, and never come back. At $1,250, David solves that immediately and gives a 4.7-star / 18-year gym a site that matches its reputation — plus unlocks new membership and spa revenue streams.

**Payment Structure:**
- 50% upfront: **$625**
- 50% on delivery: **$625**

**Optional Upsells:**
| Service | Price | Pitch |
|---|---|---|
| Monthly Maintenance | $75/mo | "Class schedules change, trainers change, prices change. I'll keep everything current — including seasonal holiday hours." |
| Google Business Profile Optimization | $150 one-time | "4.7 stars / 303 reviews is great, but your GBP photos, categories, and class schedule attributes can be dramatically improved to drive more foot traffic." |
| Domain + Hosting Setup | $100 one-time | "If the current host is what's causing broken pages, let's fix it from the root." |

---

## Pitch — Email Version

**Subject:** Your class schedule link is sending new members to a 404 error

Hi Jim,

I was researching Cocoa Beach gyms this week and came across Cocoa Beach Health & Fitness. The Google reviews are fantastic — 4.7 stars from 303 people, and several of them specifically mention how clean and welcoming the staff are. It's clear you've built something real over the past 18 years.

But I need to share something you may not know: the class schedule link on your website returns a 404 error. Meaning anyone who clicks on it to find out about your classes — which is one of the first things a prospective member does — gets a broken page instead. On a regular basis, potential new members are hitting that error and leaving without ever calling.

For a gym that offers Spin, Yoga, Iron Barre, Drums Alive, and Silver Sneakers, the class schedule is basically your menu. And right now, the menu is broken.

My name is David Gibson and I'm a web designer based in Brevard County. I'd love to rebuild your site — fix the class schedule page properly, update the membership pricing (the current page still shows 2013 rates), clean up the broken footer links, and build something that reflects the quality of what you've been running since 2008. Seven pages, fully mobile-friendly, for $1,250.

Half upfront, half when you approve the finished product. I can show you a mockup before you commit to anything.

David Gibson
dgib.me | Brevard County, FL

---

## Pitch — In-Person Script

**Opening:**
"Hi — is Jim available? I'm David Gibson, I'm a web designer local to Brevard. I stopped by because I was looking at your website this morning and I found something I wanted to show him in person if he has two minutes."

**Bridge to Problem (show on phone):**
"So someone new to Cocoa Beach hears about your gym and they want to see what classes you offer. They go to your website, they click on 'Class Schedule' — [demonstrate on phone] — and they get this. [Show the 404 error page.] Not the schedule. Just an error.

That happens to everyone who clicks that link. Every tourist on A1A, every new resident, every person who saw you on Instagram — if they click the class schedule, they get a broken page. And most of them don't call. They just leave.

On top of that — [show membership page] — this page still has membership prices from 2013. If someone sees a price that's over a decade old, they assume it's wrong, and they don't trust the rest of the site."

**Mockup Teaser:**
"I put together a rough concept — [show mockup or sketch]. Deep navy and surf blue, feels coastal and athletic. Big 'View Class Schedule' button right in the navigation that actually works. Membership page with your real current prices. All your classes described, the BodyWorks spa featured, your team introduced. Reviews from your 303 Google customers front and center."

**Price:**
"Twelve fifty for the full site — seven pages, fully mobile-friendly, no more broken links. Six twenty-five upfront, six twenty-five when you sign off on the finished product."

**Close:**
"I can have a full proposal and a mockup to you by end of week. What's the best email for you, Jim?"

---

### Objection Handlers

**"We're not sure we have time to deal with a website right now."**
"I totally understand — you're running a gym. Here's the thing: I handle everything. I write the copy, I organize the content, I build the pages. I just need an hour of your time total: one call to go over the direction, and one review when it's done. You don't have to do anything except approve it."

**"We've had the site for years and the gym is busy."**
"Absolutely, and that's a testament to the community you've built. But think about what you're missing: every person who clicks the class schedule link and gets a 404 just leaves. With 303 Google reviews and 4.7 stars, you could be getting significantly more from people finding you online. The broken page is the only thing stopping them."

**"Can't we just fix the class schedule link ourselves?"**
"Possibly — though the fact that it's been broken suggests it's not a simple fix. But even if you fixed just the 404, you'd still have a non-mobile-friendly site, 2013 membership pricing, and a design from around 2010 that doesn't match the quality of what you've built inside. Fixing one link keeps an outdated site. A full rebuild makes the whole thing work for you."

---

## Strategic Notes

**Best Time to Visit:**
Mid-morning on a weekday (9–11am) — after the early-morning rush, before the lunchtime crowd. The gym is open from 6am; early morning will be too busy for a conversation. Ask for Jim by name; if he's unavailable, Crystal or a front-desk staff member can relay the message.

**Rapport Tips:**
- Compliment the 4.7 Google reviews and the diversity of classes — it's a genuinely impressive community gym
- The "World Famous" tagline is a personality statement — engage with it: "I love the 'world famous' tagline, it has real energy — the new site should feel exactly that confident."
- BodyWorks & Spa is an unusual differentiator for a gym — acknowledge it as something that makes this place different from every Anytime Fitness in a strip mall
- Mention the snowbird/vacationer community — Jim clearly cares about serving them, and the new site should speak to them (day passes, vacation packages, Massagebook access)

**Urgency Framing:**
"The class schedule 404 is losing you real new members right now, today. Summer is coming — that's when Cocoa Beach sees the most traffic from tourists and seasonal residents. If the class schedule is still broken when that surge hits, you'll lose a significant number of potential members to gyms that have a working website. This is genuinely time-sensitive."
