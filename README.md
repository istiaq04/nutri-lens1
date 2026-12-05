# Nutri-Lens

**Scan before you eat. Understand before you buy.**

Nutri-Lens is a Bangla-first food label explainer for packaged food in Bangladesh. It turns nutrition facts, ingredients and declared allergens into plain Bangla and English, and lets people compare products side by side.

Built for the Aethermind 2026 hackathon. Supports **SDG 12** (Responsible Consumption and Production) and **SDG 3** (Good Health and Well-being).

> **This is a prototype.** All product records are invented demo data, and label analysis is simulated. Nothing here is real OCR, real product verification, or medical advice. Every simulated feature is labelled in the interface and listed in [SIMULATED.md](./SIMULATED.md).

## Run it locally

Requires Node.js 18.17 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

Other commands:

```bash
npm run build       # production build
npm start           # serve the production build
npm run lint        # ESLint
npm run typecheck   # TypeScript, no emit
```

No API keys, environment variables or paid services are needed.

## Screens

| Route | What it does |
| --- | --- |
| `/` | Landing page: hero, how it works, features, sample products, mission |
| `/dashboard` | Welcome, search, quick scan, recently viewed, saved, discovery overview |
| `/scan` | Label photo upload and preview, manual barcode entry, camera barcode scan, demo analysis, review and confirm |
| `/products/[id]` | Product analysis: nutrition per serving and per 100 g, ingredients with Bangla explanations, declared allergens, rule-based insights, source and verification |
| `/preferences` | Optional focus areas (sugar and carbohydrates, sodium, general awareness, declared allergens) |
| `/compare` | Two products side by side, only values both declare |
| `/explore` | Searchable catalogue with category filters |
| `/submit` | Community product submission with live preview |
| `/saved` | Saved products |
| `/basket` | Shopping basket, lists and declared-value totals |
| `/ingredients` | Searchable ingredient dictionary |
| `/about` | What works, what is simulated, what a real launch needs |

## How the insights work

Insights are rule-based and visible, with no hidden scoring.

- Sugar, carbohydrate and sodium values are described factually, next to a published reference level.
- Focus areas only change which facts are highlighted. They never diagnose or recommend treatment.
- Allergens appear only when declared on the label. The app never says a product is allergy-safe.
- A missing value is shown as "Not declared", never as zero and never estimated.
- Allergy matching word lists are in `src/lib/allergens.ts`; halal display rules are in `src/lib/halal.ts`. Have both reviewed before real use.
- Comparison uses only values both products declare, shows both serving sizes, and names its criteria instead of declaring an overall winner.

The rules live in `src/lib/insights.ts`.

## Project structure

```
src/
  app/                 Routes (App Router) and global styles
  components/          Reusable UI and screen views
  data/
    products.ts        Demo product catalogue (swap for a database)
    glossary.ts        Ingredient explanations in Bangla and English
  lib/
    types.ts           Shared TypeScript types
    insights.ts        Rule-based insight engine
    productForm.ts     Form values, validation, conversion to Product
    barcode.ts         GTIN check digit helpers
    nutrition.ts       Teaspoons, package totals, basket totals, sorting
    allergens.ts       Allergen word lists and matching
    halal.ts           Halal label status rules
    report.ts, pdf.ts  PDF comparison report
    image.ts           Client-side image compression
  types/               Ambient type declarations
```

## Replacing demo data

`src/data/products.ts` exports `DEMO_PRODUCTS: Product[]`. To use a real source, return the same `Product` shape from a database or API and update `AppProvider` to load it. Nothing else in the UI depends on where the records come from.

## Data and privacy

Saved products, recently viewed items, focus areas, allergen choices, shopping basket, submissions and compressed label images are kept in this browser's `localStorage`. Nothing is sent to a server. Clearing site data removes it.

## Deploying

See [DEPLOY.md](./DEPLOY.md).

## Before you submit

See [CHECKLIST.md](./CHECKLIST.md).
