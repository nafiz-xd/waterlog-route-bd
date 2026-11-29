# Waterlog Route BD — Borshay Dhaka: Kon Rasta Dubey, Kon Rasta Shukno

Dhakar borshakale report kora pani-joma (waterlogging) spot-er ekti sadharan guide — kon elakay bhari brishtite pani jome, ar shekhan theke bachte shukno bikalpo rasta konta.

Live demo: GitHub Pages-e `index.html` khullei cholbe — kono build step lage na.

## Ki ache

- **20 ta report kora spot** — Mirpur 10, Mirpur 11, Kazipara, Shewrapara, Dhanmondi 27, Shantinagar, Moghbazar, Malibagh, Rampura, Karwan Bazar, Tejgaon, Mohakhali, Banani 11, Uttara, Jatrabari, Nazimuddin Road (Old Dhaka), Green Road, Kalabagan, Elephant Road, Farmgate
- **Prottek spot-e:** elakar nam, severity (Halka / Majhari / Bhoyonkor), bhari brishtite ki hoy (ek line), ar shukno bikalpo rasta
- **Khujo ar filter:** elakar nam diye search, severity diye filter — filter share kora jay (`?q=mirpur&sev=bhoyonkor`)
- **Schematic map (inline SVG, CDN lage na):** 20 ta spot severity-ronger dot diye bosano — dot-e chap dile elaka, severity ar bikalpo rasta dekhay; card theke "Map-e dekho" chap dile map-er oi dot highlight hoy. Eta scale-e mapa ashol map na, shudhu jayga bojhanor jonno; puropuri offline cholbe
- **Dark mode** toggle (system preference onujayi shuru hoy, pochondo save thake)
- **Bangla-first UI** — Baloo Da 2 (heading) + Hind Siliguri (body)

## Gurutto-purno sotorkota

> Egula report kora spot — brishtir poriman onujayi obostha bodlay, ber howar age verify koro.

Ei page-e **kono live ba real-time pani-jomar data nei**, ar kono spot-er **pani-r govirota mapa hoy ni** — severity (Halka / Majhari / Bhoyonkor) shudhu dharona-mulok. Spot-er tottho bivinno somoye manusher report theke newa; ber howar age obossoi ashe-pasher karo kach theke ba sorasori jene nao.

## Design

- Palette: monsoon-teal — primary `#0F766E`, accent blue `#0369A1`, halka `#F0FDFA` background; dark mode-e deep slate-teal palette (UI UX Pro Max colors.csv row 37 theke newa)
- Severity rong: Halka amber, Majhari orange, Bhoyonkor red — prottek card-e ekta "pani-r level" strip ache
- Signature detail: prottek card-er bikalpo rasta dashed line diye alada kora — map-e aka detour-er moto
- Layout: RAM card grid (`repeat(auto-fit, minmax(min(100%, 300px), 1fr))`), `clamp()` fluid type, semantic color token, 4px spacing grid; animation shudhu transform + opacity

## Chalano

Shudhu `index.html` browser-e kholo, ba GitHub Pages-e main branch-er root theke serve koro. Map inline SVG, tai puropuri offline cholbe; shudhu Google Fonts (Baloo Da 2 + Hind Siliguri) CDN theke ashe — offline-e system font-e pore jabe.
