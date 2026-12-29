# Performance checks

Use the relevant checks for one action at a time. For a full review, record evidence, gaps and exclusions by number. These are diagnostic questions. Apply a change only when the evidence supports it.

## Rendering

1. Reserve stable space for results and show a loading state only during a perceptible wait.
2. Debounce costly search work while updating the input immediately. Reject stale results.
3. Defer offscreen images while keeping the main visible image discoverable and eager.
4. Split large bundles at route boundaries. Check for extra sequential requests.
5. Virtualize long lists only when rendering cost justifies it. Preserve focus, reading order and scroll position.
6. Profile repeated renders and expensive layout work before memoizing.
7. Check font weight, subsets and loading order. Self-host only where licensed and useful.
8. Defer optional third-party scripts and respect consent. Preserve dependencies of critical controls.

## Requests

9. Coalesce equivalent in-flight reads within the same permission and locale scope.
10. Page large result sets with a stable order. Test duplicates and gaps.
11. Bound upstream waits and cancellation. Retry only safe operations within a limit.
12. Stream long model responses when partial output is useful. Handle cancellation and incomplete responses.
13. Run independent reads concurrently within provider and device limits.

## Server

14. Queue slow nonessential jobs with visible status and idempotent retries.
15. Measure repeat reads before using a shared cache such as Redis. Define ownership, expiry and invalidation.
16. Measure latency between application and database regions before moving services.
17. Compare build-time, server and client rendering against freshness and personalization needs.
18. Check saturation, shared state and connection limits before adding instances or load balancing.

## Database

19. Count queries per result. Batch repeated lookups where appropriate.
20. Inspect plans for common filters and sorts before proposing an index. Account for write cost.
21. Return only required fields and verify access checks remain intact.
22. Measure connection waits and pool saturation. Respect database limits across instances.

## Delivery

23. Compare right-sized WebP or AVIF against current bytes and visual quality.
24. Use edge delivery for shareable assets. Keep account-specific results isolated.
25. Verify Brotli or gzip for compressible responses without delaying streaming.
26. Check browser caching, revalidation and asset versioning. Test account changes and stale inventory.

## Measurement

27. Follow slow requests through existing traces such as OpenTelemetry, with sensitive values redacted.
28. Use permitted, aggregated user timings where available. Keep field data separate from lab runs.
29. Repeat the same interaction on a phone with a constrained connection and record conditions.

## Additional Goetia checks

30. Change search, currency or account while a response is pending. Confirm no previous result or price replaces the new one.
31. Test keyboard activation during loading and after recovery. Check that focus and action positions remain stable and repeated input cannot duplicate a transaction.

Items 1–29 adapt the grouped suggestions in [Castilho's caption](https://www.instagram.com/reel/DhTP82rMCHx/). Items 30–31 are original regression checks.
