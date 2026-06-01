# 🖥️ LED Display Company — Full Website Design Plan
### Senior UI/UX Design Blueprint | HTML · CSS · JS

---

## 🎯 BRAND DIRECTION & DESIGN SYSTEM

### Color Palette (Premium Blue Identity)
```
Primary Blue:      #0A1628  → Deep navy (dark background base)
Accent Blue:       #0057FF  → Electric cobalt (CTAs, highlights)
Glow Blue:         #00A3FF  → Neon sky (hover effects, glow)
Ice Blue:          #C8E6FF  → Soft frost (text on dark)
Pure White:        #FFFFFF  → Headlines, contrast text
Surface Dark:      #0D1F3C  → Card backgrounds
Border Subtle:     rgba(0,87,255,0.2) → Subtle dividers
Gold Accent:       #FFD700  → Premium badge/tag only (sparingly)
```

### Typography System
```
Display Font:   'Bebas Neue' or 'Barlow Condensed' — Bold, industrial, large headlines
Body Font:      'DM Sans' or 'Outfit' — Clean, modern, readable
Mono Accent:    'JetBrains Mono' — Spec/technical details
```

### Design Personality
- **Dark-dominant** with electric blue lighting effects
- **Cinematic** — feels like entering a control room or stadium
- **Premium Industrial** — precision meets spectacle
- **Motion-forward** — elements breathe, glow, reveal on scroll

---

## 📁 PROJECT STRUCTURE

```
/index.html          → Home
/about.html          → About Us
/products.html       → Products
/solutions.html      → Solutions
/projects.html       → Projects
/news.html           → News
/contact.html        → Contact Us
/css/style.css       → Global styles + variables
/css/animations.css  → Scroll reveals, glows, transitions
/js/main.js          → Nav, scroll, counters, mobile menu
/js/animations.js    → GSAP or vanilla scroll animations
/assets/             → Images, videos, icons, SVGs
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 1 — HOME (index.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the Home page for a premium LED display company targeting the UAE/GCC market. The page must feel cinematic, powerful, and ultra-premium — like INFiLED.com meets Daktronics with a deep navy-blue identity.
>
> **NAVIGATION:**
> Fixed transparent navbar that turns solid dark navy `#0A1628` on scroll with a 1px electric blue bottom border. Left: company logo (white SVG wordmark). Center: nav links — Home, About Us, Products, Solutions, Projects, News, Contact Us — in uppercase tracking-widest 13px. Right: a glowing "Get a Quote" CTA button with electric blue `#0057FF` border, white text, and a blue glow pulse on hover. Include a hamburger menu icon for mobile. Add a thin blue progress bar at the very top of the page that fills as the user scrolls.
>
> **HERO SECTION (Full screen, 100vh):**
> Full-screen background video (autoplay, muted, loop) showing an LED wall in action — a stadium, concert, or retail display. Dark overlay: `linear-gradient(135deg, rgba(10,22,40,0.85) 0%, rgba(0,87,255,0.15) 100%)`. Centered content layout:
> - Small uppercase label above headline: `◆ LED DISPLAY SOLUTIONS` in electric blue with letter-spacing
> - Main headline (2 lines, massive): `"ILLUMINATE EVERY VISION"` in Bebas Neue 96px white, with the word "VISION" filled with an animated blue gradient shimmer
> - Subtext: `"Premium LED display solutions for retail, events, stadiums, and architecture — engineered for the Middle East."` — 20px, light slate, max-width 600px center
> - Two CTA buttons side by side: primary `[Explore Products]` solid blue, secondary `[View Projects]` ghost white border with hover glow
> - Animated scroll indicator: a thin white vertical line bouncing downward with "SCROLL" text rotated 90°
> - Bottom left corner: floating live specs bar showing `"P1.25 — P10 | Indoor & Outdoor | Custom Builds"` in small mono font
> - Bottom right: a looping blue neon counter: `2000+ Screens Installed`

