# Complete Implementation Guide: AEO and GEO
## All the necessary changes beyond HTML

---

## PART 1 — HTML Best Practices Checklist

### Inside the `<head>`

1. **Title tag formatted as a question**
   Write the title as a question your client would ask an AI.
   Instead of "Accounting for MEI", use "What does a MEI need to know about accounting?"

2. **Meta description with a direct answer**
   The description should answer the title's question in 1 or 2 sentences. Avoid calls to action like "contact us". AIs use this field as a summary snippet.

3. **Author meta tag with name and role**
   Add `<meta name="author" content="Name, Role">`. Content without an identifiable author is treated with less trust by LLMs.

4. **Publication and last-modified dates**
   Include `<meta name="date">` and `<meta name="last-modified">`. Undated content is treated as potentially outdated and is cited less often.

5. **Meta robots with extended parameters**
   Use `max-snippet:-1` and `max-image-preview:large` to ensure AIs can crawl the full content, not just a limited snippet.

6. **Open Graph (og:title, og:description, og:type, article:published_time)**
   Bing Chat, LinkedIn AI, and other tools that index social networks use Open Graph data to enrich generated responses.

7. **Schema Markup — Article**
   Identifies the author, publication date, and topic of the content in a structured format that the AI reads before any CSS or visual layout.

8. **Schema Markup — FAQPage**
   Marks each question and answer on the site with Schema.org's Question/Answer type. This is the most direct element for citation: AIs extract each Q&A and use them as the basis for the answer.

9. **Schema Markup — HowTo**
   Marks tutorials with numbered steps. Perplexity and Google AI Overviews display steps as a list directly in the answer to the user.

10. **Schema Markup — Organization**
    Registers the company's credentials (name, founding year, presence on other platforms) so that AIs recognize the site as a source with a verifiable identity.

---

### Inside the `<body>`

11. **A single H1 with the main question of the page**
    Each page should have a single H1 that mirrors the title tag. AIs use the H1 to understand what the page is about before reading the rest.

12. **TL;DR (summary) in the first paragraph**
    Answer the main question right at the beginning of the page. Language models prioritize the start of the content when generating responses. If the answer is buried in the fifth paragraph, it won't be extracted.

13. **Visible update date marked with the `<time>` tag**
    Use `<time datetime="2025-06-28">June 28, 2025</time>` in the body of the page. AIs validate the consistency between the date in the HTML and in the metadata.

14. **H2 and H3 formatted as questions for each section**
    Each subheading should be a question the user would ask. "How much does an accountant cost for a MEI?" works. "Price Table" does not work for AEO.

15. **Ordered lists for steps and procedures**
    Use `<ol>` whenever there is a sequence. AIs identify ordered lists as procedures and extract them more frequently than plain text.

16. **Tables with a descriptive `<caption>`**
    Comparison tables are the most frequently cited element by AIs. The `<caption>` attribute is the "legend" the AI reads to understand what the table represents. Do not omit it.

17. **Data and statistics with explicitly cited sources in the text**
    Whenever you cite a number, indicate the origin: "According to data from the Federal Revenue (2024)...". Data without a source is ignored or used without credit to your site.

18. **FAQ marked in the HTML with Schema.org Microdata**
    In addition to the JSON-LD in the `<head>`, mark the FAQ section in the body with `itemscope itemtype="https://schema.org/FAQPage"`. AIs validate the consistency between both sources.

19. **References section with links to primary sources**
    Articles with verifiable references (links to official government sites, scientific publications, market reports) have higher credibility in language models.

---

## PART 2 — Changes Outside the HTML

### 📄 robots.txt — The entry gate for AIs

This is the most critical and frequently ignored change. Without permission in the robots.txt, none of the HTML or schema practices work: the bots simply don't reach the content.

```
# Traditional search bots (keep)
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

# ✅ NEW: AI Search Bots
User-agent: GPTBot
Allow: /

User-agent: Claude-Web
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: cohere-ai
Allow: /

User-agent: anthropic-ai
Allow: /

# ✅ If you want to block training but allow citation in searches:
# (Specific for OpenAI — separates indexing from training)
User-agent: GPTBot
Disallow: /private-data/
Allow: /
```

