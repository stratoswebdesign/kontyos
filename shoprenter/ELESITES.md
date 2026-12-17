# Élesítési forgatókönyv – kontyos.hu (Shoprenter, Párizs téma)

## ÉLESÍTVE – 2026-12-17 ~16:35: főoldali Lighthouse-javítások, látható változás nélkül (aktív téma: „Kontyos 25”, `paris_27`)
- Kérés (Artúr): a mobil Lighthouse-riport minden pontja javuljon, de a dizájn ne változzon.
- Mérés (PageSpeed, mobil): előtte 29–61 / 87 / 96 / 100 (CLS 1,08, LCP 5,3 s, TBT 760 ms) → utána 71 / 97 / 100 / 100 (CLS 0,06, LCP 3,9 s, TBT 420 ms). Asztali: 74 / 97 / 100 / 100.
- `ky-home.tpl` (`src/` helyett `/home/user/work/mkhome.py`-jal generálva, ld. ág `perf-fooldal-2026-12-17`): webp méretváltozatok `img/r/**` (120–2000 px) `srcset`/`sizes`-szal, mért megjelenítési méretek alapján; a rejtett szezonhősök képei `loading="lazy"`; a karácsonyi hős Don Cherry képe `fetchpriority="high"`; korai szezon-szkript + CSS a snippet elején (`html[data-ky-season]`), így a nem aktív szezonhős már az első festéskor rejtett (ez okozta a CLS 1,0-t); hős `margin-top` inline szkript; `.t-fhead h3` `aria-level="2"`.
- `ky-header.tpl`, `ky-footer.tpl`: logók jsDelivr-ről; lábléc `h4` `aria-level="3"`.
- `common/pagehead.tpl`: viewport csak a főoldalon `width=device-width, initial-scale=1` (`requestUri|split('?')|first == '/'`; máshol marad a régi, iOS-input-zoom miatt); preconnect cdn.jsdelivr.net + PrataHU font preload; Quicksand és fancybox CSS `media="print" onload` (+ noscript); slick `defer`; `kontyos.css` → jsDelivr `@be87226` (cdn-assets ág).
- `common/footer_scripts.tpl`: globális JS `ky-live-1215c.js` → jsDelivr `@be87226/shoprenter/assets/ky-live-1217.min.js` (forced reflow csökkentve: `fit()` csak változáskor ír, `fitWords()` egy mérési körben; minifikálva); `setMainPadding` null-védelem.
- `sections/header.tpl`: üres `<span id="js-hamburger-icon" hidden>` a `mobile_menu2` előtt (a modul szkriptje addEventListener-hibát dobott).
- `common/footer.tpl`: Széchenyi-link `aria-label`.
- **jsDelivr:** a teljes repó (>50 MB) GH-csomagként 403-at ad, ezért a CDN-fájlok a kis, árva `cdn-assets` ágon vannak (C1 `24fee5b` képek+font, C2 `be87226` + css/js). **Ezt az ágat törölni/átírni tilos.** A `src/build.py` és a `shoprenter.py` még github.io URL-eket generál: újrageneráláskor át kell állítani.
- Ellenőrzés: régi/új DOM-összevetés 412 és 1440 px-en (870 elem, csak 1 px alatti eltérés), konzolhiba 0, axe: heading-order, meta-viewport, link-name (Széchenyi) megszűnt; maradt: color-contrast (Artúr döntése kell), admin-only szerkesztőlink.
- Visszaállás: „Kontyos 24” (`paris_26`) aktiválása.
- Következő kiadás alapja: friss másolat a `paris_27`-ből.

## ÉLESÍTVE – 2026-12-17 ~14:45: Black Friday blokkok ki a sablonokból (aktív téma: „Kontyos 24”, `paris_26`)
- Kérés (Artúr): a BF-blokk ne legyen az oldalon sehol. Ok: a főoldal (`ky-home`) és a Csomagajánlatok (`ky-page-csomagok`) BF-blokkja (`data-season="bf"`) a HTML-ben maradt, csak a `kontyos.js` dátumos szezonváltója rejtette el (`hidden`) – szövegkinyerők, JS nélküli látogatók és keresők látták.
- Kiadás: „Kontyos 24” (`paris_26`, a `paris_25` másolata): `ky-home` 1 blokk (BF hero + `#bf-csomagok-home`), `ky-page-csomagok` 2 blokk (BF hero, `#pk-bf`) kivágva; a `bf karacsony` közös blokkok (koktélcsomagok, forralt) maradtak. Szerverről visszaolvasva: 0 találat. Második fájl mentése most is csak oldal-újratöltés után ment.
- Mérés: sitemap 97 oldala + /black-friday 301 célja: mind `paris_26`, „black friday” / `data-season="bf"` / `KY-BF` = 0.
- Repó: a két snippet és a demó `index.html`, `csomagok.html` ugyanígy vágva. A `src/build.py` még generálja a BF-blokkot: újrageneráláskor ki kell venni.
- Következő kiadás alapja: friss másolat a `paris_26`-ból.

## ÉLESÍTVE – 2026-12-15 ~15:40: karácsonyi csomagok – DRS 5 palack, mini-kosár ár, ingyenes szállítás a kosárban (aktív téma: „Kontyos 23”, `paris_25`)
- Kérés (Artúr): a PIRI nélküli 5 palackos csomagokon a betétdíj is 5 palack legyen; a talált hibák (mini-kosár régi ár, „ingyenes szállítás” ellentmondás) javítása.
- Admin #522 és #531: Termék kiegészítők „Betétdíj – 6 db” (DRS02, addon 6) → „Betétdíj – 5 db” (DRS 06, addon 17). Kosár: 17 990 + 250 = 18 240 Ft, 10 990 + 250 = 11 240 Ft.
- Az „Ingyenesen szállítható” (`free_shipping`) a Shoprenterben be van kapcsolva: #522, #536, #539 (a katalógus `free: true` ezekkel egyezik) → a landing/E09 felirata helyes volt, a saját kosár-szkript nem nézte.
- Globális JS: `ky-live-1215c.js` (fájlkezelő gyökér) = `ky-live-bw1129m.js` +
  (1) `edes-unnepek` 17990 / drs 250 / „5 tétel”, `konnyu-karacsony` 10990 / drs 250 / „5 tétel”;
  (2) Shoprenter-kosár: `free = base >= LIMIT || sorok között free csomag`; a sorokat név szerint is a katalógushoz köti (`byName`), mert a csomagok Shoprenter-URL-je (`/edes-unnepek-borcsomag-522`) nem a katalógus `url`-je;
  (3) mini-kosár: `free: base >= LIMIT || !!p.free`.
  Köztes fájl: `ky-live-1215b.js` (1+3 és a byName nélküli 2), árva: `ky-live-bw1215.js` (első lekérés 404-et cache-elt – feltöltés előtt sose kérd le).
- Kiadás: „Kontyos 23” (`paris_25`, a `paris_24` másolata), csak `common/footer_scripts.tpl`: `ky-live-bw1129m.js` → `ky-live-1215b.js`, aktiválás után (élő témában) → `ky-live-1215c.js`. Visszaolvasva.
- Mérés: /karacsonyi-ajandek-bor `ky-live-1215c.js`; mini-kosár Édes Ünnepek „17 990 Ft · Ingyenes a szállítás!”, Könnyű „10 990 Ft · még 13 760 Ft”; kosár Édes Ünnepek: „Ingyenes a szállítás”, DRS 250, 18 240 Ft. Tesztkosár kiürítve.
- E09 (1041754): betétdíjat nem említ, árak helyesek – nem változott.
- Következő kiadás alapja: friss másolat a `paris_25`-ből; a globális JS alapja a `ky-live-1215c.js`.

