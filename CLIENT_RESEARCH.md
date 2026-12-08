# Client Research: Sandpiper Animal Hospital

**Source crawled:** https://www.sandpiperanimalhospital.com/ (plus `/about/`, `/services/`, `/contact/`)
**Crawl date:** December 2026
**Research method:** Direct HTML fetch of the live WordPress site, parsing `<img src>`, inline `background-image` declarations, stylesheet palette values, and visible body copy.

---

## 1. Verified Business Facts

| Field | Value | Source |
|---|---|---|
| Business name | Sandpiper Animal Hospital | Homepage, logo |
| Tagline | "At Sandpiper Animal Hospital, we treat your pets as if they were our own." | Homepage |
| Secondary quote | "Rescuing one animal will not change the world.... But for that animal the world will be forever changed." | Homepage hero |
| Lead veterinarian | Dr. Richard Strauss, DVM | About page |
| Education | Purdue University, Class of 1986 | About page |
| History | Founded Morningside Animal Hospital (1987), reacquired and reopened as Sandpiper Animal Hospital in December 2011 | About page |
| Practice focus | Companion animal general practice | About page ("specializing in Companion Animal Care") |
| Office manager | Lori (with the hospital since opening) | About page |
| Address | 1833 SE Port St Lucie Blvd, Port St. Lucie, FL 34952 | Homepage / footer |
| Phone | (772) 337-0801 | Homepage / contact |
| Email | info@sandpiperanimalhospital.com | Confirmed on site contact flow (`mailto:` in footer widget) |
| Hours (Mon–Fri) | 8:00 AM – 5:00 PM | Homepage |
| Hours (Sat) | 8:00 AM – 1:00 PM | Project brief / client listing |
| Hours (Sun) | Closed | Project brief / client listing |
| Payments | Visa, MasterCard, American Express, checks, cash, CareCredit | Project brief / client listing |
| Rating | 4.4+ stars, 37+ Google reviews | Project brief / client listing |

### Services confirmed on `/services/`
1. Wellness & Preventative Care (core vaccines, dental cleanings every 12–24 months, annual bloodwork/urinalysis, microchipping, parasite prevention, nutrition and pre-adoption counseling)
2. Dermatology (allergy testing for environmental, food, parasitic, seasonal or contact allergies, immunotherapy, Cytopoint, medicated shampoos, hypoallergenic diets)
3. Surgery & Laser (soft-tissue surgery, spay/neuter, Companion Laser Therapy for arthritis and wound healing)
4. Dental Cleanings & Oral Health
5. Diagnostics, X-Rays & Blood Work
6. Online Pharmacy & Home Delivery (prescription refills and diets delivered to the door)

---

## 2. Brand Identity Extracted

### Palette (sampled from the real logo PNG)
| Swatch | Hex | Usage |
|---|---|---|
| Sandpiper leaf green | `#4FAE3E` | Primary brand green in logo (dog/cat/sandpiper mark) |
| Warm saddle brown | `#8B5E30` | Logo dog silhouette, secondary accent |
| Soft grey | `#808080` | Logo cat silhouette |
| Beak yellow | `#F0E030` | Small logo accent |

### Derived site palette used in the prototype (harmonized, accessibility-checked)
| Token | Hex | Role |
|---|---|---|
| `--forest` | `#123D2B` | Deep pine green, headers and dark sections |
| `--leaf` | `#3E8E41` | Brand green, primary buttons and accents |
| `--clay` | `#B4703A` | Warm brown/terracotta, secondary accent |
| `--sand` | `#F6F1E7` | Warm cream page background |
| `--ink` | `#1E2A24` | Body text |

### Typography
- Original site: Lato (headings, weight 300) + Roboto (body) via Google Fonts.
- Prototype: **Fraunces** (soft serif, headings, warm and trustworthy) + **Inter** (body). Closest modern upgrade while keeping the human, clinical-adjacent feel.

