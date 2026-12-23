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

## Interactive finale (V5)
The original single-tree V4 animation, colors, typography, and timings are unchanged. The interactive finale unlocks at 19.5 seconds, when the greeting is fully visible and the tree is rotating; the original ambient particles continue.

- Click, hold, or drag above the bottom cloud area to produce a stream of soft pastel gradient stars without outlines, one every 80 ms per pointer.
- Stars collide with the rotating tree's projected cloud outlines and the rasterized greeting letters, bounce, then settle into a pile along the bottom.
- Click the bottom of the tree or anywhere below it to launch 1–3 little fireworks rising from the touch point. Holding repeats after 0.65 s. All emitters share a 0.55 s minimum firework launch interval.
- Up to 440 interactive stars are retained. Older settled stars recycle when the limit is reached. Firework particles are separately capped.
- Supports mouse and touch, including multitouch. R restarts, F toggles fullscreen where supported. Refresh to restart on mobile. Resizing resets the interactive particles.
- To update the original GitHub Pages site, replace its root index.html with this file. No external dependency or server is required.

## V6 · Music
The first click starts both the animation and an instrumental arrangement of Jingle Bells by James Lord Pierpont. This custom 75 BPM arrangement uses synthesized soft piano, harp, bass and bells. It loops after 89.6 seconds. The note button or M pauses and resumes the music. R resets the page. The audio is embedded in index.html, so that single file can replace V5 on GitHub Pages. The lowercase greeting is unchanged.