## ÉLESÍTVE – 2026-12-14 ~22:50: Black Friday csomagok végleg nem rendelhetők (admin + 301, sablon nem változott)
- Ok: a BF Mini (#497, KY-BF-DISZKONT) és a BF Prémium (#500, KY-BF-PREMIUM) a kampány után is **Engedélyezett** volt, `available` = Igen, készlettel (Raktár 1: 67 / 52), és a /black-friday oldal (információs oldal 72) élt, működő „Kosárba teszem” gombokkal. Így jöttek a kampány utáni BF-rendelések (pl. #117852 dec. 13. 16:19, #117864 dec. 13. 20:40 – Mini).
- Admin: #497 és #500 → **Letiltott**, `available` = Nem (készletszám nem módosítva). Termékoldaluk: „A termék nem található!”; kosárba POST (`product_id` 497/500) nem kerül a kosárba (ellenőrizve). Feedekből/sitemapből kiesnek.
- Információs oldal 72 (/black-friday) → **Letiltott** (a kötelező cím mező üres volt, „Black Friday” lett).
- 301 (új): `black-friday`, `black-friday-mini`, `black-friday-premium-500` → `kedvezmenyek/csomagajanlatok`. A régi `black-friday-diszkont`, `black-friday-premium`, `black-friday-diszkontcsomag-497` láncban szintén ide visz. UTM-es hírlevél-linkek is (ellenőrizve).
- A főoldal és a Csomagajánlatok BF-blokkja dátum szerint rejtett (nem látszik); a sablonokban maradt, de a letiltott termék miatt nem rendelhető.
- Visszakapcsolás (2027-es BF): #497/#500 Engedélyezett + available Igen, oldal 72 Engedélyezett, a három új 301 törlése.

## ÉLESÍTVE – 2026-12-14 ~19:30: MINDEN PIRI forralt elfogyott (az epres is) + karácsonyi csomagok PIRI nélkül (aktív téma: „Kontyos 22”, `paris_24`)
- Kérés (Artúr): minden forralt és a forralt csomag „Elfogyott”; a két karácsonyi csomagból a forralt ki mindenhonnan (web, e-mail, hirdetés). Döntés (kártya): arányos ár – Édes Ünnepek 17 990 Ft (lista 20 150), Könnyű karácsonyi 10 990 Ft (lista 13 750), 5 palack.
- Admin: új készletállapot „Elfogyott” (stock_status_id 15, EN „Sold out”). #486 epres, #445 klasszikus, #493 narancsos: látható, `available` = Nem, raktárak 0, minden készletállapot 15 → a termékoldalon „Elfogyott”, natív kosárgomb nincs. #535 csomag: Letiltott marad, állapot 15.
- #522 Édes Ünnepek: bruttó 20 150, akciós 17 990; leírás HU+EN „5 palackos…”, PIRI-sor ki; főkép `kontyos-edes-unnepek-v5.jpg`. #531 Könnyű karácsonyi: 13 750 / 10 990; rövid leírás és leírás PIRI nélkül; főkép `kontyos-konnyu-karacsony-v4.jpg`. Termékoldalon ellenőrizve (Shoprenter a kedvezményt −10%-nak kerekíti, a snippet −11%-nak).
- Repó (f46129c, b75033a): `SEASON_PACKS` két csomag, epres `avail: false`, karácsonyi herókban a PIRI-k helyett Édes eperbor / meggybor. Patch: `shoprenter/upload/patch-2026-12-14c.json` (7 snippet).
- Kiadás: „Kontyos 22” (`paris_24`, a `paris_23` másolata): ky-home, ky-page-csomagok, ky-page-karacsony, ky-page-forralt, ky-page-pirimama, ky-p-epres-…, ky-p-narancsos-…; visszaolvasva: a karacsony/forralt/pirimama/ky-p fájlok bájtra = repó; home és csomagok célzott csere. Élőben 8 oldal: `paris_24`, PIRI kosárgomb 0, 17 990 / 10 990 megjelenik, régi ár 0.
- E-mail E09 (1041754, dec. 18.): árak, −20%, csomaglisták PIRI nélkül; képek: `em26-x-ph-edes-unnepek-5.jpg`, `em26-x-ph-konnyu-5.jpg` (repó `img/email`), hero `em26-x-hero-e09-v2.jpg` (narancsos PIRI helyett Berry Secco, böngészős vásznon szerkesztve) – mind a fájlkezelő gyökerében. E10 és a vásáros levelek nem érintettek.
- Hirdetések: Google-ön csak a Shopping fut (a feed a készletállapotot viszi, a PIRI-termékek kiesnek); Meta: a fiók a Chrome-ban nem elérhető (profilváltás kell) → forralt hirdetések leállítása és a karácsonyi csomagkreatívok ellenőrzése függőben.
- Következő kiadás alapja: friss másolat a `paris_24`-ből.

## ÉLESÍTVE – 2026-12-14 ~10:30: PIRI forralt csomag LE (klasszikus és narancsos PIRI elfogyott), csak az epres rendelhető (aktív téma: „Kontyos 21”, `paris_23`)
- Kérés (Artúr): az epres kivételével minden PIRI-palack elfogyott → a csomag le mindenhonnan (webshop, e-mailek, hirdetések), egyenként is csak az epres legyen rendelhető.
- Repó (b3f74c6, 25cf722): `catalog.json` – klasszikus és narancsos `avail: false`; `HIDDEN_PACKS = {'forralt-6'}`; `hb()` (hero-palack hotspot) elfogyott palacknál „Elfogyott”, kosárgomb nélkül. Patchek: `shoprenter/upload/patch-2026-12-14.json`, `patch-2026-12-14b.json`.
- Admin: #535 (KY-PIRI-5) **Letiltott**, nem rendelhető, készlet 0, „Jelenleg nem elérhető” (39 db fogyott a 60-ból). #445 klasszikus és #493 narancsos: látható marad, `available` = Nem, „Jelenleg nem elérhető” → nincs natív kosárgomb. #486 epres változatlan.
- 301: 949 (`piri-mama-forraltbor-csomag-5-palack-535`) → `forralt-bor`; új: `piri-mama-forraltbor-csomag` → `forralt-bor` (az elküldött E07 linkjei is ide futnak).
- Oldal 76 (/forralt-bor) meta HU+EN: csomag említése nélkül.
- SalesAutopilot: E08 (1041753) „Otthonra – PIRI Mama palackban” csomagblokk kivéve, visszaolvasva 0 találat; E07 már ki volt küldve (dec. 6.); E09, E10, vásáros levelek tiszták.
- Kiadás: „Kontyos 21” (`paris_23`, a `paris_22` másolata), 12 snippet (ky-home, ky-page-csomagok/-forralt/-pirimama, 8× ky-p-…). Szerverről visszaolvasva: forralt-6 = 0, KY-PIRI-5 = 0, klasszikus/narancsos data-add = 0. A `ky-page-csomagok` és a `ky-home` élőben eltér a repótól → célzott csere. Szerkesztő: fájlonként oldal-újratöltés kell, különben a Mentés nem ment.
- Mérés (cache-törlés nélkül): főoldal, /forralt-bor, /pirimama, Csomagajánlatok, /karacsonyi-ajandek-bor: `paris_23`, csomag 0, klasszikus/narancsos kosárgomb 0, epres van.
- Meta: a két forralt csomagos hirdetés (Split 120253816474860717, HERO 120253816607650717) leállítása a Chrome Facebook-profilján múlik (fiókhozzáférés).
- Következő kiadás alapja: friss másolat a `paris_23`-ból.

## ÉLESÍTVE – 2026-12-11 ~15:45: Édes Ünnepek és Könnyű karácsonyi csomag – klasszikus PIRI → epres PIRI (aktív téma: „Kontyos 20”, `paris_22`)
- Kérés (Artúr): mindkét karácsonyi csomagban a klasszikus (sötétkék) PIRI Mama forralt bora helyett az epres legyen. Ár változatlan (mindkét PIRI 2 190 Ft): Édes Ünnepek 22 340 → 19 900 Ft, Könnyű karácsonyi 15 940 → 12 900 Ft.
- Repó (2dcd524): `SEASON_PACKS` edes-unnepek + konnyu-karacsony tétel; `img/csomag/pack-edes-unnepek.webp`, `pack-konnyu-karacsony.webp` újragenerálva (GitHub Pages-ről töltődnek, a kosárkép is); Shoprenter-főképek: `shoprenter/upload/kontyos-edes-unnepek-v4.jpg`, `kontyos-konnyu-karacsony-v3.jpg`.
- Admin #522: Ismertető HU+EN „Epres PIRI Mama forralt bora 1 l”, főkép `kontyos-edes-unnepek-v4.jpg` (fájlkezelő gyökér). #531: Rövid ismertető + Ismertető HU+EN („…és az Epres PIRI Mama forralt borából”, lista: „Epres PIRI Mama forralt bora 1 l”), főkép `kontyos-konnyu-karacsony-v3.jpg` (korábban `product/Kontyos2026/kontyos-konnyu-karacsony-v2.jpg`). Mentés: „Ment és szerkeszt”, valódi kattintással; a termékoldalakon (`/edes-unnepek-borcsomag-522`, `/konnyu-karacsonyi-borcsomag-531`) ellenőrizve.
- Kiadás: „Kontyos 20” (`paris_22`, a `paris_21` másolata): `ky-home`, `ky-page-karacsony`, `ky-page-csomagok` – célzott csere a két csomagkártyában (kép + alt + tartalomsor); a `ky-page-karacsony` bájtra = 2dcd524, a másik kettő élőben eltér a repótól (régi eltérés), ott csak a kártyák változtak. Szerverről visszaolvasva egyezik.
- Mérés: főoldal, /karacsonyi-ajandek-bor, /kedvezmenyek/csomagajanlatok – 6/6 lekérés `paris_22`, a kártyákban 0 klasszikus, 1-1 epres. Cache-törlés nem kellett.
- A PIRI-palackok készlete a webshopban helykitöltő (1000, készletcsökkentés nélkül), a csomagoké sincs a palackokhoz kötve → a valós epres készletet a webshop nem mutatja.
- Következő kiadás alapja: friss másolat a `paris_22`-ből.

## ÉLESÍTVE – 2026-12-10 ~15:00: PIRI Mama forraltbor csomag VISSZA, új összetétellel, max. 60 db (aktív téma: „Kontyos 19”, `paris_21`)
- Kérés (Artúr): a forralt csomag kerüljön vissza: 3 epres, 1 klasszikus (sötétkék), 1 narancsos; limit 60 db.
- Repó (1364cfa): `FORRALT6` új sorrend, `HIDDEN_PACKS = set()`, `limit=60`, /pirimama leírás „3 epres, 1 klasszikus és 1 narancsos”, `img/csomag/pack-forralt-6.webp` újragenerálva. Ár változatlan (10 950 → 8 760 Ft).
- Admin #535 (KY-PIRI-5): **Engedélyezett**, főkép `kontyos-piri-mama-forralt-csomag-v2.jpg` (1059×1059, fehér alap, fájlkezelő gyökér), készlet `quantity` = `quantity_2` = 60 (Raktár 1 levon), elfogyás esetén „Jelenleg nem elérhető” (nem rendelhető tovább, mint a BF Mini).
- 301: a `piri-mama-forraltbor-csomag` → `forralt-bor` szabály törölve; a 949-es (`…-5-palack-535`) vissza → `piri-mama-forraltbor-csomag`. A termékoldal 200.
- Oldal 76 (/forralt-bor) meta: „…alkoholmentes forró ital és forraltbor-csomag.”
- Kiadás: „Kontyos 19” (`paris_21`, a `paris_20` másolata, benne a 12-07-es „Értesítést kérek” javítás is), 7 snippet: 6 db élő = 9f1453b bájtra → 1364cfa; `ky-page-csomagok` élőben eltér → célzott beszúrás (forralt szezon csomagblokk + „Forralt csomag” blokk, a régi transzformáció fordítottja). Szerverről visszaolvasva mind egyezik. Mentés: csak valódi egérkattintással a Mentés gombra (JS `.click()` nem ment).
- Mérés (Cache törlés után): főoldal, /forralt-bor, /pirimama, Csomagajánlatok, 4 PIRI termékoldal, csomag termékoldal: 200 + `paris_21`, a csomag mindenhol megjelenik.
- Nyitott: élő `llms.txt` (fájlkezelő) – most a repóé is listázza a csomagot, a fájlkezelőben lévő régi is; nem kell hozzányúlni.
- Következő kiadás alapja: friss másolat a `paris_21`-ből.

## ÉLESÍTVE – 2026-12-05 ~18:05: PIRI Mama forraltbor csomag (5 palack) rejtve – mindenhonnan (aktív téma: „Kontyos 18”, `paris_20`)
- Kérés (Artúr): a forralt csomag kerüljön le a weboldal minden részéről, legyen láthatatlan.
- Repó (4b12b7a): `HIDDEN_PACKS = {'forralt-6'}` a `src/build.py`-ban; ha benne van, kimarad: /forralt-bor „Forraltbor-csomag” blokk, Csomagajánlatok forralt-szezon csomagblokk
  (a forralt hero „A csomagok →” az Újbor-blokkra ugrik, `id="pk-forralt"`) és „Forralt csomag” blokk, /pirimama csomag-kártya (csak a bögre marad, `.pm-ups.one` középre),
  4 PIRI termékoldal „Forralt csomag” szekciója, `catalog.js`, `llms.txt`.
- Kiadás: „Kontyos 18” (`paris_20`, a `paris_19` másolata), 7 snippet: `ky-page-forralt`, `ky-page-pirimama`, 4× `ky-p-…piri…` (élő = 2a99d7f, bájtra) + `ky-page-csomagok`
  (élőben eltért a repótól → célzott blokk-kivágás az élő tartalmon, ugyanaz a transzformáció a repó előző verzióján bájtra a 4b12b7a-t adja). Szerverről visszaolvasva egyezik.
- Admin: termék #535 (KY-PIRI-5) **Letiltott** (nem törölve) → kategória-lista, kereső, sitemap, Merchant/Meta feed kiveszi; a termékoldal „A termék nem található!”.
  Tartalmi oldal 76 (/forralt-bor): meta description „…valamint alkoholmentes forró ital.”; a cím mező üres volt, a mentéshez kötelező → „Forralt bor” (HU+EN), így az og:title is ez.
- Mérés: asztali + iPhone (főoldal, /forralt-bor, /pirimama, Csomagajánlatok, Kedvezmények, 4 PIRI + bögre termékoldal, karácsony, kereső „forralt”/„csomag”) mind `paris_20`,
  `forralt-6` / KY-PIRI-5 / „forraltbor csomag” 0 találat. Chrome-ban vizuálisan rendben. Cache-törlés nem kellett.
- Nyitott: az élő `llms.txt` (`/custom/kontyos/image/data/llms.txt?v=2`, fájlkezelő) még listázza a csomagot – a repó `llms.txt`-je javítva, fel kell tölteni.
  A globális `ky-live-bw1129m.js` katalógusában bent maradt (adat, nem jelenik meg; kosárba úgysem tehető).
- Visszakapcsolás: `HIDDEN_PACKS`-ból törlés + build + a 7 snippet kiadása + #535 Engedélyezett + oldal 76 meta.
- Következő kiadás alapja: friss másolat a `paris_20`-ból.

## ÉLESÍTVE – 2026-12-01 17:35: Édes Ünnepek – klasszikus PIRI a narancsos helyett; karácsonyi herók: Berry Secco (aktív téma: „Kontyos 17”, `paris_19`)
- Kérés (Artúr): a narancsos PIRI Mama elfogy → az Édes Ünnepek csomagban mindenhol a klasszikus (sötétkék címkés) PIRI Mama forralt bora; a herókban a narancsos helyett a kék, erdei gyümölcsös Berry Secco.
- Repó (845f8aa): `SEASON_PACKS` edes-unnepek tétel; `xmas_landing` hero (Epres PIRI, Don, **Berry Secco**); `PK_HERO['karacsony']` (klasszikus PIRI, Don, **Berry Secco**, Epres PIRI); `img/csomag/pack-edes-unnepek.webp` újragenerálva. Ár változatlan (22 340 → 19 900 Ft, mindkét PIRI 2 190 Ft).
- Admin, termék #522: Ismertető HU+EN: „PIRI Mama narancsos forralt bora 1 l” → „PIRI Mama forralt bora 1 l”; főkép `product/Kontyos2026/kontyos-edes-unnepek-v2.jpg` → `kontyos-edes-unnepek-v3.jpg` (1059×1059, fehér alap; a fájlkezelő dropzone-ja a gyökérbe töltötte fel, nem a Kontyos2026 mappába). A csomag készlete nincs a palackokhoz kötve (1000-es helykitöltő), ott nem kellett módosítás.
- Kiadás: „Kontyos 17” (`paris_19`, a `paris_18` másolata): `ky-home`, `ky-page-karacsony`, `ky-page-csomagok` – célzott blokkcsere (hb-palack + edes-unnepek kártya), az élő tartalomban minden régi blokk pontosan a várt számban volt; szerverről visszaolvasva egyezik. A forralt szezon herói (narancsos palackok) és a PIRI 5 palackos csomag nem változott.
- Mérés: főoldal, /karacsonyi-ajandek-bor, /kedvezmenyek/csomagajanlatok, /edes-unnepek-borcsomag-522 – asztali + iPhone, mind `paris_19`; a kártyákon és a karácsonyi herókban 0 narancsos, Berry Secco a herókban, a termékoldalon a v3 kép és az új lista. Chrome-ban vizuálisan is rendben. Cache-törlés nem kellett.
- Következő kiadás alapja: friss másolat a `paris_19`-ből.

## ÉLESÍTVE – 2026-11-29 21:45: PIRI Mama forró itala 0% – elfogyott (aktív téma: „Kontyos 16”, `paris_18`)
- Kérés (Artúr): a forró ital legyen elfogyott, ne lehessen rendelni – úgy, mint a Klára áfonyánál („Elfogyott” + letiltott „Értesítést kérek”).
- Admin (termék #487, Forró_Itala): Raktár 1 és Raktár 2 készlet 1000 → 0 (megjelenített 2000 → 0), „Nincs készleten állapot”: Jelenleg nem elérhető → **Nincs raktáron**
  („Elfogyott” állapot nincs a boltban). A termék Engedélyezett marad. Ellenőrizve: a Shoprenter a kosárba tételt elutasítja (a kosár üres marad).
  Visszakapcsolás: a két raktárkészlet visszaírása + `catalog.json` `avail: true` + kiadás.
- Repó: `catalog.json` `avail: false`; `src/pirimama.py` – a landing termékkártyája és JSON-LD-je figyeli az `avail`-t (Elfogyott / Hamarosan újra elérhető +
  letiltott „Értesítést kérek”); `src/pdp.py` – a PIRI- és a Don-elrendezés ragadós kosársávja (`pd-buybar`, `has-buybar`) elfogyott terméknél nem jelenik meg.
- Kiadás 1: „Kontyos 15” (`paris_17`, a `paris_16` másolata): `ky-p-piri-mama-forro-itala-0`, `ky-page-forralt` (kártya: Elfogyott, „+” nélkül), `ky-page-pirimama`.
  Az élő tartalom mindhárom fájlnál bájtra egyezett a 5129cd4-gyel → célzott csere, szerverről visszaolvasva egyezik. Mérés közben derült ki a termékoldal ragadós
  „Kosárba” sávja → Kiadás 2: „Kontyos 16” (`paris_18`, a `paris_17` másolata), csak a `ky-p-piri-mama-forro-itala-0` (sáv és `has-buybar` nélkül).
- Mérés: anonim asztali + iPhone lekérés (forró ital, /pirimama, /forralt-bor, klasszikus PIRI, Klára áfonya, főoldal) mind `paris_18`; a forró italnak sehol nincs
  `data-add` gombja, a klasszikus PIRI ragadós sávja megmaradt. Chrome: termékoldal és /pirimama-kártya rendben. Cache-törlés nem kellett.
- Tanulság (fájlszerkesztő): a JS-es tartalomcsere után a „Mentés” gomb gyakran `disabled` marad; ami működött: egy (akár hatástalan) valódi kattintás a gombra,
  aztán +„\n”-es csere, ~1,2 mp várakozás, vissza a pontos tartalomra (~1,2 mp) → a gomb aktív, a valódi kattintás ment („A fájl mentése sikeres.”).
- Nem változott: a globális JS (`ky-live-bw1129m.js`) – az „Illik mellé” ajánlókban a forró ital nem szerepelt. A kereső-találatlistában (K.p) még megjelenhet „+” gombbal;
  a kosár ilyenkor üres marad.
- Következő kiadás alapja: friss másolat a `paris_18`-ból.

## ÉLESÍTVE – 2026-11-26 16:55: Don Cherry koktélsor ujjal húzható (aktív téma: „Kontyos 14”, `paris_16`)
- Hiba (Artúr, telefonon): a koktélsor nem volt swipe-olható. Ok: érintésnél a böngésző a pointert implicit a megérintett koktélgombhoz köti; amikor a húzás
  elején `setPointerCapture`-rel átvettük a sorra, a gomb `lostpointercapture` eseménye felbuborékolt, és a kód húzásvégnek vette. Egérrel nincs implicit capture,
  ezért az egérhúzásos teszt nem fogta meg.
- Javítás (commit dac1ce0): `lostpointercapture` csak `e.target === vp` esetén zár. Teszt: CDP-s valódi érintésekkel (balra/jobbra húzás, függőleges görgetés a sáv
  fölött → az oldal görög, koppintás a szomszédra) – demóban és élesben is rendben.
- Kiadás: „Kontyos 14” (`paris_16`, a `paris_15` másolata), csak a `ky-page-doncherry` (b59ea91…), szerverről visszaolvasva egyezik. 132/132 oldal 200 + `paris_16`.
- Tanulság: mobil interakciót **érintéses** (CDP `Input.dispatchTouchEvent`) teszttel kell ellenőrizni, nem egérhúzással.
- Következő kiadás alapja: friss másolat a `paris_16`-ból.

## ÉLESÍTVE – 2026-11-26 14:28: DON CHERRY landing – `/don-cherry` (aktív téma: „Kontyos 13”, `paris_15`)
- Kérés (Artúr): a Graphasel Don Cherry landingjét a PIRI Mama szabályai szerint kitenni; a doncherry.hu a kontyos.hu/don-cherry címre irányítson.
- Forrás: Graphasel csomag (WeTransfer, nov. 26., Artúr Letöltések/`fejlesztesre`): Lovable TanStack-projekt (`don-cherry-cocktail-carousel.zip`, a képek csak
  Lovable-eszközmutatók → a hiányzókat a közzétett `don-cherry-cocktail-carousel.lovable.app` `/__l5e/assets-v1/…` címeiről töltöttük le), fontleírás (Poppins Bold, Archivo SemiExpanded; a kód Montserrat 800-at használ a címekhez).
- Átültetés (commit bbb6f23 + 14d18aa): `src/doncherry.py` → `doncherry.html` (a demófájl neve azért nem `don-cherry.html`, mert az a termékoldalak testvér-linkjével ütközne) → `snippets/ky-page-doncherry.tpl`.
  Saját `<style>` (.dc) és JS az oldalon, a jsDelivr-es CSS/JS változatlan. Képek: `img/doncherry/` (webp + életkép-videó 832/540 px, 0,8 / 0,36 MB) a GitHub Pagesről.
  - Valódi kosár: Vásárlás → `don-cherry`, `don-cherry-gyumolcse`; Koktélcsomag → `koktel-tonic` / `-negroni` / `-americano` / `-manhattan`; ár + termékoldal-link mindenhol.
  - Vásárlista: a Graphasel feliratai, dátum + élő státusz a közös FAIRS-ból (`data-fair`). Kapcsolat: mailto-űrlap helyett HIRLEVEL5 hírlevél; cím 6773 (a forrásban 6775).
  - Fejléc: sötétvörös (#7C000B), fehér logó, keret nélkül (`body:has(.dc)`); a Lovable fix menüje helyett ragadós belső menü.
  - Koktélsor: natív, végtelen, húzható/nyilazható (Embla helyett); a képek a betöltés után előtöltődnek (mobilon különben lapozáskor villant).
  - Koktélok oldal: link a landingre („Don Cherry világa…”).
- Tartalmi oldal **83** („Don Cherry meggyvermut”, SEO-URL `don-cherry`, a 80-as beállításaival; SEO-cím: `DON CHERRY – prémium édes meggyvermut | Kontyos`).
  Először Letiltottként, a téma aktiválása után Engedélyezett.
- Kiadás 1 (14:15): „Kontyos 12” (`paris_14`, a `paris_13` másolata): új `ky-page-doncherry`, `ky-page-koktelok` (élő = repó előző verziója, bd1bff6…),
  `information.tpl` mindkét `ky_imap`-be `"don-cherry": "ky-page-doncherry"`. Kiadás 2 (14:28): „Kontyos 13” (`paris_15`, a `paris_14` másolata) – csak a
  `ky-page-doncherry` (képelőtöltés). Mindkettő szerverről visszaolvasva bájtra egyezett. Cache-törlés nem kellett.
- Mérés: 132/132 anonim lekérés (66 oldal × asztali/iPhone) 200 + `paris_15` (gyors sorozatnál a szerver 201-es, ~2 KB-os fojtó választ ad – lassítva újrapróbálva mind OK);
  Playwright élesben asztali + iPhone: minden kép betölt, videó megy, lapozás azonnali, „Kosárba” valódi kosárba tesz (0 → 1) + mini-kosár; új JS-hiba nincs (a régi 2 marad).
- doncherry.hu: Netlify `doncherry-atiranyitas` (site 3dcab147-46a7-45df-8739-c2d209fefd7c, `/*` → `https://www.kontyos.hu/don-cherry` 301!, SSO csak a nem-élesen),
  domainek felvéve (doncherry.hu elsődleges + www). **DNS (Artúr, webdns.integrity.hu): A `@` és A `www` → 75.2.60.5** – utána tanúsítvány + mérés.
- Tanulság: a fájlszerkesztőben egy már megnyitott fül „Mentés” gombja néha nem reagál JS-es tartalomcserére → valódi billentyűleütés (x + Backspace) után a valódi kattintás ment.
- Következő kiadás alapja: friss másolat a `paris_15`-ből.

## ÉLESÍTVE – 2026-11-23 15:25: kiegészítők színválasztója, szövettáska, gin-szöveg (aktív téma: „Kontyos 11”, `paris_13`)
- Kérés (Artúr, Attila 11-13-i levele alapján + kinyomtatott korrektúra):
  - Gunpowder gin: le kell venni „A készlet erejéig kék díszdobozban, ajándék pohárral érkezik.” mondatot → törölve a gin oldaláról, és a Negroni csomag
    ugyanilyen megjegyzése is (Negroni-oldal, Don Cherry + Don gyümölcse oldal koktélcsomag-kártyája, Csomagok oldal). A Shoprenter-termékleírásokban nem volt benne.
  - Meggymag párna és Kontyos borospohár: a régi oldalon a vevő színt választott. **A Shoprenterben megvannak a termékopciók**, csak a saját termékoldalunk nem küldte:
    párna `option[6]` = 15 Fehér / 20 Virágos / 18 Piros; pohár `option[1]` = 1 kék / 3 piros; szövettáska `option[4]` = 10 „kék – indákkal” (egyetlen érték).
  - Szövettáska: a „További képek” fülön lévő kép (`product/Kiegészítők/Indas_szovettaska.jpg`) lett a főkép (a hibás Kontyos2026-kép törölve a termékből), és felkerült a
    Csomagok oldal „Egész évben” sorába (a Kiegészítők kategóriában eddig is ott volt).
- Megoldás (commit 4676867): `catalog.json` „opts” mező; a termékoldalon színválasztó (képes választógombok, a főkép vált), `name="option[ID]"`;
  a **pagehead.tpl-ben egy kis szkript** a kosárba tételhez (`fetch` POST `product_id`) hozzáteszi az `option[ID]` mezőt – a termékoldalon a kiválasztott,
  máshol (kártyák, ajánlók, mini-kosár) az első értéket. Így a globális JS-hez (élesben `ky-live-bw1129m.js` a fájlkezelőből) nem kellett nyúlni.
  Térkép: `cdn_pin.py` generálja a catalog „opts” + `live_pid.json` alapján (398, 388, 392). Új képek: `img/p/meggymag-parna-{viragos,piros}.webp`,
  `img/p/kontyos-borospohar-388-piros.webp` (fehér háttér kivágva), szövettáska `img/p|t/kontyos-szovettaska-392.webp` (Indas).
- Kiadás: „Kontyos 11” (`paris_13`, a `paris_11` másolata): 8 snippet (a `ky-page-csomagok` élőben eltért a repótól → célzott javítás az élő tartalmon:
  megjegyzés törlése + szövettáska-kártya beszúrása) + `pagehead.tpl` (CSS 890d0b9 → 4676867, opció-szkript). `footer_scripts.tpl` változatlan.
- Mérés: Playwright élesben, asztali + iPhone: párna 3 színgomb, választáskor vált a főkép; kosár: párna „Szín: Piros” (választott) / „Fehér” (alap),
  pohár a Csomagok kártyájáról „Szín: kék”; gin/Negroni oldalon nincs „díszdoboz”; szövettáska új kép + „Grafika: Kék, indás minta”. Új JS-hiba nincs.
- Tanulság (fájlszerkesztő): ha a megnyitott fül „Mentés” gombja szürke marad, a szerkesztő a tartalmat már mentettnek hiszi → előbb egy +„\n”-es
  változat mentése, utána a pontos tartalomé (két valódi kattintás). A fülek bezárásakor felugró „Nem mentett változtatás” ablakokra mindig „Nem”.
- Nyitott: a saját kosároldalunk (adapter) nem írja ki a kiválasztott színt a tétel alá (a Shoprenter-kosárban, a rendelésben és a visszaigazoló levélben benne van).
- Következő kiadás alapja: friss másolat a `paris_13`-ból. (A `paris_12` „Kontyos 10” néven soha nem volt aktív.)

## ÉLESÍTVE – 2026-11-19 09:05: PIRI Mama reklámfilmek + Széchenyi-badge (aktív téma: „Kontyos 10”, `paris_11`)
- Kérés (Artúr): a /pirimama hangulatvideója helyére a hosszú, fekvő HERO-film; a PIRI termékoldalak videója helyére a split screen, fekvőben;
  a Széchenyi-badge a főoldalon maradjon fix jobb lent, minden más oldalon elég a láblécben.
- Források (Vision Studio, SwissTransfer, Artúr Letöltések mappája): `PIRI_Mama_FINAL_16x9.mov` (51 mp, 1080p) és a javított
  `PR_Split screen16_9_final.mov` (nov. 18. 10:31, 17 mp, 4K). Webre: H.264 CRF 24/25, +faststart; 1080p + 720p (`<source media="(max-width:900px)">`),
  poster = 0. képkocka (webp). HERO: `img/pirimama/hero-film-{1080,720}.mp4` (6,8 / 3,4 MB, AAC hang); split: `img/video/piri_split-{1080,720}.mp4` (2,6 / 1,1 MB, hang nélkül).
- Commit 890d0b9: `.pm-video` / `.pd-video` 16:9 (`height:min(56.25vw,100svh)`, `object-fit:contain` – nincs vágás); a HERO némán, ismétlődve indul
  látótérben, „Hang be / Némítás” gomb (`.pm-snd`; első hangosításkor elölről indul). A régi `piri_hangulat.mp4` / `hangulat-720.mp4` a repóban maradt.
- Széchenyi (`pagehead.tpl`, cdn_pin.py): `body.home-body` → fix jobb lent (200×140, telefonon 120×84, a jogi sor jobbról 210 px-et hagy);
  `body:not(.home-body)` → a `.ky-legal-logos` sorban, saját sorban (200×140, telefonon 180×126).
- Kiadás: „Kontyos 10” (`paris_11`, a `paris_10` másolata): 5 snippet (`ky-page-pirimama`, 4× `ky-p-…piri…`) – az élő tartalom mind egyezett a d336d6c-vel;
  `pagehead.tpl`: a Széchenyi-blokk csere + CSS-hash 495d965 → 890d0b9. **A `footer_scripts.tpl` nem változott**: élesben NEM a jsDelivr-es
  `kontyos.live.js` töltődik, hanem `/custom/kontyos/image/data/ky-live-bw1129.js` (a 495d965 másolata módosított SEASON_DATES/PHASE_FROM-mal,
  Black Week nov. 23–29.) – ez a változás nincs a repóban, a `cdn_pin.py` footer-kimenete ezért élesben nem használható vakon.
- A témamásolás kétszer futott le (lassú visszajelzés) → a második „Kontyos 10” (`paris_12`) soha nem volt aktív, tiszta `paris_10`-másolat.
- Tanulság: a fájlszerkesztőben a JS-ből hívott `Mentés`-kattintás nem mentett; a valódi kattintás igen. Ellenőrzés a szerverről:
  `GET theme-api.shoprenter.com/shops/kontyos/themes/<téma>/files/template/<útvonal>` (X-JWT-Token fejléc) – a szerkesztő megnyitott fülei elavult tartalmat mutathatnak.
- Mérés: 24/24 anonim lekérés (12 oldal × asztali/iPhone) `paris_11` + 890d0b9; a /pirimama-n HERO, a 4 PIRI termékoldalon split screen.
  Playwright élesben: a videók játszanak (asztalon 1080p, iPhone-on 720p), a hanggomb működik; badge: főoldal fix (200 / 120 px), /pirimama,
  termékoldal: lábléc (static); új JS-hiba nincs (a régi 2 marad). Cache-törlés nem kellett (a főoldal azonnal `paris_11`).
- Következő kiadás alapja: friss másolat a `paris_11`-ből.

## ÉLESÍTVE – 2026-11-18 19:20: hópelyhek a PIRI Mama oldalakon (aktív téma: „Kontyos 9”, `paris_10`)
- Kérés (Artúr): a Graphasel Lovable-landingjén az egész oldalon végig hulló hópelyhek – a /pirimama-ra és a forralt termékoldalakra is.
- Commit 495d965: `snowfall()` (src/build.py) – fix, kattintás-átengedő réteg, 32 pehely (telefonon 18), a Graphasel arany hópehely-formája
  (`img/pirimama/hopehely.svg`) maszkként, törtfehér színnel; `prefers-reduced-motion` esetén kikapcsol. CSS: `.page-snow` a `kontyos.css`-ben.
  Oldalak: /pirimama + a 4 PIRI Mama termékoldal (klasszikus, epres, narancsos, 0%) – a többi oldal változatlan.
- Kiadás: „Kontyos 9” (`paris_10`, a `paris_9` másolata): 5 snippet (`ky-p-piri-mama-forralt-bora`, `ky-p-epres-…`, `ky-p-narancsos-…`,
  `ky-p-piri-mama-forro-itala-0`, `ky-page-pirimama`) – mindegyik élő tartalma egyezett a repó előző verziójával (5977cc5), csak utána csere;
  `pagehead.tpl` + `footer_scripts.tpl`: d9e30a7 → 495d965 (a JS azonos, csak a CSS változott) → aktiválva, cache törölve.
- Előtte élesben injektálva tesztelve (kontyos.css helyi fájlra cserélve + réteg beszúrva): fix réteg, maszk és animáció rendben.
  Utána: 18 lekérés (9 oldal × asztali/iPhone) mind `paris_10` + 495d965; pehely csak a 5 PIRI-oldalon; Playwright: 32/18 pehely, mini-kosár
  továbbra is működik, az értékelő űrlap megvan, új JS-hiba nincs.
- Következő kiadás alapja: friss másolat a `paris_10`-ből.


## ÉLESÍTVE – 2026-11-18 12:22: termékértékelés írása (aktív téma: „Kontyos 8”, `paris_9`)
- Hiba (Siket Gábor továbbította, 11-18): az értékelést kérő levélből érkező vásárló nem talált értékelő űrlapot. A Kontyos-termékoldal
  a Párizs teljes tartalmát lecseréli, így a gyári `productreview` modul (`position_4`) is eltűnt; a vélemények statikusak (catalog.json).
- Javítás (commit d6a7747): `shoprenter/snippets/ky-review.tpl` – a gyári modul rejtve renderelődik (product_id + CSRF), a látható űrlap
  az `#ertekelesek` szekcióba kerül, és a gyári végpontra küld (`/index.php?route=product/productreview/addreview`) → admin › Termék értékelések, jóváhagyásra.
  Koktélcsomagoknál (nincs vélemény-szekció) saját szekciót rajzol. Horgony: `#ertekeles-irasa` (a `#review_form` / `#review` is ide visz).
- Élesben a snippet tartalma a `product/product.tpl` ky-ágába van beillesztve (`KY-REVIEW START/END`), mert a fájlszerkesztőben új fájl nem hozható létre.
- Tesztelve élesben injektálva (asztali + iPhone): megjelenés, kliens-ellenőrzés, szerver-hibaág (hiányos adat → Shoprenter-hiba, friss token) –
  valódi vélemény nem lett beküldve. JS/CSS (jsDelivr d9e30a7) változatlan.
- 11-18 12:15: a **„Vélemény ösztönző”** automatikus levél (Marketing › Automatikus események, id 2, HU; 7 nappal a rendelés után) új arculatot kapott:
  `shoprenter/email/velemeny-osztonzo.html` (a régi: `velemeny-osztonzo.EREDETI.html`). Minden régi szöveg és változó maradt; új „Írj véleményt”
  szekció a `[PRODUCT_LIST_REVIEW]` változóval; javítva: logó-link, webshop@ e-mail-link (a fele zoltan.bencsik@-re mutatott), adatkezelési URL.
  Az EN változat érintetlen. A `[PRODUCT_LIST_REVIEW]` tényleges kimenete élő levélben még nem látott.
- Az értékelések a boltban **automatikusan elfogadódnak** (Termék értékelések › Mind) – a köszönőszöveg ehhez igazítva (commit bbfa0e7, `paris_9`-ben is).
- Aktiválva (Artúr jóváhagyásával) + Labor › Cache törlés. Mérés: 106/106 Kontyos-termékoldal (53 × asztali/iPhone) 200, mind `paris_9`,
  mindegyiken a gyári űrlap + a Kontyos-űrlap; az „Édes ünnepek” csomag (522) nincs a térképben → a Párizs gyári űrlapja jelenik meg (működik).
  Playwright élesben: PIRI (asztali), Kajszi `#review_form` horgonnyal (iPhone – az űrlap nyitva, fancybox nincs), Negroni (iPhone – saját szekció);
  kliens-ellenőrzés OK, új JS-hiba nincs (a régi 2 marad). Valódi vélemény nem lett beküldve.
- Nyitott: az új (automatikusan elfogadott) vélemények a Kontyos-oldalon csak a katalógus frissítése után látszanak (pl. nov. 3/8 PIRI Mama vélemények).
- Következő kiadás alapja: friss másolat a `paris_9`-ből.

## ÉLESÍTVE – 2026-11-17 18:25: kosárba tétel visszajelzése (aktív téma: „Kontyos 7”, `paris_8`)
- Hiba: élesben a „Kosárba” után semmi nem látszott – az adapter (`src/shoprenter_adapter.js`) elnyelte a kattintást, a demó mini-kosara nem futott.
- Javítás (commit d9e30a7): a gomb azonnal „dolgozik” (`ky-adding`), a Shoprenter-kosár frissítése után felugrik a mini-kosár
  (termék, a valódi kosárösszegből számolt „még X Ft az ingyenes szállításig”, Tovább a kosárhoz / Vásárolok még, Illik mellé),
  a fejléc kosár-számlálója ugrik egyet (`bump`). A felugró ablak `.ky`-burkolóban van (a stíluslap `.ky` alá zárt). Hiba esetén a termékoldalra visz.
- Kiadás: `cdn_pin.py d9e30a7` → „Kontyos 7” (`paris_8`, a `paris_7` másolata): a `pagehead.tpl` és a `footer_scripts.tpl` jsDelivr-hivatkozásában
  csak a commit-hash cserélve (219c1df → d9e30a7) → aktiválva, cache törölve. 219c1df óta a CSS/JS-ben más változás nem volt.
- Előtte élesben próbálva (Playwright, a jsDelivr-kérés helyi fájlra cserélve), utána élesben valódi kattintással: /pirimama, /gyumolcsbor,
  termékoldal (iPhone), főoldal (iPhone), Csomagajánlatok – mindenhol azonnali gombállapot, mini-kosár, számláló 0 → 1.
- Következő kiadás alapja: friss másolat a `paris_8`-ból.


## ÉLESÍTVE – 2026-11-17 este: PIRI Mama landing – `/pirimama` (aktív téma: „Kontyos 6”, `paris_7`)
A Graphasel Lovable-landingjének statikus átültetése (forrás: `src/pirimama.py`, demó: `pirimama.html`).
A stílus és a JS az oldal snippetjében él → a jsDelivr-re rögzített `kontyos.css` / `kontyos.live.js` **változatlan** maradt.
A képek a GitHub Pages-ről jönnek (`img/pirimama/`), mint a termékképek.
- Tartalmi oldal **80** („PIRI Mama forralt bor”, SEO-URL `pirimama`, menü/lábléc nélkül, Engedélyezett).
  SEO-cím: `PIRI Mama forralt bor – a tél fűszereivel | Kontyos`; meta-leírás a 80-as oldalon.
- **Fontos:** a `paris_5` NEM tiszta alap – a `paris_3`-ból készült a `paris_4`-gyel egy időben, és hiányoznak belőle a „Kontyos 4” módosításai
  (pl. a lábléc régi telefonszáma). Ezért friss másolat készült: „Kontyos 5” (`paris_6`) = `paris_4` másolata.
  - `paris_6`: új `snippets/ky-page-pirimama.tpl`, frissült `snippets/ky-page-forralt.tpl` (link a PIRI Mama oldalra), az `information/information.tpl`
    mindkét `ky_imap` térképébe bekerült a `"pirimama": "ky-page-pirimama"` → aktiválva, cache törölve, oldal Engedélyezett.
  - Élesben derült ki: a Webshop-doboz `.card` osztályát a generátor `k-card`-ra nevezte (Párizs-ütközés), az oldal saját stílusa viszont `.card`-ot várt
    → javítás `pm-sc` osztállyal (commit 14b0462) + build-ellenőrzés; kiadás: „Kontyos 6” (`paris_7`) = `paris_6` másolata a javított snippettel → aktiválva, cache törölve.
  - Következő kiadás alapja: friss másolat a `paris_7`-ből (a `paris_5` ne legyen alap).
- Mérés (anonim, asztali + iPhone, 12 oldal × 2 kör): mind `paris_7`, a `/pirimama` 200, 22 belső link és 38 kép/videó él;
  Playwright: sötét fejléc arany logóval, vásár-dátumok élnek, „Kosárba” valódi Shoprenter-kosárba tesz (0 → 1).
  A konzol 2 JS-hibája (`addEventListener` / `offsetHeight` null) minden oldalon megvan, nem a landingtől jön.
- Nyitott: pirimama.hu → `https://www.kontyos.hu/pirimama` 301 (Artúr); og:image; sitemap / Search Console; Joules et Jaques font és hero-fotó licence (Graphasel).

## ÉLESÍTVE – 2026-11-10 este
- 44 meglévő termék = sandbox (főkép, ár, akció; cikkszám/gyártói cikkszám érintetlen) – ellenőrizve mezőnként.
- 22 új termék **Engedélyezett**, 29 régi **Letiltott** (a natúr almalé marad Engedélyezett – Sanyi dönt róla).
  A régi kampánycsomagok (382, 384, 389, 414, 427, 454) Kifutott maradtak, mint a sandboxban; az URL-átvétel elmaradt,
  az új szezonális csomagok URL-je `…-<id>` (pl. `/edes-unnepek-borcsomag-522`).
- 8 sablon a sandbox szerint (a `product_list.tpl` utólag, 22:29) (footer_scripts: `kontyos.live.js`, jsDelivr @219c1df) – bájtra ellenőrizve.
- Tartalmi oldalak 67, 70, 72, 73, 76, 78 Engedélyezett; ÁSZF (5) → `/aszf`, Adatkezelés (49) → `/adatkezelesi-tajekoztato` a sandbox szövegével.
- HIRLEVEL5 Engedélyezett; hírlevél köszönőoldal + automatikus köszönő levél = sandbox.
- 301: a lenti lista 25 sora (a `nonapi-csomag` régi, `oszi-borcsomag`-ra mutató sora átírva) + a két régi jogi URL.
- Karbantartási mód KI. Kosár → pénztár (utolsó lépés előtt) élesben kipróbálva, a tesztkosár kiürítve.

**Utóélet, 2026-11-10 22:00–22:52 – vegyes régi/új dizájn → témaváltás:**
- Nyitás után a nem bejelentkezett látogatók kéréseinek ~25–33%-a a módosítás előtti Párizs-sablonnal renderelődött
  (friss adatokkal) – a Shoprenter egyes kiszolgálóinak elavult sablon-gyorsítótára. Admin nézetben nem jött elő.
  A Labor › Cache törlés (2×) és a sablonok újramentése nem segített; közben a bolt karbantartásban volt.
- Megoldás: **Téma másolása** (Párizs → „Kontyos”, belső név `paris_1`) és aktiválása – új néven nincs elavult gyorsítótár.
  A sablonok bájtra egyeznek a `paris_global`-lal. Előtte a sandboxban kipróbálva (ott is `paris_1` az aktív).
  Elveszett: a kategória/kereső oldalsáv régi Párizs-dobozai (customcontent 5/10/11 + oldalsáv-hírlevél) – az új oldalakon nem kellenek.
- Mérés nyitás után: ~400 anonim lekérés (69 oldal, asztali + iPhone UA) – 0 régi, 0 borító; 22:50-től élesben.
- **23:35-től az aktív téma: „Kontyos 2” (`paris_2`).** A `paris_1`-ben mentett utólagos módosítások is csak a kiszolgálók egy részén
  jelentek meg (a jelenség minden már lefordított témánál fennáll), ezért a **módosítások élesítése = témamásolás**:
  1. a módosítást a még soha nem aktív témapéldányba (vagy egy friss másolatba) írjuk – inaktív témában nincs gyorsítótár;
  2. a másolatot aktiváljuk (Téma kiválasztás › Műveletek › Aktivál);
  3. kívülről mérünk (`/tmp`-s chk4-szkript mintájára: kontyos.live.js, Kampányok, készítő-sor, Széchenyi-arány, korhatár-ablak, testvér-linkek).
  A korábbi témák (`paris_global`, `paris_1`) inaktív tartalékok.
- 23:35-ös kiadás: termékoldali testvér-linkek (17 snippet, 404 volt), lábléc (Kampányok: csak Vásárok + Koktélok; „Weboldalt készítette
  és karbantartja: Stratos Webdesign” a fizetési logók sorában), Széchenyi-badge arány (200×140, mobilon 140×98), a Shoprenter beépített
  korhatár-ablaka elrejtve (a Kontyos-kapu marad). Mérés: 269/269 lekérés hibátlan, 0 db 404 a renderelt linkek között.
- **2026-11-11 09:35-től az aktív téma: „Kontyos 3” (`paris_3`).** Kiadás: mobilon (≤760 px) a Széchenyi-badge termék-
  és aloldalakon a láblécbe kerül (static, 180×126), így nem takarja a ragadós „Kosárba” sávot; a főoldalon marad fix
  jobb lent 120×84; asztalin változatlan 200×140, a jogi sor jobbról 210 px-et hagy neki. Mérés: 276 lekérés (69 oldal ×
  asztali/iPhone × 2) hibátlan (az első, párhuzamos körben 15 időtúllépés a téma első fordítása miatt, egyenként újra: mind OK);
  Playwright iPhone 13: „Kosárba” látható, nincs vízszintes görgetés.
- **2026-11-11 10:05-től az aktív téma: „Kontyos 4” (`paris_4`).** (A másoláskor egy második „Kontyos 4” is létrejött,
  `paris_5` – soha nem volt aktív, ez a következő kiadás tiszta alapja.) Kiadás:
  - telefonszám mindenhol **+36 30 094 5042** (`tel:+36300945042`): ky-footer, ky-page-aszf/-info/-adatkezeles; adatbázisban:
    Kapcsolat oldal (egyedi tartalom HU/EN, Siket Gábor sora is), tartalmi oldalak 5, 43, 48, 49, 64; `llms.txt`.
    A bolt `config_telephone` már az új szám volt; a rendelési levelekben (26 állapot) nem szerepelt szám.
  - mobilmenüből (drawer) kikerült a FRISS;
  - Széchenyi-badge telefonon: csak a termékoldalon (`body.product-page-body`) a láblécben, minden más oldalon fix jobb lent 120×84;
  - `sections/contact_paris.tpl` kikapcsolva (`{% if false and … %}`) – a rejtett régi Párizs-menüben Shoprenter-mintaadatok
    voltak (Debrecen, info@shoprenter.hu, +36-1/234-5012).
  - Aktiválás után a főoldal ~13%-a még `paris_2`-t adott (teljes oldalas gyorsítótár) → Labor › Cache törlés → 60/60 `paris_4`.
  - `llms.txt`: a fájlkezelő nem ír felül (törlés + feltöltés kell: `fileconnector?mode=delete&path=/llms.txt`), és a
    `/custom/…` statikus fájlokat a szerver 30 napig cache-eli → a 301 célja `custom/kontyos/image/data/llms.txt?v=2`
    (következő frissítéskor `v=3`).
  - Mérés: 150/150 lekérés (asztali + iPhone) hibátlan; Playwright iPhone 13: Kosárba látható, menü FRISS nélkül.
- Közben javítva: `product/product_list.tpl` (Gyümölcsborok, Csomagajánlatok kategóriaoldal) – kimaradt az élesítésből;
  Széchenyi 2020 infoblokk fix, jobb alsó sarokban (200×140, mobilon 120×84) – a `pagehead.tpl` Kontyos-blokkjában.

**Tanulság (termékmentés POST-tal):** a keresőbarát URL (`keywords[1][keyword]`) és a bruttó árak (`gross_price`,
`product_special[n][gross_price]`) a Vue-űrlapban élnek, a HTML-ből nem olvashatók ki. Ha kimaradnak, a Shoprenter
`név-id` URL-t generál, illetve akciós terméknél elutasítja a mentést („Az akciós ár mező nem lehet üres”).
Mindhármat ki kell tölteni (URL: `document.ShopRenter.data.keywords`; bruttó = nettó × 1,27).

Csak Artúr jóváhagyása után, és miután Gabiék minden terméknél beírták a gyártói cikkszámot (SAP).
Javasolt időpont: késő este, alacsony forgalomnál. Becsült idő: 30–45 perc + ellenőrzés.

## 0. Már elkészült élesben, rejtve (2026-11-10)
| Mi | Állapot | Miért nem látszik |
|---|---|---|
| 22 új termék (csomagok, koktélcsomagok, partnertermékek) | **Letiltott**, SEO-URL beállítva | letiltott termék nem jelenik meg |
| 68 `ky-*` snippet a `paris_global` témában | új fájlok, bájtra egyeznek a repóval | egyetlen sablon sem hivatkozik rájuk |
| Koktélok (67), Vásárok (70), Black Friday (72), Karácsonyi ajándék bor (73), Forralt bor (76) | **Letiltott**, menü/lábléc/modul nélkül | látogatóként a főoldalra irányít |
| Vásár-értesítő űrlap (form 3) + oldal (78, `/vasar-ertesito`, noindex) | űrlap kész, oldal **Letiltott** | az oldal letiltott |
| HIRLEVEL5 kupon (5%, vevőnként 1×) | **Letiltott** | letiltott kupon nem váltható be |
| Lezáró borító: `common/maintenance.tpl` (forrás: `karbantartas.html`), az eredeti `ky-backup-maintenance` néven | kész | csak karbantartási módban jelenik meg |
| 38 meglévő termék új főképe `product/Kontyos2026/kontyos-<id>.jpg` | feltöltve, termékhez még nincs kötve | nincs hivatkozás rá |
| Sablon-mentések: `ky-backup-pagehead`, `-footer-scripts`, `-footer`, `-home`, `-header`, `-product`, `-information` | snippetként a témában | nincs használatban |

Az éles termékazonosítók: `shoprenter/live_pid.json`; az éles kosárkód: `shoprenter/assets/kontyos.live.js`
(a sandboxos `kontyos.js` a sandbox azonosítóival dolgozik – élesben **nem** az töltődik be).

## 1. Előtte (bármikor, láthatatlan)
- [x] Biztonsági mentés az élő sablonokról: a témában `snippets/ky-backup-*.tpl` (7 db, 2026-11-10) + a Shoprenter „Korábbi verziók”.
- [x] A 74 meglévő cikkszám éles product_id-je egyezik a `live_pid.json`-nal (2026-11-10; a „farsang 2026” élesben két szóközzel szerepel, kifutott termék).
- [x] A CSS/JS helye élesben: **jsDelivr CDN, rögzített commitra** (jóváhagyva 2026-11-10). A sandbox már így tölt és működik. Élesítés előtt: `python3 shoprenter/cdn_pin.py` (a legutolsó commitra rögzít), majd a `pagehead` / `footer_scripts` beszúrandó része a `templates/common/*.KONTYOS-BESZURAS.txt`-ből (élesben `kontyos.live.js`!).
- [x] 301-es átirányítási lista: `shoprenter/atiranyitasok.csv` (felvitel csak élesítéskor). Nyitott: a natúr almalé kikapcsolása (most is árulják).

## 2. Élesítés sorrendje
0. **Hirdetések szüneteltetése** (Google Ads, Meta), majd **karbantartási mód BE** – a látogatók a lezáró borítót látják, adminként a bolt tovább tesztelhető.
1. **Termékek**
   - 44 meglévő termék frissítése (ár, akció, leírás, kép, betétdíj-kiegészítő) Sanyi táblázata szerint;
   - 22 új termék → **Engedélyezett**;
   - 30 régi termék → **Letiltott** (nem törlés);
   - URL-átvétel: a régi Édes Ünnepek (384), Könnyű karácsonyi (454), Prémium adventi (427) SEO-URL-je kap `-2025` végződést,
     az új 522/531/536 megkapja a tiszta URL-t (`edes-unnepek-borcsomag`, `konnyu-karacsonyi-borcsomag`, `premium-adventi-borvalogatas`).
2. **Tartalmi oldalak** – az 5 rejtett oldal és a Vásár-értesítő (78) → **Engedélyezett** (menü/lábléc pipák nélkül, a menüt a ky-header adja);
   Rólunk / ÁSZF / Adatkezelési tájékoztató / Kiszállítás: SEO-URL egyeztetése az `information.tpl` térképével
   (`rolunk`, `aszf`, `adatkezelesi-tajekoztato`, `kiszallitas`).
3. **Sablonok** (a `TELEPITES.md` táblázata szerint, mindegyik után Mentés + ellenőrzés):
   `pagehead` (CSS) → `footer_scripts` (**kontyos.live.js**) → `header` → `footer` → `home` → `product` → `information`.
4. **Hírlevél** – HIRLEVEL5 kupon → **Engedélyezett**; automatikus köszönő levél a kóddal, köszönőoldal.
5. **301 átirányítások** felvitele.
6. **18+ korhatár-kapu** – a `kontyos.live.js` része, a sablonokkal együtt él.

7. **Karbantartási mód KI**, hirdetések vissza.

## 3. Ellenőrzés közvetlenül utána
- főoldal, 3 termékoldal (bor, csomag, koktélcsomag), Rólunk, Koktélok, Vásárok – asztali és mobil;
- kosár: hozzáadás, darabszám, betétdíj, ingyenes szállítás határa; pénztár végig (utolsó lépés előtt megállva);
- keresés, belépés, regisztráció, kapcsolat, elállás, 404, süti-sáv;
- GA4 / Meta pixel / Google Ads események (kosárba tétel, vásárlás) a GTM előnézetben.

## 4. Visszaállítás
A `ky-backup-*` snippetek tartalmát (az első megjegyzéssor nélkül) visszamásolni a téma fájlszerkesztőjében (7 fájl). A termék- és oldalállapotokat
a fenti listák alapján vissza lehet kapcsolni; a snippetek maradhatnak, mert hivatkozás nélkül nem látszanak.
