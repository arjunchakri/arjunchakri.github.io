# Wedding invitation — arjunchakri.github.io/wedding

Single-page bilingual (EN / తెలుగు) invitation. Share `?lang=te` for the Telugu version.

## Our Story section
Artwork lives in `wedding/images/` (`hero.jpg` for the hero circle, `story-*.jpg` for the swipe carousel);
edit the `GALLERY_IMAGES` list in `index.html` to add or reorder pictures.
The Google Photos card shows self-hosted thumbnails (`images/album-*.jpg`) and links to the shared album;
the two videos are cards that open directly on YouTube. Keep images around 1000px wide and under 350 KB.

## Fill in details
Edit the `CONFIG` block near the top of the `<script>` in `index.html`:
- `weddingVenueName` / `weddingVenueMapsQuery` — shows the venue + "Open in Google Maps" on the Wedding card.
- `contacts` — `[{ name: "Arjun", phone: "+91XXXXXXXXXX" }]` shows the RSVP (Call / WhatsApp) section.

Calendar times live in `EVENTS` (UTC; IST = UTC+5:30). Wedding starts 6:00 PM IST (24 Feb); reception 7:00 PM IST (28 Feb).

## Link preview
`og-image.jpg` (1200x630) is what WhatsApp/iMessage show. The page is `noindex` (not listed in Google);
remove the `robots` meta tag in `<head>` if you want it searchable.