> ⚠️ Note: Many CMS (WordPress, Webflow, Shopify) generate a default robots.txt
> that does not mention these new bots. Check yours at:
> https://yourwebsite.com/robots.txt

---

### 🗺️ sitemap.xml — Map for crawlers

AI bots follow the sitemap.xml to discover pages. An outdated sitemap causes new pages to be ignored for weeks.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yourwebsite.com/accounting-mei-guide</loc>
    <!-- ✅ lastmod is essential: indicates when the content was updated -->
    <lastmod>2025-06-28</lastmod>
    <!-- ✅ changefreq helps bots decide how often to revisit -->
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
</urlset>
```

Additional best practices:
- Submit the sitemap to Google Search Console and Bing Webmaster Tools.
- Keep `<lastmod>` updated when content changes.
- Exclude login, cart, and internal pages that have no informational value.

---

### ⚡ Speed and Core Web Vitals — AIs prefer fast sites

Models that index the web in real-time (like Perplexity) have read timeouts. Sites that take more than 3 seconds to load are often ignored or incompletely indexed.

Recommended minimum metrics:
- LCP (Largest Contentful Paint): under 2.5 seconds
- FID / INP (interactivity): under 200ms
- CLS (visual stability): under 0.1

Practical actions:
- Compress images to WebP and use `loading="lazy"` for below-the-fold images.
- Use a CDN (e.g., Cloudflare) to distribute content geographically.
- Enable server caching and minify CSS/JS.

---

### 🔗 Link Building with a focus on editorial citation

For GEO, the logic changes: it's not just about backlinks. AIs prioritize content that is **mentioned and referenced by other trusted sources**.

What to do:
- Write articles in partnership with portals in your industry that link back to your original content.
- Publish proprietary data (surveys, reports) that other sites cite as a source.
- Maintain a consistent presence on platforms that AIs index: LinkedIn, Wikipedia (if applicable), industry association portals.

> Relevant data: 84% of citations generated by AIs come from third-party
> editorial content referencing the original site — not the site itself.
> (Reporter Outreach, 2025)

---

### 🧩 Consistency of Online Identity (Entity Building)

AIs recognize brands by "entity" — a set of consistent information spread across the web proving the company exists and is trustworthy.

What to ensure:
- The company name, address, and phone number (NAP) must be identical on the website, Google Business Profile, LinkedIn, and any directory listings.
- Claim your profile on the Google Knowledge Panel.
- Maintain an "About Us" page with detailed info on the founder, history, and area of expertise — AIs use this page to validate the organization's identity.

---

### 📊 Monitoring — How to know if it's working

Unlike traditional SEO (which has trackable rankings), GEO requires a manual and continuous monitoring approach.

Practical methods:
1. Ask questions directly in ChatGPT, Perplexity, and Gemini about topics in your market and check if your site is cited.
2. Use the search operator in Google: `site:yourdomain.com` to see which pages were recently indexed.
3. Set up Google Alerts with your company name and main products.
4. Track referral traffic in Google Analytics 4 to see if clicks from AI sources are growing.

---

## Summary: Implementation Priorities

| Priority | Action | Impact |
|---|---|---|
| 🔴 Critical | Allow bots in robots.txt | Nothing works without this |
| 🔴 Critical | Add FAQPage schema | Direct citation in AI answers |
| 🟠 High | Update title tags to questions | Semantic alignment with AI queries |
| 🟠 High | Add TL;DR at the start of articles | Easy extraction of main content |
| 🟡 Medium | Publish original data with sources | Citeable and traceable content |
| 🟡 Medium | Update sitemap with correct lastmod | Fast discovery of new content |
| 🟢 Complementary | Entity building (consistent NAP) | Long-term trust in models |
| 🟢 Complementary | Manual monitoring in AIs | Measure results and adjust strategy |
