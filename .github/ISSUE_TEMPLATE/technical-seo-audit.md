---
name: "Technical SEO Audit Checklist"
about: "Find problems that stop search engines from crawling, indexing and rendering your site, and check speed and security."
title: "[Technical SEO Audit] "
labels: ""
assignees: ""
---

# Technical SEO Audit Checklist

Start with the pages that bring enquiries or sales. Fix problems that block indexing before working on smaller issues.

**Before you start:** Issues in a public repository are visible to everyone. Don't include passwords, personal data or private client information.

Website or page:
Date:

## Crawling

- [ ] Crawl your website and record the status code, title, canonical and robots directives of each URL
- [ ] Open `/robots.txt` and check that it doesn't block important pages, CSS, JavaScript or images
  - Why: Blocking a page in robots.txt hides its content and any noindex tag from crawlers.
- [ ] Check that your firewall or CDN isn't blocking legitimate search engine crawlers
- [ ] Make sure important pages are reachable through normal HTML links
- [ ] Find orphan pages that have no internal links pointing to them
- [ ] Limit crawling of endless URL combinations, such as filters, sorting options and internal search results

## Indexing and Search Console

- [ ] Review the Page indexing report in Google Search Console
- [ ] Inspect your most important URLs to see whether Google has indexed them
- [ ] Remove accidental `noindex` tags and `X-Robots-Tag` headers from pages you want in search
- [ ] Keep thank-you pages, account pages and other private or low-value pages out of search as needed
- [ ] Protect private content with authentication instead of relying on robots.txt or noindex
- [ ] Fix manual actions and security issues reported in Search Console
- [ ] Check Bing Webmaster Tools for crawling and indexing errors

## Sitemaps and canonicals

- [ ] Publish an XML sitemap and reference it in robots.txt
- [ ] Submit the sitemap in Google Search Console and Bing Webmaster Tools
- [ ] Include only indexable, canonical URLs that return status 200 in the sitemap
- [ ] Update sitemap `lastmod` dates only when the page content actually changes
- [ ] Add a self-referencing canonical tag to each indexable page
- [ ] Point duplicate pages to the preferred version with a canonical tag
- [ ] Check URLs where Google chose a different canonical from the one you declared

## Redirects and errors

- [ ] Redirect HTTP to HTTPS and check that the SSL certificate is valid
- [ ] Choose either the www or non-www domain and redirect the other permanently
- [ ] Use one consistent format for trailing slashes and lowercase URLs
- [ ] Use permanent redirects (301 or 308) for pages that have moved for good
- [ ] Fix broken internal links and point them directly to the final URL
- [ ] Shorten redirect chains and remove loops
- [ ] Return a real 404 or 410 status for removed pages with no suitable replacement
  - Why: Showing an error page with a 200 status creates a soft 404.
- [ ] Investigate repeated server errors (5xx) and timeouts

## Mobile and JavaScript

- [ ] Check that the mobile version has the same main content, links and metadata as desktop
  - Why: Google uses the mobile version of a page for indexing.
- [ ] Add a viewport meta tag and fix horizontal scrolling on phones
- [ ] Use URL Inspection to view the rendered page and confirm the main content appears
- [ ] Build internal navigation with `<a href>` links rather than click-only scripts
- [ ] Make sure pop-ups don't cover the main content when visitors arrive from search

## Speed and Core Web Vitals

- [ ] Review real-user Core Web Vitals in Search Console, separately for mobile and desktop
  - Why: Google evaluates these metrics at the 75th percentile of page views.
- [ ] Improve Largest Contentful Paint (LCP) if it is above 2.5 seconds
- [ ] Improve Interaction to Next Paint (INP) if it is above 200 milliseconds
- [ ] Improve Cumulative Layout Shift (CLS) if it is above 0.1
- [ ] Test key page templates on a phone using mobile data
- [ ] Compress images, serve modern formats such as WebP or AVIF, and size them for the screen
- [ ] Avoid lazy-loading the main image at the top of the page
- [ ] Remove unused scripts, plugins and tracking tags
- [ ] Enable caching and consider a CDN for visitors across different regions

## Structured data and languages

- [ ] Validate structured data with Google's Rich Results Test and fix critical errors
- [ ] Check that structured data matches the visible page content
- [ ] Set the correct `lang` attribute on each page
- [ ] If you have separate language versions, give each its own URL and add reciprocal hreflang tags

## Prioritise fixes

- [ ] Group issues by page template so one fix can solve many URLs
- [ ] Assign each fix an owner and recheck the affected pages after release

## Go deeper

- [Technical SEO Made Simple](https://www.thrillax.com/technical-seo-checklist-small-business/)
- [Core Web Vitals in Simple Words](https://www.thrillax.com/core-web-vitals-explained/)
- [Google Search Console for Beginners](https://www.thrillax.com/google-search-console-for-beginners/)

[Made by Thrillax](https://www.thrillax.com/)
