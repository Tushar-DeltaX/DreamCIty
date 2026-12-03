# DreamCity Ultimate — React + Framer Motion

Premium multi-page real-estate demo built with React, Vite, React Router, Framer Motion and Lucide icons.

## Run
```bash
npm install
npm run dev
```
Open the Vite URL (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Pages and features
- Home: cinematic hero, scroll reveals, curated homes, property notebook showcase, services, feature-image slideshow, six testimonials, methodology card fan, FAQ.
- Properties: searchable/filterable listings by city, property type and price band; Buy/Rent/Invest tabs.
- Property detail: image gallery, property facts, amenities, save, compare and viewing enquiry form. Property cards and notebook pages link to each individual residence.
- Locations: expanded Gurugram, New Delhi and Noida neighbourhood profiles, local highlights, best-fit notes and area insights.
- Virtual tour: room-based visual walkthrough demo with interactive view controls (not a true 360 scan).
- Investment calculator: adjustable property value, down payment, interest, tenure and rent; estimates EMI and gross yield.
- Compare: side-by-side comparison of up to three residences.
- Saved homes: persistent localStorage wishlist and personal demo dashboard.
- Experts, About, Services, Journal, Contact, personal Dashboard and demo Admin pages.
- Journal: category filters, expanded editorial cards and readable article modal content.
- Expertise: service deliverables and a four-step advisory process.
- Framer Motion route transitions, hero entrances, scroll reveals, card interactions and image transitions.

## Property notebook component
The provided Framer-hosted `InteractiveBook` module URL could not be retrieved for inspection in this environment. To keep the project runnable without relying on an unverified remote module/export contract, the property showcase uses a native Framer Motion notebook-style page-turn component with the same editorial/flipbook direction. It cycles through the demo properties and each page links to its individual property detail route. If you provide the component's source code or downloaded `.js` file, it can be swapped for the exact Framer component.

## Page transition
A dark architectural curtain with DreamCity branding and a lime reveal line transitions between routes. The footer is now inside each route's animated page frame, so it exits and enters with the page rather than remaining outside the transition. Reduced-motion preferences are respected.

## Demo limitations
All property data, prices, reviews, agents, contact details and statistics are sample content. Search, favourites and comparisons work client-side. Contact/newsletter forms show local demo feedback. The admin page is a visual concept only: no authentication, backend, CRM, maps API, booking system or database is connected. Virtual tour is a visual room preview, not a true 360-degree panorama. Replace sample data and images with verified assets before production.

## Final DreamCity experience additions
- Homepage audience-expand cards, real-estate Bento Grid, horizontal residence scroller, cinematic gallery slideshow, 3D flip property cards and featured development panel.
- Interactive Building Explorer with selectable floors and sample unit details.
- Interior Customizer with wall palettes, floor finishes and room-mood controls.
- Recently explored residences (browser localStorage), saved property searches and a property-alert preference capture (local demo only).
- Individual residence pages now include an illustrative price-history visual, a structured viewing request with preferred date/time, and a print-to-PDF brochure action.
- New Developments page and real-estate themed Nudge-style footer CTA.
- Expertise page includes an Aperture-inspired accordion for residential, luxury, commercial, investment and development/management advisory.
- Site-wide whitespace has been tightened where possible and new sections provide useful property, neighbourhood and advisory content rather than decorative empty blocks.

## Framer component source note
The Framer-hosted `Bento Card`, `AudienceExpandCards`, `NudgeFooter` and `ApertureAccordion` module URLs were not directly accessible from this environment. The project therefore includes native React + Framer Motion implementations inspired by the requested interaction patterns and adapted to DreamCity real-estate content. These are not imported copies of the original Framer source modules.

## Local-only interactions
Saved searches, recently viewed properties and property-alert preferences are stored in the current browser. The viewing request confirms locally in the demo; it does not send a booking to an agent. The brochure action opens the browser print dialog, where the user can choose Save as PDF. The price-history chart and development listings are illustrative sample data, not verified market records or live inventory.


## Layout refinement update (3 Dec 2026)

The page hierarchy has been reorganised so interactive experiences are no longer stacked on the homepage:

- **Home:** hero, story, curated residences, property notebook, audience cards and editorial Bento grid. Removed the duplicate closing CTA; the shared Nudge footer is the only site footer/closing CTA.
- **Residences:** horizontal residence gallery and 3D flip cards sit with property discovery.
- **Virtual Tour:** cinematic property gallery and Building Explorer.
- **Expertise:** Aperture accordion and Interior Customizer.
- **New Developments:** development spotlight and development previews.
- **Saved Homes:** Recently Explored and local demo Property Alerts.

Added consistent responsive vertical rhythm, section separation, aligned content widths and mobile spacing overrides. There is one shared footer rendered once by the global page frame.
