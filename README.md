# Payment Change Compiler

A deterministic rules engine that compiles a proposed cross-border payout into a traceable readiness verdict — instead of an LLM guessing what might matter, a fixed, versioned rule set decides, and every finding cites the exact rule that raised it.

**[Live demo →](https://avikcincy-sanju.github.io/payment-change-compiler/)** (live once GitHub Pages is enabled — see Hosting section below)

## What this is

This repo contains two things:

- `index.html` — a standalone, dependency-light front end that runs the core-plus-context decision engine entirely client-side. No backend, no build step. Open the file directly or host it on GitHub Pages.
- The same rule logic, tested, lives in a separate Python reference implementation (`pcp_core_and_context.py`) — the front end mirrors it, rule ID for rule ID, so the JavaScript here isn't a separate invented tool, it's a browser-native view of the same decision engine.

## The architecture

```
Universal FX core (currency, ownership, rate timing, refunds, reconciliation)
                    +
Relationship-specific context (marketplace seller / B2B supplier / contractor payroll)
                    +
Regulatory & compliance review (jurisdiction-scoped, never self-certified)
                    =
A compiled readiness verdict: Blocked · Conditionally ready · Ready for approval
```

The core rule doesn't know or care who's receiving the money. The context layer adds only what's genuinely different about that relationship — a marketplace seller needs rate disclosure, a B2B supplier needs contracted payment terms, a contractor needs worker classification and tax withholding confirmed. Nothing is duplicated between layers.

## What this deliberately is *not*

- **Not payment execution.** This doesn't move money or integrate with any payment provider. Providers like Stripe or Adyen already solve "can I technically send money into this corridor" — this tool answers a different question: what does *your organization* need to decide before turning that capability on.
- **Not an AI decision-maker.** There is no language model anywhere in the decision logic. AI's role in the full design is narrower and sits at the edges — turning a plain-English request into structured input, and turning findings into a narrative report — neither of which is wired into this static demo. What you're running here is the deterministic core itself.
- **Not comprehensive regulatory research.** Only two jurisdictions (China, India) carry real, sourced regulatory notes. Every other jurisdiction is honestly labeled as unresearched rather than silently treated as low-risk.
- **Not defended against DOM tampering.** Form values are trusted as entered through the UI. Someone deliberately editing the page's DOM or JavaScript state could force an unrecognized value into a field and get an inconsistent result. This is out of scope for a client-side research demo with no server and nothing at risk on the other end — it's a correctness nicety, not a security boundary, and isn't worth the added complexity of a centralized validation layer for what this tool is.
- **Not a claim of uniqueness.** This is a differentiated combination of ideas, not a claim that nothing like it exists anywhere. Adjacent tools exist in flow-of-funds mapping, enterprise architecture, and regulatory-change management — none do this exact combination publicly, as far as this project's research could establish, but that's a bounded claim, not an absolute one.

## Hosting this yourself

1. Push this folder's contents to [avikcincy-sanju/payment-change-compiler](https://github.com/avikcincy-sanju/payment-change-compiler).
2. In the repo's Settings → Pages, set the source to your default branch, root folder.
3. GitHub will publish it at `https://avikcincy-sanju.github.io/payment-change-compiler/`.

No build step, no dependencies to install — it's a single HTML file with inline CSS and JavaScript, plus two Google Fonts loaded from CDN.

## License

MIT — do whatever you'd like with it.
