# Data Tools: clean web data for developers and AI agents

Ready-to-run Python examples for pay-per-use [Apify](https://apify.com/fguiraud) Actors that turn **search trends, news, competitor ads, documents, websites, YouTube, TikTok and Instagram videos and audio** into clean JSON, Markdown, CSV and Excel.

🌐 Website: **https://fernandoguiraud16-coder.github.io/data-tools/**

Each example is a single short script plus a `sample-output.json` from a real cloud run, so you can see exactly what you get before running anything.

![Sample output of the TikTok Transcript Scraper: real results from a cloud run](assets/outputs/output-tiktok-transcript-scraper.png)

## Examples

| Example | What it does | Actor |
|---|---|---|
| [google-trends](examples/google-trends) | Compare terms over time, export to CSV, see rising searches and what's trending now | [Google Trends Scraper](https://apify.com/fguiraud/google-trends-scraper) |
| [google-news](examples/google-news) | Save news articles as Markdown files, or get alerts for new stories only | [Google News Scraper](https://apify.com/fguiraud/google-news-scraper) |
| [google-ads-transparency](examples/google-ads-transparency) | Every Google Search, Display and YouTube ad of a competitor, longest-running first, and alerts for new ads | [Google Ads Transparency Scraper](https://apify.com/fguiraud/google-ads-transparency-scraper) |
| [trends-to-news](examples/trends-to-news) | Find the fastest rising searches on a topic and the news that explains them | Trends + News |
| [pdf-to-markdown](examples/pdf-to-markdown) | PDF, Word, Excel, PowerPoint and scans to Markdown, or to RAG chunks in JSONL | [PDF to Markdown Extractor](https://apify.com/fguiraud/document-to-markdown-tables) |
| [pdf-table-extractor](examples/pdf-table-extractor) | Every table in a PDF to an Excel workbook, one sheet per table | [PDF Table Extractor](https://apify.com/fguiraud/pdf-table-extractor) |
| [tech-stack-whois](examples/tech-stack-whois) | Enrich a list of company domains: CMS, email provider, hosting, age, security grade | [Tech Stack Detector & WHOIS](https://apify.com/fguiraud/website-tech-dns-whois-ssl) |
| [bulk-whois](examples/bulk-whois) | Find available and soon-to-expire domains in a list | [Bulk WHOIS Lookup](https://apify.com/fguiraud/bulk-whois-domain-lookup) |
| [tiktok-transcripts](examples/tiktok-transcripts) | The newest videos of TikTok accounts to a CSV of transcripts, hooks, captions and views, most viewed first | [TikTok Transcript Scraper](https://apify.com/fguiraud/tiktok-transcript-scraper) |
| [audio-transcription](examples/audio-transcription) | Audio or video to text and SRT subtitles, 99 languages | [Audio & Video Transcription](https://apify.com/fguiraud/audio-video-transcriber) |
| [podcast-transcripts](examples/podcast-transcripts) | Transcribe only the new episodes of your favourite podcasts | [Podcast Transcript Scraper](https://apify.com/fguiraud/podcast-transcript-scraper) |
| [youtube-transcripts](examples/youtube-transcripts) | YouTube videos, Shorts, whole channels, playlists and keyword searches to Markdown with timestamps, SRT or text | [YouTube Transcript Scraper](https://apify.com/fguiraud/youtube-transcript-scraper) |
| [Google Hotels guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/google-hotels-api-python/) | Hotel prices per night and total stay for any city and dates, ratings, reviews, amenities; daily price monitor | [Google Hotels Scraper](https://apify.com/fguiraud/google-hotels-scraper) |
| [Google Jobs guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/google-jobs-api-python/) | Job listings from LinkedIn, Indeed and company sites with salary ranges and apply links; alerts for new jobs | [Google Jobs Scraper](https://apify.com/fguiraud/google-jobs-scraper) |
| [LinkedIn & Indeed jobs guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/linkedin-indeed-jobs-api-python/) | Jobs listed on LinkedIn, Indeed, Monster and company career sites in one search, with every apply link | [Job Postings Aggregator](https://apify.com/fguiraud/job-postings-aggregator) |
| [Company contacts guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/company-emails-from-websites/) | Role emails, phones, address and social profiles of companies from their websites, one row per company | [Website Contact Scraper](https://apify.com/fguiraud/website-contact-scraper) |
| [YouTube channel guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/youtube-channel-transcripts/) · [YouTube search guide](https://fernandoguiraud16-coder.github.io/data-tools/guides/youtube-search-transcripts/) | Every video of a channel, or the top videos for a keyword, as transcripts | [YouTube Channel Transcripts](https://apify.com/fguiraud/youtube-channel-transcripts) · [YouTube Search Transcripts](https://apify.com/fguiraud/youtube-search-transcripts) |
| [mcp-agents](examples/mcp-agents) | Use all of these as tools in Claude, Cursor or any MCP client | Apify MCP server |

Also in the family (same engine as Audio & Video Transcription, so the `audio-transcription` example works with them too):

| Actor | What it does |
|---|---|
| [Instagram Reels Transcript Scraper](https://apify.com/fguiraud/instagram-reels-transcript-scraper) | Instagram Reels to text with author, date, likes and comments ($0.006 per Reel) |
| [TikTok Transcript Scraper](https://apify.com/fguiraud/tiktok-transcript-scraper) | TikTok videos or whole accounts to text with views and likes ($0.009 per video) |
| [Facebook Video Transcript Scraper](https://apify.com/fguiraud/facebook-video-transcript-scraper) | Public Facebook videos and Reels to text with author, views, caption and hashtags ($0.009 per video) |
| [Video to Text Transcriber](https://apify.com/fguiraud/video-to-text-transcriber) | TikTok, Instagram, X, Facebook and MP4 links to transcripts and readable subtitles, per minute |
| [SRT Subtitle Generator](https://apify.com/fguiraud/srt-subtitle-generator) | Broadcast-formatted SRT/VTT subtitles (42 characters, 2 lines) |

## More Actors

| Actor | What it does |
|---|---|
| [Google Autocomplete & Keyword Research](https://apify.com/fguiraud/google-keyword-research) | Keyword ideas from Autocomplete, People also ask and related searches, for any country and language ($0.0006 per idea) |
| [PDF Text Extractor](https://apify.com/fguiraud/pdf-text-extractor) | Text per page and metadata from PDFs, with OCR for scans ($0.003 per document) |
| [YouTube Comments Scraper](https://apify.com/fguiraud/youtube-comments-scraper) | Comments and replies of videos, Shorts, channels, playlists or searches, with likes, dates and creator hearts. Only-new-comments mode for monitoring. ($0.0004 per comment) |
| [Cohere Transcribe 2 Nano](https://apify.com/fguiraud/cohere-transcribe) | Audio and video links to text with the open Cohere Transcribe 2 Nano model in 14 languages, with SRT, VTT and word timestamps. ($0.005 per minute) |
| [Google AI Overview Tracker](https://apify.com/fguiraud/ai-overview-brand-tracker) | For each keyword: whether Google shows an AI Overview, its text, the sources it cites and the brands it mentions. Reports changes between runs. ($0.015 per keyword) |
| [Website to Markdown Crawler](https://apify.com/fguiraud/website-to-markdown-crawler) | A site or docs section as clean Markdown, page by page, without menus, footers or cookie banners, with token counts and RAG chunks. ($0.002 per page) |
| [US Business Entity Search & New LLC Leads](https://apify.com/fguiraud/us-business-entity-search) | Companies by name, or newly formed LLCs and corporations, from official open data of New York, Texas, Colorado, Connecticut, Oregon and Pennsylvania. ($0.001 per entity) |
| [Career Site Jobs Scraper](https://apify.com/fguiraud/career-site-jobs-scraper) | Every open job of a company from its own careers page: Greenhouse, Lever, Ashby, SmartRecruiters, Recruitee, Personio and Breezy HR. ($0.001 per job) |
| [Himalayas Remote Jobs Scraper](https://apify.com/fguiraud/himalayas-jobs-scraper) | Remote jobs with salary ranges as numbers, seniority, accepted countries and time zones, and the full description. ($0.0008 per job) |
| [Built In Jobs Scraper](https://apify.com/fguiraud/builtin-jobs-scraper) | Tech and startup jobs with salary range, level, work mode, skills and industries, plus the full description. ($0.001 per job) |
| [Cutshort Jobs Scraper](https://apify.com/fguiraud/cutshort-jobs-scraper) | Tech jobs in India with skills, salary range, experience, remote policy and company details. ($0.001 per job) |
| [Instahyre Jobs Scraper](https://apify.com/fguiraud/instahyre-jobs-scraper) | Unavailable since January 2027: Instahyre closed its public job search. It read tech jobs in India. ($0.0008 per job) |
| [App Store Reviews Scraper](https://apify.com/fguiraud/app-store-reviews-scraper) | Reviews and star ratings of any iPhone or iPad app in any country, with app details. Filter by stars, date, keyword or version. ($0.0001 per review) |
| [Google Play Reviews Scraper](https://apify.com/fguiraud/google-play-reviews-scraper) | Reviews and star ratings of any Android app in any language, with developer replies and app details. ($0.0001 per review) |
| [TikTok Shop Sales Tracker](https://apify.com/fguiraud/tiktok-shop-sales-tracker) | Units sold, price, discount and rating of the products shown on US category pages. Tracking a product by its link is unavailable since December 2026. ($0.002 per product) |

## Windows app

[Offline Transcriber](https://fernandoguiraud16-coder.github.io/data-tools/offline-transcriber/) ([Microsoft Store](https://apps.microsoft.com/detail/9p2v15vtj7ws)): audio and video to text on your own PC with Whisper, nothing uploaded. Free, with a one-time Pro upgrade.

## For AI agents

- **MCP:** every tool is served at `https://mcp.apify.com/?tools=fguiraud/<tool>`, and the ones in [`mcp/`](mcp/) are in the [official MCP registry](https://registry.modelcontextprotocol.io) as `io.github.fernandoguiraud16-coder/<tool>`. See [`examples/mcp-agents`](examples/mcp-agents/).
- **Claude Code plugin:** `/plugin install data-tools --marketplace fernandoguiraud16-coder/data-tools` adds the 6 skills and the Apify MCP server with 14 tools; Claude Code asks for your Apify API token once (runs are billed to your Apify account at each tool's pay-per-use price).
- **Agent skills:** `npx skills add fernandoguiraud16-coder/data-tools` installs [6 skills](skills/) for Claude Code, Codex, Cursor and other coding agents.
- **[llms.txt](llms.txt):** a short index of all tools for LLMs.

## Quick start

1. Create a free Apify account and copy your API token from **Console → Settings → API & Integrations**.
2. Install the client and set the token:

   ```bash
   pip install -r requirements.txt
   export APIFY_TOKEN=your_token          # Windows PowerShell: $env:APIFY_TOKEN="your_token"
   ```

3. Run any example:

   ```bash
   python examples/google-trends/compare_terms.py "chatgpt, gemini, claude" --geo US
   ```

## Pricing

All Actors are **pay per result**: you pay a fraction of a cent per item (term, article, ad, document, domain, video or audio minute), and failed or empty items are not charged. Apify's free plan includes monthly credits, enough to try every example. Exact prices are on each Actor's page.

## Support

Found a bug or need a feature? Open an issue on the Actor's page in the Apify Store (replies within 48 hours), or an issue in this repository for problems with the examples.

## License

The example code is [MIT licensed](LICENSE): copy it into your own projects.
