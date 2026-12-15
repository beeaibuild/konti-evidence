# Konti — fejlesztési napló

> **Nyilvános másolat.** A privát repó naplójának adatvédelmi okból módosított változata. A `github.com/beeaibuild/kontener-app` PR- és CI-hivatkozásai
> a privát repóra mutatnak: azonosítók, nem nyilvánosan, függetlenül ellenőrizhető bizonyítékok.

A mérföldkövek, döntések, teszt- és telepítési bizonyítékok naplója.
A fő fájlban az aktuális hónap bejegyzései vannak, a legújabb elöl.
A dátumtartományokat a zárónap szerint rendezzük; azonos napon a
korábbi bejegyzéssorrend megmarad. Hónapváltáskor az előző hónap az archívumba kerül.
A dátum nélküli útmutatók és a történeti összegzések külön jelöltek.

**Archívumok:**

- [2026. november](archive/DEVELOPMENT-LOG-2026-11.md)
- [2026. október](archive/DEVELOPMENT-LOG-2026-10.md)
- [2026. július–szeptember](archive/DEVELOPMENT-LOG-2026-07-09.md) — a korai, több hónapot átfogó mérföldkövek.

A merge, CI, staging, éles kiadás és üzemi eredmény külön bizonyíték.
A részletes PR/CI/deploy hivatkozások a bejegyzésekben maradnak.
Új bejegyzés: dátum, mit, miért, bizonyíték, mi maradt nyitva.
A történeti állításokat ne olvasd jelenidejű státuszként.

## 2026.12.15. — Admin fejlesztések, AI és aktuális kiadási állapot

