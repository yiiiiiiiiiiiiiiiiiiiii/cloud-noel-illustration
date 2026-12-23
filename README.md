# Cloud Noël · Illustration
A standalone, interactive Christmas illustration optimized for browsers.

Open index.html directly. Click or tap to start; press F for fullscreen where supported, R to restart. The composition adapts to the viewport. HTML is self-contained and requires no internet connection or third-party runtime.

## Animation
- 0–2.1 s: first cloud inflates from a fixed ground point.
- 2.1–10.3 s: remaining clouds grow into the tree.
- 10.2–12.8 s: crown star falls into place.
- 12.85 s onwards: smaller stars drop, bounce, trail and settle. Settled stars use smoothly interpolated visibility and subtle breathing, with no on/off blinking.
- 16.8 s: tree and crown turn, caption appears. The crown is stylized: evenly spaced twelve-point silhouette, alternating lengths and continuous depth variation.
- Snow and rotating decorative dots continue through the finale.

## GitHub Pages
Unzip, upload the contents into the root of a new public repository (e.g. cloud-noel-illustration), then Settings > Pages > Deploy from a branch > main > /(root) > Save. Keep this project separate from the luminous version.

## Credits
Caption: “Merry everything and happy always” is a commonly collected contemporary Christmas Instagram greeting. It is not attributed to a particular author or verified to a particular like count. Reference: https://www.theknot.com/content/christmas-captions
Caveat Bold: SIL Open Font License; license and original font source provided in fonts/.

## V4 refinements
- Thirty-five stratified ornament destinations arranged around seven cloud levels; the bottom has more positions than the top. Projected overlap attenuates smoothly while the tree rotates.
- The topmost white cloud radius is reduced from 31 to 22 world units.
- Vertical background gradient: soft Tiffany-inspired turquoise at the top, original sky blue at the bottom.
