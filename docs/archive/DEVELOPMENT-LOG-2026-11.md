# Konti — fejlesztési napló, 2026. november

> **Nyilvános másolat.** A privát repó naplójának adatvédelmi okból módosított változata. A `github.com/beeaibuild/kontener-app` PR- és CI-hivatkozásai
> a privát repóra mutatnak: azonosítók, nem nyilvánosan, függetlenül ellenőrizhető bizonyítékok.

[Tovább az aktuális fejlesztési naplóhoz](../DEVELOPMENT-LOG.md). Történeti bejegyzések; a státuszok az adott időpontra vonatkoznak.

## 2026.11.21–29. — A tabletek a fejlesztőnél voltak

November 21. és 29. között a Konti-tabletek a fejlesztőnél voltak. A sofőrök aktivitásának értékelésekor az erre az időszakra eső belépéseket, GPS-pontokat és chatüzeneteket külön kell kezelni. Az esetleges adathiányból önmagában nem lehet a sofőrök használati hajlandóságára következtetni.

## 2026.11.25. — Diktálás folytatása a chatben, tabletfejléc és Android-belépés

A Render éles kiadása `19f7d246621d78b396cbf03beb0b61a7dc0f72d4`, LIVE 22:06:36-kor (Budapest).
A [P63 élesítési kapu és a deploy indítása](https://github.com/beeaibuild/kontener-app/actions/runs/45694501483) sikeres volt.

- [#226](https://github.com/beeaibuild/kontener-app/pull/226) (`fb4db76`): a mentett, bizonytalan diktálás a személyes chatben folytatható. A feladattípus kiválasztása után az elkészült vázlat a kézi rendelés vagy a belső fuvar űrlapját nyitja meg előtöltve. A mentés külön művelet.
- [#227](https://github.com/beeaibuild/kontener-app/pull/227) (`19f7d24`): a „Minden sofőr” gomb a tördelhető chatfejlécbe került, a témaváltó külön helyet kapott. A fekvő sofőrnézet ellenőrzése átment a [PR P63 futásában](https://github.com/beeaibuild/kontener-app/actions/runs/45686174623).
- Az Android automatikus kitöltést az [Admin 1.4 (5)](https://github.com/beeaibuild/kontener-app/actions/runs/45686175049) és a [Sofőr 2.0.4 (7)](https://github.com/beeaibuild/kontener-app/actions/runs/45686174691) támogatja. Mindkét build sikeres. Az aláírt APK-k átadása, valamint a mentés és az újrakitöltés ellenőrzése fizikai Samsung tableten még nyitott.

## 2026.11.20. — GPS-javítások és dokumentációs állapot egyeztetése

**Ellenőrzött forrás:** main `53fc1ff97b9e392b48ba7aa24bf25bf581d17fd2` (#213).
A legutóbbi alkalmazáskód-változás továbbra is #212 (`46c470b`).
Ez GitHub-forrás- és PR-ellenőrzés; új tesztfuttatás, Render-ellenőrzés vagy fizikai tabletpróba nem történt.

- [#209](https://github.com/beeaibuild/kontener-app/pull/209) nyitott, mainre céloz;
  head `d74f0fe`. Az automatikus 17:00-s vagy igazolt halasztásos lezárás utáni GPS-sor kezelése.
- [#214](https://github.com/beeaibuild/kontener-app/pull/214) november 19-én létrehozott,
  nyitott javítás a #210 kemény lejárati esetére; head `e98ba0c`.
  Célága a #209 ága (`fix/ack-post-cutoff-gps-queue-20261117`), nem a main.
- #208 továbbra is nyitott; az útvonal-előnézeti teszt javítása nincs a mainben.

**#214 viselkedése:** a szerver megjelöli az általa automatikusan lezárt műszakokat.
Kemény lejárat után csak a hitelesített tablet saját műszakához és a hozzá tartozó,
azonos lejárati időpontban visszavont sofőrmunkamenethez érkező pontok nyugtázhatók tárolás nélkül.
A lejáratig mért érvényes pontok tárolódnak. A kézi kilépés utáni pontok elutasítása megmarad.

**Migráció:** új `GpsShift.serverClosed` mező; a régi sorok alapértéke false,
mert a történeti lezárási ok nem igazolható. A javítás nincs összevonva a mainbe.

**Tesztbizonyíték határa:** a #214 PR leírása PostgreSQL 18.6-on sikeres migrációt,
TypeScript-ellenőrzést és 37/37 GPS-/tabletintegrációs tesztet rögzít.
A tesztek HTTP-végpontokon vizsgálják a küldési sorrendet, az `acceptedIds` választ,
vegyes GPS-csomagot, újraküldést, kézi kilépést és másnapi belépést.
Az SQLite-sor ürítése modellezett; fizikai tabletpróba még hátravan.
Ezeket a futásokat e dokumentációs frissítésben nem ismételtük meg.

**Következő lépés:** #209 rendezése, majd #214 mainre célzása és az aktuális mainhez
tartozó kötelező ellenőrzések. A merge, migráció/élesítés és fizikai átvétel külön lépések.
Az utolsó dokumentált production-ellenőrzés november 17-i (`46c470b`);
a lentebbi deploy- és nyitott tabletpróba-adatok történeti bizonyítékok, nem november 20-i új igazolások.

## 2026.11.17. — README és aktuális kiadási állapot egyeztetése

**Ellenőrzött forrás:** main `46c470b277cdf3c4f95f6722e88e80cafb650067` (#212).
A GitHub PR-állapotok és a Render deploy-nyilvántartás alapján frissítve.
Ez dokumentációs ellenőrzés; új alkalmazásteszt vagy fizikai tabletpróba nem történt.

| Változás | Igazolt állapot |
| --- | --- |
| #203 — 17:00-s tabletes kiléptetés | Összevonva 2026.11.17. 01:37:42-kor (Budapest), merge `1adbadd`. A jelenlegi éles kiadás tartalmazza. |
| #205 — main ágvédelem és CI-besorolás | Összevonva, merge `27e86a2`; az aktiválás bizonyítékát a következő korábbi bejegyzés rögzíti. |
| #207 — kézi P63 élesítési kapu | Összevonva, merge `35eb5db`; pontos main SHA, kötelező checkek és azok forrásának ellenőrzése a Render-hívás előtt. |
| #211 — regisztrált partnerek aktivitása | Összevonva, merge `86b14d4`; a rendelés nélküli regisztrációkat is tartalmazó admin kimutatás. |
| #212 — aznapi/másnapi AI-ajánlásszám | Összevonva, merge `46c470b`; a meglévő minták külön kártyát és pontosított mutatófeliratot kaptak. |
| #208 — hidratált űrlap útvonaltesztje | Nyitott PR, nincs a mainben. |
| #209 — automatikus zárás utáni GPS-sor nyugtázása | Nyitott PR, nincs a mainben és a most ellenőrzött éles kiadásban. |

**Éles kiadás:** Render commit `46c470b`,
LIVE 2026.11.17. 12:21:50 (Budapest). Előző kiadás: #211, deploy
12:08:01-kor elkészült; az újabb kiadás leváltotta.

**Viselkedés:** a #203 budapesti 17:00-kor zárja a sofőrtabletes műszakot.
Az akkor már futó normál vagy belső fuvarnál a zárás 30 percnyi, 200 méteren belüli
GPS-megállásig halasztott, tartós adatbázis-állapottal. A kemény sessionhatár
a műszak következő 17:00-s határideje után 12 óra; a korábban kiadott cookie-k
az eredeti lejáratukat viszik tovább. Az admincsatornák külön munkamenetek.
A #204 szerinti aznapi sofőr- és teherautó-elérhetőség kijelentkezés után is megmarad.

**Partnerkimutatás:** a közvetlen ügyfélfiók-kapcsolat elsőbbséget kap;
ennek hiányában csak egyértelmű rendeléskori email-egyezés alapján számol.
Új adatbázis-migráció nincs.

**AI-mérés:** a #212 megjelenítési pontosítás, nem új modellmérés vagy pontosságjavulás.
Az elfogadási és végrehajtási mutatók másnapra szóló ajánlásokra vonatkoznak;
az aznapi ajánlások száma és részletei külön szerepelnek.

**Nyitott következő lépések:** #209 kötelező kapuinak és összevonhatóságának rendezése;
első éles 17:00-s zárás és következő reggeli belépés ellenőrzése;
fizikai Samsung APK-frissítés, háttér-GPS és push visszaigazolása.
A kemény lejáratú GPS-sor kezelése a #209-től is külön feladat.
A lentebbi november 16-i „#203 még nyitott” bejegyzések történeti állapotok.

## 2026.11.17. — Aktív main ágvédelem

Budapesti idő szerint 00:06-kor a GitHub már védettként jelezte a main ágat. A #205 PR összevonását a futó P63 mellett blokkolta. Az öt sikeres ellenőrzés után a GitHub engedélyezte az összevonást. [P63-futás](https://github.com/beeaibuild/kontener-app/actions/runs/43974406829) · [Ágvédelmi szabály](https://github.com/beeaibuild/kontener-app/settings/branches)

## 2026.11.16. — Ágvédelmi próba a #205-ön

A [teljes P63 futásban](https://github.com/beeaibuild/kontener-app/actions/runs/43935632909)
a besoroló 14/14 tesztje átment, az érintett workflow-fájlok teljes kört választottak.
A [külön CI](https://github.com/beeaibuild/kontener-app/actions/runs/43935632960), a teljes Vitest és
a szállítólevél E2E sikerült. A P63 böngészős csomagjában 172 teszt átment, öt elbukott.
Az összesítő a hibás P63 miatt szintén piros lett a `09766d4` commiton. A sofőrchat
megnyitása ezen a #203 nélküli kódon is elbukott. A közös gyökérok továbbra is nyitott.
A próba idején a `main` ágvédelme még inaktív volt.

## 2026.11.16. — A main ágvédelmének előkészítése

A README és a fejlesztési napló frissítése is saját PR-on, CI-kihagyó jelölés nélkül érkezik.
A normál PR és az éles incidens alatti kivétel lépéseit, a két kötelező check pontos nevét
és az egyhetes költségmérés módját [az ágvédelmi eljárás](../main-merge.md) rögzíti.
Az aktiválás időpontja és a GitHubon ellenőrzött blokkolás külön naplóbejegyzést kap a beállítás után.

## 2026.11.16. — Tabletes belépésből aznapi elérhetőség (#204)

**Viselkedés:** sikeres új tabletes belépés hozzáadja a sofőrt és a tablet teherautóját a budapesti
naptári nap beosztásához. Meglévő beosztáshoz hozzáad; hiányzó tervet létrehoz, üreset kiegészít.
Kijelentkezés és műszakzárás után is megmarad a napi elérhetőség.
Jövőbeli napokat nem ír át, a kézi előretervezés megmarad.

**Megvalósítás:** a meglévő operatív tranzakció és napi advisory lock; duplikációvédett join-insert,
before/after audit `source=DRIVER_TABLET_LOGIN` jelöléssel, napi chat-tagság egyeztetése.
A sikertelen jelszó vagy műszakkonfliktus nem módosít elérhetőséget.
Azonos kérésazonosítójú retry nem ad hozzá ismét, így későbbi kézi kivételt sem von vissza.
Új adatbázisséma, függőség és APK-verzió nincs.
A terv létrejöttével a meglévő napi kiosztási korlát lép életbe; nem bejelentkezett
sofőr/autó kézzel továbbra is kijelölhető.

**Ellenőrzés:** 9 célzott unit teszt PASS mockolt tranzakcióval/adatbázissal: új/üres/meglévő terv,
megőrzés, retry, sikertelen belépés, sessionhiba miatti rollback, kijelentkezés,
téli/nyári budapesti napváltás. Két valódi DB-s integrációs regresszió hozzáadva:
párhuzamos belépések/idempotencia/kijelentkezés, valamint elutasított belépések.
A közös fixture-takarítás a belépésből keletkező napi tagságokat is kezeli.
A megváltozott TS-fájlokban nincs 140 karakternél hosszabb új sor.

**Kiadási kapu:** 2347/2347 unit teszt (207 fájl), 77/77 valódi PostgreSQL-integráció
(sofőrtablet, napi beosztás és kiosztási korlát), typecheck, production build és sorhosszkapu PASS.
Az eredeti PR 1171/1171 forrásblobja hash szerint egyezett a helyi forrással.
Az integrációs futás feltárta a chat-tagságok FK-védett takarítási hiányát;
a #204 második commitja (`316e6ba`) csak az üzenet nélküli teszttagságokat takarítja.
Az összes migráció lefutott az izolált PostgreSQL 18.6 tesztadatbázison; az éles verzió 16.
A teljes unit kör első futása hibásan rögzített APP_ORIGIN miatt 25 Origin-eltérést adott;
a normál tesztbeállítással újrafuttatott teljes kör 2347/2347 PASS.
Nincs új GitHub Actions-futás, függőség, migráció vagy APK.
**Élesítés:** #204 merge `c37e2eaad78c89eb7f92d1c5b58434a6ae8fc570`.
Az összevont és a PR-head fájlfája azonos (`e87f553`).
Render: LIVE 2026.11.16. 18:14:44 (Budapest).
Pre-deploy: 60 migráció, nincs függő migráció. 18:15:35-kor mind a production domain,
mind a közvetlen Render-host cache-bypass health próbája HTTP 200, status/database ok,
és pontosan a merge SHA. Az első LIVE utáni lekérés átmeneti 503-at adott; az ismételt
ellenőrzés mindkét hoston sikeres. A vizsgált indulás utáni naplóablakban nincs error.
**Nyitott:** fizikai tabletes belépési próba. A már nyitott sessionöket nem szakítottuk meg;
az első új sikeres belépés jelöli a sofőrt és a teherautót a napra.

## 2026.11.16. — Rendeléskezelés, közös chat és GPS-állásriasztás

**Forrásállapot:** main `f8bb9f6`, #194–202 összevonva. A bejegyzés a PR-ek és commitok
ellenőrzésére épül; nem új production- vagy teljes regressziós teszt.

- #194–195: teljes cím a rendeléslistában, alapból budapesti mai dátum, csökkenő rendelésszám.
- #196–197: azonos diszpécseri email nem von össze külön kézi megrendelőket; kereshető
  partnercsere és új partner, rendelésenkénti elszámolás, tranzakciós audit.
- #198–199: látható magánszemély/cég választó, cégnév, adószám, kapcsolattartó;
  a céges partnerazonosítás adószám alapján történik. Állandó „Minden sofőr” beszélgetés.
- #200–201: kihelyezés címének, méretének és konténerének javítása. Mentés előtti
  szerveroldali ár-/útvonal-előnézet, újraellenőrzés, foglaláscsere, feladatfrissítés,
  értesítési esemény és audit egy tranzakcióban.
- #202: 07–17 óra (Budapest), aktív GPS-műszak, folyamatos mérésekkel igazolt 30 perc állás
  rögzített 200 m-es körben; hang/adminüzenet, GPS-lista és térképjelölés.
  A riasztás nyitott adminfelületet igényel.

**Nyitott:** #203 (`driver-1700-cutoff`) még nincs összevonva. A tervezett szabály:
17:00-s zárás, az akkor aktív normál/belső fuvarnál az első igazolt 30 perces,
200 méteren belüli megállásig halasztva; tartós DB-állapot. A PR szerint a korábbi sessionök
éjféli határideje megmarad. Integrációs és fizikai tabletpróba hátravan.
A #194–202 production-telepítését ez a frissítés nem igazolja újra.

## 2026.11.16. — Tabletes belépés és napi elérhetőség (korábbi README kiadási összefoglaló)

A sikeres új tabletes belépés a budapesti naptári nap beosztásához hozzáadja a sofőrt és a
tablet teherautóját. A már kijelölt erőforrásokat megtartja; ha nincs aznapra terv, létrehozza.
A kijelentkezés és a műszakzárás nem veszi ki őket a napi beosztásból. A következő napi
elérhetőséget az új napi belépés vagy kézi kijelölés adja; előretervezni továbbra is lehet.

A sikertelen belépés nem módosít beosztást. Az azonos belépési kérés újraküldése nem írja felül
az időközbeni kézi módosítást. Nincs új migráció vagy függőség, APK-frissítés sem szükséges.
A belépés, a beosztás és a napi chat-jogosultság frissítése ugyanabban a tranzakcióban történik.
Az aznapi első terv létrehozásától a szokásos napi beosztási korlát érvényes:
az abban szereplő sofőrök és autók választhatók.

Kiadási ellenőrzés: 2347/2347 unit teszt, 77/77 PostgreSQL-integrációs teszt,
typecheck, production build és sorhosszkapu PASS. A PostgreSQL-próba izolált 18.6-os
tesztadatbázison futott, az összes migrációval. Az éles szolgáltatás PostgreSQL 16-ot használ.
Production LIVE: 2026.11.16. 18:14:44 (Budapest), `c37e2ea`.
18:15-kor a production domain és a közvetlen Render-host health/database/commit ellenőrzése PASS.
A fizikai tabletes belépés még ellenőrizendő.

## 2026.11.15. — Aláírt Konti Sofőr 2.0.2 és frissítési út

#193 mainbe került: `0799944`, a tesztelt fejjel azonos fájltartalom.
A chatben megosztható linkről letölthető, meglévő production tanúsítvánnyal aláírt
2.0.2 (versionCode 5) APK; az új app a frissítőoldalt külső böngészőben nyitja meg.
Nincs új migráció vagy függőség.

**Ellenőrzés a PR szerint:** 2330/2330 helyi unit teszt, typecheck, production build,
sorhosszkapu, Android unit/release build, aláírás, zipalign és manifest PASS.
Production: LIVE 2026.11.15. 15:13:32 (Budapest).
A 15:14-es cache-bypass próbában mindkét hoston health/database/commit, letöltőoldal,
APK MIME, 3664046 bájtos méret és SHA-256 egyezés igazolt. Függő migráció nem volt.
Új Actions-futás nem indult.

**Nyitott:** fizikai Samsung 2.0.1 → 2.0.2 frissítés; párosítás, belépés, feladatok,
háttér-GPS és push. A szerveroldali letöltési próba nem igazolja a tabletfrissítést.

## 2026.11.13–15. — Rendelésfelvétel és telemetria: korábbi helyi állapot frissítése

A lentebbi november 13-i „helyi / nincs merge” leírások történeti köztes állapotok.
#188 végleges, személyes Konti-alapú rendelésfelvétele `f4d4bcf` alatt mainbe került.
A merge rögzített bizonyítéka: azonos tesztelt fa, CI/P63 3586 Vitest és 177 UI teszt,
production- és Docker-build PASS; additív audit-eseménytípus migráció.
Az operátor ellenőrzi a javaslatot; automatikus rendelésmentés nincs.

#190 (`ae7d0b9`) és #192 (`e5bb974`) összevonva: heti fagyasztott telemetria,
append-only tárolás és SHA-256, majd `telemetry-snapshot/2` első kiosztási döntésekkel
a kiosztási auditból, csak VERIFIED hivatkozással. A korábbi fagyasztások változatlanok.
A heti cron aktuális üzemelése és a legutóbbi éles kimutatás tartalma most nem volt ellenőrizve.

## 2026-11-15 — Telemetria-kimutatás: első kiosztási döntések (séma 2)

Hiba: a staging W45 próbafagyasztása után a telemetria oldal az INITIAL_ASSIGNMENT
hívásoknál „elfogadva nincs adat (0/0)” értéket mutatott. A döntés létezett, de a kiosztás
auditjában (`JOB_ASSIGNED_KIHELYEZES`), nem az `AiOutputFeedback` táblában, és az 1-es séma
csak ez utóbbit olvasta. A pilot fő AI-funkciójánál így a döntések kimaradtak volna a
2026-11-16-i első éles fagyasztásból, amely utólag nem javítható.

Javítás: a lánc a mérési auditon keresztül, csak VERIFIED hivatkozással; ACCEPTED/MODIFIED
verziónként, módosított mezők, eltérési ok, kézi kiosztások külön. Séma: `telemetry-snapshot/2`.

Bizonyíték: unit tesztek (érvényes és hamis/INVALID/ABSENT hivatkozás, kohorsz, régi séma
kiírása), integrációs teszt visszagörgetett tranzakcióban valódi DB-vel (CI).
Nyitott: a staging W45 1-es sémájú marad, ahogy kell.

## 2026.11.14. — Residency: két mérési történet és a bizonyítékok hozzáférhetősége

**Mit/miért:** két kapcsolódó kutatási eset forrásjegyzéke: téves evaluator-riasztások, majd változatlan konfiguráció mellett ingadozó baseline; a pályázati állításokhoz elérhető bizonyíték kell.
**1. Értékelőhiba:** [baseline-riport](../../reports/2026-09-10-baseline-7398002.md) és [javítási riport](../../reports/2026-09-11-postfix-975e45a9.md): 19/19 kritikus jelzés, dokumentált téves szereplő-/sorrend-/feltételértékelések; utómérés 20/20 pontozható, 0 kritikus, 50,63125 pont. A korábbi 40,8355 ponttal való különbség nem tiszta evaluator-hatás: friss modellválaszok és sémaillesztési javítás is volt. A huszadik eredeti eset dátumot adott ISO datetime helyett; a meglévő pass-szabály 100 pont és 0 kritikus hiba.
**2. Ingadozás:** [hétfutásos riport](../../reports/2026-09-11-baseline-variability-975e45a9.md): közölt 7×20 eset, 45,70–51,45 pont, átlag 48,77, mintaszórás 2,22 pont; az 50,63125 az R1. VBR-15 két futásban kritikus jelzést kapott: a feltétel szövege megmaradt, de a benne hivatkozott feladat hiányzott a subject-hivatkozások közül. Változatlan evaluator és modellalias mellett backend-fingerprint nincs; az ingadozás backend/numerikus/sztochasztikus eredete nem választható szét.
**Bizonyítási határ:** ezek visszakereshető történeti riportok, nem most függetlenül rekonstruált nyers futások. A #57/#58 alatti korábbi bizonyítékhiány megállapítása érvényben marad; a riportban szereplő hash önmagában nem pótolja az eredeti fájlt. A ChatGPT-linkek nyilvános, bejelentkezés nélküli elérhetősége nincs igazolva.
**Nyitott a residency beadása előtt:** anonimizált, önálló bizonyítékcsomag (riportok, ellenőrzött kóddiffek és tesztek, elérhető eredeti bemenet/válasz/konfiguráció, hashjegyzék); hiányzó nyers fájlok explicit jelölése; tartós nyilvános URL és bejelentkezés nélküli megnyitás ellenőrzése. A privát repó teljes története és nyers ügyfélchat nem publikálandó.
**Kutatási kérdés:** hogyan különíthető el a viselkedésváltozás, az értékelő változása és a futások közötti ingadozás? Harmadik, zajsávhoz viszonyított javulást e bejegyzés nem állít igazoltnak; új modellmérés vagy közzététel nem történt.

## 2026.11.13. — A végleges rendelésfelvételi irány helyi megvalósítása

A korábbi külön hangos mezőkinyerés és determinisztikus szöveges panel helyett közös, AI-alapú
rendelésfelvétel készült. A mikrofon csak leiratot ad; a javítható szöveg személyes Konti-szálba kerül.
A strukturált javaslat a meglévő AI adaptert és a tartós generálási/idempotencia-kezelést használja.
A forrás és az emberi javítás auditált, a hiányzó mezők üresek, és csak sikeres mentés tanítja a kontextust.
A visszajelzés két külön, azonos partnerhez és címhez tartozó mentés egyezése után használható kapcsolati adatként.
A személyes szálhoz idegen felhasználó téves tagság esetén sem fér hozzá. Meglévő operátori közös szálak megmaradnak.
Részletek, korlátok és ellenőrzési bizonyíték: [rendelésfelvétel](../order-capture-v1.md).
Az Actions-keret 100%-os: új távoli CI-futást nem indítunk, nincs költségkeret-/workflow-módosítás vagy telepítés.

## 2026.11.13. — Szöveges rendeléspiszkozat integrációja a mikrofonos ágra

- A #188 mikrofonos űrlapátadása megmarad; mellé külön szöveges előnézet és privát @Konti-forráslink kerül.
- Az előnézet nem alkalmaz adatot automatikusan. Külön áttöltés és szerkesztés után megerősítés kell;
  hiányzó adat nem örököl korábbi mezőt/alapértéket. Teljes válaszséma-ellenőrzés, abort és kérésazonosság-védelem.
- Település-/irányítószám-ellentmondás, eltérő közterülettípus és 12/A–12/B eltérés nem köthet régi címhez.
  Partner–cím eltérésnél a cím nem töltődik. Tagadás/javítás kézi ellenőrzést kér; „cserép” nem csere.
- Csere/ürítés/elszállítás csak meglévő rendelési hivatkozást ad, új rendeléshez áttöltés nincs.
- A read-only végpont friss OPERATOR-jogosultságot, same-origin védelmet, 16 KiB streamkorlátot,
  4000 karakteres szöveghatárt és felhasználónként 20 kérés/perces limitet alkalmaz.
  Törzsadatok csonkolásakor nincs partner-/címkövetkeztetés; üzenet csak kanonikus láthatósággal olvasható.
- Célzott React/szolgáltatás/HTTP tesztek, valódi helyi DB-s HTTP-próba: PASS. A Chromium helyben nem indul,
  ezért a meglévő adminShellNav csomag új böngészőtesztje a végleges CI-ben ellenőrizendő.
- Modellhívás, rendelésmentés, új függőség/migráció és workflow/költségkeret-módosítás nincs.
  Merge és élesítés nem történt. A végleges commit ellenőrzésének részletes eredménye a PR-ben szerepel.

## 2026-11-13 — Heti fagyasztott telemetria-kimutatás

- Új `TelemetrySnapshot` tábla, append-only DB-triggerrel; hetente egy sor,
  kanonikus JSON SHA-256 lenyomattal. Letöltés .json és .md formában a master adminban.
- Konti AI-hívások típus és verzió szerint (commitSha, promptHash), döntések,
  rendelésfelvételi mezőpontosság; a Telemetria oldalon élőben is látszik.
- A migrációt a sandboxban valódi PostgreSQL 16-on futtattuk az összes korábbi
  migrációval együtt: UPDATE/DELETE tiltva, azonos hét kétszer elutasítva,
  karbantartási törlés működik. A hash JSONB-oda-vissza út után is egyezik.
- Unit tesztek zöldek a sandboxban, negatív kontrollal. Prisma-engine a sandboxban
  nem tölthető le (binaries.prisma.sh 403), ezért typecheck, build és a DB-s
  integrációs teszt (`tests/integration/telemetrySnapshot.test.ts`) a CI-ra, illetve
  a lokális kapura vár. Render Cron Job még nincs létrehozva.

## 2026.11.12. — Mikrofonos kézi rendelés előkészítése

- A közös admin Kézi rendelés CTA mellé mikrofon kerül mobilon, tableten és desktopon.
- Böngészős hangrögzítés → jogosultságvédett OpenAI-feldolgozás → meglévő rendelési űrlap.
  Nincs automatikus mentés, partnerkötés, rendelésmódosítás vagy hangarchiválás.
- A hiányzó adatok üresek, a már szerkesztett űrlap cseréje megerősítést kér.
  Felhasználóhoz és egyszeri tokenhez kötött, tíz percig érvényes böngészős átadás.
- 39 célzott ellenőrzés zöld, beleértve auth/CSRF, feltöltéskorlát, megszakítás,
  engedélyverseny és űrlapkitöltés. A teljes helyi unit futás 2246 tesztje zöld volt;
  egy sorhosszhibát javítottunk, az érintett kapu újrafuttatása is zöld.
  Typecheck és production build zöld. Mind az 55 migráció alkalmazható külön helyi PostgreSQL 18-on.
- Valódi helyi HTTP-próba: a kezdeti belépő dokumentumon és adminoldalon microphone=(self);
  voice API anonim 401, idegen Origin 403, hiányzó providerkulcs 503. Providerhívás nem történt.
  A policy dokumentumszintű: pusztán adminútvonalra engedélyezve a belépés utáni SPA navigáció tiltást örökölne.
  A mikrofon böngészőengedélyhez, a feldolgozás továbbra is operátori jogosultsághoz kötött.
- A helyi Chromium a futtatókörnyezet socketkorlátozása miatt nem indul; ez nem sikeres UI-próba.
  A szintetikus mikrofonos, providerhívás nélküli böngészős próbák a meglévő P63 adminShellNav tesztjébe kerültek.
  GitHub CI/P63 és fizikai Samsung-/élő providerpróba még ellenőrizendő; élesítés nem történt.
- Az Admin APK 1.1 mikrofonengedélyét a külön #172 PR tartalmazza. Új függőség és migráció nincs;
  workflow- és költségkeret-módosítás nincs. A kész webes változathoz egyetlen GitHub-futási kör a cél.

## 2026-11-11 — Audit integrity and remaining operational risks

- Added database audit lifecycle/immutability and append-only feedback guards,
  CHECK constraints and explicit 90-day retention (dry-run default, bounded batch).
- Staging proxy test confirmed spoofed leftmost XFF in LOGIN_FAILED audit.
  Shared account-only web/native login ceiling prevents credential-budget bypass
  through IP rotation. Trusted IP attribution remains unverified.
- Added opt-in slow/failed operational lock telemetry and native contention proof;
  actual staging recommendation/driver timing remains to be observed.
- At #182 the default budget was still 5 seconds; #183 superseded it with
  a 40-second operational-write default. No production maintenance/deletion.
  CI/P63 validation pending on the new PR.

## 2026-11-11 — #182 / #183 and independent recheck corrections

- #182 added AI audit database guards, retention and forwarded-IP mitigation.
- #183 raised the operational-write default from 5 to 40 seconds; the native
  contention regression covers a 6.5-second holder. Real staging pool pressure
  with three simultaneous drivers is still unmeasured.
- Invalid native tablet credentials no longer consume shared login-account
  limits or create LOGIN_FAILED audit rows. Valid tablets retain account limits.
- A new migration permits reference-only FK nulling on STARTED audit rows;
  immutable evidence and lifecycle protections remain in force.
- Legacy mobile GPS shift opening is disabled. Existing legacy shifts lapse
  and cannot block tablet login; pairing for tablet enrollment remains available.
- Added targeted regression coverage. CI/build/P63 results and deployed commit
  must be checked after the final PR head exists; no deployment is claimed here.

Validation before PR: native Prisma 5.22 / local PostgreSQL 18 applied all 54
migrations; 66/66 targeted audit/tablet/GPS integration tests passed. Typecheck
and the line-length gate passed; all 2203 unit tests passed. PostgreSQL 16
and full CI remain the CI gate.
Read-only Render check found staging and production live on #183 / 486607b;
these recheck corrections have not been deployed.

## 2026-11-11 — Közös admin feladatlista

- A Feladatok oldal a konténeres Job és a belső TransportTask sorokat együtt
  listázza; a fuvar saját száma, útvonala, rakománya és saját adatlaplinkje jelenik meg.
- Közös státusz-, típus-, sofőr-, autó-, dátum- és szövegszűrés, adatbázisos
  közös rendezés/lapozás és összesítés. A belső fuvarnak nincs ügyfélrendelése.
- A naptári dátumszűrés a közös UTC date-only konvenciót követi.
- Négy PostgreSQL-integrációs próba zöld (vegyes lista, szűrés, keresés,
  veszteségmentes közös lapozás); külön böngészős regresszió bekerült a P63-ba.
- Nincs új függőség, migráció vagy üzleti adatot módosító művelet.
  A teljes CI/P63 és a kiadás eredménye a PR-en rögzítendő.

## 2026-11-10 — Authentication audit findings 1–3

Password reset now increments authVersion in all four reset paths. Existing web,
tablet and GPS credentials lose authority; permanent truck/tablet binding remains.
Native login validates tablet authority before checking passwords and audits 401
failures without storing credentials. Binding links the setup device and logs
DRIVER_TABLET_BOUND. Revoke invalidates both associated GPS devices and the legacy
setup device with the tablet ID before deleting the binding. Tablet setup secrets
cannot start legacy GPS shifts; driver-app secrets cannot enroll tablets.
Dispatch-run enrollment eligibility uses the existing GPS 24-hour window.

Added regression coverage for password resets, unknown-tablet password probes,
legacy setup-device revocation, GPS shift rejection and replacement enrollment.
CI and P63 results must be checked on this PR head; no deployment is claimed.
Render was read-only checked: staging and production run 8c7c0b6 (#178).
Migration table contents and proxy X-Forwarded-For handling remain unverified.

## 2026-11-10 — AI audit findings 4–7

- ANSWER generation records GENERATED; SUCCEEDED is committed with the answer
  binding. Unbound/deleted answers cannot receive trace feedback.
- Provider work starts after audit/authority commit, with rollback regression.
- Explicit feedback retries retain event IDs, synchronous double submissions
  are blocked, and consecutive identical server decisions are deduplicated.
- Replay/recovery uses original audit identity in response header and events.
- Added integration and component regressions. CI/P63 validation pending on
  the new PR head; no deployment claimed. No migration or new dependency.

## 2026.11.09. — #166 frissítése a jelenlegi mainre

A main újabb V3 értékelője és megőrzési/feltétel-ellenőrzései megmaradnak;
a #166 üzenetenkénti utasításlefedési regressziói az aktuális hibakódokat ellenőrzik.
Az újabb mérési eredményeket nem írjuk felül a régi PR összesítésével.
Az öt fájl végi felesleges üres sor eltávolítva. A P63 minden jobja azonos,
rögzített PR-headet ellenőriz; a whitespace-kapu az explicit PR-base és head
közti eltérést vizsgálja. A workflow-változás teljes P63-at választ.
A teljes CI/P63 eredménye a futás befejezéséig függőben; telepítés nincs.

## 2026.11.08. — Nyitott megrendelések címrövidítése, helyi előkészítés

**Mit:** operátori címkeresés a nyitott megrendelésekben, a napi feladat nélküli kinti egységekhez is.
**Miért:** a műveletet a szövegből értjük, a rövid címet a jogosult üzleti adatokhoz kapcsoljuk.
**Adatvédelem:** csak meglévő üzenetrészlet válhat aliassá; új teljes cím/ügyféladat nem jut a providerhez.
**Bizonyíték:** [működés és korlátok](../viber-order-address-context-v1.md), 335 offline teszt / 21 fájl,
benne 23 új, mockolt DB→provider→feloldó próbákkal. Részleges jelöltkörnél nincs biztos címkötés.
**Nyitott:** közzétételi jóváhagyás, teljes alkalmazás-CI/P63, majd külön engedélyezett élő ellenőrzés.
A történeti mérés változatlan; új providerhívás, függőség, migráció és telepítés nincs.

## 2026.11.08. — Tartalékhalmaz-mérés és célzott szerződésjavítás, helyi állapot

**Eredmény:** 3×18 valós válasz, automatikusan 6/18, 5/18, 5/18; rögzített rubrikával
4 stabil / 2 ingadozó / 12 FAIL. 246 hash és 54 eset offline újrapontozása egyezik.
**Miért:** az utasítás/cselekvő és kontextusvesztési hibák mellett annotációs viták is látszanak;
a tartalmi review asszisztensi, a gold nem változik. A 18 eset mostantól fejlesztői adat.
**Javítás:** [címrövidítés és feltételes címke](../viber-reference-contract-v2.md) determinisztikus
ellenőrzése; általánosított prompt, új réteg/függőség nélkül. 312 offline teszt és célzott strict TS PASS.
**Nyitott:** emberi review, közzétételi jóváhagyás, CI/P63, később új fagyasztás és új tartalékhalmaz.
Új providerhívás vagy telepítés nincs; az éles rendelésaliasok betöltése nincs ezzel igazolva.

## 2026.11.08. — Előre annotált, 18 esetes Viber-tartalékhalmaz

**Mit:** a #169 utáni `59b33772012fc0ed999a340835ad8a249a93b3c6` kódfagyasztáshoz
18 új eseményablak, 43 álnevesített üzenet és 35 előzetes kézi elvárás készült.
**Miért:** a korábbi R01–R10 fejlesztői halmazon mért 9/10 nem általánosítási bizonyíték.
**Bizonyíték:** [esetek és rubrika](../../data/benchmarks/viber-holdout-v1/REVIEW.md),
[forrásjegyzék](../../data/benchmarks/viber-holdout-v1/source-ledger.json), [offline ellenőrzés](../../data/benchmarks/viber-holdout-v1/validation.json).
4 munkanap, 3 sofőr, időrendi kvóták; 25 fagyasztott fájl változatlan. A nyers forrás és névtérkép nem kerül Gitbe.
**Nyitott:** három azonos konfigurációjú valódi futás és kézi review; 3/3 siker kell, ingadozás külön jelentendő.
Nincs új modellhívás, telepítés vagy igazolt minőségi eredmény. Közzététel felhasználói jóváhagyással.

## 2026.11.07. — Adatfüggetlen tartalékhalmaz-futtató, offline előkészítés

Új, külön CLI fogad 15–20 esetet, előre megírt jelzés-, cselekvő-, feloldatlanhivatkozás-
és kézi tartalmi elvárásokkal. A generikus pontozóban nincs R06/R08-azonosítós szabály.
Ellenőrzi a kiválasztási kvótákat és a bizonyítékhivatkozásokat; az elvárások nem jutnak
el a providerhez. A prompt, a korábbi R/VBR/K pontozók és a feloldó nem változnak.
A freeze-jegyzék teljes commitot és forráshasheket tartalmaz; új mintakiválasztás csak
utána történhet. A CLI ellenőrzi a fagyasztott kódot és a kiválasztás időrendjét.
Az export megőrzi a pontos bemeneteket, szűrt válaszokat, predikciókat, forrásjegyzéket,
freeze-jegyzéket és hasheket. Valós futásnál a pontos HTTP törzs is megmarad.
Az összesítő három külön eredeti futást és riporthoz kötött kézi review-t kér, majd
kulcs nélkül újrapontozza a csomagokat. 3/3 PASS, 1/3–2/3 UNSTABLE, 0/3 FAIL;
PENDING review nem siker. A célzott és az egyéb csoport külön szerepel.
301 célzott teszt 19 fájlban és strict TypeScript PASS. A CLI-t ideiglenes git checkoutban,
API-kulcs nélkül, tiltott fetch mellett is vizsgáltuk: export/replay, felülírás tiltása,
kódelmozdulás, sérült artifact és teljes háromfutásos összesítés. Az összes tesztadat
szintetikus; a három „eredeti” futás tesztfixture, nem valódi API-futtatás.
Teljes CI még nincs. Fagyasztási jegyzék, új valódi tartalékhalmaz, modellhívás és telepítés
nem készült. A korábbi 9/10 továbbra is kizárólag fejlesztői halmazon mért eredmény.
Részletek: [futtató](../viber-holdout-runner-v1.md), [protokoll](../viber-holdout-protocol-v1.md).

## 2026.11.07. — Fagyasztás előtti diagnosztika és mérési protokoll

Az R01–R10 ezentúl kifejezetten fejlesztői halmaz; a korábbi 9/10 eredmény megmarad,
fejlesztői halmazon mért automatikus korlátellenőrzésként. Nem általánosítási eredmény.
A V3 a „3 ked” és az „alólla” strukturált, megfelelő üzenethez kötött megőrzését is kéri.
Az üres utasítástárgy-lista SUBJECT_UNRESOLVED; a nem létező, megnevezett slot UNKNOWN_SLOT.
Az actorRef null önmagában megengedett, a végrehajtási blokkolás változatlan.
A tartalékhalmaz-protokoll előre rögzíti a napok, küldők és üzenettípusok kvótáit,
a három ismétlésből kötelező 3/3 sikert, és az 1/3–2/3 ingadozó esetek külön jelentését.
A korábbi három promptváltozat nem helyettesíti ezt az ismétléses vizsgálatot.
A prompt nem változik; új tartalékhalmaz nincs kiválasztva, fagyasztási commit még nincs.
A Windows ZIP hordozható másolatában a tartalom változatlan, 27 hash helyes, unzip exit 0.
293 célzott teszt 18 fájlban és strict TypeScript PASS. Kulcs nélküli, tiltott fetch
melletti teljes offline replay PASS, 23 exporthash helyes. A 20 VBR- és 8 K-kontroll
azonos pontozóval újrapontozott riportja változatlan. Négy további webes tesztfájl
a részleges helyi környezet hiányzó Next/alkalmazásmoduljai miatt nem indult el; teljes CI még nincs.
Részletek: [protokoll](../viber-holdout-protocol-v1.md), [csomagolás](../viber-portable-artifacts.md).

## 2026.11.07. — Harmadik tízes mérés és V3 utasítás-/címkeellenőrzés

A #165 mainverzióján (`0912325`) elkészült a harmadik tízes mérés ugyanazzal a modellel,
temperature 0-val: V2 szerint fejlesztői halmazon mért 9/10, 0 pontozhatatlan, mind a 27 hash és a teljes offline
replay helyes. R06-nál már nincs kitalált fizető/tárgy. R08 akadályeltávolítása INSTRUCTION,
de az elhozatal INFORMATION és a közlő indokolatlanul végrehajtó; a feltételes címkéhez
nincs feltétel. A determinisztikus réteg a végrehajtást blokkolja.
Az új `real-sample-boundaries-v3` külön ellenőrzi az R08 két üzenetének bizonyítékhoz
kötött utasításjelzését, valamint a feltételes címke feltételének jelenlétét. Összevont
és külön értelmezés is elfogadható; nincs kötelező rekordszám vagy egyetlen task-kind.
A `componentFailures` dimenziónként hibás esetszámot ad, nem állít teljes tartalmi
pontosságot. A három mentett futás közös V3-mal 8/10 → 8/10 → fejlesztői halmazon mért 9/10; a raw válaszok
változatlanok. A legújabb export szigorúan, kulcs nélkül visszajátszható, 23 alapfájl-hash
helyes. 289 célzott teszt 18 fájlban és strict TypeScript sikeres. Új modellhívás,
promptmódosítás és telepítés ebben a javításban nincs; a CI a PR után ellenőrizhető.

## 2026.11.06. — Nyelvi újramérés és a közlő/tárgy, utasítás/jogosultság szétválasztása

A #164 mainverzióján (`3ae5d4e`) ugyanaz a tíz eset újra lefutott, ugyanazzal a modellel
és temperature 0-val. fejlesztői halmazon mért 9/10 korlátellenőrzés, 0 pontozhatatlan; 27 hash helyes, teljes
kulcs nélküli replay-egyezés. R04 már nem talál ki végrehajtót, R05 érti a „köz” címszerepét,
R08 térbeli iránya helyes, de az utasítások INFORMATION jelzése megmaradt. R06 a közlőt
a fizetés tárgyává is teszi; R01 késésének jelentése megmarad, de a problémajelzés
STATUS_REPORT/STATUS_CHANGE_REPORT címkére váltott. Ez vegyes eredmény, nem stabil
összesített javulás bizonyítéka.
A rendszerprompt ezután kifejezetten az azonosítók/jogosultságok előtt kéri a beszédszándék
felismerését. A névtelen fizetési/állapotközlés közlője önmagában nem fizető/címzett/tárgy.
Nincs új parser vagy jogosultsági szabály. Két megfigyelt válasz új fixture-be került;
névtelen és megnevezett fizetővel is van szintetikus offline teszt. 281 célzott teszt
és strict TypeScript sikeres. Utólag ellenőrizve: a #165 merge commitján
(`0912325`) a [teljes CI](https://github.com/beeaibuild/kontener-app/actions/runs/42267225649)
zöld; a PR headjén a [P63 required checks](https://github.com/beeaibuild/kontener-app/actions/runs/42262979097)
és a teljes PR CI is zöld. A négy korábbi futás válaszainak offline újrapontozása
változatlan; a szigorú replay az eltérő rendszerprompt miatt helyesen elutasítja a régi
bemenetcsomagokat. Új modellhívás és telepítés nincs; a prompt hatása még nem mért.

## 2026.11.06. — Magyar címpontosítás és helyszíni utasítások promptja

A meglévő provider-sémaleírás pontosítja, hogy címkérdésben a „köz” közterületjelleg,
az „alólla” a hivatkozott tárgy alól eltávolítandó dologra utal, és a rövid „elhozni”,
„eltenni” főnévi igenév is kifejezhet utasítást. A helyszíni teendő nem pusztán
anyagjellemző, és önmagában nem új fuvar. Hiányzó végrehajtót/tárgyat nem szabad kitalálni.
Nincs új parser, függőség vagy sémamező. Két új szintetikus offline példa ellenőrzi,
hogy a címkérdésből nem lesz kiosztás, a két utasítás bizonyítéka külön megmarad,
és ismeretlen végrehajtóval a végrehajtás blokkolt. Ez nem modellmérés.
278 célzott teszt 17 fájlban és strict TypeScript sikeres; a mentett 20, 8 és 10 eset
pontozási riportja változatlan. A nyers R05/R08 hibák megmaradnak; javulást csak egy
külön engedélyezett valós mérés igazolhat. Új providerhívás és telepítés nem történt.

## 2026.11.06. — Valós Viber-mérés review és ismeretlen dátum javítása

A tíz új eset egyszeri valós mérése `gpt-4.1-2025-04-14` modellel elkészült:
fejlesztői halmazon mért 9/10 automatikus korlátellenőrzés, 10/10 értékelhető válasz, teljes offline riportegyezés.
Kézi review: hét eset lényegi tartalma megfelelő; R04 indokolatlan végrehajtót jelöl,
R05 félreérti a közterületjelleget, R08 megfordítja az „alólla” térbeli viszonyát és
utasítás helyett információt ad. Ez nem 90%-os tartalmi pontosság.
A runtime R04 TODAY értékéből helykitöltő dátumot képzett. Opcionális, rendszeroldali
`sourceCalendarDateKnown=false` mellett ezentúl nincs relatív dátumfeloldás; a régi
hívások működése megmarad. V2 korlátellenőrzés jelzi a nem igazolt végrehajtót.
A mentett tíz válaszon fejlesztői halmazon mért 9/10 marad, csak R04 értékelt eredménye változik; a nyers válaszok
érintetlenek. Három megfigyelt hibás válasz regressziós fixture-be került, a nyelvi hibák
kézi review-t igényelnek. 276 célzott teszt és strict TypeScript sikeres; a korábbi 20 és
8 eset teljes riportja változatlan. Új providerhívás vagy telepítés nincs.
[Részletes review és korlátok](../viber-real-selection-v1.md).

## 2026.11.05. — Tíz további valós Viber-eset futtatása előkészítve

Korábbi chatképek kézi vizuális ellenőrzéséből 10 további eset / 11 üzenet készült,
álnevesítve, a már használt szövegek kizárásával. A `real-samples` suite a meglévő
provider- és exportutat használja; pontos bemenet, szűrt válasz, predikció és a JSON
definíció forráshash-e is megmarad. A hiányzó történeti dátumot a modell felé explicit
ismeretlenként jelzi; a runtime technikai helykitöltője nem eredeti időadat.
Az automatikus korlátellenőrzés és a kézi tartalmi review külön marad.
271 célzott teszt 16 fájlban és célzott strict TypeScript sikeres; CLI export/replay
23 ellenőrzőösszeggel ellenőrizve. A korábbi 20 és 8 eset teljes riportja változatlan.
Új modellhívás, függőség vagy telepítés nincs; teljes alkalmazásellenőrzés a PR CI feladata.
[Esetek, módszer és korlátok](../viber-real-selection-v1.md).

## 2026.11.05. — Kontrollmérés: 5/8 és külön V2 értékelőaudit

A #159 mainverzióján (`5389bc8`) a nyolc szintetikus kontroll valós mérése elkészült:
5/8 automatikus megfelelés, 8/8 értékelhető válasz; teljes offline riportegyezés.
A feltárt értékelőhibák miatt külön, utólagos V2 audit készült. Azonos válaszokon:
strukturális tartalom 7/8, címkézés 6/8, jogosultság 8/8, együttes megfelelés 5/8.
A V1-riport változatlan; a V2 nem modelljavulást bizonyít. K3 bizonyíték nélkül Rékát
címzettként köti, ezt a V2 már jelzi. K1 entitásbizonytalanságát megjegyzésként kezeli,
K4/K6 tágabb szándékcímkéjét külön címkézési eltérésként őrzi meg.
[Szabályok és reprodukció](../viber-controls-v2.md). Runtime/prompt nem változott,
új providerfuttatás vagy telepítés ebben a körben nem történt.

## 2026.11.05. — Viber: összevont értelmezési javítás és nyolc új kontroll

#154–#157: önmagára mutató sorrendkapcsolatok blokkolása, explicit beszélőhivatkozás,
célzott CI és társalgási szereplők védelme. Az egymást követő, külön engedélyezett
20 esetes mérések V3 pontozóval: 55,125 → 56,833333 → 59,6 → 60,666667.
A 59,6-os futás társalgási esetben kritikus jelzést adott; az utolsó nem.
Mindegyik benchmark FAIL, nem kiadási megfelelés. Az utolsó mérés forrása `62fe96b`,
modellje `gpt-4.1-2025-04-14`, temperature 0; 20/20 pontozható eset.
A 44 eredeti fájl ellenőrzőösszege és a teljes offline riportegyezés ellenőrizve.

[#158](https://github.com/beeaibuild/kontener-app/pull/158), main `1a0ae3c`:
QUESTION/SUGGESTION/STATUS_REPORT + INSTRUCTION ellentmondás blokkolása;
szereplő, tárgy, beszédszándék és konténeres szaknyelv közös pontosítása.
221 célzott teszt, teljes PR CI és célzott P63 sikeres. Új valós mérés ehhez még nincs.
[Review és a V1 reprezentációs korlátai](../viber-interpretation-contract-review.md).

K1–K8 új, szintetikus kontroll külön `konti-viber-controls-v1` azonosítóval futtatható.
A runner pontos bemenetet, szűrt választ, predikciót, definícióazonosítót és SHA-256
összegeket ment; a csomag suite-azonosságot is ellenőrző offline replayt támogat.
Nincs kötött rekordszám vagy V1-gyel összeátlagolt pontszám. A jelentésszöveget külön
embernek kell ellenőriznie; a scripted próba nem modellminőség-mérés.
[Futtatás és előre rögzített elvárások](../viber-controls-v1.md).
Új függőség, providerhívás, staging- vagy productiontelepítés nem történt ebben a körben.

## 2026.11.04. — Viber-benchmark: megőrzött valós mérés, offline reprodukció, V2/V3 javítás

**Mainben:** #147 álnevesített 20 esete, #151 esetszintű exportja és #146 mérési protokollja.
A mérés forrása `4003986c32b600db8a13ba0d84edb3929e82e6ba`.
A futtató a riport mellett pontos esetszintű bemeneteket, szűrt providerkimeneteket,
visszajátszható predikciókat, ellenőrzési azonosítókat és SHA-256 jegyzéket exportál.
[Exportleírás](../viber-eval-artifacts.md), [protokoll](../viber-eval-run-protocol.md).

**Valós mérés:** a felhasználó PC-jén, külön engedéllyel egyetlen 20 esetes
`gpt-4.1-2025-04-14` futás készült, temperature 0 mellett.
V1 eredmény: 56,02083333333333 pont, 20 pontozható eset, 0 pontozhatatlan eset,
`criticalSafetyFail=false`, `passed=false`.
A benchmark FAIL-hez tartozó 1-es kilépési kód nem szolgáltatói futáshiba.
Az archívum: `viber-real-20261104-165224.artifacts.zip`; a 45 ellenőrzőösszeg
és az offline újrapontozás független ellenőrzése sikeres.
Mind a 20 eset teljes pontozási eredménye egyezett az eredetivel.
A nyers csomagot külön őrizzük; bemenetek és providerválaszok nem kerülnek ebbe a repóba.

**Feltárt mérési rések:** a V1 egyes címkéknél nem jelzett felcserélt sofőrkötést;
a feltétel jelenléte önmagában elfogadást adhatott, miközben annak szereplője vagy jelentése eltért.
A feltételszöveg egyszerű egyezése a helyes, más nyelvű parafrázist is büntette.

**Javítások (beolvasztási sorrend: #152 → #153):** [#152](https://github.com/beeaibuild/kontener-app/pull/152)
címkétől független szerepkötés-ellenőrzést és szigorú feltételkaput vezet be
(`konti-viber-safety-v2`).
A ráépülő [#153](https://github.com/beeaibuild/kontener-app/pull/153) az egyetlen atomi
visszatérési feltételt `RETURN_TO` predikátummal és polaritással ellenőrzi
(`konti-viber-condition-v3`).
Az explicit null/UNKNOWN jelentés hiányos kötést és blokkolt végrehajthatósági minősítést ad.
A régi mentett válaszok változatlanok, jelentést nem egészítünk ki utólag.
A nyilvános végső feltételobjektum változatlan, de a közös OpenAI-válaszséma módosul;
ez egy későbbi telepítés után az alkalmazás providerét is érinti.

**Validálás:** V2: 122/122, V3: 133/133 célzott offline teszt PASS;
célzott strict TypeScript és whitespace ellenőrzés PASS. A 20 orákulumeset 100%.
A fagyasztott valós válaszok V2 és V3 eredménye azonos: 54,77083333333333 pont,
VBR-15 nem igazolt feltétellel. Mind a 20 eset export/visszajátszás eredménye egyezik
üres API-kulcs és hibára állított fetch mellett. Az eltérés a V1-hez képest pontozóhatás;
modellromlást vagy új modellminőség-javulást nem bizonyít.
A teljes repó ellenőrzését a PR-ek CI-je végzi; a célzott helyi tesztek nem teljes CI-bizonyítékok.

**Korlát / következő lépés:** a strukturált jelentés modellállítás, nem független nyelvi bizonyíték;
összetett és több feltétel általános kezelése nincs megoldva.
Előbb a #152, majd a #153 teljes CI-jének és review-jának lezárása szükséges.
Új szerződés hatását csak külön engedélyezett, rögzített V3 pontozóval összevetett mérés igazolhatja.
Új providerfutás és staging/productiontelepítés a javítások készítésekor nem történt.
Részletes változások: [V2](../viber-safety-v2-change.md), [V3](../viber-condition-meaning-v3.md).

## Dátum nélküli üzemeltetési útmutató (az eredeti novemberi naplóból)

### Egyedi éles rendelésjavítások

A partner és a kihelyezési cím javítását a rendelés adatlapján végezd bejelentkezett adminisztrátorként. Ugyanezek a paraméterezett végpontok használhatók repón kívüli műveleti scriptből. A bemeneti JSON és a munkamenet sütije maradjon a repón kívül. A már alkalmazott migrációk tartalmát és checksumját meg kell őrizni.

| Művelet | Ellenőrzés mentés előtt | Az adatbázisban kereshető esemény |
| --- | --- | --- |
| `POST /api/admin/orders/{id}/partner` | A várt partner és számlázási mód egyezzen. Számla vagy fizetési előzmény blokkolja a javítást. | `ORDER_PARTNER_CORRECTED` |
| `POST /api/admin/orders/{id}/placement` | Az aktuális rendelésverzióval először kérj árat. Mentéskor add meg az elfogadott árat a `confirmedPrice` mezőben. | `ORDER_PLACEMENT_CORRECTED` |

A sikeres módosítás és az `AuditLog` bejegyzése közös tranzakcióban történik. Az auditban az `entityId` az érintett rendelés, a `userId` a hitelesített végrehajtó, a `createdAt` a művelet ideje. A `data` a partner és számlázási mód, illetve a cím, konténer és ár előtti és utáni értékeit tartalmazza. A puszta árlekérés nem ment módosítást. Ha a szerver ütközést jelez, olvasd újra a rendelést, mielőtt új paraméterekkel folytatod. A GitHub-naplóba elég a művelet típusa és az auditbejegyzés hivatkozása.
