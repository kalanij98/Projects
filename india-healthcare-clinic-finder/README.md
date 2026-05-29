# India Healthcare Clinic Finder

**Freelance project · Python · Claude API · AI-powered web research**

> Automates days of manual medical directory research into a single command — verified clinic data across 26 specialties, exported to a formatted Excel file.

---

## The problem

A client needed a verified database of independent medical clinics across Indian cities — 26 specialties per city, with:
- Clinic name and specialty type
- Doctor / decision maker name
- Verified direct phone number (not IVR / call-centre)
- GPS location / area
- WhatsApp availability

Manual research across JustDial, Practo, Google Maps, Lybrate, and Yappe.in was taking days per city. Corporate chains and government hospitals had to be excluded. Duplicate entries had to be removed. Phone numbers had to be verified as real direct lines, not switchboards.

---

## The solution (v8 — current)

A Python tool using the **Anthropic Claude API** with live web search that:

1. Takes a city name and specialty as input
2. Searches Google Maps, JustDial, Practo, Lybrate, and Yappe.in via Claude's live web search tool
3. Searches in 5 layers — main city, each sub-specialty, each local area / neighbourhood, Practo/Lybrate doctor listings, and nearby areas
4. Applies exclusion rules — 25+ corporate chains excluded by name AND by address AND by IVR number pattern
5. Reads review content to detect and exclude fraud / malpractice-flagged clinics
6. Deduplicates strictly by phone number and clinic name
7. Labels multi-branch doctors as Branch 1 / Branch 2
8. Normalises all phone numbers — mobiles to `+91 XXX XXX XXXX`, landlines to `+91-0661-XXXXXXX`
9. Flags conflicting numbers across sources with ⚠️ and uses Google Maps as the trusted source
10. Applies **cross-category boundary rules** — prevents neurologists appearing in physiotherapy sheets, psychiatrists appearing in neurology sheets, and other medically adjacent overlaps
11. Saves a formatted, colour-coded Excel file — opens automatically when complete
12. Built-in diagnostic function to verify API key, web search access, and file saving before any real run

---

## Demo

<a href="https://drive.google.com/file/d/1-vs4hLzBVZvE6q4LIp00kdf1NY0cMOxh/view?usp=sharing" target="_blank">
  <img src="https://img.shields.io/badge/Demo%20Video%20%E2%9E%A1%EF%B8%8F-f2d305?logo=googledrive" alt="Watch Demo" height="40" />
</a>

Screen recording showing the tool running end-to-end — from terminal to formatted Excel output.

---

## Sample output

**[→ See SAMPLE_OUTPUT.md](./SAMPLE_OUTPUT.md)** — real output for Muscles & Rehabilitation, Rourkela.

10 verified independent clinics found including:
- `5.0★ / 153 reviews` — Physio Clinic, Basanti Railway Fatak
- `4.9★ / 125 reviews` — The Thera Care (Occupational Therapy)
- `4.8★ / 40 reviews` — Healthcare Physiotherapy Clinic, Udit Nagar

Exclusions documented: Apollo, SAIL Hospital, IGH, Medical College — all with reasons.

---

## How it evolved (v1 → v8)

| Version | Approach | Problem discovered | Outcome |
|---|---|---|---|
| v1 | BeautifulSoup web scraper | JS rendering — 0 results. JustDial blocked | Architecturally unable to reach data |
| v2 | Scraper + Ollama local LLM | Ollama generated fake clinic data from memory | Entire output fabricated — unusable |
| v3 | Claude API + live web search | Deprecated model string → HTTP 400 on every call | Excel saved but completely empty |
| v4 | Fixed model + fallback mode | API key exposed in source file. Files saving to wrong location | Security issue. Files unlocatable |
| v5 | Better prompt + Excel formatting | Save function never called for single-specialty searches | Single searches printed to terminal, never saved |
| v6 | Fixed save path + landline formatting | Fraud clinics included. Chain doctors slipping through by address | Data quality failures |
| v7 | Chain detection by address + IVR pattern + fraud filter + locality search | Head/Brain and Nerves returning same records. Psychiatrists in wrong category. Only one city had locality search | Category overlap across sheets |
| **v8** | **Cross-category boundary rules + corrected specialty definitions + all cities locality search** | — | **Current working version** |

**[→ See ARCHITECTURE.md](./ARCHITECTURE.md)** for the full technical detail of every failure, root cause, and fix.

---

## Tech stack

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| AI / search | Anthropic Claude API with live web search tool |
| Data processing | Pandas |
| Excel output | OpenPyXL — colour-coded headers, alternating rows, frozen pane, auto-width columns, master sheet |
| API key handling | Environment variable — never stored in source code |

---

## What I learned

- **Hallucination vs retrieval** — a generative model produces plausible text; a retrieval tool with web access finds real facts. Not the same thing, and choosing the wrong one for the job produces convincingly wrong output
- **Deprecation warnings are breaking errors** — treating a `DeprecationWarning` as minor caused 19 specialties to silently fail and export an empty Excel file
- **Chain detection needs three checks** — clinic name, address text, and phone number pattern. Name alone lets chain doctors slip through under their own name while listing an Apollo OPD address
- **IVR numbers reliably identify corporate chains** — specific prefix patterns flag Apollo, Medanta, and others even when the clinic name looks independent
- **Fraud detection requires reading review content** — a 3.5★ rating hides *"FRAUD — provided false report"* in the text. Rating alone is not a quality signal
- **Locality-by-locality search recovers missing records** — city-wide queries miss clinics that only appear under neighbourhood names
- **API keys in source files will be exposed** — rotate immediately if this happens; environment variables are the only safe approach
- **Self-diagnosing tools save debugging time** — a single diagnostic function identified rate limit hits, invalid keys, and file-saving failures in seconds across multiple development cycles
- **Category overlap needs explicit prompt rules** — medically adjacent specialties (neurology vs neuro-physiotherapy, orthopaedics vs physiotherapy) will bleed into each other without cross-category boundary instructions in the prompt
- **Locality coverage must be consistent across all cities** — adding one city's neighbourhoods and omitting others produces uneven record counts across the database

---

## Source code

This repository is a portfolio showcase. Source code is maintained privately.

For access or freelance enquiries: [kalanij98](https://github.com/kalanij98)

---

## License

MIT © 2026 [Kalani Chathuri Jayawardena Godigamuwa](https://github.com/kalanij98)

This project is open for learning and reference. If you use or adapt this work, please credit the original author.
