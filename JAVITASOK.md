# MONYK v6 — elvégzett javítások (v5 → v6)

`versionCode 27→28`, `versionName "2.7"→"2.8"` (a build.gradle-ben) — ez a release
tartalmazza a `MONYK_v4_hibakeresés.md` riport mind a 11 pontjának feldolgozását.

## 🔴 Kritikus

**#1 — `window.open()` nem működött**
`MainActivity.kt`: `setSupportMultipleWindows(true)` bekapcsolva + `onCreateWindow()`
implementálva a `WebChromeClient`-ben. Egy ideiglenes, kezdetben láthatatlan WebView-t
adunk át "új ablakként":
- ha a hívó oldal egy valódi külső URL-re navigál (http/https/tel/sms/mailto/geo/
  whatsapp/market) → natív `Intent(ACTION_VIEW)`-vel megnyitjuk a megfelelő appot
  (WhatsApp, SMS, Térkép, böngésző), az ideiglenes ablak láthatatlan marad és bezáródik;
- ha nem történik navigáció ~400 ms-on belül (a `window.open('','_blank')` +
  `document.write()` "nyomtatható ablak" eset, és a `URL.createObjectURL(blob)`
  képnagyítás eset) → az ideiglenes WebView-t egy egyszerű, bezárható, natív
  nyomtatás-gombbal ellátott dialógusban jelenítjük meg.
- `startActivity` hibáját (pl. nincs telepítve WhatsApp) elkapjuk és jelezzük a JS-nek
  (`window._onExternalOpenError`), nem dob el csendben.

**#2 — `pendingQrCallback` beragadás kamera-elutasításnál**
`onRequestPermissionsResult()` denied ágában mostantól a `pendingQrCallback`-ot is
töröljük és értesítjük, ugyanúgy mint a `pendingCameraCallback`-et.

**#3 — Holt exact-alarm permission/híd**
Eltávolítva: `SCHEDULE_EXACT_ALARM`/`USE_EXACT_ALARM` permission a manifestből,
`canScheduleExactAlarms()`/`openExactAlarmSettings()` híd a Kotlinból (megerősítve
grep-pel, hogy egyik JS fájl sem hívta őket).

**#4 — 1,8 mp-es fix deeplink-delay**
Lecserélve egy "ready" jelzésre: a JS oldal a fő init végén (`MonykShare.init()` után)
meghívja `AndroidBridge.notifyAppReady()`-t; a natív oldal ekkor dolgozza fel a
hidegindításkor kapott deeplinket. 6 mp-es biztonsági fallback is van, ha a JS oldal
valamiért sosem jelezne (induláskor sosem vész el csendben a deeplink).

**#5 — Elavult `*_extracted.js` segédfájlok**
Mindhárom újragenerálva a friss HTML-ből (`tools/regen_extracted_js.py` — érdemes
minden release előtt lefuttatni, ahogy a riport is javasolta). `node --check`-kel
ellenőrizve mindhárom.

## 🟡 Közepes

**#6** — `androidx.biometric` lerögzítve a stabil **1.1.0**-ra (`1.2.0-alpha05` helyett;
a `1.2.x`/`1.4.x` vonal jelenleg is alfa).

**#7 — CDN-függőségek (offline-first)**: **nem tudtam javítani** — ehhez a 6 könyvtárat
(xlsx, qrcode, jspdf, jspdf-autotable, jsQR, tesseract.js) le kellett volna tölteni és
lokálisan bundle-özni, de ennek a környezetnek nincs hálózati hozzáférése. Ha szeretnéd,
a következő körben ezt is el tudom végezni, ha valahogy eljuttatod hozzám a fájlokat
(pl. feltöltve), vagy megadod, hogy melyik verziókat vendoreljem.

**#8 — `allowFileAccessFromFileURLs`/`allowUniversalAccessFromFileURLs`**: szándékos
trade-off (kamera file://-ból), nem változtattam a viselkedésen — csak bővítettem a
kódkommentet, hogy a CDN-kombinációval járó supply-chain kockázat explicit legyen.

**#9 — `mixedContentMode` vs. `usesCleartextTraffic`**: kommentár hozzáadva, hogy miért
nem ellentmondás a kettő együtt (file:// origin miatt).

**#10 — `playModeAnimation` race condition**: `openTravelMiniApp` most egy `_opened`
flaggel védett — a biztonsági timeout és a valódi animáció-callback közül bármelyik fut
le előbb, a tényleges megnyitás-logika garantáltan csak egyszer hajtódik végre.

**#11 — ~96 üres `catch(e){}` blokk**: mindhárom appban (101 db, a paren és no-paren
változatokkal együtt) most `console.warn('[MONYK]', e)`-t hív elkapáskor — a viselkedés
nem változott (a hiba továbbra is el van nyelve), csak láthatóvá vált fejlesztői
konzolon, ugyanúgy ahogy a kódban már létező, hasonló minták teszik.

## Validálás
- Mindhárom HTML JS-tartalma `node --check`-kel validálva minden módosítás után.
- A Kotlin fájl zárójel-egyensúlya ellenőrizve; **valódi Gradle/Kotlin fordítást nem
  tudtam futtatni** (nincs hálózat ebben a környezetben a Gradle/dependency letöltéshez,
  és nincs telepített Android SDK/kotlinc) — érdemes a szokásos CI/GitHub Actions
  pipeline-on átfuttatni build-ellenőrzésre, mielőtt telepíted.

## 🎨 3 kinézet rendszer (2026-07-02)

A régi 4 színtéma (Honey/Blossom/Blueberry/Ice) + sötét mód lecserélve egy mélyebb,
komponens-szintű kinézet-rendszerre: **Ledger Mono** (IBM Plex Mono, papír/tinta,
szögletes), **Folio** (Fraunces + Inter + JetBrains Mono, szerkesztőségi hero-szám),
**Ledger Color** (Manrope + JetBrains Mono, kerekített, színes kategória-kódolás).
Mindhárom világos + sötét változatban, a Beállítások → Megjelenés alatt váltható.

- `index.html`: CSS-változó rendszer bővítve (`--font-body/--font-display/--font-mono`
  + 6 új `body.theme-*[.dark-mode]` blokk), globális betűtípus/sarok/árnyék felülírás
  kinézetenként, `THEMES` JS-objektum és a Megjelenés-menü gombjai lecserélve,
  régi `monyk_theme` localStorage-érték automatikus migrációja `mono`-ra.
- `monyk-csalad-v82.html`: ugyanaz a 3 kinézet, saját CSS-változóira (`--bg/--acc/...`)
  vetítve; a Beállítások → Család téma szekció mostantól ezt a 3 opciót mutatja +
  sötét mód kapcsolót; a kinézetet a megosztott `monyk_theme`/`monyk_dark`
  localStorage-kulcsokból veszi át induláskor, tehát alapból követi a fő appban
  választottat.
- `monyk-utazas-v51.html`: egyelőre változatlan (külön kör).
- `node --check` mindhárom érintett `*_extracted.js`-en lefuttatva, hibátlan.
