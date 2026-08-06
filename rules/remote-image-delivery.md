# Remote Image Delivery

Rules for requesting third-party CDN images at the size and format actually rendered. Derived from a real incident where table-row logos drawn in a 32px box were downloading the 250px original — 1,980 KiB of images on a single route, because the code's list of available sizes was missing one entry that the CDN had all along.

## Never let the browser do the downscaling

`<img src="{original}">` inside a small box works. That is the problem: it looks right, so nobody checks it.

What it actually costs, per image:

- **Bytes on the wire.** Area scales quadratically, so a 250px source in a 64px box is ~15× the pixels you can display. On a throttled mobile connection this is the single largest category on an image-heavy route.
- **Decode time and memory.** The browser decodes at the *source* resolution before scaling. A 400×400 PNG occupies ~640 KB of bitmap regardless of the 32px box it lands in, and that decode happens on the main thread.
- **No visual benefit.** Downscaling in the browser does not look better than a correctly-sized source. Often it looks slightly worse, since CDN resizing usually applies a better filter than the compositor does.

So the rule is not "prefer smaller images". It is: **an image rendered below its natural size means the wrong URL was requested.** Fix the URL, not the CSS.

## Enumerate what the CDN offers before writing any code

Do not infer the available sizes from the URLs your API happens to return, and do not trust a size list already sitting in the codebase — it was written against whatever the CDN offered at the time and is not revalidated.

Take one real asset URL and probe it directly:

```bash
# Path-segment CDNs: substitute the segment
for V in thumb small standard medium large original; do
  URL="${BASE/\/large\//\/$V\/}"
  echo "$V $(curl -s -o /tmp/p -w '%{http_code} %{size_download}' "$URL")"
  # status alone is not enough — read the real dimensions back
  sips -g pixelWidth -g pixelHeight /tmp/p 2>/dev/null | tail -2
done

# Query-param CDNs: probe the parameter space, including values you expect to fail
for W in 24 32 48 64 96 128 256; do
  echo "$W $(curl -s -o /dev/null -w '%{http_code} %{size_download}' "$BASE?width=$W")"
done
```

Record three things per variant: **status, returned pixel dimensions, wire bytes.** Status alone lies in both directions — a CDN may `200` with the untouched original when it does not recognize a parameter, and may reject a size that a sibling asset accepts.

Two gotchas that will make you draw the wrong conclusion:

- **Probe with `GET`, never `HEAD`.** CDNs routinely answer `HEAD` with `403` or `404` for objects that serve fine over `GET`. A HEAD sweep will report variants missing that have existed for years.
- **Test the oldest assets you can find, not only recent ones.** Variants introduced later are not always backfilled. If a size works for a record created last week, confirm it also works for one created years ago before relying on it.

Write the resulting list into the code as data, with a comment saying the values were read from live responses and that adding one requires doing the same.

## The target size is display size × DPR, not display size

A logo in a 32px box on a 2× screen needs **64** physical pixels. Compute the target from both, then pick the smallest variant that covers it.

The failure this prevents is silent: request 32px worth of image, get a soft logo on every modern phone. The failure in the other direction is the expensive one — see below.

## A gap in the variant list costs quadratically, not linearly

When a CDN offers fixed sizes, the code picks **the smallest variant that covers the target**. If the list the code knows about has a hole, every request in that hole falls through to the next size up — and image cost scales with area.

```
CDN actually offers:  25px   50px   64px   250px   400px
Code's list:          25px   50px   ────   250px

Target 64px → code sees nothing between 50 and 250 → requests 250px
Cost: not 4× the pixels. (250/64)² ≈ 15×.
```

**This is the bug to look for first.** Not "the CDN has no size that fits" but "the code doesn't know about a size the CDN has." Re-derive the list from live responses rather than trusting the constant that is already in the file.

## Smaller is not always better

Downscaling is correct for fixed-size boxes (avatars, list thumbnails, logos). It is wrong for images that render at container width.

Before shrinking, ask what the element actually occupies. A full-bleed card image on a phone is often **already** being served below its ideal DPR-2 resolution — shrinking it further trades bytes for visible softness. There, the win is the **format** (JPEG → WebP/AVIF at identical dimensions), not the dimensions.

State which of the two situations applies at each call site. The same CDN serves both.

## Never upscale

If the source URL already requests a smaller variant than the computed target, leave it alone. Upgrading to a larger variant adds bytes and cannot add detail that was never there. Every size-picking branch needs this guard.

## Know which of the three architectures you are dealing with

| Architecture | How sizes are expressed | Consequence |
| --- | --- | --- |
| Pre-generated files | Path segment (`/thumb/`, `/small/`, `/large/`) | Fixed list. Ask for an unlisted one and you get 404. |
| On-demand, allow-listed | Query (`?width=64`) with a permitted set | Unlisted values return an error status, sometimes a JSON error body with a 200-looking shape |
| On-demand, arbitrary | Query (`?w=&h=&fit=`) | Any size works; you choose the exact target |

Fixed lists exist for cache economics, not laziness: arbitrary sizes fragment the edge cache and make every miss a CPU-bound transform, which is also a cheap way for anyone to burn origin cost. Expect fixed lists to stay fixed.

A `last-modified` far in the past on a resized variant is good evidence the CDN pre-generates files rather than transforming per request.

## Check whether the CDN already negotiates format

Some CDNs serve WebP/AVIF automatically based on the `Accept` header. Browsers send it; your `curl` probe does not. Compare:

```
curl -I 'https://cdn.example/img'                                   → 140 KB image/png
curl -I -H 'Accept: image/avif,image/webp,*/*' 'https://cdn.example/img' →  25 KB image/webp
```

If the second is already small, there is nothing to win from format work on that host — and adding query parameters may **hurt**, by creating a distinct cache key that misses the optimized representation.

## Leave unverified paths untouched

A CDN host usually serves several path shapes with different rules — post media, video thumbnails, profile avatars, banners. They rarely share a sizing scheme.

Handle only the paths whose behavior you confirmed against live responses, and pass everything else through unchanged. An unhandled path costs you an optimization. A wrongly-handled path costs you a broken image — `<img>` has no fallback unless someone wired `onError`, and usually nobody did.

Record in a comment that adding a path requires checking an actual response.

## Verify in the browser, not only in tests

Unit tests confirm the URL transform. They cannot tell you which URLs the app actually requests.

Load the real pages against a production build and read the network panel. In the incident this rule comes from, unit tests passed and the transform was correct — but **more than half** of the images on the target route came from a path the implementation never matched, and only opening the page revealed it.

Check: every intended request transformed, every one returning 200, no console errors, and the paths deliberately excluded still untouched.

## Measure on URLs production actually served

Do not benchmark on a hand-picked sample. Pull the real URL list from a production capture (a Lighthouse report's network records, a HAR, the network panel), then fetch each variant and total the wire bytes.

Report the transfer size for the full set, and count how many assets lacked the variant and fell back. "88% smaller across the 49 images the page really loaded" is a claim you can defend; "should be about 4× smaller" is not.
