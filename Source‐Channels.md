# Source Channels Configuration

This document explains the `source-channels.json` file used by WP Statistics to classify website traffic into different marketing channels.

## Overview

The `source-channels.json` file is a JSON configuration that defines how incoming traffic is categorized into different marketing channels. It matches referrer domains and URL parameters against predefined rules to determine the source of each visitor.

### Purpose

*   **Traffic Attribution**: Identify where your visitors come from (Google, Facebook, email campaigns, etc.)
*   **Paid vs Organic Distinction**: Separate paid advertising traffic from organic traffic
*   **Marketing Analysis**: Understand which channels drive the most traffic to your website

## File Structure

The file is an array of channel type objects. Each object has the following structure:

```json
{
  "type": "channel_type",
  "description": "Human-readable description",
  "channels": [
    {
      "name": "Display Name",
      "identifier": "machine_readable_id",
      "domains": ["domain1.com", "domain2.com"]
    }
  ],
  "rules": [
    {
      "operator": "MATCH",
      "pattern": "/regex_pattern/flags"
    }
  ]
}
```

### Fields Explained

| Field | Description |
|-------|-------------|
| `type` | The channel category (e.g., `search`, `social`, `paid_search`) |
| `description` | Human-readable description of the channel type |
| `channels` | Array of specific sources within this type |
| `channels[].name` | Display name for the channel (e.g., "Google", "Facebook") |
| `channels[].identifier` | Machine-readable ID used in database/code |
| `channels[].domains` | Array of domain patterns to match against referrer |
| `rules` | Array of URL pattern rules to apply |

## Channel Types

The file defines 17 channel types, organized into paid and organic categories:

### Paid Channels

| Type | Description |
|------|-------------|
| `paid_search` | Traffic from paid search ads (Google Ads, Bing Ads, etc.) |
| `paid_shopping` | Traffic from paid shopping campaigns |
| `paid_social` | Traffic from paid social media ads |
| `paid_video` | Traffic from paid video ads |
| `paid_other` | Other paid traffic |
| `display` | Display/banner advertising |

### Organic Channels

| Type | Description |
|------|-------------|
| `direct` | Direct traffic (no referrer) |
| `search` | Organic search engine traffic |
| `social` | Organic social media traffic |
| `shopping` | Organic shopping site traffic |
| `video` | Organic video platform traffic |
| `referral` | Referral traffic from other websites |
| `email` | Traffic from email campaigns |
| `affiliates` | Affiliate marketing traffic |
| `audio` | Traffic from audio platforms |
| `sms` | Traffic from SMS campaigns |
| `mobile_notification` | Traffic from mobile push notifications |

## Rules System

Rules determine how traffic is classified. They work by matching URL query parameters against regex patterns.

### Rule Structure

```json
{
  "operator": "MATCH",
  "pattern": "/regex_pattern/flags"
}
```

### Operators

| Operator | Description |
|----------|-------------|
| `MATCH` | Traffic matches this channel if the pattern matches |
| `NOT MATCH` | Traffic matches this channel if the pattern does NOT match |

### Rule Evaluation

1.  **Domain Check First**: The system first checks if the referrer domain matches any domain in the `domains` array
2.  **Rule Application**: If domains match, rules are evaluated to further classify the traffic
3.  **Empty Rules**: When `rules` is empty (`[]`), only domain matching is used
4.  **Multiple Rules**: When multiple rules exist, they are evaluated as AND conditions (all must match)

## Pattern Syntax

Patterns use regular expression syntax wrapped in delimiters with optional flags.

### Format

```
/pattern/flags
```

### Common Flags

| Flag | Description |
|------|-------------|
| `i` | Case-insensitive matching |

### Common Pattern Examples

#### Paid Traffic Detection

```regex
/utm_medium=(([^&]*)cp.*|ppc|retargeting|paid.*)(?:&|$)/i
```

**Breakdown:**
*   `utm_medium=` - Matches the UTM medium parameter
*   `([^&]*)cp.*` - Matches any value containing "cp" (cost-per)
*   `ppc` - Matches "ppc" (pay-per-click)
*   `retargeting` - Matches retargeting campaigns
*   `paid.*` - Matches any value starting with "paid"
*   `(?:&|$)` - Followed by `&` or end of string
*   `/i` - Case-insensitive

#### Ad Click IDs

```regex
/\b(gclid|gad_source|msclkid|yclid|dclid)\b/
```

**Breakdown:**
*   `\b` - Word boundary
*   `gclid` - Google Click ID
*   `gad_source` - Google Ads source
*   `msclkid` - Microsoft/Bing Click ID
*   `yclid` - Yandex Click ID
*   `dclid` - DoubleClick ID

#### Social Media Paid Traffic

```regex
/\b(li_fat_id|twclid|ttclid)\b|utm_medium=(([^&]*)cp.*|ppc|retargeting|paid.*)(?:&|$)/i
```

