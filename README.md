# Prospect Research Kit

A reusable AI-agent skill for finding and qualifying prospective **business customers**. Bring your own offer, market, and target profile. No service accounts, API keys, industry-specific dependencies, or live contact lists are included.

## Try it

Give your agent [SKILL.md](SKILL.md) and [PLAYBOOKS.md](PLAYBOOKS.md), or give it this repository and ask it to read both. If your agent supports reusable skills, copy SKILL.md, PLAYBOOKS.md, WHY-NOW.md, EXAMPLE.md, and prospects-template.csv together into a skill folder named `prospect-research-kit`. The tracker file is needed only for CSV-shaped output; keep actual leads outside the repository. The agent needs permitted web search or browser access for live research; without it, it can still build the search plan and evaluate evidence you supply.

> Use this kit to find eight independent commercial cleaning companies in three midsize Ontario cities for an inventory-tracking product. Prioritize companies that advertise multiple service lines or operate multiple teams. Exclude franchises. Start with Google Search and Maps, then check Meta Ad Library for recent promotion signals. Return a shortlist with evidence, unknowns, and duplicates. Research only; do not contact anyone.

For a first run, pick 5–10 leads and 3–5 markets. A human should be able to open every evidence URL and understand why a lead made the shortlist.

For a timing-focused search, add: “Prioritize leads with a verified recent change or an open procurement notice. Explain why each lead is timely.”

## What's included

- [SKILL.md](SKILL.md): the agent's operating instructions and output contract
- [PLAYBOOKS.md](PLAYBOOKS.md): discovery channels, query patterns, and the qualification rubric
- [WHY-NOW.md](WHY-NOW.md): public tenders, store openings, launches, hiring, and other timely signals
- [EXAMPLE.md](EXAMPLE.md): a fictional worked example and expected decisions
- [prospects-template.csv](prospects-template.csv): a blank lead tracker for private use

This kit does not scrape platforms, send or schedule messages, or modify a CRM. Discovery is not outreach permission. Keep actual leads, source screenshots, credentials, and trackers out of the public repo.

Platform references: [Google Search](https://support.google.com/websearch/answer/2466433?hl=en), [Google Maps](https://support.google.com/maps/answer/3092445?hl=en), [Instagram ads](https://secure.facebook.com/business/ads/instagram-ad), and [Meta Ad Library](https://www.facebook.com/ads/library/).
