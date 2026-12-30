---
name: "GA4 Setup and UTM Tracking Checklist"
about: "Set up Google Analytics 4, track enquiries, and measure Instagram and WhatsApp traffic and clicks."
title: "[GA4 Setup and UTM Tracking] "
labels: ""
assignees: ""
---

# GA4 Setup and UTM Tracking Checklist

Use this to set up a new GA4 property or review an existing one. Replace `example.com` below with your own domain.

**Before you start:** Issues in a public repository are visible to everyone. Don't include passwords, personal data or private client information.

Website or page:
Date:

## Property setup

- [ ] Create the GA4 account under a Google account owned by the business
- [ ] Set the reporting time zone to India Standard Time and the currency to Indian rupees if you operate in India
- [ ] Create a web data stream for your website
- [ ] Install the Google tag directly or through Google Tag Manager, using only one method
  - Why: Installing both can count the same page views twice.
- [ ] Give team members and agencies individual access with only the permissions they need
- [ ] Update your privacy policy to explain the analytics data you collect
- [ ] Set up a consent banner and Google consent mode where required for your visitors
- [ ] Check that no email addresses, phone numbers or other personal information appear in URLs or events sent to GA4

## Data settings

- [ ] Review event data retention under Admin and choose a period that suits your reporting needs
- [ ] Define internal traffic rules for your team and activate the internal traffic filter
  - Why: This keeps your own visits from mixing with customer visits.
- [ ] Add payment gateways, such as Razorpay or PayU, to the list of unwanted referrals if they redirect customers back to your site
- [ ] Set up cross-domain measurement if your customer journey spans more than one domain you own
- [ ] Link GA4 to Google Search Console and, if you run ads, to Google Ads

## Leads and key events

- [ ] List the actions that matter to your business, such as enquiries, bookings, calls and purchases
- [ ] Track successful form submissions with `generate_lead`
  - Why: Tracking button clicks alone also counts forms that fail validation.
- [ ] Track taps on `tel:` phone links as a separate event, such as `phone_click`
- [ ] For online stores, send GA4 ecommerce events such as `view_item`, `add_to_cart`, `begin_checkout` and `purchase`
- [ ] Include a unique `transaction_id`, value and currency with each `purchase` event
- [ ] Mark the actions that represent real business results as key events
- [ ] Create custom dimensions for any custom event parameters you want to use in reports

## UTM tagging rules

- [ ] Fill in `utm_source`, `utm_medium` and `utm_campaign` for every tagged link
- [ ] Use consistent lowercase values and keep a shared list of approved names
  - Why: UTM values are case-sensitive, so `Instagram` and `instagram` appear as separate values.
- [ ] Use `utm_content` to tell different placements or creatives apart
- [ ] Never add UTM parameters to links between pages on your own website
  - Why: Internal UTMs distort where sessions are recorded as coming from.
- [ ] Never put personal information in UTM parameters
- [ ] Keep Google Ads auto-tagging on unless you have a specific reason to change it

## Traffic from Instagram

- [ ] Add a tagged link to your Instagram bio
  - Example: `https://example.com/?utm_source=instagram&utm_medium=social&utm_campaign=profile&utm_content=bio`
- [ ] Tag Instagram story links separately with `utm_content=story` and a campaign name
- [ ] If you use a link-in-bio tool, tag each link inside it that points to your website
- [ ] Use `utm_medium=paid_social` for paid Instagram ads, and test how they appear in GA4 channel reports
- [ ] Check Session source / medium in Traffic acquisition to confirm Instagram visits are recorded

## Traffic from WhatsApp

- [ ] Tag links that you send in WhatsApp messages, broadcasts or status updates to bring people to your website
  - Example: `https://example.com/?utm_source=whatsapp&utm_medium=social&utm_campaign=diwali_offer&utm_content=status`
- [ ] Use different campaign or content values for broadcasts, status and individual follow-ups
- [ ] Tag the destination URL inside any QR code used on flyers, packaging or in your shop
- [ ] Review the channel grouping for these visits and create a custom channel group if you need a separate WhatsApp channel

## WhatsApp clicks from your website

- [ ] Find every WhatsApp button and link on your site, including floating chat buttons
- [ ] Check which addresses they use, such as `wa.me`, `api.whatsapp.com` or `whatsapp://`
- [ ] Turn on enhanced measurement and check whether outbound clicks record your WhatsApp links
  - Why: Floating widgets and `whatsapp://` links may not behave like normal web links, so test each one.
- [ ] Create a dedicated `whatsapp_click` event, preferably in Google Tag Manager, that covers all your WhatsApp buttons
- [ ] Add a parameter such as `cta_location` to show where the button was clicked, for example header, footer or service page
- [ ] Mark `whatsapp_click` as a key event if WhatsApp is a main enquiry channel
  - Why: A click means someone opened WhatsApp. It doesn't confirm that they sent a message.
- [ ] Test both incoming and outgoing tracking, and make sure each WhatsApp click sends only one custom event
- [ ] Compare GA4 clicks with actual enquiries in WhatsApp or your CRM, and mark which leads became customers

## Testing and reporting

- [ ] Open your site in a private window and check visits and events in Realtime and DebugView
- [ ] Submit a test form and confirm it records only once
- [ ] Allow time for processed data to appear in standard reports before judging results
- [ ] Build a monthly report that shows sessions and key events by source and landing page
- [ ] Create an exploration or custom channel group for referrals from ChatGPT, Gemini, Perplexity and other AI tools

## Go deeper

- [How to Track Instagram and WhatsApp Clicks in GA4 with UTM Links](https://www.thrillax.com/utm-instagram-whatsapp-ga4/)
- [Free UTM Link Builder for GA4](https://www.thrillax.com/tools/utm-builder/)
- [How to Track AI Tools Traffic in GA4](https://www.thrillax.com/track-ai-tools-traffic-in-ga4/)

[Made by Thrillax](https://www.thrillax.com/)
