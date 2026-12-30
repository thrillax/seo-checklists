---
name: "AI Search and GEO Readiness Checklist"
about: "Make your site easy for ChatGPT, Gemini, Perplexity and Google AI Overviews to find, understand and cite."
title: "[AI Search and GEO Readiness] "
labels: ""
assignees: ""
---

# AI Search and GEO Readiness Checklist

GEO stands for generative engine optimisation. This checklist helps you improve your chances of being cited in ChatGPT, Gemini, Perplexity and Google AI Overviews. No checklist can guarantee a citation.

**Before you start:** Issues in a public repository are visible to everyone. Don't include passwords, personal data or private client information.

Website or page:
Date:

## Set a baseline

- [ ] Write a list of questions your customers ask before buying or hiring
- [ ] Include comparison, pricing, location and problem-solving questions
- [ ] Add questions in Hindi or other Indian languages if your customers use them
- [ ] Ask the same questions in ChatGPT, Gemini, Perplexity and Google
- [ ] Record whether each answer mentions your brand, links to your site, or cites competitors
  - Why: AI answers change between runs, so use a consistent set of questions and compare over time.

## Crawling and access

- [ ] Confirm your important pages are indexed and allowed to show snippets in Google
- [ ] Check the Search generative AI control in Google Search Console settings
  - Why: This setting controls whether your content can appear in AI Overviews and AI Mode.
- [ ] Review `nosnippet`, `max-snippet` and `data-nosnippet` rules on pages you want cited
- [ ] Allow `OAI-SearchBot` in robots.txt if you want to appear in ChatGPT search
- [ ] Allow `PerplexityBot` if you want to appear in Perplexity search results
- [ ] Decide separately whether to allow training crawlers and tokens such as `GPTBot` and `Google-Extended`
  - Why: Google-Extended also affects grounding in the Gemini app, while AI Overviews and AI Mode follow Google Search settings.
- [ ] Submit your sitemap to Bing Webmaster Tools to help Bing discover your pages
- [ ] Check that your firewall or CDN doesn't block the AI search crawlers you chose to allow
- [ ] Put essential information in visible HTML text rather than only in images, PDFs or content that needs a click to load

## Content worth citing

- [ ] Give a direct answer at the start of each important section, then add detail
- [ ] Organise pages with clear headings that match the questions readers have
- [ ] Add original experience, examples, research or photos that other pages don't have
- [ ] Explain what you offer, who it is for, where you work and what it costs, or how pricing is decided
- [ ] State units, currency, location and dates when they affect the meaning of a fact
- [ ] Support claims with links to original sources
- [ ] Use tables to compare products or options when readers need to compare them
- [ ] Avoid creating many thin pages for slight variations of the same question
  - Why: Google warns against creating separate pages mainly to manipulate rankings or AI responses.

## Trust and brand consistency

- [ ] Show the author's name and relevant experience, with a link to an author or About page
- [ ] Show published and updated dates, and change them only when the content meaningfully changes
- [ ] Keep your About and contact pages complete and easy to find
- [ ] Describe your business the same way on your website, Google Business Profile and social profiles
- [ ] Add accurate Organization or LocalBusiness structured data with `sameAs` links to your official profiles
- [ ] Keep product details current in your website and in Google Merchant Center if you sell products
- [ ] Earn mentions from relevant publications, industry associations, podcasts and communities
- [ ] Collect genuine customer reviews on the platforms your customers trust
- [ ] Correct wrong or outdated information about your business on your own site and profiles

## Optional extras

- [ ] Finish the items above before spending time on an `llms.txt` file
  - Why: Google Search doesn't use llms.txt, and no special markup is required for Google's AI features.
- [ ] Verify any claim that a tool or tactic guarantees inclusion in AI answers

## Measure and improve

- [ ] Review the generative AI performance reports in Google Search Console
- [ ] Review the AI Performance report in Bing Webmaster Tools
- [ ] Track referral traffic and key events from AI assistants in GA4
- [ ] Repeat your baseline questions regularly and note changes in mentions and citations
- [ ] Look at the sources AI tools cite for your topics to find gaps in your own content
- [ ] Update pages where AI tools describe your business or information incorrectly
- [ ] Ask new leads how they heard about you, including AI assistants
  - Why: Some visits from AI tools arrive without a clear referrer.

## Go deeper

- [How to Get Your Brand Cited in ChatGPT Responses](https://www.thrillax.com/chatgpt-citations-how-to-get-recommended-by-ai/)
- [Behind AI Overviews: Why Google’s Change Isn’t About Ranking, It’s About Trust Signals](https://www.thrillax.com/google-ai-overviews-trust-signals/)
- [Measuring Visibility in AI Search](https://www.thrillax.com/ai-search-visibility-metrics/)

[Made by Thrillax](https://www.thrillax.com/)