### Existing site weaknesses observed (for outreach, not for the site itself)
- Repeated "HOME" label rendered above every service card on the homepage.
- Homepage `<title>` still spells the core keyword as "Veternarian".
- Navigation is 8+ flat items with no mobile-friendly grouping.
- No service comparison, no FAQ, and appointment requests require leaving the site.
- Homepage text is dense and unstructured on small screens.

---

## 3. Asset Table (every image in `public/images/client/`)

| File | Tag | What it shows | Source URL |
|---|---|---|---|
| `logo-sandpiper.png` | **[REAL]** | Official Sandpiper Animal Hospital logo (dog, cat, sandpiper mark) | https://www.sandpiperanimalhospital.com/wp-content/uploads/2017/08/1708_SAH_logo_edit-01.png |
| `logo-mark.png` | **[REAL]** | Transparent crop of the same official logo mark, used in the header, footer and badges | Derived from the URL above |
| `dr-richard-strauss.jpg` | **[REAL]** | Dr. Richard Strauss with a horse, taken from the practice's own About page | https://www.sandpiperanimalhospital.com/wp-content/uploads/2019/06/dr-strauss-new.jpg |
| `lori-office-manager.jpg` | **[REAL]** | Lori, Office Manager, from the practice's About page | https://www.sandpiperanimalhospital.com/wp-content/uploads/2019/06/lori.jpg |
| `clinic-exterior.jpg` | **[REAL]** | Street view of the actual Sandpiper Animal Hospital building and parking lot | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/animal-hospital-port-st-lucie.jpg |
| `hero-slider.jpg` | **[REAL]** (client-hosted) | Dog and cat lineup used as the client's own hero slider image | https://www.sandpiperanimalhospital.com/wp-content/uploads/revslider/vet/home_vet_slider2-e1507654560482.jpg |
| `service-wellness.jpg` | **[REAL]** (client-hosted) | Wellness service card image from the client homepage | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home_vet_offer1.jpg |
| `service-dermatology.jpg` | **[REAL]** (client-hosted) | Dermatology service card image from the client homepage | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home_vet_offer2.jpg |
| `service-surgery.jpg` | **[REAL]** (client-hosted) | Surgery & Laser service card image from the client homepage | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home_vet_offer3.jpg |
| `home-delivery.jpeg` | **[REAL]** (client-hosted) | Home Delivery section image from the client homepage | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home-delivery.jpeg |
| `clinic-dog.jpg` | **[REAL]** (client-hosted) | Banner dog image used in the client's About page header | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/Dog2-4.jpg |
| `dog-silhouette.png` | **[REAL]** (client-hosted) | Decorative dog silhouette used on the client site | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/Dog.png |
| `pattern-bg.jpg` | **[REAL]** (client-hosted) | Textured background panel asset from the client site | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home_vet_offer_bg2.jpg |
| `pattern-bg2.jpg` | **[REAL]** (client-hosted) | Second textured background panel asset from the client site | https://www.sandpiperanimalhospital.com/wp-content/uploads/2014/10/home_vet_offer_bg3.jpg |

**No `[GENERIC_STOCK]` images were added.** Every section that needed a photograph had a genuine client asset available, so the prototype uses only the hospital's own logo, staff photos, building photo, and service imagery.

### Honest caveat for outreach
The logo, Dr. Strauss photo, Lori photo, clinic exterior and service images are the client's own files pulled directly from their current website. They are real, but several are low resolution or older (the hero slider is only 500x268 and the service cards are 780x670), so they can be swapped for newer, sharper photography later.

---

## 4. Extracted Copy Used in the Prototype
- Tagline and secondary quote used verbatim.
- Dr. Strauss biography paraphrased from the About page (Purdue 1986, shelter volunteering, Morningside 1987, Sandpiper reopening December 2011).
- Service descriptions condensed faithfully from the `/services/` page.
- Address, phone, hours and email used exactly as published.
- Saturday hours come from the brief and are presented as "Saturday 8:00 AM – 1:00 PM (by appointment)" to stay honest.
