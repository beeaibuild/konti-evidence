# Visszfuvar-összevetés — V1 (#142 A)

> **Nyilvános másolat.** A módszer leírása olvasható, de a hivatkozott alkalmazás- és tesztkód a privát repóban van.
> A közölt eredmények ezért ebből a repóból függetlenül nem reprodukálhatók.

A **Napi működés → Visszfuvar-összevetés** kézi, csak olvasó adminfunkció.
`KONTI_AI_BACKHAUL_ENABLED=true` kapcsoló kell; alapból kikapcsolt. Nem része a
tervezési chatnek vagy a háttérben futó kaszkádvizsgálatnak; nem módosít tervet,
nem küld értesítést. A partner/admin-kontextus külön feladat: #254.

## A számítás és korlátai

A mai budapesti tervből indul. Csak egyszerű, telephelyi lerakással modellezhető
kihelyezést és elszállítást kezel. Belső fuvar, csere, ürítés, nehéz rakomány,
fuvarkör, pótkocsi, ismert időablak vagy hiányos terv esetén nincs feltételezett
végrehajthatóság. Minden érintett autóhoz aktív, egyértelmű sofőr–autó-pár és
friss, megbízható GPS kell. A GPS önmagában nem igazol üres autót: a kihelyezés
utáni állapot csak a tervből, a már megkezdett kihelyezés befejezése utáni
feltételes pontból vagy az aznapi igazolt lezárt kihelyezésből származik.
A már megkezdett feladat a helyén marad. A számítás a meglévő foglalásokat,
konténerállapotot, napi feladatszámot és ismert súlykorlátokat szűri.
A szerkezeti változás vagy budapesti napváltás elavulttá teszi a számítást.

Azonos autón belüli sorrend és másik autóra áthelyezés ugyanazon teljes útvonalon
értékelendő. Az eredeti autóról lekerülő feladat költsége is változik. A telephelyi
üres konténerfelvétel, az elszállítás utáni lerakás, az összes későbbi feladat és
a nap végi visszatérés is beleszámít. Ki nem osztott fuvarnál a külön körfuvar
csak hipotetikus alap. Legfeljebb három nem dominált alternatíva; ha a két cél
ellentétes, az eredmény kompromisszum, nem egyértelmű megtakarítás.

Az útvonal a meglévő közúti szolgáltatót használja. Futásonként legfeljebb 64
irányított, helyben gyorsítótárazott útszakasz, 30 mp számítás, adminonként két
kérés percenként. A timeout a válaszra vonatkozik; a megkezdett szolgáltatói
hívás a saját timeoutjáig tarthat. Hiba/hiány/keret esetén nincs részleges rangsor.
Az útszakaszok aktuális forgalmi adatok, nem előre garantált menetidők.
A megjelenített számítási és útvonal-idők különböznek. Nem becslünk rakodást,
várakozást, euró/forint vagy üzemanyag-megtakarítást. Az üzemeltetővel tisztázandó
a telephely tényleges lerakási jogosultsága, emelő/terhelés és munkafolyamat.

## Szintetikus példák és mérés

A rögzített költségmátrix (`tests/unit/backhaul.test.ts`, privát repó) elvárt eredményei:
külön körfuvaros hipotetikus alap 40→22 km és 40→22 perc, 5 egyedi hívás;
kétjárműves átillesztés későbbi megállóval 60→42 km; háromjárműves
összehasonlítás 60→42 km, dominált opció kiszűrve. Ellenpélda: a lokálisan
vonzó megközelítés teljes flottára 21→32 km, ezért nem jelenik meg javulásként.

A futás eredményében a vizsgált elszállítás, kiértékelt alternatívák, nem
értékelhető állapot oka, útvonalhívások és távolság-/időbecslés külön jelenik meg.
Ez nem rögzített elfogadás vagy teljesítés. Nem írunk ajánlásgenerálási,
végrehajtási vagy snapshot-rekordot, így #238/#239 és a fagyasztott riportok
változatlanok. Pilot előtt külön mérési terv kell egy új, elkülönített
visszfuvar-kategóriára: mentett összevetés → admin döntése → tényleges
útvonal/munka és igazolt operatív eredmény. A nem értékelhető esetek külön
számolandók, kézi átkiosztás önmagában nem tulajdonítható a funkciónak.

Pilot csak elkülönített környezetben: az üzemeltető ellenőrizze egy távolság- és
időnyereséges eset, egy kompromisszum és egy elutasított eset fizikai
feltételeit. Éles kapcsoló és kiadás csak külön jóváhagyással.