>
> **ABOUT STRIP (100px height):**
> A dark section `#0D1F3C` with 4 animated stat counters separated by vertical blue lines:
> `12+ Years Experience | 2,000+ Projects | 40+ Countries | 24/7 Support`
> Numbers count up from 0 when scrolled into view. Each stat has a small glowing blue icon above it.
>
> **PRODUCTS PREVIEW SECTION:**
> Dark background `#0A1628`. Section title: `"OUR PRODUCT RANGE"` with a short electric blue underline bar. A horizontal scroll card row (or 3-column grid) showing product categories: Indoor LED, Outdoor LED, Transparent LED, Flexible LED, Sports LED, Creative LED. Each card: dark glass-morphism card `rgba(0,87,255,0.08)` with a 1px blue border, product category image, category name in bold, short tagline, and a `→ View Products` link in blue. Hover: card lifts with a blue glow shadow.
>
> **SOLUTIONS SECTION:**
> Full-width section with a large faint grid background (CSS only). Two-column layout: Left side shows a tall stacked list of solution industries — Retail, Corporate, Stadiums, Events & Rental, DOOH, Broadcasting — each as a clickable row that highlights in blue with an animated right-arrow and changes the right column image. Right side: a large display window showing the corresponding industry image with a blue frame glow.
>
> **FEATURED PROJECTS SECTION:**
> Title: `"PROJECTS THAT DEFINE EXCELLENCE"`. Horizontal scrolling project cards (or a 3-column masonry-style grid). Each project card is a full image with a gradient overlay. On hover: a smooth reveal of project name, location, and product used, sliding up from the bottom. Bottom right: `[View All Projects →]` button.
>
> **WHY CHOOSE US SECTION:**
> Dark section with 6 icon cards in a 3×2 grid. Each card shows: a blue glowing icon, bold title, and 2-line description. Topics: Premium Quality, Certified Technicians, Custom Engineering, Fast Delivery, After-Sales Support, UAE Expertise. Cards have a subtle blue border with a hover glow.
>
> **CLIENTS / PARTNERS LOGO BAR:**
> Auto-scrolling logo marquee (infinite loop left scroll) on a slightly lighter dark surface. Title: `"TRUSTED BY INDUSTRY LEADERS"`. Client logos shown in white/grayscale, turning full-color blue-tint on hover.
>
> **CTA BANNER:**
> Full-width section with a faint background video or animated dot-grid. Large headline: `"Ready to Transform Your Space?"` centered. Subtext. Two buttons. Background has a soft animated blue radial glow pulse in the center.
>
> **FOOTER:**
> Dark `#060E1C`. Four columns: Logo + tagline + social icons | Quick Links | Products | Contact Info. Bottom bar: copyright + `Built in UAE`. Thin blue top border on footer. All footer links hover to electric blue.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 2 — ABOUT US (about.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the About Us page for the same premium LED display company. The page should feel like a corporate documentary — confident, credible, and visually impressive. Tone: authoritative and human at the same time.
>
> **HERO SECTION (60vh):**
> Not a video here — use a dramatic full-width image of an LED screen installation (stadium or corporate). Dark overlay `rgba(10,22,40,0.75)`. Left-aligned content: breadcrumb `Home > About Us`, large headline `"WHO WE ARE"` in Bebas Neue 80px, subtext in 20px. A thin animated blue horizontal line draws in left to right under the headline on page load.
>
> **COMPANY STORY SECTION:**
> Two-column layout. Left: large section number `"01"` in 120px semi-transparent blue, below it `"OUR STORY"` label and a 3-paragraph story block. Right: a tall image of the office/warehouse or team. An angled `clip-path` separator between sections for visual depth.
>
> **MISSION & VISION CARDS:**
> Two large side-by-side cards. Mission card: solid electric blue `#0057FF` background, white text, icon. Vision card: dark navy background with blue border, white text, icon. Both have a glass-morphism inner glow effect.
>
> **STATS ROW:**
> Same animated counter style as homepage strip. 5 stats: `Founded Year | Projects Completed | Countries Served | Team Members | Support Hours/Year`. Horizontal dividers are thin animated lines that draw in on scroll.
>
> **CORE VALUES SECTION:**
> Title: `"WHAT DRIVES US"`. 6 value tiles in a 3×2 grid, each with: a large blue outlined number (01–06), value name in bold, one-line description. On hover, the tile's background fills softly from bottom to top with a dark blue shade.
>
> **TEAM SECTION:**
> Title: `"THE MINDS BEHIND THE SCREENS"`. 4-column grid of team member cards. Each card: circular or square photo with blue frame, name bold, title in blue, LinkedIn icon. Hover: slight scale-up, blue glow on frame.
>
> **CERTIFICATIONS & PARTNERSHIPS:**
> A grid of certification badge logos (ISO, CE, etc.) on a slightly lighter card surface. Each badge has a tooltip on hover.
>
> **CTA STRIP:**
> `"Let's Build Something Extraordinary Together"` with a `[Contact Us]` button.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 3 — PRODUCTS (products.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the Products page for a premium LED display company. Feel: a high-end product catalog — clean, technical, and impressive. Reference INFiLED.com and Absen.com for structure and Daktronics for the depth of product info.
>
> **HERO (40vh):**
> Dark blue gradient background with very subtle animated LED pixel pattern (CSS keyframe dots blinking softly). Center: `"OUR PRODUCTS"` headline, subline: `"Built for performance. Designed for impact."` A blue animated underline sweeps in on load.
>
> **FILTER BAR:**
> Sticky below the hero. Pill-style filter buttons: `All | Indoor | Outdoor | Transparent | Flexible | Creative | Sports`. Active state: solid blue with white text. Others: dark border, white text, blue hover. Smooth filter/fade animation when switching categories.
>
> **PRODUCT GRID:**
> 3-column responsive grid (2 tablet, 1 mobile). Each product card:
> - Top: Product image with dark overlay showing pixel pitch specs on hover
> - Card body `#0D1F3C`: Product series name bold white, category tag in blue pill, 2-line description
> - Spec pills row: Pixel Pitch, Brightness, Refresh Rate — shown as small blue-outlined tags
> - Footer: `[View Details]` button left, `[Get Quote]` text-link right
> - Hover: card lifts 6px, blue glow shadow, image slightly zooms
>
> **PRODUCT DETAIL EXPANDABLE (optional inline):**
> Clicking a card opens a smooth slide-down panel below it with full specs table, application icons, and a download datasheet button.
>
> **COMPARISON CTA:**
> A blue banner between the grid sections: `"Compare Products Side by Side →"` with an interactive comparison tool teaser.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 4 — SOLUTIONS (solutions.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the Solutions page. This page targets decision-makers (B2B) — it should feel consultative, authoritative, and visually aspirational. Reference Unilumin.com and Bebright.global for the industry-segmented approach.
>
> **HERO (50vh):**
> Fullscreen background of a massive LED installation (airport, mall, or stadium). Dark overlay. Center-left text: `"LED SOLUTIONS FOR EVERY INDUSTRY"`, subtext: `"From retail corridors to stadium perimeters — we engineer the display around your vision."` Blue animated line below headline.
>
> **INDUSTRY SOLUTIONS GRID:**
> Large tiles in a 3×2 grid (or 2×3). Each industry tile is a full-image card with:
> - Category icon top-left (white SVG)
> - Industry name bottom-left large white
> - Hover: blue overlay slides in from bottom with a short description and `[Explore Solution →]`
> Industries: Retail & Commercial | Corporate & Office | Sports & Stadiums | Events & Rental | DOOH & Advertising | Broadcast & XR
>
> **SOLUTION DEEP-DIVE (tabbed section):**
> Tabs for each industry. Active tab shows: a 2-col layout — left: industry challenge + how we solve it + recommended products (card links). Right: large industry showcase image with a floating stats box (e.g., `"30% increase in engagement"`).
>
> **PROCESS SECTION:**
> Title: `"HOW WE DELIVER"`. Horizontal step timeline (4 steps): Consultation → Design & Engineering → Manufacturing → Installation & Support. Each step: step number in large outline blue, icon, title, 2 lines. Animated connecting line draws between steps on scroll.
>
> **CTA:**
> `"Tell Us About Your Project"` → full-width dark blue CTA with a form teaser or a button to Contact.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 5 — PROJECTS (projects.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the Projects (Portfolio) page. This should feel like a gallery of landmark achievements — premium, visual-first. Reference Lazulite.ae's portfolio style and Daktronics case studies.
>
> **HERO (35vh):**
> Dark background with a grid of blurred/dimmed project thumbnails. Center: `"OUR PROJECTS"` + counter: `"2,000+ Installations Worldwide"`. Filter buttons below the headline: All | Retail | Corporate | Sports | Events | DOOH | Outdoor.
>
> **PROJECT MASONRY GRID:**
> A CSS masonry-style grid with alternating card sizes (some cards 1-col wide, some span 2 cols for featured). Each card:
> - Project photo full-bleed
> - Bottom gradient overlay always visible showing: project name and location icon + city
> - Hover: full blue-tinted overlay slides up with: full project name, industry tag, product used, `[View Case Study →]`
> - Featured projects have a small gold `★ Featured` badge top-right
>
> **PROJECT STATS BAR:**
> Between grid and footer: animated counter strip showing `Countries | Industries | Products Used | Year Range`.
>
> **LOAD MORE:**
> A centered `[Load More Projects]` button (not pagination) with a subtle loading spinner in blue.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 6 — NEWS (news.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the News/Blog page. It should feel like a premium editorial publication — clean, scannable, and credible. Dark-on-light OR light version of the dark theme with white card surfaces.
>
> **HERO (30vh):**
> Simple — dark background, `"NEWS & INSIGHTS"` large, subtext `"Industry updates, product launches, and company milestones."` Blue tag categories as filter pills below.
>
> **FEATURED ARTICLE (top):**
> Full-width large card: wide left image (60%), right side: category tag in blue, large article title, excerpt 2 lines, author avatar + name + date, `[Read More →]` button.
>
> **ARTICLE GRID:**
> 3-column card grid below. Each card: thumbnail top (with aspect-ratio 16:9), category pill in blue, article title in bold white (on dark cards), date + read time in small gray, short 2-line excerpt, `[Read →]` link.
>
> **NEWSLETTER STRIP:**
> `"Stay Ahead of the Industry"` — email input + subscribe button in electric blue. Dark background, centered layout.
>
> **SIDEBAR (optional on desktop):**
> Right sidebar: Recent articles list, popular tags cloud, social follow widgets.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PAGE 7 — CONTACT US (contact.html)
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### DESIGN PROMPT:

> Design the Contact Us page. It should feel inviting, professional, and easy to use. Tone: approachable yet premium. No clutter — pure clarity.
>
> **HERO (30vh):**
> Dark blue gradient. Center: `"LET'S TALK"` in Bebas Neue 72px, subtext: `"Have a project in mind? We'd love to hear from you."` Below: 3 inline quick-contact icons with labels: `📞 Call Us | ✉️ Email Us | 📍 Visit Us`.
>
> **CONTACT LAYOUT (2-column):**
>
> LEFT COLUMN — Contact Form:
> Dark card `#0D1F3C`, 1px blue border, inner padding 48px.
> Fields: Full Name, Company Name, Email Address, Phone Number, Subject (dropdown: General Inquiry / Product Quote / Project Consultation / Support), Message textarea, File Upload (optional), `[Send Message]` button — solid blue, full width, glow on hover.
> Form fields: dark input backgrounds `#0A1628`, blue border on focus, smooth transition. Floating labels or clean placeholder labels above.
> Success state: smooth green-tinted confirmation banner with checkmark animation.
>
> RIGHT COLUMN — Contact Details:
> 4 info cards stacked:
> - 📍 Office Address with embedded Google Map thumbnail that opens full map on click
> - 📞 Phone numbers (main + support)
> - ✉️ Email addresses
> - ⏰ Business hours
> Each card: small blue icon, bold label, detail text. Hover: slight blue left-border glow.
> Bottom: social icons row — LinkedIn, Instagram, YouTube, Facebook — each a square dark button with blue hover fill.
>
> **MAP SECTION:**
> Full-width embedded Google Map at the bottom (100% width, 400px height) with a dark map style. A custom blue pin marker. Overlay bar at top of map: `"Find Us at [Location Name], Dubai, UAE"`.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## 🔧 GLOBAL COMPONENTS
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### Navigation (All Pages)
- Fixed top navbar, transparent → solid on scroll
- Active page link highlighted in electric blue
- Mobile: slide-in drawer menu from right, full dark overlay

### Footer (All Pages)
- 4-column layout: Brand | Quick Links | Products | Contact
- Newsletter subscribe row above the footer columns
- Bottom bar: copyright + UAE flag icon + social icons
- Thin animated blue line at very top of footer

### Scroll Animations (global JS)
- `.reveal` class — fade up on scroll (IntersectionObserver)
- Counter animation for stat numbers
- Parallax on hero images (subtle, 0.3 speed)
- Sticky section headers on Solutions/Products pages

### Loading Screen
- Brand logo centered on `#0A1628`
- Electric blue circular progress ring animating around logo
- Fades out after 1.5s reveal, page fades in

### Cursor (Desktop)
- Custom cursor: small white circle + trailing blue dot
- On hover over links/buttons: cursor expands to a blue ring

---

## 🚀 DEVELOPMENT SEQUENCE (Step-by-Step)

```
Step 1:  Set up file structure + CSS variables + global reset
Step 2:  Build Navigation component + mobile menu
Step 3:  Build Footer component
Step 4:  Build global animations.css + main.js scroll observer
Step 5:  Build Home page (index.html) — start with hero video
Step 6:  Build About Us page
Step 7:  Build Products page + filter logic
Step 8:  Build Solutions page + tab system
Step 9:  Build Projects page + masonry grid
Step 10: Build News page
Step 11: Build Contact Us page + form validation
Step 12: Cross-browser testing + mobile responsiveness
Step 13: Performance audit (lazy load images, optimize video)
Step 14: Final polish — animations, micro-interactions, QA
```

---

## 📱 RESPONSIVE BREAKPOINTS

```css
/* Mobile  */ @media (max-width: 768px)
/* Tablet  */ @media (min-width: 769px) and (max-width: 1199px)
/* Desktop */ @media (min-width: 1200px)
/* Wide    */ @media (min-width: 1600px)
```

---

*Design Plan prepared by Senior UI/UX Designer*
*Reference sites analyzed: Lazulite, INFiLED, Unilumin, Absen, Daktronics, BeBright, Pixcom, LED House, Digitaluniq, Hawaii LED, LED Screen Dubai*
