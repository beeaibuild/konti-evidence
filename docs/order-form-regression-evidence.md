# Rendelési űrlap: útvonal-előnézeti regresszió (#208 / #247)

> **Nyilvános másolat.** A módszer leírása olvasható, de a hivatkozott alkalmazás- és tesztkód a privát repóban van.
> A közölt eredmények ezért ebből a repóból függetlenül nem reprodukálhatók.

A [#247](https://github.com/beeaibuild/kontener-app/pull/247) kiinduló mainje
`5e8a4510212f484d934bc4bda41189a9cff9b436`, tesztelt HEAD-je
`c0e550778a88f598d244f5e4b25f3424d3d1cb2b`. A main merge:
`ba591651a6e2266dddb2853f54f245294850e0aa`. A #208 merge nélkül lezárva, az ága megmaradt.

## Reprodukálható érzékenységi próba

Izolált Chromium és helyi PostgreSQL, mesterséges adatok, mock távolság és térképkép. A
`src/components/OrderForm.tsx` munkapéldányában kizárólag helyi, nem commitolt
mutációt használtunk: `useEffect` mount után bekapcsolt egy külön, becsléstől
független útvonalcímkét és egy data-URI képet az `!estimate` ágon. A
konténerkattintás így nem törölhette a hibás előnézetet.

1. A mutánson futtasd a kiinduló main negatív tesztjét: `npx playwright test
   --project=ui e2e/ui/orderFormRoutePreview.spec.ts -g 'becslés előtt nincs
   útvonal-előnézet' --repeat-each=5 --retries=0`. Mért eredmény: **1 hamis
   zöld, 4 hibát jelző futás**, tehát a régi ellenőrzés időzítésfüggő volt.
2. Ugyanezen a mutánson futtasd a #247 tesztjét ugyanígy egyszer, a
   `--repeat-each` nélkül. Az interakció és a becslés hiánya ellenőrzése után
   a „Becsült útvonal” címke állítása bukott: **várt 0, talált 1**.
3. Állítsd helyre az alkalmazásfájlt (ellenőrzött blob:
   `e0a412092a9c5adcc057b5a080678c9fa6a5c7a6`), és futtasd újra a #247 tesztjét
   `--repeat-each=10 --retries=0` opciókkal. Megfigyelt eredmény: **10/10 zöld**.

Az alkalmazás hibáját mutáció nélkül nem észleltük. A mutáció nem került Gitbe.
A teljes publikus és admin előnézet 9/9, a #245 négy üzleti böngészőtesztje 4/4.
A szélesebb csomag korábbi 15/17 eredményében a két maradék a meglévő
jelszómező-locator és a nettó/bruttó elvárás volt.

[CI](https://github.com/beeaibuild/kontener-app/actions/runs/49159714143) és
[P63](https://github.com/beeaibuild/kontener-app/actions/runs/49159714142): sikeres.
