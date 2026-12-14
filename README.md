## Moises Centeno

Software developer working in TypeScript, Node.js and Python. I build document-generation tooling, browser-automation agents and LLM pipelines for operations-heavy businesses.

### Open source

**[pdf-template-fill](https://github.com/moisescenteno21/pdf-template-fill)**: TypeScript library and CLI on pdf-lib for filling PDF templates.
- Fills AcroForm fields (text, checkbox, dropdown, radio, option list) or draws into coordinate boxes on flat PDFs from a JSON layout
- Fits text by measured glyph width, steps the font size down to a floor, then truncates with an ellipsis
- Returns a per-field report (filled, missing, unused, shrunk, truncated) so nothing fails silently
- ESM, typed, no native dependencies; node:test suite with CI on Node 18, 20 and 22

### Other work

- **PO reconciliation agents:** browser-automation agents that match work orders to purchase orders across builder supply portals by price, site, lot and work type. They commit only exact matches and queue ambiguous ones for human review.
- **Multi-model estimating pipeline (pilot):** two-model scope analysis with a reconciliation pass, deterministic pricing rules, and protected PDF/Excel output.
- **LLM classification API:** FastAPI service with Pydantic validation, SQLAlchemy/SQLite persistence and a Claude API client.

### Stack

TypeScript · Node.js · Python · FastAPI · Next.js · React · Tailwind CSS · pdf-lib · SQLAlchemy · SQLite · AWS · GitHub Actions

### Contact

moecenteno12347@gmail.com · [moisescenteno21.github.io](https://moisescenteno21.github.io)
