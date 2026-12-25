# Verification record — release 0.2.1 (2026-12-25)

## Automated

- `npm test`: 181 pass, 0 fail (run 2026-12-25 on the generated repository).
- `check-new-demo.mjs` of the demo hub (starter naming citymeter-shell 0.7.8): every check passes (files, shell, discovery, languages, versions, identity, trend, trend-files, hygiene, campus, budget).
- Data: the page's default view holds every listing of the export (390); 363 of them pass the sheet's count rule. The sheet was read on 2026-12-25; the export's SHA-256 is `41c6556d49ec94ed492af229f13e198585491944ef828c092eac5ffb5ccd8f55`.
- Brand marks: 76 of 151 brands; every file used has the SHA-256 the research register records for that brand id, and the bytes in the sprite have the SHA-256 the manifest records.
- Contact data: no published file carries a telephone number, an e-mail address or a LINE account, read percent-decoded too; 6 source links are withheld for that reason.

## Rendered locally

- 2026-12-25, headless Chromium with software WebGL, the files of this release served from a local web server beside what the sibling demos publish. The basemap's tile host is not reachable there, so the basemap itself (roads, water, context buildings) was empty.
- Five views: Thai, light, 1440 × 900 · English, dark, 1440 × 900 · Thai, light, 393 × 740 · English, dark, 393 × 740 · Bangkok in Thai, light, 1440 × 900.
- In all five: no error in the console, no failed request of the page's own, no sideways scroll, no clipped text, no text under 12 px, no English string missing (`window.__citymeterI18n.missing` empty), no map label that reads 0.
- What the first view said: “390 รายการในทะเบียนวิจัย · 363 ผ่านเกณฑ์นับของชีต · 27 รอตรวจหรือไม่นับ · รายการซ้ำและส่วนย่อย 1 รายการแสดงไว้ แต่ไม่รวมในยอดพื้นที่” · “9% ของแบรนด์อยู่ใน 3 ย่านนี้ สยาม · เมืองทองธานี–อิมแพ็ค · ย่านบางกะปิ (แกนการค้าลาดพร้าว) 14 จาก 150 แบรนด์ · 15 จาก 389 รายการ”; in English: “390 listings in the research register · 363 pass the sheet’s count rule · 27 wait for a check or are not counted · 1 duplicate listing or part of a listed place is shown and left out of the area totals”. The legend read “ย่าน · จำนวนแบรนด์”; Bangkok: “98 รายการในทะเบียนวิจัย · 83 ผ่านเกณฑ์นับของชีต · 15 รอตรวจหรือไม่นับ”.

## Live

- Release 0.1.0 was published on 24 December 2026; the files GitHub Pages served were compared byte for byte with the repository: 107 of 107 the same.
- Release 0.2.0 was published on 25 December 2026; the files GitHub Pages served were compared byte for byte with the repository: all the same.
- The live check of release 0.2.1 is written here after it is published.

## Not checked

- Whether each listing is an open shop today (no field visit).
- Whether each brand's mark is its current one (the research register's file is taken as it is).
- Browsers other than Chromium.
- A mall's campus with the real building tiles: the tile host is not reachable where this release was built, so it was drawn with stand-in buildings (Beauty Stores and Car Service for release 0.2.1); the real ones are to be looked at on the published page.
- The English names of brands and shops (they stay as their sources write them).
