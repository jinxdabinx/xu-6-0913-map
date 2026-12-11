# 柚子茶 map

Places from @xu.6_0913's TikTok captions, on a map with a category filter.

- Videos read: 333 (333 TikToks (all of them)).
- Places: 947. Categories: Food 858, Sights 73, Shopping 10, Stays 6.
- Cities: Taipei 344, New Taipei 212, Taoyuan 103, Taichung 69, Yilan 42, Tainan 40, Chiayi 25, Changhua 21, Kaohsiung 20, Taitung 18.
- Pins: no pin 786, found by name 81, exact 69, street level 11.

## How it was made
1. Video list collected from the TikTok profile page (signed out).
2. Each video page downloaded; caption read from its embedded JSON.
3. Places taken from captions: addresses plus the shop name next to them; for captions that only list shop names, the name alone.
4. Pins from OpenStreetMap (Nominatim). "Exact" = house number matched; "street level" = right street; "found by name" = no address in the caption, pin came from searching the shop's name, so check it.
5. Category (Food, Shopping, Sights & activities, Stays) guessed from the name and caption words.

The same place in several videos is one entry, noted as "Also in N other videos".
