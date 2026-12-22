# Research execution plan

Status: awaiting approval. Full research has not started.

Prepared: 2026-12-22
Workspace: DailyPlanner-Research
Purpose: product discovery, market research, business analysis, and technical feasibility for a commercial mobile application.

## Working constraints

- No application development.
- No Flutter, React Native, Swift, or Kotlin application code.
- Research documents live only under `/research`.
- Existing research is reviewed before any overwrite.
- Every finding includes a source URL and date.
- Statistics, pricing, and market data are never fabricated.
- Claims are tagged as verified fact, estimate, or assumption.

## Repository inspection

Inspected on 2026-12-22.

Current contents:

- `.cursor/skills/` with seven research skills
- No `/research` directory existed before this plan
- No product brief, prior findings, or application code

The repository is ready to become the persistent research workspace. There is no existing research to review or overwrite.

## Available Agent Skills

All seven project skills are present, readable, and scoped to discovery work:

| Skill | Use in this project |
| --- | --- |
| `market-research` | Market definition, segments, demand, TAM/SAM/SOM |
| `competitor-analysis` | Named competitors, substitutes, pricing, gaps |
| `startup-financial-model` | Unit economics, costs, runway, scenarios |
| `mobile-product-strategy` | Beachhead, MVP scope, roadmap, kill criteria |
| `mobile-ux-research` | Jobs, journeys, usability, accessibility evidence |
| `mobile-architecture` | Feasibility, offline/sync, security, backend boundaries |
| `app-store-growth` | Store listing, search, conversion, acquisition constraints |

Each skill requires source standards and fact / estimate / hypothesis labeling. Later skills consume earlier outputs and do not redo them.

## Web research capabilities

Verified on 2026-12-22:

- Web search returns current URLs and snippets.
- Page fetch can read official policy pages and public App Store listings.
- Network egress is unrestricted.
- GitHub access to this repository includes pull and push.

Capability checks used official or public pages only. Those checks are not product findings.

Search snippets will be treated as leads. A claim is usable only after the underlying page is opened and dated.

## Parallel subagents

Parallel workers are available. Independent tracks can be delegated, then reviewed before consolidation.

Proposed split after approval:

1. Market research
2. Competitor analysis
3. UX and job evidence from public sources
4. Technical feasibility and store-policy constraints

Financial modeling, product strategy, and store-growth planning stay sequential because they depend on reviewed earlier findings.

Subagent output is draft evidence. It is not copied into consolidated documents until sources, dates, and claim tags are checked.

## Missing inputs

The repository name implies a daily-planner product, but no brief is present. These items are still unknown:

- Exact product concept and primary job to be done
- Target geography and language
- iOS, Android, or both
- Intended user versus buyer
- Monetization intent
- Any founder constraints, existing notes, or excluded competitors

Until those are confirmed, the plan treats “commercial daily planner mobile app” as a working label, not a validated product definition.

## Proposed research sequence

### Phase 0. Lock the brief

Confirm concept, geography, platforms, and decision criteria. Record open assumptions.

### Phase 1. Market and demand

Use `market-research`. Define the category, segments, substitutes, demand signals, and sized TAM/SAM/SOM with formulas and sources.

### Phase 2. Competitive landscape

Use `competitor-analysis`. Compare direct apps, adjacent tools, and the status-quo workaround. Capture dated pricing and listing evidence.

### Phase 3. UX evidence

Use `mobile-ux-research`. Synthesize public reviews, store feedback, and published usability evidence. Do not invent interviews or quotes.

### Phase 4. Technical feasibility

Use `mobile-architecture`. Assess platform constraints, offline/sync, privacy, and backend needs. Produce recommendations only, no application code.

### Phase 5. Economics and distribution

Use `startup-financial-model` and `app-store-growth`. Model costs and pricing only from sourced inputs. Note store-policy limits on billing and acquisition.

### Phase 6. Product recommendation

Use `mobile-product-strategy`. Consolidate reviewed findings into beachhead, MVP scope, risks, metrics, and kill criteria.

### Phase 7. Review

Check every consolidated claim for URL, date, and fact / estimate / assumption tag. Flag gaps instead of filling them.

## Planned document set

```text
research/
  00-research-execution-plan.md
  01-research-brief.md
  02-market-research.md
  03-competitor-analysis.md
  04-ux-research.md
  05-technical-feasibility.md
  06-financial-model.md
  07-app-store-growth.md
  08-product-strategy.md
  09-source-log.md
  10-consolidation-review.md
```

Drafts from parallel workers, if used, will be stored under `research/drafts/` and reviewed before consolidation.

## Evidence rules

- Prefer official statistics, company pages, store listings, filings, and platform policy docs.
- Record publisher, URL, access date, geography, and the exact figure used.
- Date store prices, ratings, and feature gates on the day they are captured.
- Treat third-party download, revenue, or keyword tools as estimates and name the tool.
- If a number cannot be sourced, omit it or mark it as an assumption.
- Keep conflicting sources visible.

## Limitations

- No first-party App Store Connect or Play Console data.
- No paid app-intelligence subscription is available in this environment.
- No recruited user interviews or live usability sessions can be run here.
- Some market reports may be paywalled; those figures will be omitted unless a public source exists.
- Public store pages can change after capture; findings will be dated snapshots.
- Architecture work will stay at feasibility level and will not produce application code.

## Approval gate

Full research starts only after approval of this plan.

Useful confirmations before Phase 1:

1. Approve this sequence and document set.
2. Confirm or correct the product concept.
3. Name target geography, language, and platforms.
4. State any must-include or must-exclude competitors.
5. Say whether monetization should be assumed open, subscription, paid, or undecided.
