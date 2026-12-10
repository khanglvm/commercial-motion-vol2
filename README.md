# Commercial Motion Vol 2: Vertical 9:16 Luxury E-Commerce and Skincare Studio Loops

Four silent 1080x1920 vertical looping product backdrops built for Shopify mobile hero sections, TikTok and Instagram Reels ads, and luxury skincare, perfume, watch, and jewelry storefronts. Every clip holds a locked studio camera on an empty center podium with clean upper space for headlines or pricing overlays.

Live preview: [https://khanglvm.github.io/commercial-motion-vol2/](https://khanglvm.github.io/commercial-motion-vol2/)
Watch 45s showreel (YouTube): [https://youtu.be/d0YjYp349cc](https://youtu.be/d0YjYp349cc)
Buy full pack ($29): [https://whop.com/checkout/plan_PpyHRCUQ47i7B/](https://whop.com/checkout/plan_PpyHRCUQ47i7B/)
Storefront: [https://store.khangle.dev](https://store.khangle.dev) | [https://whop.com/khang-le/](https://whop.com/khang-le/)

## Included clips

| Clip | Resolution | Duration | MP4 / WebM size | Loop check | Best placement |
| --- | --- | --- | --- | --- | --- |
| `01-amber-glass-water-ripples-9x16.mp4` | 1080x1920 (9:16) | 7.708s (24 fps) | 6.56 MB / 1.50 MB | SSIM 0.9663 (MAE 2.251) | Perfume, serum, and botanical skincare ads |
| `02-brushed-silver-silk-waves-9x16.mp4` | 1080x1920 (9:16) | 7.833s (24 fps) | 2.26 MB / 0.49 MB | SSIM 0.9896 (MAE 1.597) | Clinical skincare, grooming, and tech product heroes |
| `03-terracotta-arch-sunlight-9x16.mp4` | 1080x1920 (9:16) | 7.833s (24 fps) | 3.13 MB / 1.30 MB | SSIM 0.9829 (MAE 2.306) | Mediterranean wellness, ceramics, and organic cosmetics |
| `04-obsidian-marble-gold-rim-9x16.mp4` | 1080x1920 (9:16) | 7.833s (24 fps) | 1.74 MB / 0.35 MB | SSIM 0.9840 (MAE 1.864) | Luxury watches, fine jewelry, and dark fragrance campaigns |

Every MP4 file is silent H.264 (`yuv420p`) with the `moov` atom at the start (`+faststart`) for immediate progressive playback.

## Pack contents

- `deliverables/`: Four 1080x1920 silent `+faststart` H.264 MP4 loops.
- `web/`: Four 1080x1920 silent WebM loops (349 KB to 1.50 MB) for fast mobile web delivery.
- `posters/`: Four 1080x1920 WebP poster frames captured at `t=5.0s` (58 KB to 210 KB) for instant first paint.
- `LICENSE-COMMERCIAL.txt`: Royalty-free commercial license for storefronts, ads, and client work.
- `README.md`: File specs and HTML embed snippet.

## Embed in Shopify, Framer, Webflow, or HTML

Pair the WebM source first with the MP4 fallback and the matching WebP poster so mobile browsers paint immediately:

```html
<video
  autoplay
  loop
  muted
  playsinline
  width="1080"
  height="1920"
  poster="posters/01-amber-glass-water-ripples-9x16_poster_5s.webp"
>
  <source src="web/01-amber-glass-water-ripples-9x16.webm" type="video/webm" />
  <source src="deliverables/01-amber-glass-water-ripples-9x16.mp4" type="video/mp4" />
</video>
```

Pause background loops when the visitor requests reduced motion (`window.matchMedia('(prefers-reduced-motion: reduce)')`).

## License

Commercial use in e-commerce stores, paid and organic ads, mobile apps, and unlimited client deliverables is included with purchase. Reselling or redistributing the standalone video or image files is prohibited. Read `LICENSE-COMMERCIAL.txt` for full terms.
