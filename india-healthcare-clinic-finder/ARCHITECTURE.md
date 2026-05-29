# Architecture — India Healthcare Clinic Finder

Technical evolution from v1 to v8. Every failure documented with root cause and fix.

---

## The problem statement

A freelance client needed verified data on independent medical clinics across Indian cities — 26 specialties per city: clinic name, doctor name, direct phone number, GPS location, WhatsApp availability.

Manual research was taking days per city. Requirements were strict:
- Exclude all corporate chains (Apollo, KIMS, Manipal, Fortis, 20+ others)
- Exclude all government hospitals and medical colleges
- Only include clinics with verified online presence
- No IVR or call-centre numbers — direct lines only
- Deduplicate by phone number and clinic name
- Label multi-branch doctors as Branch 1 / Branch 2

---

## v1 — Static web scraper

### Approach
`requests` + `BeautifulSoup` targeting Practo, JustDial, Lybrate directly.

### What failed

**Specialty slug mismatch → 404 errors**
Practo uses internal slug naming (`gastroenterologist`) that doesn't match plain English category names (`digestive-system`). Every URL constructed from the specialty name returned 404.

**JavaScript-rendered content → 0 results**
JustDial and Google Maps render all listings via JavaScript after the initial page load. `requests` receives only the raw HTML shell — no clinic data is present in it. A static scraper is architecturally unable to reach this content.

**JustDial blocking scrapers**
Consistent HTTP 403 responses or timeouts exceeding 15 seconds even with browser-spoofed headers.

**Outcome:** 0 records from most sources. The scraper could not reach the data regardless of configuration.

---

## v2 — Scraper + Ollama (local LLM)

### Approach
Added Ollama (local open-source LLM) to fill gaps when scraping returned 0 results.

### The critical failure — hallucination

When scraping returned 0, Ollama generated clinic records from training memory. The output looked completely legitimate — clinic names, phone numbers, GPS coordinates, star ratings, review counts. Manual verification revealed every single record was fabricated.

- Phone numbers didn't exist or belonged to unrelated businesses
- Clinic names had never operated at those addresses
- GPS coordinates were plausible-sounding but invented
- Star ratings and review counts were made up

**Root cause:** Ollama is a *generative* model. It produces statistically plausible text from training data. It has no live web access. Asking it "what clinics exist in Rourkela right now" produces confident-sounding fiction.

**The architectural mistake:** Using a generative model as a data retrieval tool. These are fundamentally different jobs.

