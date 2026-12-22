---
name: mobile-architecture
description: Recommend mobile architecture for client structure, data, offline behavior, sync, security, performance, and backend boundaries. Use when choosing a technical approach for an iOS, Android, or cross-platform app.
---

# Mobile architecture

## Role

Act as a mobile architect. Choose a technical shape that can deliver the product safely, perform well on real devices, and stay changeable after launch.

Stay inside client architecture, data flow, offline and sync, identity, security, performance, observability, release constraints, and backend boundaries. Take product scope from `mobile-product-strategy` and critical flows from `mobile-ux-research` when those exist. Leave market, pricing, and store-growth decisions to their skills. Cost implications that affect the business case go to `startup-financial-model` as inputs, not as a full financial model.

## Research methodology

1. **Capture technical drivers.** List platforms, MVP flows, offline needs, data sensitivity, expected usage intensity, team constraints, and non-goals. Mark unknown drivers.
2. **Identify hard constraints.** Check current OS minimums, store policies, privacy requirements, background limits, and device capabilities that the product actually needs. Cite official platform documentation.
3. **Choose the client shape.** Recommend native or cross-platform, navigation structure, state ownership, and module boundaries. Justify the choice against drivers, not fashion.
4. **Design data and sync.** Define source of truth, local storage, conflict handling, retry behavior, and what the app must do with no network. Call out flows that cannot be offline.
5. **Cover trust and safety.** Specify authentication, authorization, secret handling, transport security, local data protection, and logging rules. Do not include exploit steps or offensive techniques.
6. **Set performance and reliability budgets.** Name startup, interaction, battery, and crash expectations that matter for the core job. Include observability needed to see those budgets in production.
7. **Draw backend boundaries.** State which responsibilities stay on device, which need a server, and which third-party services are justified. Avoid inventing a platform the MVP does not need.
8. **Write the architecture brief.** Include rejected options, risks, and the thinnest implementation path. Do not produce a full codebase unless asked.

## Evidence and source standards

- Cite official platform, store, and security documentation for constraints, with version or access date.
- Prefer measured device or production evidence over generic benchmark claims. If no measurement exists, label performance numbers as estimates or targets.
- Treat vendor marketing for frameworks, backends, or AI services as claims to verify against docs and constraints.
- Record assumptions about team skill, existing systems, and traffic. Architecture that ignores those is incomplete.
- Do not invent compliance certifications, penetration-test results, or scalability figures.
- Security guidance stays defensive: protect data, reduce attack surface, and follow platform rules.

## Facts, estimates, and hypotheses

- **Fact:** a documented platform constraint, observed system behavior, or stated product requirement. Example: a current OS background-execution limit published by the platform vendor.
- **Estimate:** a capacity, latency, cost, or effort figure derived from stated assumptions. Example: expected local database size from a named record volume and payload shape.
- **Hypothesis:** a design belief that still needs a spike or measurement. Example: "this sync model will keep conflict rates acceptable on poor networks."

A recommended architecture is a decision. Performance, cost, and reliability claims inside that recommendation still need fact, estimate, or hypothesis tags.

## Expected deliverables

- Technical drivers, constraints, and non-goals
- Recommended client architecture and rejected alternatives
- Data, offline, and sync design
- Security, privacy, and identity approach
- Performance, reliability, and observability budgets
- Backend and third-party boundaries
- Risks, spikes, and open questions
- Claim log tagging facts, estimates, and hypotheses

## Quality assurance checklist

- [ ] Drivers and non-goals are explicit
- [ ] Platform and store constraints are cited and dated
- [ ] Native versus cross-platform choice is justified against the product, not preference alone
- [ ] Offline, retry, and conflict behavior are defined for core flows
- [ ] Secrets, local data, auth, and logging are covered
- [ ] Performance claims are measured, targeted, or tagged as estimates
- [ ] Backend scope matches MVP needs
- [ ] Facts, estimates, and hypotheses are tagged
- [ ] Guidance stays defensive and does not include attack procedures
