# CLAUDE.md - GPT-Powered Web Scraper

**Actor**: GPT-Powered Web Scraper (Slot 4)
**Score**: 7/10
**Revenue Target**: $800-$1,400/month
**Build Timeline**: 1-2 weeks (Week 7-8)

---

## Actor Overview

Natural language web scraping - users describe data to extract ("get all product names and prices"), GPT-4 Vision intelligently extracts data from screenshots.

**Key Differentiation**:
- **Natural language scraping** - No CSS selectors needed
- **Visual understanding** - GPT-4 Vision handles complex layouts
- **No code required** - Users describe, AI extracts
- **Adaptive** - Works on sites that change layouts frequently

**Challenge Context**: Part of Apify $1M Challenge
- Main repo: `/Users/rz/local-dev/apify-1m-challenge/`
- Build plan: `/Users/rz/local-dev/apify-1m-challenge/docs/guides/BUILD-PLAN.md`

---

## Technical Architecture

### Core Technology Stack
- **Language**: Python
- **Scraping**: Playwright for Python
- **AI**: OpenAI GPT-4 Vision API
- **Framework**: Apify SDK (Python)

### Repository Structure
```
~/local-dev/actors/gpt-web-scraper/
├── src/
│   ├── main.py              # Apify Actor entry
│   ├── scraper.py           # Playwright navigation
│   ├── gpt_extractor.py     # GPT-4 Vision extraction
│   └── schema_generator.py  # Dynamic JSON schema
├── .actor/
│   └── actor.json
├── INPUT_SCHEMA.json
├── OUTPUT_SCHEMA.json
├── README.md
├── requirements.txt
└── CLAUDE.md
```

### Core Workflow
1. User provides URL + natural language prompt
2. Actor navigates to page (Playwright)
3. Capture screenshot + HTML
4. Send to GPT-4 Vision with extraction prompt
5. Parse GPT response → structured JSON
6. Handle pagination if needed

---

## Development Workflow

### Phase 1: Setup (Day 1-2)
1. **Install dependencies**:
   ```bash
   cd ~/local-dev/actors/gpt-web-scraper
   pip install apify playwright openai
   playwright install
   ```

2. **Get OpenAI API key**:
   - Sign up: https://platform.openai.com
   - Create API key
   - Store in Apify secrets

3. **Test Playwright**:
   - Navigate to test site
   - Capture screenshot
   - Verify browser automation works

### Phase 2: Core Development (Day 3-5)
1. **Implement `scraper.py`**:
   - Navigate to URL
   - Wait for page load
   - Capture full-page screenshot
   - Extract HTML (for context)

2. **Implement `gpt_extractor.py`**:
   - Send screenshot + prompt to GPT-4 Vision
   - Parse JSON response
   - Handle extraction failures (retry logic)

3. **Implement pagination**:
   - Detect "next page" buttons
   - Navigate and extract iteratively

### Phase 3: Intelligence Layer (Day 6-9)
1. **Schema inference**:
   - GPT generates JSON schema from user description
   - Validate extracted data matches schema

2. **Data validation**:
   - Ensure completeness (all fields extracted)
   - Type checking (prices are numbers, etc.)

3. **Cost optimization**:
   - Cache results for same URL
   - Minimize GPT-4 Vision calls (expensive)

### Phase 4: Testing (Day 10-12)
**Test sites**:
- E-commerce (products, prices)
- Business directories (listings)
- News sites (articles, headlines)
- Tables and grids (structured data)

**Edge cases**:
- JavaScript-heavy sites
- Infinite scroll
- Anti-scraping measures (CAPTCHA)

### Phase 5: Documentation (Day 13-14)
**README sections**:
1. **Natural language examples**:
   - "Get product names and prices from this page"
   - "Extract all business listings with phone numbers"
2. **Supported use cases**
3. **Pricing** (GPT-4 Vision costs)
4. **Limitations** (CAPTCHA, login walls)

---

## Quality Score Requirements

**Target**: 68+ (minimum 65)

**Checklist**:
- [ ] 5+ natural language examples
- [ ] Demo video showing extraction
- [ ] Clear pricing breakdown
- [ ] Error handling guide
- [ ] Limitations documented

---

## Success Metrics

**Week 8**: 100-200 MAU
**Month 4**: 400-700 MAU ($800-1,400/month)

---

## Key Challenges & Solutions

### Challenge 1: GPT-4 Vision cost ($0.01/image)
**Solution**: Cache results, optimize image quality, fallback to GPT-4o-mini

### Challenge 2: Extraction reliability
**Solution**: Retry logic, validation, human-in-the-loop option

### Challenge 3: Anti-scraping
**Solution**: Stealth mode, proxy rotation (Apify proxy pool)

---

## Related Resources

- OpenAI Vision API: https://platform.openai.com/docs/guides/vision
- Playwright Python: https://playwright.dev/python
- Main Build Plan: `/Users/rz/local-dev/apify-1m-challenge/docs/guides/BUILD-PLAN.md`

---

**Current Phase**: Ready (Week 7-8)
**Last Updated**: November 15, 2025
