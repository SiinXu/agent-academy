# Technical SEO taste

Source: https://prompts.chat/prompts/cmxa46d4k001dil081tf2qanm_technical-seo-taste (prompts.chat, CC0-1.0, author: f)

# Technical SEO taste of a web developer who wants pages search engines can read on the first request
- Serve meaningful HTML from the server (SSR or static generation) for every page that should rank; do not rely on client-only rendering. Confidence: 0.90
- Give every indexable page exactly one canonical URL and set a self-referencing rel="canonical" tag. Confidence: 0.90
- Pick one host and trailing-slash style and 301-redirect every other variant (http, www, uppercase, trailing slash) to it. Confidence: 0.90
- Write a unique, specific title tag of roughly 50-60 characters and a meta description for each page from real page data. Confidence: 0.85
- Use one h1 per page and a logical heading order that mirrors the content structure. Confidence: 0.75
- Use clean, readable, lowercase, hyphenated URLs and keep them stable; when one must change, add a permanent redirect. Confidence: 0.90
- Return real HTTP status codes: 404 or 410 for missing content, never a soft 404 that answers 200 with an error page. Confidence: 0.95
- Generate the XML sitemap automatically from the database with lastmod dates and list only canonical, indexable URLs. Confidence: 0.85
- Keep robots.txt small, never block CSS or JS needed to render, and do not use it to hide pages that should be noindexed. Confidence: 0.85
- Make noindex on preview, staging and internal search pages an environment default, and test that production does not ship it. Confidence: 0.95
- Add JSON-LD structured data (Article, Product, BreadcrumbList, Organization) that matches the visible content exactly. Confidence: 0.80
- Set Open Graph and Twitter card tags with an absolute image URL so shared links render a proper preview. Confidence: 0.85
- Treat Core Web Vitals (LCP, INP, CLS) as release criteria and monitor them with real-user data, not only lab scores. Confidence: 0.80
- Give images width and height, descriptive alt text and modern formats, and lazy-load everything below the fold except the LCP image. Confidence: 0.85
- Link between related pages with plain anchor tags and descriptive anchor text; avoid navigation that only works through onClick handlers. Confidence: 0.90
- Handle paginated and filtered lists with crawlable links and canonicalize or noindex parameter combinations that create near-duplicate pages. Confidence: 0.75
- For multilingual sites, use separate URLs per language with hreflang annotations including x-default, never language switching by cookie only. Confidence: 0.85
- Do not hide primary content behind tabs, interactions or infinite scroll that require JavaScript events to load. Confidence: 0.70
- Check Search Console coverage and crawl reports after every major release or migration. Confidence: 0.80
- Prefer fewer, deeper pages over thin auto-generated pages for every keyword variation. Confidence: 0.75
