# Makers’ Guild — Open Proposal v0.1

> **A Living Portfolio & Agent-to-Agent Matching Guild for the AI Era**  
> **Korean version:** [PROPOSAL.ko.md](./PROPOSAL.ko.md)  
> **Status:** Open Draft / RFC v0.1 (2026-12-29)  
> **Author:** Sungchul Ham (`@kcccham`)

---

## Why This Proposal Exists

The hiring web is built on a static artifact: a few pages of self-reported text frozen in time.

In practice, that creates four structural failures:

1. **Real builders disappear.** People who stay at one organization for a decade or more—keeping production systems running, fixing subtle bugs, and designing durable architecture—have the smallest networks and the least polished self-promotion.
2. **Packaging beats substance.** Self-PR, keywords, credentials, and frequent job hopping outweigh actual engineering judgment and practical problem solving.
3. **Right person, right place, right time is impossible with resumes.** Hiring teams rarely need "the most decorated candidate." They need the *exact fit*—not overqualified, not underqualified—for the specific problem in front of them, at the moment it matters.
4. **Workers cannot see their own market value.** When individuals stand alone, pricing is opaque and intermediaries capture margins while candidates guess blindly.

In the AI era, relying on static resumes and keyword filters is no longer just unfair—it is uncompetitive.

---

## The Core Idea: A Digital Makers’ Guild

Instead of another centralized, ad- or recruiter-driven platform that sells workers' attention as a product, what if builders formed a **cooperative guild** powered by personal AI assistants?

Think of the medieval guild, rebuilt for software craft:

- **Proof of work over self-promotion:** Membership and reputation grow from verifiable, user-owned work—personal projects, open-source commits, architecture notes, issue resolution, and structured documentation—not from marketing copy.
- **A living portfolio assistant:** Each maker keeps a private AI assistant that continuously distills their owned work (Git, issue trackers, design docs) into an up-to-date capability profile—without leaking private secrets or proprietary code.
- **Agent-to-agent matching:** Organizations state the *real* problem, constraints, timing, and budget. Each side's assistant compares fit quietly and accurately before either human wastes time on 100 blind applications.
- **Collective market transparency (like a union/cooperative):** Guild members share anonymized rate benchmarks and project terms so skilled makers know their true market value and avoid opaque middlemen and underpricing.
- **"Talk to my assistant":** Forward incoming calls to your assistant. It takes the caller's number and purpose, then calls back on your behalf—so an assistant can be the first point of contact, not just the back office.

---

## System Shape — DFD Level 0

```
[Maker's Owned Work Logs] ──┐
 (Git, Issues, Design Docs) │
                            ▼
                  ┌───────────────────┐
                  │  0. Guild Match   │────► [Maker: Living Value & Fit Signals]
                  │  (Private Distill │
                  │   + Verify Loops  │────► [Hiring Team: Unbiased Fit Brief]
                  │   + Guild Rates)  │
                  └───────────────────┘
                            ▲
[Hiring Team's Real Problem]┘
 (Constraints, Timing, Budget)
```

### Design Discipline: Putting Probability on Rails

AI operates on structure (ontology) and probability. In statistics, every probabilistic step carries a margin of error—and chaining steps widens that error.

So this system must follow **structured programming discipline**:
- Small, verifiable stages instead of black-box guesses
- Explicit confirmation loops that close the margin of error before moving forward
- Clear separation between private raw artifacts and shareable capability summaries

---

## What Makes This Cooperative (Not Just Another Platform)

- **Member-owned rules:** Makers decide what their assistants may disclose and under what terms.
- **No blind resume dumps:** Introductions happen only when both sides' assistants confirm genuine mutual fit and the humans consent.
- **Fair compensation visibility:** Shared, anonymized compensation bands protect both independent builders and hiring teams from guesswork.
- **Respect for craft at every career stage:** Quiet, long-tenure practitioners compete on equal footing with loud self-promoters.

---

## Open Questions (RFC — Seeking Feedback & Collaborators)

1. **Trust without leaking secrets:** What verification methods prove real ownership and problem-solving depth from private/personal repositories without exposing sensitive code?
2. **Governance:** How should a maker-owned guild prevent capture by recruiters, ads, or large investors?
3. **Starting niche:** Which engineering community feels this pain most acutely first (e.g., legacy system modernization, senior web/database specialists, public-sector IT)?
4. **Protocol:** What minimal, open schema should two assistants use to describe *"a real problem"* and *"a verified capability"*?
5. **Sustainability:** Should a guild run on modest member dues, transparent flat matching fees, or open cooperative funding?

---

## How to Respond

This is an open concept note (`v0.1`), not a finished product or a pitch deck.

If you have felt the same gap—either as a builder who ships quietly or as a team trying to find the *right* person at the *right* time—please open an Issue, share a critique, or reach out on LinkedIn.

*Craft should speak louder than packaging.*
