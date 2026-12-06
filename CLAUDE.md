# Cat Zania Hotel & Pet shop website

Static one-page site: `index.html` + photos in `img/`. No build step. Open `index.html` in a browser to preview.

## Business facts (source of truth)
- Cat hotel, grooming, cat supply shop. 121/1488 Tha Raeng, Bang Khen, Bangkok 10220 (Ekanakorn village near Watcharaphon junction, first soi on the right).
- Open 09:00–18:00. Phone 096 954 9226 (hotel), 099 446 9449 (grooming). LINE @catzania. FB https://www.facebook.com/profile.php?id=61557066044678. IG https://www.instagram.com/catzania_hotel
- Rooms (17): Small 110×95×60 cm 199 THB/night (4), Large 120×240×60 cm 350 (9), Large VIP 240×240×60 cm 500 (4). Small is a promotional rate (shown with a "Promo" badge). 5–9 nights −5%, 10+ nights −10%. Food is not included: owners bring their cat's own food.
- Every room: 30,000 BTU air-con running 24 h, CCTV viewable 24 h, air purifier, dehumidifier, pet-safe cleaning, security system. No staff sleeps on site overnight: never claim one does.
- Grooming (short / dense short / long): Basic 350/400/450, Special 450/500/550, Premium 550/650/700. Short clip 650, scissor cut 750. Add-ons: spot trim 150/spot, mat removal 50/spot, nails-eyes-ears 100, stud tail 50, antifungal shampoo 150, flea & tick 300. Difficult cats +100–500.
- Free pick-up/drop-off within 5 km.
- Stay rules: vaccine book required; booking 50% deposit, walk-in 100%; 24-hour days from check-in time, overtime 20 THB/hour rounded up.

## Design rules
- Brand navy `#011383` (from logo), white, rubberwood `#b67a3a`, star yellow `#f2b630` only for stars and the Small room's promo badge. Font: Anuphan (Google Fonts).
- Photos sit in white rounded "door" frames (`.door`), echoing the real glass cabinet rooms. Rooms section is drawn to true scale.
- Bilingual: every string is `<span class="th">…</span><span class="en">…</span>`; the button toggles `data-lang` on `<html>`. Always add both languages.
- Avoid generic AI-template look: no all-caps labels, no emoji icons, no gradient cards, no invented reviews.
