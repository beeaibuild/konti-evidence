# Konti — fejlesztési napló, 2026. július–szeptember

> **Nyilvános másolat.** A privát repó naplójának adatvédelmi okból módosított változata. A `github.com/beeaibuild/kontener-app` PR- és CI-hivatkozásai
> a privát repóra mutatnak: azonosítók, nem nyilvánosan, függetlenül ellenőrizhető bizonyítékok.

[Tovább az aktuális fejlesztési naplóhoz](../DEVELOPMENT-LOG.md). Történeti bejegyzések; a státuszok az adott időpontra vonatkoznak.

## 2026.09.21–29. — Közös operatív kommunikáció és ügyfélkapcsolat

**Mit:** közös napi emberi chat jogosultsági korlátokkal, üzenetfrissítéssel, adminisztrálható írási politikával, rate limittel és privát képcsatolmányokkal (szerveroldali Cloudflare R2; képek kezelése és típus-/méretellenőrzése). Fekvő sofőrtablet-alap. Az ügyfélfiók a hozzá kapcsolt rendeléseket megjeleníti, és megjelent a regisztrációt lezáró e-mailfolyamat.

**Miért:** a Viber-féle kommunikációból fokozatosan saját, jogosultságkezelt munkafolyamat épüljön, anélkül hogy a sofőr megkapná a tervezési vagy más felhasználók privát adatait.

**Bizonyíték:** [#75](https://github.com/beeaibuild/kontener-app/pull/75), [#77–80](https://github.com/beeaibuild/kontener-app/pull/80), [#81](https://github.com/beeaibuild/kontener-app/pull/81), [#83](https://github.com/beeaibuild/kontener-app/pull/83), [#86](https://github.com/beeaibuild/kontener-app/pull/86), [#87](https://github.com/beeaibuild/kontener-app/pull/87). Műszaki anyag: [human-chat-reliability.md](../human-chat-reliability.md), [private-chat-media.md](../private-chat-media.md), [admin-chat-write-policy.md](../admin-chat-write-policy.md).

## 2026.09.08–19. — Az AI architektúra megalapozása, read-only futtatás és értelmezési eval

**Mit:** verziózott, adatminimalizált AI-környezeti szerződés; visszavonható, aktív mód szerinti több szerepkörös session; tartós Conversation/Participant/Message modell; providerfüggetlen, read-only AI runtime. Ezt követte a Viber-értelmezés szabályzata, a strukturált kimenet, a tesztadatok és értékelési kapuk. A közös napi chat és az operátori/sofőri hozzáférések külön szabályozottá váltak.

**Miért:** előbb legyen ellenőrizhető a kontextus, a jogosultság és az értelmezés pontossága, csak azután szülessen valódi operatív írásra alkalmas döntéstámogatás.

**Bizonyíték:** [#48](https://github.com/beeaibuild/kontener-app/pull/48), [#49](https://github.com/beeaibuild/kontener-app/pull/49), [#51](https://github.com/beeaibuild/kontener-app/pull/51), [#52](https://github.com/beeaibuild/kontener-app/pull/52), [#54](https://github.com/beeaibuild/kontener-app/pull/54), [#58–63](https://github.com/beeaibuild/kontener-app/pull/63), [#66–71](https://github.com/beeaibuild/kontener-app/pull/71). Az értelmezés **nem jogosultsági igazságforrás**. Lásd [konti-viber-eval-safety-v2.md](../konti-viber-eval-safety-v2.md).

## 2026.08.18–09.06. — A mini ERP napi működésének kiépítése

**Mit:** kihelyezési értesítés és „Megtelt a konténer” ügyféljelzés; belső fuvarfeladatok, admin számlázási alap/panel; diszpécsertérkép és jelölők; ügyfélregisztráció; kézi adminrendelés; e-mailes lemondási életciklus; heti kapacitás és szabályalapú, ember által elfogadható átszervezési javaslatok. A publikus landing is megújult; a `main` CI-kaput és a health-ben megjelenő commit-azonosítót kapott.

**Miért:** a rendelési alapfolyamatot operatív, kommunikációs és erőforrás-oldali rendszerként kellett továbbépíteni; a térkép és a kapacitás értelmezhetővé tette a napi munkát.

**Bizonyíték:** [#4](https://github.com/beeaibuild/kontener-app/pull/4), [#6](https://github.com/beeaibuild/kontener-app/pull/6), [#11](https://github.com/beeaibuild/kontener-app/pull/11), [#14](https://github.com/beeaibuild/kontener-app/pull/14), [#17](https://github.com/beeaibuild/kontener-app/pull/17), [#19](https://github.com/beeaibuild/kontener-app/pull/19), [#23](https://github.com/beeaibuild/kontener-app/pull/23), [#25](https://github.com/beeaibuild/kontener-app/pull/25), [#28](https://github.com/beeaibuild/kontener-app/pull/28), [#34](https://github.com/beeaibuild/kontener-app/pull/34), [#35](https://github.com/beeaibuild/kontener-app/pull/35), [#37](https://github.com/beeaibuild/kontener-app/pull/37), [#45](https://github.com/beeaibuild/kontener-app/pull/45). A #11 számlázási panel **nem** bizonyít önmagában külső számlázószolgáltatói kiállítást.

## 2026.07. — V1: a rendelési és üzemeltetési alap

**Mit:** publikus rendelés, alapárkalkuláció, adminrendelés-kezelés és kiosztás, sofőrfeladatok és teljesítési státuszok, konténer-/erőforrás-/feladatlisták, auditált tranzakciós állapotgépek. Ekkor a fizetés még mock volt. Verziózott Prisma-migráció, regressziós kapu, auth/CSRF-hardenelés, strukturált JSON-log és health-check, staging és mentés/visszaállítási bizonyíték került a folyamatba.

**Miért:** először helyes és visszaállítható üzleti magot kellett építeni, nem AI-val vagy látványos diszpécserfunkcióval kezdeni.

**Bizonyíték:** történeti [v1 állapotjelentés](../release-state-v1.md), [v1 regression](../final-regression-v1.md), [backup/restore proof](../backup-restore-proof-p36.md), [logging és health](../logging-health-p33.md), [migrációk](../migration-workflow.md). Ezek a júliusi állapotot igazolják, **nem** a mai teljes funkciókészletet.