**Ellenőrzött állapot (GitHub + Render, budapesti idő):** a dokumentációs frissítés alapjául szolgáló main SHA
`a8e1e20d845335fa9e1ac66822892f490ee5f91d` (#262). A production web,
a közös staging web és az overdue cron egyaránt ezen a SHA-n LIVE.
A Render státusz telepítési bizonyíték; e dokumentációs ellenőrzésben nem
futtattunk health/smoke-tesztet, nem küldtünk GPS-pontot és nem írtunk üzleti adatot.

| Kiadás | Merge SHA (rövidítve) | Production LIVE |
| --- | --- | --- |
| [#257](https://github.com/beeaibuild/kontener-app/pull/257) | `2f23f4f` | 12.14. 13:39:22 |
| [#258](https://github.com/beeaibuild/kontener-app/pull/258) | `3046a57` | 12.14. 15:09:57 |
| [#260](https://github.com/beeaibuild/kontener-app/pull/260) | `e623c58` | 12.15. 16:57:35 |
| [#261](https://github.com/beeaibuild/kontener-app/pull/261) | `0d2e075` | 12.15. 18:38:46 |
| [#262](https://github.com/beeaibuild/kontener-app/pull/262) | `a8e1e20` | 12.15. 19:33:48 |

A jelenlegi staging LIVE 19:28:10;
overdue cron LIVE 19:27:14.
A korábbi GPS staging (`ff6a9c9`) december 15-én leváltásra került;
a közös staging **már nem a GPS-javítási jelöltet futtatja**.

### Áttekintő, áthelyezés és partneradatok

- **[#260](https://github.com/beeaibuild/kontener-app/pull/260) — kattintható státuszok:** az Áttekintő hét státuszkártyája
  és az Egyéb két státusza a megfelelő rendeléslistára visz, minden időszakra
  (`period=all`), így a lista szűrése a számlálóval egyezik. Nulla darabos
  kategória is nyitható; az Összes rendelés és a lista alapértelmezése változatlan.
- **[#261](https://github.com/beeaibuild/kontener-app/pull/261) — áthelyezés:** az admin a kihelyezett konténerhez új címet,
  sofőrt, autót és előre beállított vagy egyedi díjat ad meg.
  Kétcímes `TransportTask`, az eredeti rendeléshez kötött `OrderRelocation`;
  a sofőr külön navigálhat a felvételhez és a célhoz. Sikeres lezáráskor
  tranzakcióban változik a rendelés és a konténer címe, külön tételként
  elszámolva a 27% áfás díjat. Sikertelenség vagy lemondás feloldja a foglalást.
  Az eredeti cím története, bérleti idő kezdete, alapár és kihelyezési feladat
  megmarad. A fizetés és a belső számlapiszkozat külön díjat mutat; függő,
  fizetett, visszatérített vagy számlázott rendelésre új áthelyezés nem indítható.
  Migráció: `20261215173000_order_relocations`; korábbi rendelések és számlák
  áthelyezési díja nulla. A PR 409 sikeres helyi célzott tesztet és PG-migrációs
  próbát rögzít. A tényleges kétcímes navigáció átvétele külön ellenőrzendő.
- **[#262](https://github.com/beeaibuild/kontener-app/pull/262) — céges kézi rendelés és partneradatok:** a szállítási cím marad
  az útvonal és az ár alapja; a székhely opcionális, lehet azonos vagy külön,
  a mentett partneradat automatikusan átvehető. A partner adatai (név, e-mail,
  telefon, számlázási cím, céges kapcsolattartó, adószám) jogosultság- és
  verzióellenőrzéssel szerkeszthetők; az audit a változott mezőneveket tárolja.
  A regisztrált belépési adatok és a történeti rendelési adatok nem íródnak át.
  Hiányzó kézi céges számlázási címnél a piszkozat a partner később pótolt
  székhelyét használja; ha az is hiányzik, a piszkozat nem készül el.
  Migráció: `20261215190000_partner_billing_address`; nincs automatikus
  székhelyképzés fuvarcímből. A PR 154 sikeres helyi tesztet, PG-migrációt
  és célzott TypeScript-ellenőrzést rögzít.

### Ellenőrzések és nyitott pontok

A következő CI és P63 futások az adott PR pontos fején completed/success
állapotúak a GitHub Actions szerint (nem újrafuttatott tesztek):

| PR | CI | P63 |
| --- | --- | --- |
| #255 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49261124270) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49261124287) |
| #256 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49267322820) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49267322823) |
| #257 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49279302787) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49279302762) |
| #258 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49290748388) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49290748354) |
| #260 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49570594893) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49570594871) |
| #261 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49596244057) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49596244073) |
| #262 | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49608697667) | [zöld](https://github.com/beeaibuild/kontener-app/actions/runs/49608697491) |

- A #261/#262 két új migrációt tartalmaz. Éles migrációs leltárt, mentést
  és adatbázis-integritást ebben a frissítésben nem ellenőriztünk külön.
- Nyitott PR: #214 GPS-szerver, #244 GPS APK (draft), #142 eredeti AI draft;
  az utóbbiból #255 és #258 célzott részek már mainben és az éles kódban vannak.
  Az eredeti #142 nem tekinthető teljes egészében megvalósítottnak.
- A GPS helyi sorának helyreállítása, fizikai Samsung-próbák, a #143 tényleges
  ügyfélfolyamatai és a #250/#252 igények továbbra is külön kezelendők.
- A partnerismereti ajánlás eredményessége és a visszfuvar valós előnye nem
  bizonyított. A telepítés, a használat, az elfogadás és a sikeres fuvar
  külön mérési állapot.

### Kiadási funkciójegyzék (a korábbi README részletes állapotából)

| Terület | Mit tartalmaz az éles webes kiadás? |
| --- | --- |
| Kézi rendelés | [#234](https://github.com/beeaibuild/kontener-app/pull/234): partner kiválasztása a névmezőből koppintással vagy Enterrel; a már szerkesztett szállítási cím megmarad. [#235](https://github.com/beeaibuild/kontener-app/pull/235): budapesti kerületválasztás és irányítószám-kitöltés, ha a cím egyértelmű. |
| Admin → Áttekintő: rendelési státuszok | [#260](https://github.com/beeaibuild/kontener-app/pull/260): mind a kilenc státusz a megfelelő, minden időszakra szűrt rendeléslistát nyitja. |
| Áthelyezés | [#261](https://github.com/beeaibuild/kontener-app/pull/261): kihelyezett konténer kétcímes áthelyezése az eredeti rendelésen, folyamatos bérlettel, külön díjjal. A cím és a díj csak sikeres lezáráskor módosul. |
| Kézi rendelés és partnerek | [#262](https://github.com/beeaibuild/kontener-app/pull/262): opcionális, elkülönített céges székhely és szerkeszthető, verzióellenőrzött partneradatok. Szállítási cím alapján árazunk; szükséges számlázási cím nélkül nem készül céges számlapiszkozat. |
| Admin és sofőr: kivitt konténer | [#251](https://github.com/beeaibuild/kontener-app/pull/251), [#257](https://github.com/beeaibuild/kontener-app/pull/257): tényleges konténer kiválasztása csak a fuvar indításáig, szerveroldali tiltással utána. A szerződéses méret és ár nem változik. |
| Chat | [#256](https://github.com/beeaibuild/kontener-app/pull/256): automatikus követés az üzenetlista alján, megtartott olvasási hely visszagörgetésnél és olvasható sötét témájú idézetek. |
| Admin → Áttekintő: túlfutások | [#236](https://github.com/beeaibuild/kontener-app/pull/236): díj felszámítása, összeg módosítása, egyedi vagy csoportos elengedés. Az elengedés nem zárja le a bérletet; a döntés a rendelésben visszakereshető, a későbbi túlfutás külön időszak. |
| Admin → Áttekintő: sikertelen feladatok | [#237](https://github.com/beeaibuild/kontener-app/pull/237): újratervezés, másik sofőr, visszavonás vagy kezeltnek jelölés. Az eredeti sikertelen próbálkozás és a sofőr jelzése megmarad; a kezelt jelölés nem teljesítés. |
| Master Admin → Telemetria | [#238](https://github.com/beeaibuild/kontener-app/pull/238): az első kiosztás és a meglévő fuvarra adott ajánlás külön kategória. Külön mérjük az emberi döntést, az alkalmazást, a felülírást, az indulásig megtartást és az ajánlás szerinti teljesítést. Az arányoknál számláló és nevező látszik; a hiányos esetek külön szerepelnek. |
| Master Admin → Heti ajánlások utókövetése | [#239](https://github.com/beeaibuild/kontener-app/pull/239): az utolsó nyolc lezárt budapesti hét élő, csak olvasható nézete. A hozzárendelhető későbbi teljesítést az ajánlás eredeti heténél mutatja egyszer. Nem írja át és nem adandó össze a fagyasztott heti riportokkal. |

Az ajánlás szerinti teljesítés megfigyelt egyezés; ebből nem következik az ajánlás
helyessége vagy az AI okozati előnye. Lásd a mérési szabályokat (a nyilvános másolatnak nem része).
A #238/#239 kiadásakor a négy meglévő éles heti riport változatlan maradt. Az utókövetés szerepköreit CI-ben
bejelentkezve ellenőriztük; élesben a bejelentkezésre irányítást és az alkalmazás állapotát.
A webes kiadás nem igazol fizikai tablet-, új staging GPS-pont- vagy APK-frissítési próbát.

#### Éles: csere vagy további konténer

A [#245](https://github.com/beeaibuild/kontener-app/pull/245) bejelentkezett ügyfélnek ugyanazon a fizikai címen
saját, kint lévő, azonos típusú konténer esetén választást ad. A csereigény a meglévő rendelésre kerül,
a további konténer külön, naplózott új rendelés. A vendég- és adminfolyamat változatlan.
Az első valódi csere és további rendelés külön ellenőrzendő a [#143](https://github.com/beeaibuild/kontener-app/issues/143) lezárásához.
Lásd a kiadási és visszaállítási tervet (a nyilvános másolatnak nem része).

### Függő fejlesztések és átvétel

- **#214 / #244:** GPS-szerverjavítás és APK-jelölt nyitott; nincs éles kiadás.
  A közös staging december 15. óta a #262 webes kódot futtatja, nem a GPS-jelöltet.
  A régi lezárt műszakok helyi sorának helyreállítása nem garantált.
- **#250:** tabletátvétel és megnyitás visszaigazolása; fejlesztési igény.
- **#252:** az AI-megerősítés budapesti napváltási viselkedésének vizsgálata;
  a kiváltó ok nem bizonyított.
- **#142:** eredeti draft nyitott; a #255 és #258 a célzottan megvalósított részek.
- A #249 push retry-diagnosztika éles, de a küldés viselkedése változatlan.
  A fizikai Samsung- és nyomtatási próba (#251/#257), a tényleges kétcímes
  áthelyezés átvétele (#261) és a #143 ügyfélpróbái még külön ellenőrzendők.

## 2026.12.14. — Visszfuvar, chat, konténerválasztás és partnerismeret

- **[#255](https://github.com/beeaibuild/kontener-app/pull/255) — visszfuvar:** kézi, determinisztikus, csak olvasó admin-összevetés.
  Az eredeti és a fogadó jármű teljes hátralévő útját, a lerakást és a visszatérést
  is figyelembe veszi; hiányos útvonalból nincs részleges rangsor. A GPS önmagában
  nem bizonyít üres járművet. A ki nem osztott fuvar külön köre hipotézis.
  A mainbe került `8b1ce22` SHA-val, a későbbi webes kiadás tartalmazza;
  a `KONTI_AI_BACKHAUL_ENABLED` alapból kikapcsolt, tényleges éles állapotát
  itt nem ellenőriztük. Nincs automatikus átkiosztás vagy új LLM-hívás.
  A 132/132 helyi Vitest és 4/4 Chromium-futás szintetikus bizonyíték;
  nem igazol valós megtakarítást. [Mérési korlátok](ai-backhaul-v1.md).
- **[#256](https://github.com/beeaibuild/kontener-app/pull/256) — chat:** a legfrissebb üzenet követése újratöltés és képméret-változás
  után is, kézi visszagörgetéskor megmaradó olvasási pozíció és új üzenet jelzés;
  jól olvasható idézet sötét témában. Merge `b39c636`; a #257-tel élesbe került.
  Fizikai Samsung-próba nincs igazolva.
- **[#257](https://github.com/beeaibuild/kontener-app/pull/257) — tényleges konténer (#251):** az admin és a kijelölt sofőr
  kizárólag a kihelyezés vagy csere indításáig módosíthatja a kivitt konténert;
  az indítás után a szerver a már nyitott választó mentését is tiltja.
  A szerződéses méret és ár változatlan. Az eltérő méret külön megerősítést
  igényel. A #249 push-diagnosztika is ebben a kiadásban került élesbe.
  Fizikai tablet- és nyomtatáspróba továbbra sem igazolt.
- **[#258](https://github.com/beeaibuild/kontener-app/pull/258) — első AI-kiosztás, [#254](https://github.com/beeaibuild/kontener-app/issues/254):**
  az azonos aktív partner és pontos cím elmúlt 180 napjában legalább három,
  auditált döntéshez köthető igazolt teljesítés ad sofőrelőzményt. Felülbírált
  ajánlásnál a mentett és ténylegesen teljesített terv számít. Alkalmas
  jelölteknél, azonos terhelés és hasonló ismert menetidő mellett vehető
  figyelembe a gyakoriság, az esetszám megjelenik. A források az AI-auditban
  maradnak; nincs új modellhívás, migráció vagy automatikus kiosztás, a sofőrchat
  nem kap új adatot. A kontrollteszt feladata az azonos eseteken történő
  baseline-összevetés, a 180 nap / három előzmény határ, az operátori
  felülbírálások és a tényleges fuvareredmények mérése. Javulás nem igazolt.
- **[#259](https://github.com/beeaibuild/kontener-app/pull/259):** dokumentációs merge (`c98796c`), a #251/#257 és #258
  kiadási állapotának és méreteltérési döntésének rögzítése.

## 2026.12.14. — Kiadási állapot és a fennmaradó fejlesztések

**Frissítés, 15:10 — #251/#257 élesben:** a #251 a #257-tel együtt kikerült. Védett kézi
kiadás [P63][p63257] a `2f23f4f02dcef3b52594c76a76ce36f945191382` SHA-n; Render live 2026.12.14. 13:39:22 Budapest. Ezzel a #249 push retry-napló
is élesbe ment. Utána a #258 került ki: `3046a5795bd316c1ee02b02ae3b48385ec0d051d`, [P63][p63258], live 15:09:57 Budapest; ez az aktuális éles SHA.
A méreteltérés szabályát a fejlesztő a kiadás előtt egyeztette az üzemeltetővel; a kód jelenlegi működése
maradt (azonos méret megerősítés nélkül, nagyobb és kisebb külön sofőri megerősítéssel), kódváltozás
nem kellett. Health/smoke eredményt ez a bejegyzés nem rögzít; a fizikai Samsung- és
nyomtatási próba továbbra sem igazolt. Méreteltérés és kiadás (a nyilvános másolatnak nem része).

[p63257]: https://github.com/beeaibuild/kontener-app/actions/runs/49283283061
[p63258]: https://github.com/beeaibuild/kontener-app/actions/runs/49299866481

**Éles web:** a #246 dokumentációs merge-je (`5e8a4510212f484d934bc4bda41189a9cff9b436`)
lett a #245 funkció jóváhagyott kiadási SHA-ja. [Védett kiadás][release245]; Render 2026.12.13. 21:13:13 Budapest. Kiadáskori health HTTP 200,
adatbázis-OK; a magyar és angol rendelési oldal elérhető. A #143 valódi ügyfélpróbái még nyitottak;
nem hoztunk létre éles tesztrendelést. Kiadási és visszaállítási terv (a nyilvános másolatnak nem része).

**Main, külön telepítés nélkül (13:39-ig, lásd a frissítést):** `86b72304869d49ce21ce80d84f2d574db73bf698`.
A production→main diffben nincs migráció, függőség, GPS- vagy APK-változás. A futó webhez képest
az alkalmazásbeli eltérés a push retry-napló (#249), valamint a tényleges konténer és annak
admin-, audit- és szállítólevél-kezelése (#251). A #247/#248 teszt és bizonyíték.

| Eredeti feladat → utód | Ellenőrzött állapot |
| --- | --- |
| #214 / #244, GPS | Mindkettő nyitott; #244 piszkozat. Közös staging: `ff6a9c9`. Nincs production kiadás vagy APK-publikálás. A már lezárt történeti műszakok késői GPS-sorához nem igazolt az általános helyreállítás; külön kiadási döntés. |
| #144 → #245, csere vagy további konténer | Az eredeti PR a történeti feature ágba került; a célzott #245 mainben és élesben. A #143 a két valódi ügyfélfolyamat ellenőrzésére vár. |
| #208 → #247, útvonal-előnézet | #247 mainben; #208 merge nélkül lezárva. A teszt hidratált interakció után vizsgál. Izolált hibainjektálásban a régi teszt öt futásból egyszer adott hamis PASS-t, négyszer helyesen bukott. A javított teszt ugyanazon a hibás kódon 1/1 futásban a várt okból bukott, a visszaállított tiszta kódon 10/10 PASS. |
| #248, rendelési regresszió | Mainben, a korábbi 17 tesztből 17 sikeres. Valódi böngészős belépési ellenőrzés és nettó/bruttó megjelenítés; nincs árképzési kódváltozás. [Bizonyíték](order-form-regression-evidence.md). |
| #117 → #249, push | #249 mainben, #117 merge nélkül lezárva. Biztonságos `driver_push_retry` hibakód, próbálkozás és várakozási idő; nincs küldési vagy időzítési változás. Diagnosztika (a nyilvános másolatnak nem része). |
| #189 → #251, tényleges konténer | #251 mainben, #189 merge nélkül lezárva, eredeti ág megőrizve. A #257-tel élesben 2026.12.14. 13:39 óta (lásd a frissítést). Méreteltérés, kiadási döntés és tabletpróba (a nyilvános másolatnak nem része). |
| #142, AI-visszfuvar és partnerkontextus | Nyitott piszkozat, közvetlenül nem beolvasztható; csak olvasási felülvizsgálat, implementáció nincs. |

**#251 ellenőrzése:** [CI][ci251] és [teljes P63 + merge-kapu][p63251] zöld az
ellenőrzött `692f76b` HEAD-en, a második P63-próba ugyanazon a kódon futott. Mind a 16 fájl
Git-blobja egyezik a merge után. 195/195 izolált Vitest (benne PostgreSQL 16), az utolsó
admin audit teszt 3/3, Playwright 3/3 retry nélkül, TypeScript és production build sikeres.
Fizikai Samsung és nyomtatás még nem igazolt.

**Új igények:** [#250][issue250] (P2) a tabletátvétel és megnyitás visszaigazolása:
a `deliveredAt` és az FCM elfogadása nem igazol tabletkézbesítést. [#252][issue252]: az első P63
AI-teszt éjfél körül időtúllépett, változatlan kóddal újrafutva átment. Nem bizonyított, hogy
a budapesti napváltás okozta. Egyik fejlesztés sem indult el.

**#142 előzetes felülvizsgálat:** a main napi terve, GPS- és útvonalolvasása, sorrend- és
jelöltkorlátai újrahasznosíthatók. Külön érték a két jármű teljes hátralévő útjának összevetése,
lerakással és visszaúttal együtt; a GPS nem bizonyít üres járművet, hiányos útvonal nem rangsorolható.
Előbb izolált, determinisztikus, csak olvasó PG16-os kétjárműves próbával érdemes frissíteni,
utána külön a szerep- és telephelyhatáros partner/admin-kontextust a meglévő ajánlás- és
telemetriai azonosítókkal. Az elfogadás vagy alkalmazás nem azonos a megtartással,
teljesítéssel vagy helyességgel. A korábbi staging nem igazolt pozitív, teljes kétjárműves esetet.

[release245]: https://github.com/beeaibuild/kontener-app/actions/runs/49154905178
[ci251]: https://github.com/beeaibuild/kontener-app/actions/runs/49174412290
[p63251]: https://github.com/beeaibuild/kontener-app/actions/runs/49174412523/attempts/2
[issue250]: https://github.com/beeaibuild/kontener-app/issues/250
[issue252]: https://github.com/beeaibuild/kontener-app/issues/252

## 2026.12.13. — #245: csere vagy további konténer, mainbe olvasztva

A [#143](https://github.com/beeaibuild/kontener-app/issues/143) ügyféloldali javítása,
a [#144](https://github.com/beeaibuild/kontener-app/pull/144) célzott portja
a [#245](https://github.com/beeaibuild/kontener-app/pull/245) alatt átkerült a mainbe:
`d86b4e102acb8c671a08fdaa03d0eeb8cc43767e`. Az ellenőrzött PR-fej
`48d53671d7cb3ec3c1f1ea7b174795ffc853009d`; a 12 módosított fájl tartalma
a merge után byte-azonos a bevizsgált PR-fej tartalmával.

- A választás előtt nincs írás. A csere a meglévő rendelésen dátumos ügyféligény,
  nem új rendelés, foglalás vagy fuvar. A további kihelyezés a normál rendelés
  egy döntési auditbejegyzéssel és egy fogadási e-mail outbox-tétellel.
- A tulajdonost, a fizikai címet és a kapcsolódó állapotot a szerver ellenőrzi.
  Ugyanaz a kérés nem hoz új rekordot; külön szándékos rendelés lehetséges.
- [CI](https://github.com/beeaibuild/kontener-app/actions/runs/49132524266) és
  [P63](https://github.com/beeaibuild/kontener-app/actions/runs/49132524394) zöld;
  a teljes Vitest-futás 3775/3775, a Docker-build zöld. Izolált PG16.16 és
  4/4 Playwright HU asztali, EN mobil, mindkét választás és admineredmény.
  A korábbi P63-hiba a teszt megfigyelő kapcsolatának kimerülése volt; a
  javítás tesztkódot módosított, három kapcsolattal 19/19 próba átment.
- Nincs új séma, migráció, függőség vagy külső szolgáltató. Valódi e-mail
  kézbesítése és tényleges ügyfélhasználat még nem ellenőrzött.
- A merge címe Render-skip jelzőt kapott, mert a production overdue cron a
  mainre automatikusan telepít. A production web, a közös GPS staging és az
  overdue cron az ellenőrzéskor változatlan. Nem történt élesítés.
  Kiadási, visszaállítási terv és első rendelési ellenőrzések (a nyilvános másolatnak nem része).

A következő, nagytakarításkori bejegyzés történeti pillanatfelvétel.

## 2026.12.13. — GitHub-nagytakarítás és fennmaradó fejlesztések

Friss induló leltár: **258 távoli ág, 18 nyitott PR**. A `main` változatlan:
`e563ec2311542e5883ddd89d8f486234d15a6511`. A main fájlfája `eda81a134084bad6a82fc4955a321055b9e2b11a`.
A takarítás után **129 ág** maradt: 131 régi ág törölve, két külön ág létrehozva
(visszaállítási archívum és ez a dokumentáció). A 131 közül 96 igazolt main-ős,
35 egy mainbe beolvasztott PR pontos eredeti feje (a merge commit a main előzménye).
Az eredeti leltárban 171 main-ős és 51 pontosan párosítható beolvasztott PR-fej volt;
ebből a kiadási, visszaállítási és egyéb lehetséges függőségeket nem töröltük.
A visszaállítási jegyzék (a nyilvános másolatnak nem része) tartalmazza mind
a 131 törölt ág pontos nevét és teljes SHA-ját, valamint a megtartás okát a többi ágnál.

**Lezárva, beolvasztás nélkül (13):** [#218](https://github.com/beeaibuild/kontener-app/pull/218), [#172](https://github.com/beeaibuild/kontener-app/pull/172), [#27](https://github.com/beeaibuild/kontener-app/pull/27), [#167](https://github.com/beeaibuild/kontener-app/pull/167), [#125](https://github.com/beeaibuild/kontener-app/pull/125), [#82](https://github.com/beeaibuild/kontener-app/pull/82), [#74](https://github.com/beeaibuild/kontener-app/pull/74), [#57](https://github.com/beeaibuild/kontener-app/pull/57), [#44](https://github.com/beeaibuild/kontener-app/pull/44), [#12](https://github.com/beeaibuild/kontener-app/pull/12), [#13](https://github.com/beeaibuild/kontener-app/pull/13), [#15](https://github.com/beeaibuild/kontener-app/pull/15), [#16](https://github.com/beeaibuild/kontener-app/pull/16).
A három meglévő megoldásnál a mainben ellenőriztük a szükséges működést.
A #218-nál megmarad a régi, célzott mikrofonjogosultság-teszt; vegyes WebView-kérésből
a main csak az audiót engedi, míg a régi PR az egész kérést elutasította.
Ez forrásszintű ellenőrzés; nem új fizikai APK-próba.
A #82 régebbi futása piros, a végleges [CI 36344953460](https://github.com/beeaibuild/kontener-app/actions/runs/36344953460) zöld;
elkülönített staging szolgáltatáson átvétel nincs igazolva. A tesztanyag és a
letöltött képi bizonyíték megmaradt. A #57 PR leírása szerint
a kritikus hibát adó futások aránya 2/7-ről 7/7-re nőtt. Ez a PR-ban közölt eredmény:
a nyers futási artefaktumok hiányában függetlenül nem rekonstruálható, ezért nem
kezeljük igazolt mérési tényként (lásd az [októberi archívum](archive/DEVELOPMENT-LOG-2026-10.md)
#58-as esetét). A közlés megmarad az eredeti PR-ban és archívumban; a változtatás nem került mainre. A #74 egyedi kísérleti adatmodelljét nem tekintjük
a #238–239 utódjával funkcionálisan azonosnak. A többi lezárás indoka
és az elérhető CI-bizonyíték az adott PR-nál visszakereshető.

**Védelem:** a `feature/digital-delivery-note` a staging cascade-monitor Render-cron aktív ágfüggősége.
Az ág tartalmazza a #144 eredeti merge-ét és a #117 bázisa is.
Maradt a `feature/143-existing-container-choice`, a #214 bázisága, az öt nyitott PR
forrásága, a telepítési/visszaállítási és APK-ágak, továbbá a kutatási és bizonytalan ágak.
A `main` és a production (`8bca6c54`),
valamint a staging web (`8ff75ece`) az ellenőrzéskor
változatlan. Nem történt telepítés, adatbázis- vagy alkalmazáskód-módosítás.
**Öt fejlesztési PR** maradt nyitva. Ez a külön dokumentációs PR a hatodik;
a main és az automatikus kiadások változatlanságáért nyitva marad.

### Fejlesztési nyilvántartás

| Prioritás / tétel | Jelenlegi állapot és elkészült munka | Hiány, szükséges tesztelés és elfogadás |
| --- | --- | --- |
| **P1** [#214](https://github.com/beeaibuild/kontener-app/pull/214) / [#210](https://github.com/beeaibuild/kontener-app/issues/210): végső GPS-lejárat | Nyitott: `fix/gps-hard-expiry-210` → `fix/ack-post-cutoff-gps-queue-20261117`. Elkészült az automatikusan zárt műszak jelölése, a késői GPS-pont tárolás nélküli nyugtázása és a migráció; a migráció nincs mainben. Régi [P63](https://github.com/beeaibuild/kontener-app/actions/runs/44559429182) zöld; a PR szerint 37/37 PG18.6 teszt. | Mai mainhez illesztés; PG16 migráció, HTTP/SQLite és fizikai tablet: vegyes csomag, ismétlés, kézi kilépés, másnapi belépés. Elfogadás: lejárat előtti érvényes pont tárolódik; lejárat után csak saját, automatikusan zárt műszak nyugtázódik tárolás nélkül. Kézi, idegen vagy érvénytelen esetet elutasít; a sor nem blokkolja az új belépést. |
| **P1** [#144](https://github.com/beeaibuild/kontener-app/pull/144) / [#143](https://github.com/beeaibuild/kontener-app/issues/143): csere vagy további konténer | Az issue nyitott; a #144 csak a `feature/digital-delivery-note` ágba került (`33b3c8c0`). A `feature/143-existing-container-choice` ágon mind a kilenc eredeti fájl elérhető: választó, szerveroldali jogosultság/normalizálás, tranzakció és három teszt. Az önálló szolgáltatás és a három teszt hiányzik a mainből. | Szűk port mai mainre; UI/DB és CI: vendég vagy idegen partner, téves cím, több találat, aktív elszállítás vagy csere, párhuzamos újraküldés. Elfogadás: egy csere a meglévő rendelésen vagy explicit, auditált új rendelés. Nincs adatkiadás, kettős díj/foglalás vagy duplikált fuvar. |
| **P2** [#208](https://github.com/beeaibuild/kontener-app/pull/208): útvonalteszt | Nyitott: `test/hydrated-route-preview-absence-20261117` → main. Egy Playwright-fájl készült; a régi [CI 44039035453](https://github.com/beeaibuild/kontener-app/actions/runs/44039035453) és [P63](https://github.com/beeaibuild/kontener-app/actions/runs/44039035487) zöld. | Friss bázis, célzott Playwright és kötelező kapuk. Elfogadás: konténerkattintásra `aria-pressed=true`, a címmezők üresek, becslés nélkül az előnézet címkéje és képe nem jelenik meg. Alkalmazáskód nem változik. |
| **P2** [#117](https://github.com/beeaibuild/kontener-app/pull/117): push diagnosztika | Nyitott: `test/driver-push-outbox` → `feature/digital-delivery-note`. Szűrt retry diagnosztika és outbox-tesztek elkészültek; a célzott tesztfájl nincs mainben. Régi [P63](https://github.com/beeaibuild/kontener-app/actions/runs/39066066232) zöld. | Mai főágon outbox/FCM: foglalási ütközés, jogosultság, hálózati retry, két fizikai tablet újrakiosztása és műszakzárás. Elfogadás: küldési viselkedés változatlan, token vagy nyers hiba nem kerül a logba, jogosulatlan címzett nem kap értesítést. |
| **P2** [#189](https://github.com/beeaibuild/kontener-app/pull/189): ténylegesen kivitt konténer | Nyitott: `feature/driver-actual-container` → main. Átadás/csere, atomikus foglalás, audit és bizonylat kész az ágon. A végpont és a célzott integrációs teszt nincs mainben. A PR szerint 2313 unit és 26 célzott PG18.6 teszt átment; felhős futás nincs igazolva. | Mai CI, PG16 versenyhelyzet, fizikai sofőrtablet és nyomtatott szállítólevél. Elfogadás: csak jogosult aktív sofőr cserélhet; méreteltéréshez megerősítés kell, ár nem változik. Az audit és a bizonylat a tényleges kódot mutatja, az eredeti visszahozandó konténer megmarad, lezárás után nincs csere. |
| **P3** [#142](https://github.com/beeaibuild/kontener-app/pull/142): AI-visszfuvar | Nyitott draft: `feature/ai-experience-backhaul-v1` → main. Olvasási partner/admin kontextus és teljes útvonal-összevetés kész az ágon; az oldal, API és szolgáltatás nincs mainben. Régi [CI 39418804253](https://github.com/beeaibuild/kontener-app/actions/runs/39418804253) és [P63](https://github.com/beeaibuild/kontener-app/actions/runs/39418804274) zöld; a régi staging csak korlátozott negatív eseteket igazolt. | Friss bázis; jogosultsági és forráshatárok, izolált pozitív kétjárműves útadat és három pozitív adminválasztás. Elfogadás: teljes maradék kör összevetése, hiányos útadatnál nincs részleges optimum, GPS nem bizonyít üres autót. Nincs automatikus kiosztás vagy privát adatszivárgás. |

A teszteredmények történeti futások; a takarítás nem indított funkcionális,
fizikai eszközös vagy éles próbát.

## 2026.12.12. — AI-ajánlások életciklusa és heti utókövetése (#238–239)

| Kiadás | Éles commit és Render-deploy | Kötelező ellenőrzés |
| --- | --- | --- |
| [#238](https://github.com/beeaibuild/kontener-app/pull/238) — életciklusmérés | `eeda297b40ad7c095cba2b9b032a9885d8dff18f`, 12:28:27 | [Éles P63 és telepítés](https://github.com/beeaibuild/kontener-app/actions/runs/48962197739), 2. kísérlet |
| [#239](https://github.com/beeaibuild/kontener-app/pull/239) — heti utókövetés | `8bca6c54d1bb453cf82d8dc714f4ade73164ce66`, 16:04:37 | [Éles P63 és telepítés](https://github.com/beeaibuild/kontener-app/actions/runs/48985726081) |

Az idők budapesti helyi idők. Mindkét élesítés után HTTP 200, adatbázis-OK és a várt
commit igazolt. A DB-ellenőrzés 62 alkalmazott és 0 félbemaradt migrációt talált;
mind a négy meglévő éles fagyasztott riport összesített ujjlenyomata változatlan.
A két PR nem igényelt sémamigrációt, automatikus visszatöltést vagy éles üzleti
adatmódosítást a próbákhoz.

- **#238:** első kiosztás és operatív ajánlás külön; emberi döntés, technikai alkalmazás,
  felülírás (típus, idő, dokumentált ok), indulásig megtartás, ajánlás szerinti tényleges
  teljesítés és adathiány külön mérve, számlálóval és nevezővel. Az új heti riport
  `telemetry-snapshot/3`; a már fagyasztott riport nem változik. A dokumentált éles
  esetben a sikeresen alkalmazott sofőr- és teherautó-kiosztást indulás előtt
  visszaállították, így a teljesült fuvar nem számít ajánlás szerinti teljesítésnek.
  A felülírás oka és az ajánlás helyessége nem igazolt. Read-only SQL és anonimizált
  regresszió: mérési módszertan (a nyilvános másolatnak nem része).
- **#239:** külön Master Admin utókövetés, a legutóbbi nyolc lezárt budapesti hétre.
  A kohorsz az ajánlás létrejöttének hete; a nézet megnyitásig figyeli az eseményeket.
  Az azonos fuvarhoz tartozó versengő alkalmazások és a kétlábas cserék vizsgálata
  megelőzi a hozzárendelést. A késői teljesítést az arra jogosult ajánlás eredeti
  heténél egyszer mutatjuk. A nevezőbe csak az értékelhető esetek kerülnek.
  A fagyasztott heti riport ezzel szemben a hétzáráskor ismert állapotot rögzíti.
- **Igazolás határa:** a #239 pontos alkalmazásforrása stagingen is ellenőrzött.
  A Master Admin és normál admin szerepkör, illetve a hétváltás bejelentkezett CI-próbában
  futott. Élesben a közvetlen URL bejelentkezés nélkül 307-tel a belépésre irányított;
  ott nem végeztünk bejelentkezett felületi próbát.
- **Privát chatpilot, módszertani tanulság:** ha a trigger egyetlen esetet sem talál, a válaszarány
  0/0, vagyis nincs adat, nem 0%. Ebből nem következik, hogy minden releváns kérdést megfigyeltünk.
  Az AI-válasz és az emberi döntés között nincs igazolt kapcsolat. A pilot időszaka és esetszámai
  a kis létszám miatt a nyilvános másolatból kimaradtak.

## 2026.12.11. — Node 22 és közvetlen teendőkezelés az Admin Áttekintőn

- **[#233](https://github.com/beeaibuild/kontener-app/pull/233) — Node 22:** stagingen a pontos tesztelt kiadáson a health,
  az adatbázis, a partner- és címkeresés, a korábbi GPS-pont megjelenítése és a
  mesterséges chatkép feltöltése és visszanyitása átment. Új GPS-pont staging
  beküldését a környezet GPS-bekötése miatt nem igazoltuk; nem küldtünk éles
  tesztpontot. A frissítés élesbe került. A [#234](https://github.com/beeaibuild/kontener-app/pull/234) és [#235](https://github.com/beeaibuild/kontener-app/pull/235) kézi
  rendelési fejlesztés december 10-én került mainre; a tesztelt kiadás már
  tartalmazta mindkettőt.
- **[#236](https://github.com/beeaibuild/kontener-app/pull/236) — túlfutások:** felszámítás, összegmódosítás és megerősített
  csoportos elengedés. A napló megtartja az időszakot, számított és tényleges díjat,
  a döntéshozót és az időpontot; a jóváírt időszak nem kerül újra elszámolásra.
  Az elengedés nem zár bérletet. Additív `20261211121500_order_overdue_decisions`
  migráció, automatikus visszatöltés nélkül. Stagingen szintetikus tételekkel
  igazoltuk az összegmódosítást és a csoportos elengedést. A meglévő túlfutási
  becslő értesítés nem veszi figyelembe az elengedést; a számlaszámítás igen.
  Éles: `37f733c`.
- **[#237](https://github.com/beeaibuild/kontener-app/pull/237) — sikertelen feladatok:** újratervezés vagy másik sofőr esetén
  az eredeti próbálkozás és a sofőr jelzése megmarad; új tervezett próbálkozás jön létre.
  A visszavonás és a kezelt jelölés külön auditált döntés, nem teljesítés.
  Nincs új migráció. A #236-tal közös staging próbán szintetikus rendelésen
  ellenőriztük a díjelengedést és az újratervezést.
  Éles: `1200389`;
  [védett éles kiadás](https://github.com/beeaibuild/kontener-app/actions/runs/48870014178). Nem módosítottunk éles rendelést teszteléshez.
