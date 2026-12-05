# Nutri-Lens

**Scan before you eat. Understand before you buy.**

Nutri-Lens is a Bangla-first food-label explainer prototype designed for packaged food consumers in Bangladesh. It helps people explore nutrition facts, understand ingredient names in Bangla and English, review declared allergens, and compare products side by side.

Built for **Aethermind 2026**.

- **SDG 3:** Good Health and Well-being
- **SDG 12:** Responsible Consumption and Production

> **Prototype notice:** Nutri-Lens currently uses invented demo product records and simulated label analysis. It does not perform real OCR, verify real products, or provide medical advice. See [SIMULATED.md](./SIMULATED.md) for a transparent breakdown of implemented and simulated features.

---

## 🎥 YouTube project explanation

Watch the Nutri-Lens project explanation and demonstration:

[![Watch the Nutri-Lens video](https://img.youtube.com/vi/uv9knFAy9yo/0.jpg)](https://www.youtube.com/watch?v=uv9knFAy9yo)

[Watch on YouTube](https://www.youtube.com/watch?v=uv9knFAy9yo)

---

## Key features

- **Food-label scan demo:** Upload a label image, preview it, enter a barcode manually, or use camera barcode scanning where supported. The current label-analysis result is simulated.
- **Bangla and English ingredient explanations:** Browse a searchable ingredient dictionary with simple explanations.
- **Nutrition insights:** View declared sugar, carbohydrates, and sodium information with rule-based highlights.
- **Allergen awareness:** Match selected allergens against ingredients and declared allergen statements. This is not an allergen-safety guarantee.
- **Product comparison:** Compare two products using values both products declare.
- **Explore products:** Search the demo catalogue, filter by category, and sort results.
- **Personal lists:** Save products, view recently visited items, and manage a shopping basket.
- **PDF comparison report:** Generate a comparison report in the browser.
- **Product submission demo:** Fill out a product submission form with validation and preview.

## Application pages

| Route | Description |
| --- | --- |
| `/` | Landing page and project overview |
| `/dashboard` | Search, quick scan, saved items, and discovery overview |
| `/scan` | Label image preview, barcode entry/scanning, and demo analysis |
| `/products/[id]` | Product nutrition, ingredients, declared allergens, and insights |
| `/preferences` | Choose nutrition focus areas and allergen preferences |
| `/compare` | Compare two products side by side |
| `/explore` | Browse and filter the demo product catalogue |
| `/submit` | Submit a product through the prototype form |
| `/saved` | View saved products |
| `/basket` | Manage shopping basket and lists |
| `/ingredients` | Search the ingredient dictionary |
| `/about` | Learn about the prototype and its limitations |

## Run locally

### Requirements

- Node.js **18.17 or newer**
- npm

### Installation

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available commands

```bash
npm run dev       # Start the development server
npm run build     # Create a production build
npm start         # Run the production build
npm run lint      # Run ESLint
npm run typecheck # Run TypeScript checks
```

No API keys or environment variables are required for the current prototype.

## Technology stack

- **Next.js 14**
- **React 18**
- **TypeScript**
- **Tailwind CSS**
- **Lucide React**

## How Nutri-Lens presents information

- Nutrition insights are rule-based and visible in the application.
- Focus areas change which facts are highlighted; they do not diagnose conditions or recommend treatment.
- Allergen matches are based on fixed word lists and declared label text. They cannot guarantee that a product is safe for someone with an allergy.
- Missing nutrition values are shown as **Not declared**, not treated as zero or estimated.
- Product comparisons use only values declared by both products and show the serving sizes.

## Prototype limitations

The current version is a frontend prototype. In particular:

| Area | Current prototype behavior | Needed for a real-world release |
| --- | --- | --- |
| OCR and label reading | Displays a sample analysis; it does not read text from uploaded photos | Bangla/English OCR or vision model and a reliable nutrition-field parser |
| Product catalogue | Contains 13 invented demo products | A sourced, maintained product database |
| Barcode lookup | Supports manual validation and camera scanning where available; no live product lookup | A connected product database and barcode lookup service |
| Product submissions | Stored only in the submitter's browser | Backend database, moderation, and verification workflow |
| Image storage | Compressed images are stored in browser `localStorage` | Secure server-side object storage |
| Accounts and sync | No accounts; data is browser-specific | Authentication and a user data store |
| Halal information | Displays information from demo records; no product is verified | Packaging evidence, certification sources, and a review process |

Nutri-Lens does not claim product accuracy, medical suitability, allergen-free status, halal certification, user impact figures, or analysis accuracy.

For the full feature-by-feature status, read [SIMULATED.md](./SIMULATED.md).

## Data and privacy

In this prototype, saved products, recently viewed items, preferences, allergen choices, shopping basket data, submissions, and compressed label images are stored in the current browser's `localStorage`. They are not sent to a Nutri-Lens server. Clearing the browser's site data removes this locally stored information.

## Project structure

```text
src/
├── app/          # Next.js pages and routes
├── components/   # Reusable interface components
├── data/         # Demo product catalogue and ingredient glossary
├── lib/          # Nutrition, barcode, allergen, halal, and report logic
└── types/        # TypeScript declarations
```

## Project documents

- [Simulated features and real-launch requirements](./SIMULATED.md)
- [Deployment guide](./DEPLOY.md)
- [Project changes](./CHANGES.md)
- [Pre-submission checklist](./CHECKLIST.md)

---

## Disclaimer

Nutri-Lens is an educational prototype intended to make packaged-food label information easier to explore. It is not a medical tool, does not replace professional advice, and should not be used as the sole basis for dietary or allergy-related decisions.
