PROJECT_NAME: sandpiper-animal-hospital
REPO_NAME: sandpiper-animal-hospital-site
CLIENT_NAME: Sandpiper Animal Hospital
LEAD_VET: Dr. Richard Strauss, DVM (Purdue University Class of 1986; practicing in Port St. Lucie since 1986; hospital opened Dec 12, 2011)
TAGLINE: At Sandpiper Animal Hospital, we treat your pets as if they were our own.
SECONDARY_QUOTE: Rescuing one animal will not change the world.... But for that animal the world will be forever changed.
CLIENT_TYPE: Veterinary Hospital & Companion-Animal General Practice
CLIENT_CITY: Port St. Lucie, FL (St. Lucie County)
CLIENT_ADDRESS: 1833 SE Port St Lucie Blvd, Port St. Lucie, FL 34952
CLIENT_URL: https://www.sandpiperanimalhospital.com/
CLIENT_CONTACT_PAGE: https://www.sandpiperanimalhospital.com/contact/
CLIENT_EMAIL: info@sandpiperanimalhospital.com
CLIENT_PHONE: (772) 337-0801
WHATSAPP_NUMBER: 17723370801
LANGUAGE: English

CURRENT_SITE_WEAKNESSES (Use in Outreach & Design Improvements):
- Outdated template with navigation clutter (repeated "Home" labels above every service card) and a spelling typo in the main title ("Veternarian").
- Hard for pet owners on phones to quickly compare services, view FAQs, or request an appointment without digging through multiple pages.

BUSINESS_DETAILS:
- Reputation: 4.4+ stars across 37+ Google reviews; praised for Dr. Richard Strauss's calm, gentle handling, spotless facility, nurse Megan & Donna, and thorough communication.
- Hours:
  - Monday – Friday: 8:00 AM – 5:00 PM
  - Saturday: 8:00 AM – 1:00 PM (by appointment / morning hours)
  - Sunday: Closed
- Payment Options Accepted: Visa, MasterCard, American Express, Checks, Cash, and CareCredit.
- Core Services (Clear, Scannable Cards with Descriptions):
  1. Wellness & Preventive Care (Annual exams, vaccinations, puppy/kitten care, heartworm & flea/tick prevention)
  2. Veterinary Dermatology (Allergy testing for environmental, food, parasitic, or seasonal skin issues)
  3. Surgery & Laser Therapy (Soft-tissue/general surgeries, spay & neuter, non-invasive therapeutic laser treatment)
  4. Dental Cleanings & Oral Health
  5. Diagnostics, X-Rays & Blood Work
  6. Online Pharmacy & Home Delivery (Refills & prescription diets delivered to your door)
- New Patients & FAQ Section (Must Include):
  - Interactive accordion FAQ covering: How to schedule an appointment, What to bring for a first visit (previous vet records), Accepted payment methods including CareCredit, Home Delivery / Prescription refills, and After-hours emergency advice.

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Crawl `https://www.sandpiperanimalhospital.com/` during `client-research` to download their real logo, Dr. Strauss / staff photos, and clinic photos into `public/images/client/`, marking each strictly as `[REAL]` or `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md`.
- Build an interactive Appointment Request Form (Pet Name/Type, Service Needed, New vs. Returning Patient, Preferred Day/Time, Owner Name & Phone) that routes to a pre-filled WhatsApp message (`https://wa.me/17723370801`) alongside prominent click-to-call `(772) 337-0801` buttons and Google Maps embed for `1833 SE Port St Lucie Blvd, Port St. Lucie, FL 34952`.
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://sandpiper-animal-hospital.pages.dev` — NEVER `*.workers.dev`).
- Create Gmail outreach draft to `info@sandpiperanimalhospital.com` strictly following `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md`:
  - Mention their strong reputation with Dr. Richard Strauss in Port St. Lucie, gently note that their current site feels dated/hard to navigate on phones, and present `https://sandpiper-animal-hospital.pages.dev` with structured service cards, New Patient FAQs, and easy appointment requests.
  - Honestly state whether real photos/logo from their site were used or temporary placeholders.
  - NO em-dashes, NO bullet lists, NO pricing or admin panel mentions, and end with the exact Anis / Founder, Anixis signature.
