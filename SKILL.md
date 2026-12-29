---
name: goetiapixel
description: "Use /goetiapixel or Goetia Pixel to refine product-card typography, localized price display and perceived loading speed on storefronts. Also use for an explicit Goetia Pixel performance review of a website or app."
---

# Goetia Pixel

Start with the requested surface. A visual review can stay on the cards. A performance request can skip typography. For a bare command, show the [card comparison](assets/cards.webp) and ask which project to review. Do not treat a review as permission to edit or publish.

## Product cards

Compare a featured item and a dense catalog tile. Reuse the existing product data, currency formatter, typeface and accessible reading order. For a design decision, show a picture of each relevant option before committing to a direction. The [offline example](cards.html) has English and Arabic samples.

| Role | Featured | Compact |
| --- | --- | --- |
| Name | 28px / 600 | 17px / 600 |
| Price | 14px / 400 | 14px / 400 |

Use these as starting sizes in rem at a 16px base. Keep ordinary prices the same readable color as the name. Leave the full price discoverable on touch and keyboard. Preserve required discount labels, original prices, units, taxes and installment terms. Keep checkout totals prominent.

Only suppress grouping for a requested US display convention, using the locale formatter. Never strip punctuation from a formatted price. Preserve fractional amounts and the currency's precision, including three decimals for KWD. Isolate mixed-direction amounts with bdi. Keep values, rounding, structured data and transactions unchanged.

Verify a long name, a sale, unavailable stock, Arabic and English where supported, 320px, desktop and 200% zoom. Check for clipping, overlapping actions and unreadable contrast. Confirm the rendered price against its input. Keep reserved image and loading dimensions stable.

## Performance

Use the [performance checks](references/performance.md) for the requested journey. Time first useful content and the first usable action. Collect the same baseline on cold and repeat loads. Include mobile network conditions. A skeleton is a waiting state. A cached price needs a freshness policy.

Follow the delay through rendering, requests and data access. Pick the smallest change supported by the trace. Use synthetic fixtures for delay, errors and stale responses. Avoid new infrastructure, paid services, real transactions and third-party telemetry unless authorized. Never treat an illustrative number in a video as a measured gain.

Show before and after pictures for visual changes. For timings, give environment, sample count, request count, results and unresolved limitations. Distinguish local measurements from field data. For review-only requests give the highest-impact recommendation and how to verify it.
