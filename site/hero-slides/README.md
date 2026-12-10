# Home page hero slides

For the three new slides on the esimtime.com home page hero ("Kendi planını oluştur", "Hediye eSIM",
"Kullandığın kadar öde"). Put here with the owner's approval on 10 Dec 2026.

## Phone in hand, empty screen

Same hand, phone, angle and size as `esimtime-fe/public/assets/images/landing-page/phone-agent-tr.webp`: 1328x1550.
The source is `phone-chat.webp` in the same folder, scaled 1.5x.

- `phone-hand-empty.png`: the screen is transparent. Put the screenshot behind this image. The camera island stays on top.
- `phone-hand-black.png`: the same with a plain black screen.

Screen corners in pixels (x, y), where the straight screen edges meet. The screen itself has rounded
corners inside these points (radius about 70 px). These are the points phone-agent-tr.webp was fitted to:

| Corner | x | y |
|---|---|---|
| Top left | 748.8 | 25.2 |
| Top right | 1247.8 | 48.9 |
| Bottom right | 1126.2 | 1296.5 |
| Bottom left | 620.7 | 1234.2 |

Keep the screenshot's own proportions: crop it to the screen's shape, never stretch it.

## Optional photos (Pixabay, free for commercial use, no attribution)

- `pixabay-7667678.jpg`: a man with a suitcase looking at his phone, plain grey studio background (easy to cut out).
- `pixabay-7012863.jpg`: a woman walking with a suitcase and her phone on a street.
- `pixabay-4631194.jpg`: a woman carrying wrapped gifts on a snowy street.

The `.json` files hold the source and licence. Pixabay's large versions (1280 px tall), backgrounds not cut out.
