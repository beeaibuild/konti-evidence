# Konti — fejlesztési napló, 2026. október

> **Nyilvános másolat.** A privát repó naplójának adatvédelmi okból módosított változata. A `github.com/beeaibuild/kontener-app` PR- és CI-hivatkozásai
> a privát repóra mutatnak: azonosítók, nem nyilvánosan, függetlenül ellenőrizhető bizonyítékok.

[Tovább az aktuális fejlesztési naplóhoz](../DEVELOPMENT-LOG.md). Történeti bejegyzések; a státuszok az adott időpontra vonatkoznak.

## Bizonyítási hibák és ellenőrzési tanulságok — visszakereshető esetek (2026.10.31.)

**Értelmezési határ:** az alábbi esetekből **nem következik bizonyítottan**, hogy egy AI-agent tesztfutást vagy PASS-eredményt kitalált. A bizonyított tanulság a jelentés, a futási artefaktum, a tesztlefedettség és a valós rendszerállapot elkülönítése. AI-hallucinációt csak konkrét, visszakereshető modellállítás és annak ellentmondó futási bizonyítéka alapján szabad állítani.

### PR #58 — valós provider-benchmark bizonyítékhiánya (2026.09.11–13.)

**Helyzet:** a megelőző [PR #57](https://github.com/beeaibuild/kontener-app/pull/57) draft hét `gpt-4.1-mini` valós providerfutást és hét FAIL benchmarkítéletet jelentett; a hangolt policy merge-elését a jobb átlagpontszám mellett romló kritikus biztonsági eredmények miatt ellenezte. Ezek a közölt számok utólag nyers futási artefaktumokból nem voltak rekonstruálhatók, ezért **nem tekintjük őket igazolt modellteljesítménynek**. A következő PR #58 scripted oracle-ja és zöld CI-je nem helyettesített valódi provider-benchmarkot.
**Ellenőrzés:** a korábbi beszélgetésben a 7 futás utólagos ellenőrzésekor az elvárt `/tmp/konti-slice5a-real/run-{1..7}.json` artefaktumok és a providerkulcs nem álltak rendelkezésre az ellenőrzési környezetben; a metrikák reprodukciója blokkolt volt. A #58 PR leírása saját magáról rögzíti: „No real-provider benchmark was run.” Ez a kijelentés a #58-ra vonatkozik, nem a #57-ben közölt hét futásra.
**Bizonyíték:** [PR #57](https://github.com/beeaibuild/kontener-app/pull/57), [PR #58](https://github.com/beeaibuild/kontener-app/pull/58), [CI 34620047165](https://github.com/beeaibuild/kontener-app/actions/runs/34620047165). Az ellenőrzés beszélgetésbeli megállapítása nem GitHubon tárolt nyers benchmarkartefaktum.
**Tanulság:** a scripted teszt PASS nem valós provider-benchmark; hiányzó nyers artefaktum esetén az eredmény **nem igazolt**, nem automatikusan „kitalált”.

### PR #59 — két tényleges, archivált, de már nem újrapontozható real-provider kampány (2026.09.14.)

**Helyzet:** a #57 (2026.09.11–13.) nem rekonstruálható állításaitól **külön** a [#59](https://github.com/beeaibuild/kontener-app/pull/59) manuális workflow két, GitHub Actions által dokumentált `gpt-4.1-mini` kampányt futtatott: [34809221837](https://github.com/beeaibuild/kontener-app/actions/runs/34809221837) (fagyasztott SHA `67696101fefd2652a3a53a28eb9cf30ef1d60950`) és [34832401936](https://github.com/beeaibuild/kontener-app/actions/runs/34832401936) (SHA `7f8fa28465ce10a063c91683f9401c7e1c0d4b14`, #60 utáni szemantikus szerződés).
**Ellenőrzés:** mindkét GitHub job SUCCESS, 7/7 valódi providerfutás és 140/140 pontozható eset; benchmark szemantikus eredmény mindkettőn FAIL. A megmentett GitHub-joblogok első kampányban 0, másodikban 10 kritikus hibás esetet jelentenek. Ez **összemosott összehasonlítás**, nem bizonyított modellromlás és nem is bizonyított pontozóhatás: a két SHA között egyszerre módosult a `scoring.ts` (pontozó), valamint a `policy.ts`, `providers.ts` és `semantic.ts` (a modellnek átadott tartalom és annak feldolgozása). Az egyes hatások így nem azonosíthatók. A korábbi nyers kimenetek újrapontozása az új pontozóval elkülöníthette volna a mérőeszköz változásának hatását; a bemeneti/policy változás hatásának becsléséhez további kontrollált futás kellett volna. A futási napló igazolja a 14 fájlos archívum sikeres feltöltését (artifact ID `10333738286`, illetve `10343520596`), de a 14 napos megőrzés után a nyers JSON/stderr fájlok már nem érhetők el; független esetszintű újrapontozás **nem végezhető**.
**Bizonyíték:** [első GitHub run](https://github.com/beeaibuild/kontener-app/actions/runs/34809221837), [második GitHub run](https://github.com/beeaibuild/kontener-app/actions/runs/34832401936), [PR #59](https://github.com/beeaibuild/kontener-app/pull/59), [PR #60](https://github.com/beeaibuild/kontener-app/pull/60); a két letöltött joblogot külön megőriztük a beszélgetés mellékleteként (nem nyers providerválaszok).
**Tanulság:** egyszerre csak egy tényezőt változtassunk kontrollált összehasonlításban; a nyers modellválaszok megőrzése teszi lehetővé a pontozó későbbi, API-hívás nélküli cseréjét és az eredmény újrapontozását. A sikeres futás és feltöltés önmagában nem tartós auditálhatóság. A következő eval protokollban a személyesadat-ellenőrzést követően tartós, verziózott és visszaellenőrizhető artefaktumarchívum szükséges; a régi két mérés összesített számai csak GitHub-logból származó, **nem újrapontozható** eredmények.

### PR #74 — zöld CI mellett feltárt tesztlefedettségi hiányok (2026.09.21.)

**Helyzet:** a Slice 7A provenance/idempotencia implementáció teljes CI-je sikeres volt, de célzott szakmai review további F1–F8 blokkoló kockázatokat talált.
**Ellenőrzés:** a korábbi felülvizsgálati körben külön vizsgálandó volt a cross-user/mode idempotencia, szemantikus fingerprint, hamis sidecar, forrásverseny és DB-invariánsok; a PR későbbi javító commitokat és új exact-tree CI-t dokumentál.
**Bizonyíték:** [PR #74](https://github.com/beeaibuild/kontener-app/pull/74), [első sikeres CI 35583951177](https://github.com/beeaibuild/kontener-app/actions/runs/35583951177), [javítás utáni CI 35593975672](https://github.com/beeaibuild/kontener-app/actions/runs/35593975672).
**Tanulság:** a zöld CI az adott tesztkészlet sikerét bizonyítja, nem a teljes biztonsági állítást. Az ellenőrzésnek a nem tesztelt invariánsokat is keresnie kell.

### PR #89 — részleges teszt-PASS nem teljes CI-PASS (2026.10.04.)

**Helyzet:** az átosztási deadlockjavításnál a célzott hozzáféréskezelési és átosztási regressziók sikeresek voltak, de a teljes [P63 37188054843](https://github.com/beeaibuild/kontener-app/actions/runs/37188054843) futás **FAILURE** maradt: 2599 teszt PASS, egy változatlan AI-orchestrator teszt FAIL (várt providerhívás 1, tényleges 0; `AUTHORITY_CONTEXT_STALE`).
**Ellenőrzés:** a PR a hibát, a pontos tesztet és azt is rögzíti, hogy a sikertelen teljes Vitest-kapu után production build/E2E/Docker nem futott. Későbbi javítások és futások külön ellenőrizendők; ez a bejegyzés az adott, piros CI-futás állapotát dokumentálja.
**Bizonyíték:** [PR #89](https://github.com/beeaibuild/kontener-app/pull/89), [P63 37188054843](https://github.com/beeaibuild/kontener-app/actions/runs/37188054843).
**Tanulság:** a célzott teszt-PASS nem azonos a teljes kapu sikerével. **Nem bizonyított**, hogy egy AI-agent ténylegesen nem futtatott tesztre állított volna PASS-t; ehhez a konkrét eredeti modellüzenet és az ellentmondó futási napló együtt szükséges.

### PR #136 — hamis STALE jóváhagyási hiba (2026.10.19.)

**Helyzet:** ugyanazon üzleti állapot rendezetlen Prisma-listái eltérő recommendationHash-t eredményezhettek, ezért érvényes ajánlás is STALE-ként záródhatott.
**Ellenőrzés:** a megfordított DB-sorrendet használó regresszió az eredeti implementáción hibázott, a javításon átment; 57 célzott teszt és helyi TypeScript-ellenőrzés PASS. A stagingben észlelt konkrét eltérés pontos mezője utólag nem volt forenzikusan bizonyítható.
**Bizonyíték:** [PR #136](https://github.com/beeaibuild/kontener-app/pull/136).
**Tanulság:** a modell-ajánlás jóváhagyhatósága determinisztikus szerveroldali állapotkezeléstől is függ; a reprodukált hibamechanizmus nem jogosít fel a staginges incidens teljes okának bizonyítottnak nevezésére.

## 2026.10.27. — Node 22 Docker runtime előkészítése (#145)

**Mit:** a közös Docker-alap Node 22.23.4 / Debian Bookworm verzióra vált; külön GitHub Actions biztonsági validációs workflow került a kódba.
**Miért:** a runtime frissítése a meglévő CA/OpenSSL/Prisma beállítások megtartásával.
**Bizonyíték:** [PR #145](https://github.com/beeaibuild/kontener-app/pull/145), 2026.10.27-én merge-elve.
**Nyitott:** a PR szerint a cache nélküli build, Node/OpenSSL/Prisma ellenőrzés, tesztek, staging migráció és production rollout **még nem igazolt**. A merge nem jelent deployt.

## 2026.10.26. — Azonos című konténer: csere vagy további rendelés (#144)

**Mit:** bejelentkezett ügyfél azonos címre és típusra történő rendelésekor kötelező csere/új konténer választás; tulajdonosi és tranzakciós újraellenőrzés, ismételt beküldés elleni védelem.
**Miért:** az aktív kint lévő konténer mellett érkező új rendelés szándékának tisztázása.
**Bizonyíték:** [issue #143](https://github.com/beeaibuild/kontener-app/issues/143), [PR #144](https://github.com/beeaibuild/kontener-app/pull/144), 64 célzott helyi teszt és TypeScript-ellenőrzés PASS; PR 2026.10.26-án merge-elve.
**Nyitott:** a PR-ben a GitHub Actions futás keret miatt kihagyva; stagingtelepítés és elfogadási próba hátra van, production bevezetés nincs igazolva.

## 2026.10.20. — Partner-/admin-kontextus és teljes útvonalas visszfuvar V1 (#142)

**Mit:** forráshoz kötött partnerelőzmények és ellenőrzött adminválasztások tanácsadó kontextusa; három privát AI-olvasóeszköz és flottaútvonalat összevető visszfuvar-felület.
**Miért:** az ajánlásoknál a döntési előzmények és a teljes hátralévő út számítson; hiányzó útadatból ne keletkezzen látszatoptimum, GPS-ből ne következtessünk automatikusan üres autóra.
**Bizonyíték:** [PR #142](https://github.com/beeaibuild/kontener-app/pull/142), staging LIVE 2026.10.20. 14:01 (commit `345ae1ce`), health OK; valódi AI tool-hívások, 403-as jogosultság/Origin ellenőrzések; CI 39418804253 SUCCESS.
**Nyitott:** PR **nyitott**, main/production változatlan; a teljes P63 regresszió a PR-jelentés idején még futott. Valós kétjárműves összevetés, pozitív adminpreferencia és üzemi haszon nincs igazolva.

## 2026.10.19. — Driver/AI/kaszkád production előkészítés és klienskiadások (#136–141)

**Mit:** #136 determinisztikus snapshot-sorrend a hamis STALE ellen; #137 driver/AI/kaszkád release-előkészítés; #138 aláírt Android release-eljárás; #139–141 külön telepíthető production és staging Windows WebView2 kliens.
**Miért:** döntés-jóváhagyás konzisztenciája, ellenőrizhető kiadási folyamat, tartós Android-frissíthetőség és kliensoldali környezetszeparáció új üzleti logika nélkül.
**Bizonyíték:** [#136](https://github.com/beeaibuild/kontener-app/pull/136), [#137](https://github.com/beeaibuild/kontener-app/pull/137), [#138](https://github.com/beeaibuild/kontener-app/pull/138), [#139](https://github.com/beeaibuild/kontener-app/pull/139), [#140](https://github.com/beeaibuild/kontener-app/pull/140), [#141](https://github.com/beeaibuild/kontener-app/pull/141); #137 CI/P63: 3226 teszt + 174 UI PASS; #138 release és emulátorpróbák PASS; #139 Windows telepítés/WebView2 login smoke PASS.
**Nyitott:** a #137 production előkészítési bizonyíték nem önmagában teljes rollout-igazolás; Android Samsung production telepítés/push, valamint Windows hitelesített dokumentum-/nyomtatási próba külön igazolandó. A staging fixture útmegtakarítása nem valós üzemi megtakarítás.

## 2026-10-19 — kapcsolható szerveroldali kaszkádfigyelő (még nem telepített)

A #131 alapját kiegészítő, böngészőtől független ellenőrzés. Adatbázisos admin főkapcsoló, generációs leállítási védelem, tartós futás- és költségfoglalás; kétperces GPS-/Google-ellenőrzés, munkafázis, ismétlést elnyomó belső riasztás és privát chat/outbox. Háttér-AI, automatikus átszervezés és partnerküldés nincs. Staging e-mail-tiltás megmarad; nincs új függőség vagy productionmódosítás. Részletek és fennmaradó átvételi kapuk: `docs/cascade-monitor.md`.

## 2026-10-19 — kaszkád staging elfogadási próba

2026-10-19 01:24–01:27 (Europe/Budapest), staging, `STAGING-CASCADE-20261019`: két mesterséges, ismert végpontú horgony és három tervezett belső tesztfuvar. Nem fizikai GPS-/tabletpróba; koordináták korábbi jelölt tesztvégpontokból, feladatok közvetlenül létrehozott, auditált fixture-ök. Valódi Google CURRENT útbecslés: A első feladat 01:50 körüli érkezésével kb. 17 perc késés, utána a második 02:23 körül kb. 22 perc késés. A napi terv nélküli első futás nem ajánlott cserét; a két tesztsofőr/jármű napi tervbe vétele után az AI az A1 ↔ B1 cserét emelte ki. A felületen megjelenő összes szigorú késéscsökkenés 37 perc (az összegzés és a sorok kerekítése eltér), az alternatívában minden érkezési határidő tartható, a legszűkebb tartalék 9 perc. Két ellenőrizhető ETA-/sofőr-/járműadatú partnertervezet elkészült; küldés és kiosztási végrehajtás nem történt.

A felületi időadatmentés valódi PATCH-útvonala és auditja igazolt: az A1 helyszíni idő üresre állításakor az A1 befejezése és az A2 érkezése ismeretlen lett, javító csere nem jelent meg. Az értéket 5 percre visszaállítottuk. Cleanup: 3 tervezett fixture LEMONDVA, 2 horgony SIKERTELEN; 0 aktív fixture, az ideiglenesen létrehozott napi terv eltávolítva, kapacitás nem változott, kiosztások változatlanok. 62 Order és 63 Job változatlan; 5 lezárt TransportTask teszttörténet megmaradt. Auditok: STAGING_CASCADE_FIXTURE_CREATED, STAGING_CASCADE_PLAN_CREATED, DISPATCH_TIMING_UPDATED, STAGING_CASCADE_FIXTURE_CLEANED. Éles adatot nem érintettünk.

Ez az alap kaszkád-/cserejavaslat-/hiányzóadat-próba elfogadva; nem bizonyítja a tényleges csere-végrehajtást, élő GPS késésdetektálását, háttérfigyelést vagy külső üzenetküldést.

## 2026-10-19 — kaszkádkockázat stagingtelepítés

2026-10-19 01:15:41 (Europe/Budapest): staging live, commit `2b40d85cd918e074929fcaaa3d3f4a5b112a9500`. A 01:10-es staging export elkészült; a `20261019001000_dispatch_timing` migráció sikeres. A teljes CI zöld (3186 Vitest teszt, típusellenőrzés, migrációs paritás, build, böngészős regressziók, Docker). Health: alkalmazás/adatbázis OK, a kiadott commit egyezik. Adatszámok: 62 rendelés, 63 Job, 31 TransportTask, változatlanok. `KONTI_CASCADE_ENABLED=true` csak stagingen. A mai üres terven a panel betöltése és a vizsgálat hibamentes. Érdemi késéslánc/csere és időadatmentés staging elfogadási próbája még hátra van; productionhoz nem nyúltunk.

### Implementáció

A napi operáció opcionális időablakokat és helyszíni időket kap. A számítás továbbviszi a várható késést a sofőr ismert sorrendjén, a hiányos adatot ismeretlenként jelzi. Friss Google-forgalmi útbecslés, friss GPS vagy diszpécseri hátralévő idő szükséges. Pontos feladatcserék közül csak a szigorú késést javító, másik szigorú késést nem növelő változat jelenik meg. Az AI meglévő jelöltek közül választ; partnerüzenet csak másolható tervezet. Alapból kikapcsolt; nyitott oldalon opcionális kétperces figyelés, háttérszolgáltatás nincs. Job módosítási időbélyeg védi az időadatmentést és az elemzést az elavult feladatoktól. Részletes bevezetés és tesztek: `docs/cascade-impact.md`.

### 2026-10-18 esti elfogadási próba

A kétfeladatos Google/AI csere friss előnézete 67,1 → 18,4 perc hátralévő utazást mutatott, 48,6 perc megtakarítással. Az előnézetet a Mégse lépés zárta; a kiosztások nem változtak. A jelölt tesztfeladatok lezárva/lemondva, a tesztkapacitások visszaállítva. A tényleges végrehajtási próba továbbra is külön ellenőrzés.

## 2026-10-19 – Teljes kaszkád főkapcsoló (#134)

- Az admin OFF most az időadatok olvasását/mentését, kézi számítást, AI-alternatívaválasztást és a háttérfigyelőt/kézbesítést együtt tiltja.
- Minden további kézi útvonalkérés, AI-hívás és eredmény előtt generációellenőrzés; a futó kérés nem vonható vissza, régi eredmény nem adható ki. Az időadatmentés a kapcsolással közös DB-zárat használ.
- A panel OFF mellett nem kér időadatot, nem mutat kézi vezérlőket vagy korábbi eredményt. Új csomagfüggőség nincs.
- Helyi validáció: 1986 unit teszt, típusellenőrzés és sorhosszellenőrzés sikeres. Új tesztek: master gate, visszakapcsolás/generáció, tiltott időadatmentés és teljes panelkapcsolás. Teljes CI és stagingátvétel külön rögzítendő.


### #134 staging kiadás és átvétel – 2026-10-19 09:58

- Teljes CI zöld: 3221 Vitest / 174 UI teszt, típusellenőrzés, migrációs paritás, production és Docker build. #134 merged: `38e033c23479404e2d93a35f583049a4a3ffeba2`.
- Staging live 09:54:31; migráció és health rendben. A 09:31-es DB-export kész. 62 Order / 63 Job / 36 TransportTask változatlan.
- Külön kétperces Render Cron; natív Node 22 trigger, új függőség nélkül. A telepítés közbeni első 404 után a 09:56-os és 09:58-as kör sikeres.
- Teljes admin főkapcsoló és kézi API-tiltás igazolt. Bezárt diszpécseroldal mellett egy OK háttérfutás; OFF→ON→OFF után a következő cron nem indít új számítást. Végállapot OFF, generáció 4, 0 úthívás/értesítés; domain adatokhoz nem nyúltunk.
- Bizonyítási határ: üres mai terv, nem élő GPS-es riasztási pilot. Stagingből nem ment levél, production változatlan. Részletes átvétel: docs/cascade-monitor.md.

## 2026-10-18 — első AI-kiosztás eredménye és mentett döntése

Az ajánláskérés technikai AuditLog-eseményt kap: eredmény, biztonságos okkód, szerveroldali idő,
útbecslés elérhetősége és az eredeti javaslat belső hivatkozásai.
A sikeres kiosztás meglévő auditja külön jelzi az elfogadást, a módosított mezőket,
az ajánlás nélküli kézi kiosztást és a mérés nélküli esetet.
A szerver az eredeti, ugyanahhoz a kezelőhöz és rendeléshez tartozó mérést ellenőrzi;
a kiosztási tranzakció visszagörgetése vagy ismételt mentése nem növeli a döntések számát.
A mérési esemény nem terheli a rendelés üzleti naplóját. Nincs új tábla vagy migráció.

Szerződés, értelmezési korlátok és heti összesítő SQL: [initial-assignment-telemetry.md](../initial-assignment-telemetry.md).
A tesztek az elfogadás/módosítás, idegen mérési hivatkozás, időmérés, mérési íráshiba és duplamentés eseteit fedik.
[#129](https://github.com/beeaibuild/kontener-app/pull/129) összevonva, staging commit:
`3a18f54c5766b077d9356f9dbd607bdf47eff52d`, live.
[CI 39143211357](https://github.com/beeaibuild/kontener-app/actions/runs/39143211357):
1933 unit, összesen 3159 Vitest / 245 fájl, 174 nagy UI-próba, külön szállítólevél- és célzott mobil/tabletpróbák,
production- és Docker-build sikeres. Az első kör két hideg next dev fordítás miatti 30 másodperces időtúllépése után
csak az érintett két összetett teszt kapott 90 másodperces keretet; az ellenőrzések változatlanok.

Élő OpenAI/Google staging-próba: az első tesztrendelés ajánlása 1988 ms,
útbecsléssel; mentés előtt 0 job és 0 döntés, mentés után 1 job, ACCEPTED, minden változásjelző false.
a második tesztrendelés ajánlása 859 ms;
a 2026-10-18-as javasolt dátumot 2026-10-20-ra módosítva 1 job és MODIFIED keletkezett,
kizárólag changes.date=true mellett. Mindkét hivatkozás VERIFIED, rendelésenként pontosan 1 döntési audit.
A technikai mérés nem jelent meg az üzleti eseménynaplóban.
Mindkét tesztrendelés LEMONDVA, 0 aktív feladat; a két tesztkonténer SZABAD.
Health: status=ok, database=ok, a fenti commitSha egyezik.

## 2026.10.18. — AI-ajánlás új rendelés első kiosztásánál

**Mit:** az első kiosztás automatikusan kitöltött sofőr–autó–dátum javaslatot kap a meglévő Konti AI-providerrel.
Az operátor átírhatja vagy mentéssel jóváhagyhatja; a javaslat nem foglal és nem értesít.
**Miért:** már a beérkező rendelés kiosztását segítse az AI, ne csak meglévő feladatok átrendezését.
**Bizonyíték:** [#126](https://github.com/beeaibuild/kontener-app/pull/126),
[teljes CI](https://github.com/beeaibuild/kontener-app/actions/runs/39128866581), végleges forrás `305c2ee12786aebde659d9caeee79e205708a8d6`.
1922 unit / összesen 3139 Vitest-teszt (244 fájl), 174 nagy UI-próba, a külön böngészős és szállítólevél körök,
TypeScript, migráció/séma-paritás, production- és Docker-build zöld. Az új három adatbázisos eset és a teljes
ajánlás → emberi jóváhagyás → kiosztás böngészős próba is sikeres, determinisztikus AI-providerrel.
**Staging:** `7f7a5375f1b787dac2bd6eafee3744fb2f30f5f3`,
2026.10.18. 15:19:55-kor live (Europe/Budapest). Nincs új migráció, titok vagy függőség.
15:20:28-kor a publikus `/api/health` válasza `status=ok`, `database=ok`, a várt commitazonosítóval.
Részletek: [kezdeti kiosztási szerződés](../initial-assignment-recommendation.md).
**Valós szolgáltatói staging-próba (15:24–15:26):** a böngészőben, meglévő operátori munkamenettel létrehozott
Egy tesztrendelés címét a Google geokódolta, telephelyi távolsága 8,3 km.
Az éles provideres ajánlás tesztsofőr / tesztautó / 2026-10-18; az ajánlás indulási pontjából 11,9 km / 20 perc
lekéréskori Google-útbecslést mutatott. Ez nem a telephelyi távolság és nem érkezési idő.
Mindhárom mező kézzel átírható volt; az „Ajánlás alkalmazása” visszaállította a javaslatot.
A konténer kiválasztása után a jóváhagyás gomb aktív lett, de nem kattintottunk rá.
Adatbázisos ellenőrzés: `jobs=0`, `assignment_audits=0`, `containerId=null`; a tesztkonténer `SZABAD` maradt.
A tesztrendelés `LEMONDVA` végállapottal lezárva, feladat továbbra sincs. Ügyfélkapcsolat fiktív, cím nyilvános helyszín.
**Nyitott:** terhelt munkanapos üzemi próba és production-kiadás; ezen a szolgáltatói próbán nem mentettünk kiosztást.

- **Staging:** #114, #115, #118 és #120 telepítve; igazolt commit `da02fd6b295ed1cebdd67f97b3705c8c67e5ab79`, 2026.10.18. 08:59-kor live, health/adatbázis rendben. A #118 tartalmazza a #116 feliratjavítását is. #117 még nyitott/nem telepített. Az új additív migráció sikeresen lefutott. A két proaktív AI-kapcsoló csak stagingen bekapcsolva.
- **Production-történet:** a #110 október 16-i kiadása `71e2a555788196942e9d4e3c8c9208b976a403da` commiton sikeresen települt; a kiadási CI, a három migráció, a health/adatbázis és a publikus oldal ellenőrzése sikeres volt. Ez történeti kiadási bizonyíték, nem a mindenkori production HEAD állítása. Előtte friss Render DB-export készült; ebből visszaállítási próba nem történt. A mostani #114–118 csomag production-kiadása nincs igazolva.
- **Éjféli szerverellenőrzés:** október 18. 00:06-kor a munkamenet visszavonása/lejárata és a műszak lezárása pontosan `2026-10-17T22:00:00Z` (= budapesti éjfél). Utolsó mért GPS-pont 23:57:50, éjfél utáni pontok: 0. A tablet párosítása megmaradt.
- **Nyitott:** a tablet belépőképernyőjének/GPS-leállásának fizikai ellenőrzését a felhasználó másnap végzi. Két tabletes átosztás egyetlen rendelkezésre álló tablettel nem volt kipróbálható. További offline/késői push, tartós műszak- és akkumulátorpróba, a production-kiadás és a tényleges logisztikai haszon mérése is hátravan.

## 2026.10.18. — Stagingtelepítés és automatikus áthelyezési ajánlás valós próbája

**Telepítés:** #118 és #120 összevonva; staging `da02fd6b295ed1cebdd67f97b3705c8c67e5ab79` live. `20261017210000_proactive_recommendations` migráció kész; health 200, adatbázis ok. `KONTI_AI_PROACTIVE_ENABLED=true`, `KONTI_AI_REASSIGNMENT_ENABLED=true`, production nem módosult.
**Próba:** napi terv két meglévő tesztsofőrrel és két tesztautóval; két horgonyfeladat és egy már kiosztott feladat. Minden indulási/célcím geokódolva. A chat láthatósága indította az ellenőrzést, kézi AI-kérés nélkül. Az első két, nem értékelhető horgonyra nem állított előnyt; a céltételre 09:10-kor egyetlen automatikus privát javaslat jelent meg. Google aktuális forgalom + OpenAI `gpt-4.1-mini`: jelenlegi beillesztési többletidő 39 perc, javasolt 7 perc; becsült előny 32 perc (82%), 31,1 km. Az indulás korábbi feladat végpontja, nem élő GPS; 0 aktív műszak.
**Előnézet és lezárás:** Elfogadom után 09:11-kor friss Google-újraszámolás, ugyanaz a 32 perc előny és külön „Biztos végrehajtsam?” lépés. DB-ben PREVIEWED alatt is az eredeti sofőr/tesztautó/sorrend 2 maradt. Végrehajtás helyett Mégse; végső státusz CANCELLED, confirmedAt és auditId null. Mindhárom tesztfuvar LEMONDVA, ma 0 aktív belső fuvar. Ügyfélrendelés 59 és job 61 maradt; ezek nem változtak a próbában.
**Határ:** ez a geokódolás → Google → automatikus AI-chat → friss előnézet folyamat átvétele, nem éles kiadás, új végrehajtási pilot vagy realizált megtakarítás bizonyítéka. A fizikai tablet/éjféli próba és az üzemi visszamérés továbbra is külön feladat.

## 2026.10.18. — Kiosztott feladat érdemi áthelyezési javaslata

**Mit:** a [#120](https://github.com/beeaibuild/kontener-app/pull/120) a #118-ra építve a már kiosztott, mai, még nem indított feladat egyetlen jobb elhelyezését is fel tudja ajánlani. A jelenlegi és javasolt beillesztési költséget közös, célfeladat nélküli tervhez viszonyítja; csak legalább 5 perc ÉS 20% javulás kerül a modell elé. Az útbecslést a Google adja, a különbséget a szerver számolja, az AI választ vagy visszautasít.
**Védelem:** generálás/elfogadás/előnézet alatt változatlan kiosztás, friss összehasonlítás és `IMPROVEMENT_LOST` elavulás, külön végrehajtási megerősítés és ismétlésvédelem. Automatikus ellenőrzéshez külön `KONTI_AI_REASSIGNMENT_ENABLED=true` kell, alapból kikapcsolt.
**Bizonyíték:** a PR és annak CI-je tartalmazza az összehasonlítás, adatminimalizálás, hiányzó referencia, eltűnő előny és a megerősített, megismételt végrehajtás tesztjeit. A végleges `a4c9041c493f3135b06609968b3c402c4cb63e2c` commit [teljes CI-kapuja](https://github.com/beeaibuild/kontener-app/actions/runs/39076221594) sikeres: migráció/sémaparitás, típusellenőrzés, 1879 unit és összesen 3088 Vitest teszt, 173 széles UI-regressziós próba és a célzott böngészős kapuk, production/Docker-build. A külön szállítólevélkapu is zöld. A GitHub artifact-feltöltésének átmeneti hálózati hibája után a változatlan kód újrafuttatása teljes egészében sikeres.
**Átvétel:** az október 18-i stagingtelepítés és valós Google/AI próba fent rögzítve; production és fizikai GPS/AI próba még nincs. Egyfeladatos áthelyezés, nem atomi csere vagy teljes napi optimalizálás. A becsült időnyereség tényleges üzleti haszonként történő visszamérése külön következő munka.

## 2026.10.18. — Kétfeladatos AI-csere és fizikai éjféli próba

**Fizikai átvétel:** a felhasználó reggeli képei belépőképernyőt, inaktív műszakot, 23:59:20-as helyi utolsó pontot és üres feltöltési sort mutattak. Újrabelépés után 09:37:33-as friss GPS-pont (17 m), aktív követés és üres sor látszott; a rendszámkötés megmaradt. A korábban nyitott éjféli → reggeli újrabelépés próba ezzel lezárva. Ez nem ezredmásodperces natív leállási mérés.

**Fejlesztés:** legfeljebb két mai, tervezett feladat pontos cseréje két külön sofőr–autó páros között. Közös kapacitásellenőrzés teli autóknál is, Google által számolt két hátralévő út összehasonlítása, legalább 5 perc és 20% előny, AI-választás a megengedett cserékből, egy privát chat-ajánlás, friss előnézet és atomikus végrehajtás. A terhelés feladatszám, nem munkaidő. Végrehajtás nélkül nincs kiosztásváltozás. Új adatbázis-migráció és APK nem szükséges.

**Állapot:** külön fejlesztési ág; automatikus keresés alapból kikapcsolt (`KONTI_AI_PAIR_REASSIGNMENT_ENABLED`). Staging- és production-telepítés nem történt ebben a lépésben. Tesztbizonyíték a PR-ben. A két-tabletes fizikai próba és a tényleges üzemi megtakarítás mérése továbbra is nyitott.

## 2026.10.17. — Proaktív, privát diszpécseri AI-javaslat

**Mit:** a nyitott, látható diszpécserchat automatikusan ellenőrzi a mai kiosztatlan feladatokat, és a meglévő Google/GPS/AI motor mentett ajánlását admin-only üzenetként kínálja fel; elfogadás, friss előnézet és külön végrehajtási megerősítés marad.
**Miért:** az üzemeltetőnek ne kelljen minden elhelyezési ajánlást külön lekérnie; tartós globális claim, percenkénti/napi híváskorlát és feladatonként napi egyszeri közzététel védi az ismétlést és a költséget. A sofőri API és a visszavont tagság nem fér hozzá.
**Bizonyíték:** [#118](https://github.com/beeaibuild/kontener-app/pull/118), `b844575ca0d43add12645f1acf40183b786cbc41`; [CI 39067499000](https://github.com/beeaibuild/kontener-app/actions/runs/39067499000) teljes egészében sikeres: migráció/sémaparitás, unit/integráció, build, böngészős regresszió és Docker. A párhuzamos közzététel, változatlan kiosztás és lemondás utáni elavulás adatbázisos teszttel igazolt.
**Nyitott:** PR-ben előkészítve, stagingre/productionbe nem telepítve; a kapcsoló alapból kikapcsolt. Valódi stagingpróba szükséges. A már kiosztott munkák optimalizálása, zárt chat melletti háttérfutás és szabad szöveg automatikus értelmezése nem része ennek a változatnak.

## 2026.10.17. — Google-forgalom és aznapi ajánlás valós stagingpróbája

**Mit:** az aznapi pont–pont Google-útbecslés aktuális forgalmat figyelembe vevő pillanatképet és időbélyeget kapott; az árazási útvonal továbbra is forgalom nélküli. A menetidőt a Google számolja, az AI engedélyezett elhelyezést választ.
**Miért:** a beosztási döntés valós közúti becslésre épüljön, anélkül hogy a későbbi indulás forgalmát, rakodási időt vagy garantált érkezést állítanánk.
**Bizonyíték:** [#115](https://github.com/beeaibuild/kontener-app/pull/115), staging `1ab4165`; valós geokódolás → Google → AI → friss előnézet: 32 perc/16,2 km becsült többletút. Végrehajtás nem történt; a két tesztfuvar lemondását DB-ellenőrzés igazolta. A próba során talált feliratjavítás [#116](https://github.com/beeaibuild/kontener-app/pull/116) CI-je zöld, még nincs telepítve.
**Nyitott:** production-kiadás és valódi operatív haszon mérése. Ez a próba nem igazol általános útvonal-optimumot vagy megtakarítást; a későbbi indulás forgalma eltérhet a lekéréskori helyzettől.

## 2026.10.16–17. — Egységes Sofőr V1 és fizikai push-próbák

**Mit:** az Android-app belépéssel indítja a GPS-t és a meglévő webes sofőrmunkafelületet; a tablet egyszeri rendszámhoz kötése megmarad. Kijelentkezéskor és budapesti éjfélkor lezárja a munkamenetet/követést; mentett feladatváltozás hangos és vizuális Android-értesítést kap, emberi vagy jóváhagyott AI-módosítástól függetlenül. Reggeli listabetöltés nem generál értesítést.
**Miért:** egyetlen sofőrappban legyen a feladatkezelés és a háttér-GPS, külön webes frontend újraírása nélkül; az értesítés az aktuális feladatot nyissa meg, a visszavontat ne lehessen elindítani.
**Bizonyíték:** [#114](https://github.com/beeaibuild/kontener-app/pull/114), staging és telepített Samsung APK; felhasználói próba: belépés/GPS, lezárt képernyős új feladat és módosítás hanggal/vizuális értesítéssel, részletmegnyitás, lemondás hanggal és érvénytelen feladat jelzése, kijelentkezés/újrabelépés. [#117](https://github.com/beeaibuild/kontener-app/pull/117): kézbesítési szűrés/retry tesztek és titkok nélküli hibakódos napló; CI zöld, még nincs telepítve.
**Nyitott:** a fizikai éjféli próba még nem lezárt; szerveroldali lejárat önmagában nem igazolja a natív GPS-szolgáltatás leállását. Két eszközös átosztás, további offline/késői push és teljes Samsung-műszakos megbízhatóság még igazolandó.

## Történeti kiindulópont — 2026.10.16.

A `main` ágba összeolvadt a [#110 production-promóciós PR](https://github.com/beeaibuild/kontener-app/pull/110). A csomag a stagingen már összerakott tablet/GPS, digitális szállítólevél, P01–P06 stabilizáció és az aznapi AI-ajánlás kódját integrálja. A #110 leírása szerint a forrás CI-jében **3034 Vitest, 173 UI és 5 szállítólevél E2E** ellenőrzés, valamint production/Docker build futott sikeresen. A stagingben az ajánlás preview, végrehajtás és stale-elutasítás böngészős ellenőrzése szerepel; az útvonal-szolgáltató ott MOCK módban futott.

**Nem igazolt kizárólag a #110 merge-ből:** a production Render-deploy tényleges sikere, az előírt production mentés ellenőrzése, az élő Google-útvonal működése és a fizikai Samsung GPS-műszak tesztje. Ezek állapotát külön deploy-/pilot-bizonyíték alapján kell bejegyezni. A #110 megnevezett alkalmazás-rollback alapja: `c0003741a21a256cd469be735addd2c2a9ed993b`; az additív sémát új rekordok törlésével visszagörgetni tilos.

Fontos hivatkozások: [release PR #110](https://github.com/beeaibuild/kontener-app/pull/110), [same-day ajánlási szerződés](../same-day-assignment-recommendation.md), [GPS-pilot](../android-gps-pilot.md), [migrációs workflow](../migration-workflow.md), [szállítólevél V1](../digital-delivery-note-v1.md).

## 2026.10.14–16. — Aznapi AI-ajánlások GPS- és útvonalkontextussal

**Mit:** új `SAME_DAY_ASSIGNMENT_V1` ajánlástípus a mai, még nem megkezdett munkák elhelyezésére, beleértve a kiosztatlanokat; megbízható, friss GPS-pozíció és az azonos teherautóhoz tartozó munkasorrend figyelembevételével becsült közúti kitérő. Megmaradt a korábbi lejárt feladatokra vonatkozó ajánlás is. Az ajánlást ember hagyja jóvá; végrehajtás előtt újraellenőrzött preview szükséges.

**Miért:** a puszta lejártmunka-átszervezés önmagában kevés operatív értéket ad; a valós napi beosztásnál az erőforrás helyzete és a már vállalt következő munka is számít. A hiányzó útvonalbecslés **nem** teszi automatikusan érvénytelenné a jogszerű jelöltet: a pontosított prompt más rendelkezésre álló tényből is ajánlhat.

**Bizonyíték:** [#108](https://github.com/beeaibuild/kontener-app/pull/108) (39 célzott same-day integrációs teszt és provider-tesztek), [#109](https://github.com/beeaibuild/kontener-app/pull/109) (mentett bemeneteken ellenőrzött promptkorrekció), [#110](https://github.com/beeaibuild/kontener-app/pull/110) (integrált release). A #109 rövid prompttesztje **nem** bizonyít mérhető, valós logisztikai megtakarítást.

**Nyitott:** valós GPS/Google útvonalas smoke és operatív pilot; a becsült közúti kitérő nem garantált érkezési idő, nem tartalmaz forgalmat, rakodást vagy teljes hátralévő munkaidőt. Részletes szabály: [same-day-assignment-recommendation.md](../same-day-assignment-recommendation.md).

## 2026.10.13–14. — Szállítólevél, konkurencia és tesztstabilitás (P01–P06)

**Mit:** a digitális szállítólevél jogosultsága aktív felhasználói módra és saját feladatra épül; adminoldali megnyitás, tranzakciós retry és auditált e-mail-helyreállítás készült. A budapesti üzleti nap és bizonylatév független lett a futtatókörnyezet időzónájától. A GPS-források olvashatóbbak; az eszközpárosítás újonnan 90 napos, a GPS-pontok megőrzése továbbra is 7 nap. Bekerültek lock-időzítési mérések és GPS admission-szerződéstesztek; az integrációs fixture-ek takarítása is szigorodott.

**Miért:** a több szerepkör, az e-mail-idempotencia, az időzónák és a konkurens írások nem pusztán UI-hibák: jogosulatlan művelethez vagy sérült üzleti állapothoz vezethetnek.

**Bizonyíték:** [#100](https://github.com/beeaibuild/kontener-app/pull/100), [#101](https://github.com/beeaibuild/kontener-app/pull/101), [#102](https://github.com/beeaibuild/kontener-app/pull/102), [#103](https://github.com/beeaibuild/kontener-app/pull/103), [#104](https://github.com/beeaibuild/kontener-app/pull/104), [#105](https://github.com/beeaibuild/kontener-app/pull/105), [#106](https://github.com/beeaibuild/kontener-app/pull/106), [#107](https://github.com/beeaibuild/kontener-app/pull/107). Részletek: [digitális szállítólevél](../digital-delivery-note-v1.md) és [lock-mérések](../lock-measurement-p06b.md).

**Nyitott:** a release utáni valós e-mail-/PDF- és párhuzamossági smoke eredményét deployment-azonosítóval kell dokumentálni; a zöld CI nem helyettesíti a production ellenőrzését.

## 2026.10.11–12. — Sofőrtablet és natív Android GPS-kísérő

**Mit:** kompakt, fekvő tabletmunkafelület az eredeti sofőr- és chatfunkciók újrahasznosításával. Külön Capacitor Android GPS-kísérő, natív háttérgyűjtéssel, helyi SQLite-pufferrel, HTTPS feltöltéssel, egyszer használatos párosítással és visszavonható eszközjogosultsággal. Az offline puffer feldolgozását javították. A meglévő sofőr UI továbbra is böngészőben marad.

**Miért:** böngészős geolocationtől nem várható megbízható, lezárt képernyős háttérkövetés. A pilotnál fontosabb az offline adatvesztés elkerülése és az eszköz-hozzáférés kontrollja, mint egy új sofőr-frontend építése.

**Bizonyíték:** [#95–97](https://github.com/beeaibuild/kontener-app/pull/97) (tablet UI), [#98](https://github.com/beeaibuild/kontener-app/pull/98) (natív GPS-kísérő és backend), [#99](https://github.com/beeaibuild/kontener-app/pull/99) (offline backlog és natív UI bridge). A GPS feature flag alapértelmezetten ki volt kapcsolva; a #98 eredeti célja staging-pilot volt.

**Nyitott:** Samsungon teljes műszak, képernyőzár, navigáció, mobilhálózat-kiesés, visszatöltés és akkumulátorhasználat mérése. Telepítési és elfogadási lista: [android-gps-pilot.md](../android-gps-pilot.md).

## 2026.10.03–09. — Jóváhagyható, auditált Konti AI V1

**Mit:** védett operatív írások, atomi lejártmunka-átszervezés, változatlanul tárolt ajánlás és döntés, elutasítási ok, explicit preview/megerősítés, legfeljebb egyszeri végrehajtás. Az AI nem kap önálló kiosztási jogot. Később rövid UI, 7/30/90 napos mutatók és legfeljebb öt, kontextus alapján releváns, strukturált korábbi feedback-példa került be.

**Miért:** a nyelvi modell értelmezhet és ajánlhat, de a jogosultság, üzleti érvényesség és végrehajtás a szerver szabályozott, tranzakciós feladata. Az „elfogadom” és a „biztosan végrehajtom” két külön döntés.

**Bizonyíték:** [#88](https://github.com/beeaibuild/kontener-app/pull/88), [#89](https://github.com/beeaibuild/kontener-app/pull/89), [#90](https://github.com/beeaibuild/kontener-app/pull/90), [#91](https://github.com/beeaibuild/kontener-app/pull/91), [#92](https://github.com/beeaibuild/kontener-app/pull/92), [#93](https://github.com/beeaibuild/kontener-app/pull/93), [#94](https://github.com/beeaibuild/kontener-app/pull/94). A #94 release PR staging-bizonyítékot és egy ismert, külön kezelt UI-tesztkivételt dokumentál; a merge nem helyettesíti a production deployment ellenőrzését.

**További műszaki leírás:** [operational-recommendations.md](../operational-recommendations.md), [operational-recommendation-metrics.md](../operational-recommendation-metrics.md), [transaction-lock-protocol.md](../transaction-lock-protocol.md).

## Történeti bevezetés és tartós döntések (a napló indulásakor)

**A napló eredeti állapotdátuma: 2026. október 18. (Europe/Budapest).**
**Forrás:** a repository verziótörténete, nyitott és összevont GitHub PR-ek és a `docs/` műszaki dokumentációja.
**Cél:** a termék fejlődésének, a fontos mérnöki döntéseknek és a bizonyítékoknak az egyhelyes, rövid, továbbvezethető rögzítése.

Ez **fejlesztéstörténet**, nem az alkalmazás üzleti AuditLogja és nem a szervernapló. Nem helyettesíti a PR-eket, a tesztjegyzőkönyveket vagy a release-runbookot. A korábbi szakaszok mérföldkőszintű rekonstrukciók, **nem** minden commitot tartalmazó teljes kronológia.

## Hogyan olvasd?

- **Kódba bekerült:** a jelzett változás GitHubon összevont PR-rel alátámasztott. Ez nem azonos a sikeres production deployjal.
- **Ellenőrzött:** csak a konkrétan hivatkozott teszt, CI, staging smoke vagy más bizonyíték keretein belül értendő.
- **Nyitott:** még igazolandó fizikai teszt, szolgáltatói integráció, telepítés vagy üzleti hatás.
- Dátumok: az események helyi, `Europe/Budapest` szerinti napja, ahol megállapítható. A PR-ek belső időbélyege UTC.
- Élő állapot vagy tesztszám esetén mindig a legújabb commit, CI-futás és deployment az irányadó; az itt szereplő számok **történeti pillanatképek**.


## Tartósan érvényes műszaki döntések

| Döntés | Indok és határ | Forrás |
| --- | --- | --- |
| AI javasol; ember hagyja jóvá és erősíti meg a végrehajtást | Modellkimenet nem közvetlen üzleti parancs; szerveroldali friss jogosultság és állapotellenőrzés kötelező | [#89–91](https://github.com/beeaibuild/kontener-app/pull/90) |
| Az operatív írásokhoz egységes lock-sorrend és célzott admission tartozik | Konkurens módosítások, holtpontok és stale állapotok kontrollja; nem általános automatikus retry | [#75](https://github.com/beeaibuild/kontener-app/pull/75), [#88](https://github.com/beeaibuild/kontener-app/pull/88) |
| Az LLM csak engedélyezett, adatminimalizált és verziózott kontextust kap | Kontextus és utasítás/jogosultság elkülönítése; a nyers chat nem jogosultsági forrás | [#48](https://github.com/beeaibuild/kontener-app/pull/48), [#54](https://github.com/beeaibuild/kontener-app/pull/54) |
| Natív háttér-GPS és újrahasznosított webes sofőr UI | A #98 külön kísérője után a #114 egységes APK-ban nyitja a webes felületet; nincs párhuzamos sofőr-frontend | [#98](https://github.com/beeaibuild/kontener-app/pull/98), [#114](https://github.com/beeaibuild/kontener-app/pull/114) |
| Séma kizárólag verziózott, előrefelé additív migrációval | Production adatok megőrzése és reprodukálható bevezetés | [migration workflow](../migration-workflow.md), [#110](https://github.com/beeaibuild/kontener-app/pull/110) |
| PR/CI/staging igazolás és production deploy külön esemény | A merge és a zöld teszt nem bizonyítja az élő szolgáltatást | [#94](https://github.com/beeaibuild/kontener-app/pull/94), [#110](https://github.com/beeaibuild/kontener-app/pull/110) |

## Nyitott bizonyítási pontok a napló indulásakor

1. **Production release:** a #110-hez tartozó production backup, migráció, Render deploy, commit-SHA ellenőrzés és production smoke tényét külön rögzíteni kell. Addig ne legyen „production igazolt” címke.
2. **GPS helyszíni pilot:** teljes valódi Android/Samsung műszak, képernyőzár, háttérkövetés, offline helyreállás, akkumulátor és eszköz-visszavonás; lásd [pilot terv](../android-gps-pilot.md).
3. **AI valós használhatósága:** nem csak séma és működő végrehajtás, hanem valódi diszpécseri döntések, visszajelzés és mérhető napi operatív haszon. A #92 telemetria alkalmas követésre, de önmagában nem bizonyít megtakarítást.
4. **Külső szolgáltatók:** éles Google-útvonal, e-mail-kézbesítés és egyéb integrációk csak saját futási bizonyítékkal nevezhetők ellenőrzöttnek.

Ezek a 2026.10.16-i induló nyitott pontok, **nem automatikus feladat- vagy hibajegyek**. Lezárásukhoz dátum + deploy/teszt-/pilot-hivatkozás kell.

## Továbbvezetési szabály — minimális adminisztráció

Csak **érdemi mérföldkő vagy termék-/architektúradöntés** esetén kerüljön új bejegyzés ide (általában release-enként, nem minden apró PR-nél). Legyen maximum 5–8 sor: **dátum, mit, miért, bizonyíték, mi maradt nyitva**. A részletes diff, teszteredmény, audit és rollout továbbra is a PR-ben/runbookban marad. Legújabb bejegyzés legfelül. A belinkelt dokumentumok és a termék állapota ne kapjanak bizonyítatlan „kész/éles” jelzőt.

### Bejegyzéssablon

```md
### ÉÉÉÉ.HH.NN. — Mérföldkő neve

**Mit:** [mi változott a termékben vagy architektúrában]
**Miért:** [melyik konkrét problémát oldja meg; fő döntés]
**Bizonyíték:** [PR és konkrét CI/smoke/deploy/pilot hivatkozás]
**Nyitott:** [1–2 érdemi, még nem igazolt pont; vagy „nincs ismert”]
```

**Ne kerüljön ide** jelszó, token, kulcs, személyes ügyféladat, nyers prompt vagy éles adatbázisrekord. A szakmai döntés és az ellenőrizhető bizonyíték az érték, nem a többoldalas munkanapló.
