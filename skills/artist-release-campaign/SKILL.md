---
name: artist-release-campaign
description: Plan and run an end-to-end Spotify Ads campaign for an artist, single, album, tour, or catalog release. Use when an artist wants campaign strategy, release timing, Spotify Pixel/CAPI measurement, a reviewable campaign preview, a validated draft, launch, and performance comparison with a previous test.
argument-hint: "<release, destination, market, and budget if known>"
allowed-tools: ["Read", "Bash", "AskUserQuestion", "WebSearch", "WebFetch"]
---

# Spotify Ads API — Artist Release Campaign

Coordinate the existing Spotify Ads skills into a complete music-promotion workflow. This is an orchestration skill, not a new API implementation: use the existing strategy, measurement, draft, asset, reporting, and debugging workflows for their documented responsibilities.

This skill operates Spotify Ads only. It does not create TikTok, Meta, or Instagram campaigns, install code on Artist Manager Pro or another website, or guarantee streams or improving results.

## Workflow

### 1. Understand the release and desired listener action

Gather only material missing information: release or artist name, release date/flight dates, destination URL (prefer a tested smart link when the listener needs a choice of streaming service), target countries, available creative/assets, budget range, and the main goal. Accept a user-provided Spotify Developer app and configured Ads account; never ask them to paste access tokens or app secrets into chat.

Clarify the measurement boundary: a click to Spotify or a smart link does not prove that a listener streamed or saved the music. Spotify Ads reporting can show the metrics exposed by the account/API; website Pixel/CAPI can measure events on a site the user controls. Do not claim it can observe listening inside Spotify unless the API provides a verified metric for the chosen workflow.

### 2. Establish measurement before campaign setup

If the user wants conversion measurement, route through `/spotify-ads-api:measurement-setup` before drafting. Inventory existing business, account, Pixel, CAPI, and dataset resources; reuse the compatible resource the user selects. For Pixel + CAPI, follow the documented Pixel-first shared-dataset order and deduplicate the same real event with one stable event ID.

Explain clearly that API setup creates/configures Spotify measurement resources but does not deploy the Pixel script to a website. Provide the implementation instructions for the user's site or tag manager. Do not select between multiple existing Pixels on the user's behalf. Protect CAPI tokens and never display them in chat or logs. Do not send a test event without explicit confirmation of its destination and effect.

If the destination is a smart-link or artist website, measure consented page views and meaningful outbound clicks there where supported. Keep that separate from attributed Spotify listens. If the user has no website or smart link, report the limitation and use the available Spotify Ads reporting metrics instead.

### 3. Plan the release campaign

Use `/spotify-ads-api:campaign-strategy` to research the supplied release page/brief, consult official Spotify Ads guidance, verify targetability and the current ad-product catalog, and produce an API-ready plan. Build a simple test structure: one broad primary audience and only add another ad set when geography, format, audience, or message creates a useful comparison. Match creative format and CTA to the destination and the listener action.

For a new campaign hierarchy, use `/spotify-ads-api:drafts` (or `/spotify-ads-api:build-campaign`, which routes there) to stage Campaign → Ad Set(s) → Ad(s). Fetch the user's account assets and ask them to choose the correct music creative, logo, and companion asset. Preview the complete proposed hierarchy, objective, flight dates, country targeting, budget, creative, CTA, destination, and measurement assumptions before staging. Label estimates as estimates and assumptions as assumptions.

### 4. Validate, review, and launch

Validate the full draft hierarchy using the documented live API contract, targetability checks, audience estimate, and product catalog. Show validation failures and let the user decide any material targeting or budget changes. Keep the work as a validated draft until the user explicitly asks to publish. Immediately before publishing, fetch the latest hierarchy version and ask for explicit confirmation of the exact campaign; publish only after that confirmation.

### 5. Read results and prepare the next test

After delivery has enough data for a meaningful comparison, use `/spotify-ads-api:report` and, when helpful, `/spotify-ads-api:dashboard` or `/spotify-ads-api:measurement-debug`. Compare the selected primary KPI (for example, cost per outbound smart-link click) with the previous campaign over comparable date windows and the same attribution definition. Also show spend, delivery, and any useful supporting metrics available from the API.

Summarize what changed, what the data supports, and one controlled next test. Preserve a baseline and change one major variable at a time when practical. Never promise every campaign will outperform the prior one; results are uncertain and may worsen. Do not label link clicks as streams, saves, or fans.

## Routing shortcuts

- Plan only, with no campaign creation: `/spotify-ads-api:campaign-strategy`.
- Set up or repair Pixel/CAPI: `/spotify-ads-api:measurement-setup` or `/spotify-ads-api:measurement-debug`.
- Stage the full campaign: `/spotify-ads-api:drafts build ...`.
- Report and compare delivered results: `/spotify-ads-api:report`.