**Breakdown:**
*   `li_fat_id` - LinkedIn First-party Ad Tracking ID
*   `twclid` - Twitter Click ID
*   `ttclid` - TikTok Click ID

#### Direct Traffic (NOT MATCH)

```regex
/\b(gclid|fbclid|msclkid|li_fat_id|twclid|ttclid|yclid|dclid|ref|source|utm_source|utm_medium|utm_campaign|gad_source)\b/
```

This uses `NOT MATCH` - traffic is classified as direct only if NONE of these parameters are present.

#### Email Traffic

```regex
/(?:ref|source|utm_source|utm_medium)=(email|e(%20|\+| |_|-)mail)(?:&|$)/i
```

**Breakdown:**
*   Matches `ref`, `source`, `utm_source`, or `utm_medium` parameters
*   Value must be `email` or `e-mail` (with various separators)

#### Display Advertising

```regex
/utm_medium=(display|banner|expandable|interstitial|cpm)/i
```

**Breakdown:**
*   Matches common display ad terms in utm_medium

#### Shopping Campaigns

```regex
/[?&]utm_campaign=(([^&]*)?(?:(?<![a-df-z])shop|shopping).*)/i
```

**Breakdown:**
*   `[?&]` - Matches `?` or `&` (query string separator)
*   `utm_campaign=` - Campaign parameter
*   `(?<![a-df-z])shop` - Negative lookbehind: "shop" not preceded by letters a-d or f-z
*   `shopping` - Or contains "shopping"

#### Mobile Push Notifications

```regex
/utm_medium=([^&]*)push(?:&|$)|utm_medium=([^&]*)(mobile|notification)([^&]*)|(?:utm_source|source|ref)=firebase(?:&|$)/i
```

**Breakdown:**
*   Matches utm_medium containing "push"
*   Or utm_medium containing "mobile" or "notification"
*   Or source/utm_source equals "firebase"

## Domain Matching

### Exact Domain Match

```json
"domains": ["facebook.com", "m.facebook.com"]
```

Matches only the exact domains listed.

### Wildcard Domain

```json
"domains": ["*"]
```

Matches any domain. Used when rules are the primary classification method.

### Regional Variants

Many services list all their regional TLDs:

```json
"domains": [
  "google.com",
  "google.co.uk",
  "google.de",
  "google.fr"
]
```

### Subdomain Variants

```json
"domains": [
  "facebook.com",
  "l.facebook.com",
  "lm.facebook.com",
  "m.facebook.com",
  "web.facebook.com"
]
```

## Classification Priority

The order of channel types in the JSON file matters. The system evaluates channel types from top to bottom:

1.  **Direct** (first, uses NOT MATCH to exclude traffic with tracking params)
2.  **Paid Channels** (checked before organic to distinguish paid from organic)
3.  **Organic Channels** (fallback for non-paid traffic)
4.  **Generic Fallbacks** (entries with `"domains": ["*"]` at the end of each category)

## Examples

### Example 1: Google Ads Traffic

**URL**: `https://yoursite.com/?gclid=abc123&utm_source=google&utm_medium=cpc`

**Classification**:
*   Domain check: Any domain (referrer may be google.com)
*   Rule match: Contains `gclid` parameter
*   **Result**: `paid_search` → `google_ads`

### Example 2: Organic Google Search

**URL**: `https://yoursite.com/` (referrer: `google.com`)

**Classification**:
*   Domain check: Matches `google.com` in search channel
*   Rule match: No paid parameters present
*   **Result**: `search` → `google`

### Example 3: Facebook Ad

**URL**: `https://yoursite.com/?fbclid=xyz&utm_medium=paid_social`

**Classification**:
*   Rule match: Contains `fbclid` and utm_medium contains "paid"
*   **Result**: `paid_social` → `facebook`

### Example 4: Email Campaign

**URL**: `https://yoursite.com/?utm_source=newsletter&utm_medium=email`

**Classification**:
*   Domain check: Any domain (`*`)
*   Rule match: `utm_medium=email`
*   **Result**: `email`

### Example 5: Direct Traffic

**URL**: `https://yoursite.com/` (no referrer, no params)

**Classification**:
*   Domain check: Empty referrer matches `""`
*   Rule match: NOT MATCH rule succeeds (no tracking params)
*   **Result**: `direct`

## Adding New Channels

To add a new channel source:

1.  Find the appropriate channel type section
2.  Add a new object to the `channels` array:

```json
{
  "name": "New Platform",
  "identifier": "new_platform",
  "domains": [
    "newplatform.com",
    "m.newplatform.com"
  ]
}
```

To add a new channel type with custom rules:

```json
{
  "type": "new_type",
  "description": "Description of new type",
  "channels": [
    {
      "name": "New Type",
      "identifier": "new_type",
      "domains": ["*"]
    }
  ],
  "rules": [
    {
      "operator": "MATCH",
      "pattern": "/utm_medium=(newtype)/i"
    }
  ]
}
```
