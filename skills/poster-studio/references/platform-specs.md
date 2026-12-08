# Platform Aspect Ratios & Safe Zones

Select the aspect ratio that matches the user's target platform and specify it clearly in your prompt (or tool aspect-ratio parameter).

| Platform / Use Case | Aspect Ratio | Framing & Safe-Zone Guidance |
| :--- | :---: | :--- |
| **Xiaohongshu (小红书图文/封面)** *(Default vertical)* | `3:4` | Strongest vertical feed presence. Keep hero headline and subject well inside outer ~8% margins; bold legible title for double-column mobile preview. |
| **Douyin / WeChat Channels / Mobile Splash** | `9:16` | **HUD Safe Zone**: Keep the bottom ~18% and right-edge ~15% clear of vital titles or faces so social UI captions and like/comment buttons never cover them. |
| **E-Commerce Main Image / Instagram Square** | `1:1` | High focal impact. Center-weight the subject at ~50–65% area with punchy concise title legible even at small thumbnail scale. |
| **Vertical Poster / Detail Hero** | `2:3` | Classic cinema/exhibition/editorial poster proportion; ideal for full-body portraits, towering architecture, and narrative scenes. |
| **Instagram Portrait Feed** | `4:5` | Slightly taller than square; balanced for fashion lookbooks and still-life product campaigns. |
| **Bilibili / YouTube / Web Hero Banner** | `16:9` | Use `asymmetric-split` (visual left/right + clean title opposite); keep bottom-right corner free of vital text (video duration badge). |
| **WeChat Official Account Cover (公众号首图)** | `2.35:1` | Keep the core face and main title near the center square (`1:1` middle crop) so shared feed cards remain cleanly framed. |
| **Print Poster (A3 / A4 Vertical)** | `1:1.414` (`2:3` or `3:4`) | Keep ≥8% breathing margin around all edges for print trim tolerance; request high-detail crisp finish. |