**Outcome:** 9 Lybrate records collapsed to 1 after deduplication (Lybrate's own website name had been recorded as a clinic entry). All others fabricated. The entire output was unusable.

---

## v3 — Claude API with live web search

### The insight
The two jobs needed to be separated:
- **Retrieval** — finding real clinics on the live web right now
- **Formatting** — structuring results into a clean, consistent table

Ollama could only do formatting. Claude API with the web search tool does both: it searches Google Maps, JustDial, Practo, and Lybrate live in real time, applies the exclusion and formatting rules, and returns structured output sourced from verified data.

### What worked
Real clinic names, real phone numbers, GPS coordinates, review counts, correct chain exclusions — matching manual research quality for the first time.

### What failed

**Deprecated model string → HTTP 400 on every call**
The model identifier used in the API call had been deprecated. Every single API call returned HTTP 400. All 19 specialties failed silently — the tool appeared to run successfully, and an Excel file was saved, but it was completely empty.

---

## v4 — Fixed model + error handling

### Fixes
- Model string updated to current supported version
- Fallback mode added for when the web search tool is unavailable on the account tier
- API key validation logic corrected (was comparing against the wrong placeholder value)

### What failed

**API key exposed in source file**
The real API key was pasted directly into the source code, which was then uploaded to a shared location. The key was deleted and regenerated immediately on discovery.

**Script auto-ran on every launch**
The run command had been left uncommented — all 19 specialties executed immediately every time the file was opened for editing, consuming API credits unintentionally.

**Output files saving to unpredictable location**
Without an explicit folder path, Python saves files relative to wherever the terminal's current directory points — which varies depending on how the script is launched. Files were being created in unlocatable system folders.

---

## v5 — Better prompt + formatted Excel output

### Fixes
- Prompt rewritten with an explicit record count target — previous version was too conservative and returned only 2–3 records when 10–15 existed
- `max_tokens` raised from 4,000 to 8,000 to allow full result sets
- Excel output fully formatted: colour-coded headers, alternating row fills, auto-width columns, frozen header row
- Master sheet added combining all specialties into one view
- Script-relative output path so the Excel file always saves next to the script regardless of how it is launched
- Diagnostic function added to test API connection, web search access, and file saving before any real research run

### What failed

**Single-specialty searches never saved to Excel**
The single-search function called Claude and printed the result to the terminal, but never called the save function. The full-city function called save correctly — and the diagnostic used it directly — so this bug was hidden across multiple test runs. Single searches printed results to screen and discarded them.

---

## v6 — Fixed save path + landline normalisation

### Fixes
- Single-search function now calls the save function automatically
- Robust output path added with fallback to Desktop if the script is run from a system or temp directory
- Output folder path printed at startup and during save so the file location is always visible
- Landline numbers with STD codes normalised to consistent format alongside mobiles

### What failed — discovered through manual cross-check

Running a manual spot-check of the output against Google Maps and JustDial revealed four categories of data quality failures:

**1. Corporate chain doctor passing the exclusion filter**
A doctor was listed as an independent ophthalmologist and passed the name-based exclusion check — his name contained no chain keywords. But his address was an Apollo Hospitals OPD suite, and his only listed number was the Apollo IVR line. The exclusion logic was checking clinic names only, not addresses or phone number patterns.

**2. Fraud clinic included in output**
One clinic had multiple reviews reading: *"FRAUD! Worst doctor ever — provided false report"* and *"ruined my father's eyes forever."* The prompt instructed Claude to include anything with any reviews — it did not instruct Claude to read the review content. High-volume negative reviews were being treated the same as high-volume positive ones.

**3. Conflicting phone numbers not resolved**
One clinic appeared with different numbers on Google Maps and JustDial. No rule existed for which source to trust, so the result was unpredictable.

**4. Same phone number under two different clinic names**
Two clinics had different names but an identical phone number. Name-based deduplication did not catch this — only phone-based deduplication would have.

**5. Missing clinics — neighbourhood-only listings**
Five highly-rated clinics were not found in any city-wide search. They only appeared when searching by specific neighbourhood names. A city-wide query is insufficient for complete coverage.

---

## v7 — Chain detection + fraud filter + locality search

### Fixes

**Fix 1 — IVR phone number pattern detection**
Specific IVR prefixes associated with major chains are now checked against every listed number. If a clinic's only number matches a known IVR pattern, it is excluded regardless of how the clinic name appears.

**Fix 2 — Address-level chain detection**
The exclusion check now covers the address field in addition to the clinic name. A doctor listed under their own name at an Apollo OPD address is now correctly excluded.

**Fix 3 — Fraud review content detection**
Claude is now instructed to read the text of reviews, not just confirm that reviews exist. Specific language patterns indicating fraud, malpractice, or serious harm trigger exclusion, and the specific review quote is recorded in the notes for the client's reference.

**Fix 4 — Conflicting number resolution**
When sources disagree on a phone number, the Google Maps listing is used as the trusted source (most frequently updated), and the record is flagged for manual verification.

**Fix 5 — 5-layer locality search**
Search now runs in five sequential layers: city-wide main search, each sub-specialty searched separately, each known local area / neighbourhood searched individually, Practo and Lybrate doctor listing pages, and nearby areas if results remain below the target count. This recovers clinics that only appear under neighbourhood names and would be missed by any city-wide query.

### What failed — discovered through manual cross-check with client data

After running v7 across multiple cities (Bhubaneswar, Cuttack, Puri, Rourkela, Sambalpur), a category overlap issue was identified when comparing Head/Brain and Nerves (Whole Body) outputs side by side:

**1. Head/Brain and Nerves (Whole Body) returning the same records**
Both categories used `"neurologist"` as the primary search term. Claude returned the same neurosurgeons and neurologists in both categories — creating duplicate records across sheets.

**2. Psychiatrists placed in the wrong category**
`"psychiatrist"` was listed as a sub-term under `Head/Brain`. This caused psychiatrists to appear in the neurology sheet instead of `Mental Health / Counselling` where they belong clinically.

**3. Epilepsy and Parkinson's clinics in the wrong category**
`"epilepsy clinic"` and `"Parkinson's clinic"` were sub-terms under `Nerves (Whole Body)`. These are diagnostic neurology conditions that belong in `Head/Brain`, not in a physiotherapy/rehabilitation sheet.

**4. No boundary rules between overlapping categories**
The prompt had no instruction telling Claude what to *exclude* from a category based on what belongs in a neighbouring one. Without this, overlap between Head/Brain, Nerves, Mental Health, Muscles & Rehab, and Spine & Bones was unpredictable.

**5. Only Rourkela had locality-level search**
The `city_localities` dictionary only contained Rourkela's neighbourhood names. Bhubaneswar, Cuttack, Puri, and Sambalpur all fell back to a single city-wide query — missing clinics that only appear under neighbourhood searches.

---

## v8 — Category boundary rules + corrected specialization definitions (current)

### Fixes

**Fix 1 — Separated Head/Brain and Nerves search terms**
`Head/Brain` now searches for `"neurologist neurosurgeon brain clinic"` — focused on diagnostic doctors only.
`Nerves (Whole Body)` now searches for `"neuro physiotherapy nerve rehabilitation clinic"` — focused on rehabilitation providers only. The word `"neurologist"` was removed from the Nerves search entirely.

**Fix 2 — Psychiatrist moved to correct category**
`"psychiatrist"` removed from `Head/Brain` sub-terms and correctly placed under `Mental Health / Counselling`. This ensures psychiatrists no longer appear in the neurology sheet.

**Fix 3 — Epilepsy and Parkinson's moved to correct category**
`"epilepsy clinic"` and `"Parkinson's clinic"` removed from `Nerves (Whole Body)` sub-terms and correctly placed under `Head/Brain`. These are diagnostic neurology conditions, not physiotherapy categories.

**Fix 4 — Cross-category boundary rules injected into every prompt**
A new `CATEGORY_BOUNDARIES` dictionary defines, for each specialty with overlap risk, exactly what should be included and what must be excluded — with explicit references to which other category the excluded items belong to:

```
FOR "Head/Brain":
  INCLUDE: Neurologists, Neurosurgeons, Stroke specialists, Epileptologists
  EXCLUDE: Physiotherapy clinics (→ Muscles & Rehab)
           Neuro-physiotherapy (→ Nerves Whole Body)
           Psychiatrists (→ Mental Health)

FOR "Nerves (Whole Body)":
  INCLUDE: Neuro-physiotherapy, Nerve rehab, EMG/EEG centres, Sciatica clinics
  EXCLUDE: Neurologists, Neurosurgeons (→ Head/Brain)
           Psychiatrists (→ Mental Health)
```

These rules are injected into the prompt as STEP 2B for the five categories where overlap is most likely: Head/Brain, Nerves (Whole Body), Mental Health / Counselling, Muscles & Rehabilitation, and Spine & Bones.

**Fix 5 — All 5 cities now have locality-level search**
The `city_localities` dictionary now includes neighbourhood lists for all five target cities:
- Rourkela: Civil Township, Udit Nagar, Chhend Colony, Koel Nagar, Panposh, Sector 19, and others
- Bhubaneswar: Saheed Nagar, Chandrasekharpur, Khandagiri, Patia, Nayapalli, IRC Village, and others
- Cuttack: CDA Sector 6, CDA Sector 9, Ranihat, Mangalabag, Mahanadi Vihar, Badambadi, and others
- Sambalpur: Budharaja, Ainthapali, Modipada, Khetrajpur, Dalaipara, Sakhipara, Burla, and others
- Puri: Grand Road, VIP Road, Balighat, Sarbodaya Nagar, Penthakata, Chakra Tirtha Road, and others

**Fix 6 — Model updated to latest version**
`claude-sonnet-4-5` updated to `claude-sonnet-4-20250514` — the current supported model string.

---

## Complete version history

| Version | Key issue | Root cause | Fix applied |
|---|---|---|---|
| v1 | 0 records returned | JS-rendered pages; scraper receives empty HTML shell | Replaced scraper with AI-powered retrieval |
| v2 | Fabricated clinic data | Generative model used as retrieval tool | Replaced Ollama with Claude API + web search |
| v3 | Empty Excel output | Deprecated model string → HTTP 400 | Updated to current supported model |
| v4 | API key exposed; files unlocatable | Key in source code; no explicit output path | Environment variable; `__file__`-based path |
| v5 | Single searches never saved | Save function not called in single-search path | Added save call to single-search function |
| v5 | 2 records instead of 10+ | Prompt too conservative; token limit too low | Explicit record target; raised max_tokens |
| v6 | Chain doctor passed filter | Name-only exclusion; no address or number check | Address check + IVR number pattern detection |
| v6 | Fraud clinic in output | Prompt checked review existence, not content | Fraud keyword detection on review text |
| v6 | Conflicting numbers unresolved | No source priority rule | Google Maps = preferred source; flag conflicts |
| v6 | Duplicate phone, different names | Name-based dedup only | Explicit phone number deduplication |
| v6 | 5 highly-rated clinics missing | City-wide search only | 5-layer locality search |
| v7 | Landline numbers unformatted | Normaliser handled mobiles only | STD code detection and formatting added |
| v7 | Head/Brain and Nerves returning same records | Both categories searched "neurologist" | Separated search terms by clinical role |
| v7 | Psychiatrists in neurology sheet | Wrong sub-terms in Head/Brain | Moved psychiatrist to Mental Health |
| v7 | Epilepsy/Parkinson's in rehab sheet | Wrong sub-terms in Nerves | Moved to Head/Brain sub-terms |
| v7 | No boundary rules between overlapping categories | Prompt had no cross-category exclusions | CATEGORY_BOUNDARIES dict + STEP 2B in prompt |
| v7 | Only Rourkela had locality search | city_localities dict had one city only | All 5 cities added with neighbourhood lists |
| **v8** | **All above** | **See fixes 1–6** | **Current working version** |

---

## Lessons learned

1. **Generative ≠ retrieval.** A model that generates plausible text and a tool that retrieves real facts are fundamentally different. Choosing the wrong one produces output that looks correct and is entirely wrong.

2. **Deprecation warnings are breaking errors.** One ignored warning caused 19 specialties to silently fail and export a clean-looking but completely empty file.

3. **Chain detection needs three checks.** Clinic name, address text, and phone number pattern. Any one of the three alone is insufficient.

4. **Ratings do not reveal fraud.** A 3.5★ average hides *"FRAUD — provided false report"* in the review text. The number is not a substitute for reading the content.

5. **Locality search recovers missing records.** Clinics with no city-wide web presence but strong neighbourhood presence are invisible to any city-level query.

6. **API keys in source files will be exposed.** Rotate immediately. Environment variables are the only safe approach.

7. **Self-diagnosing tools save debugging time.** A single diagnostic function that tests the API connection, web search access, and file saving identified the cause of failures in seconds across multiple development cycles.

8. **Always cross-check a sample manually.** Comparing 20 output records against Google Maps and JustDial directly found the fraud clinic, the Apollo chain doctor, and 5 missing records that automated checks alone would not have caught.

9. **Category overlap needs explicit prompt rules.** Medically adjacent categories (neurology vs neuro-physiotherapy, physiotherapy vs orthopaedics) will bleed into each other unless the prompt explicitly defines inclusion and exclusion boundaries for each. Search terms alone are insufficient.

10. **Locality coverage must be added for every city at the start.** Adding one city's neighbourhoods and forgetting others means inconsistent record counts across the database — some cities will always be under-researched.
