# GEO Citability Rubric

How `geo-optimizer` and `/press:audit` score content for AI answer engines
(ChatGPT, Perplexity, Google AI Overviews, Gemini). GEO score = weighted % passed.

## Why GEO differs from SEO
SEO optimizes a page to **rank**. GEO optimizes passages to be **extracted and
cited** inside an AI-generated answer. AI engines lift self-contained, sourced,
unambiguous sentences — so structure and attribution matter more than ever.

## Answer structure (weight: 30)
- [ ] Each section's first sentence directly answers its header
- [ ] Paragraphs are self-contained (readable out of context)
- [ ] One idea per paragraph; no "as mentioned above" dependencies
- [ ] A clear definition or direct answer near the top of the page

## Citable evidence (weight: 25)
- [ ] Statistics paired with named sources and years
- [ ] Claims are specific and verifiable, not vague
- [ ] No fabricated data, quotes, or sources

## Entities (weight: 15)
- [ ] Concrete products, organizations, people, standards named
- [ ] Consistent entity naming throughout
- [ ] Brand/author entity clearly identified

## Extractable formats (weight: 15)
- [ ] FAQ block with 3–5 complete Q&A pairs
- [ ] At least one comparison table or ordered list
- [ ] Definition box for the core term

## Freshness & trust (weight: 15)
- [ ] Visible "last updated" date
- [ ] Current-year data where relevant
- [ ] Author / publisher signals present

## Scoring bands
| Score | Meaning |
|-------|---------|
| 85–100 | Highly citable |
| 70–84  | Citable — publish |
| 50–69  | Partially citable — add FAQ + sourced stats |
| < 50   | Unlikely to be cited |

Publish bar: **GEO ≥ 70**.
