#flashcards/1-kvalita-kodu

# Kartičky: 1 Kvalita kódu

Poznámky: [1 Kvalita kódu](../1-kvalita-kodu.md)

## Kvalita a metriky

Čo je kvalita softvéru podľa IEEE 610.12?::Miera, do akej systém spĺňa špecifikované požiadavky a potreby alebo očakávania používateľa

Interná vs. externá kvalita?::Interná (štruktúra, zložitosť, testovateľnosť) je viditeľná vývojárovi a dá sa merať. Externá (usability, performance, reliability) je viditeľná používateľovi. Interná ovplyvňuje externú.

Vymenuj faktory kvality podľa McCalla (11).
?
**Operačné:** korektnosť, spoľahlivosť, efektivita, integrita, použiteľnosť
**Zmeny:** udržiavateľnosť, flexibilita, testovateľnosť
**Nové prostredie:** prenositeľnosť, znovupoužiteľnosť, schopnosť spolupráce

Aký je vzorec cyklomatickej zložitosti a čo znamená?
?
v(G) = E − N + 2P (hrany, uzly, súvislé komponenty), prakticky počet vetvení + 1.
Udáva počet nezávislých ciest a je mierou testovateľnosti. Používa sa pri unit (white-box) testoch.

Aké sú rozsahy CC?::1–4 nízka, 5–7 stredná, 8–10 vysoká, 11+ veľmi vysoká, nad 50 prakticky netestovateľná

Metóda má dva if a jeden while (bez zložených podmienok). Aká je jej CC?::4, teda 3 vetvenia + 1

Vymenuj iné metriky zložitosti než CC.::Halstead (V = N · log2 n), McClure (C + V), Card & Glass (fan_out²)

Čo znamenajú C&K metriky WMC, DIT, NOC, CBO, RFC, LCOM?
?
- WMC: Weighted Methods per Class
- DIT: Depth of Inheritance Tree
- NOC: Number of Children
- CBO: Coupling Between Objects
- RFC: Response For a Class
- LCOM: Lack of Cohesion of Methods

Z čoho sa počíta Maintainability Index?::Z Halsteadovho objemu, cyklomatickej zložitosti a LOC

Prečo LOC nie je miera produktivity?::Závisí od jazyka a programátora. Hodí sa na normalizáciu, napr. počet chýb na KLOC.

## Taktiky

Smell vs. taktika?::Smell je lokálny príznak problému. Taktika je riešenie na vyššej úrovni abstrakcie a pre iný atribút môže byť anti-patternom.

Aké sú performance smells?::Redundant Work, One by One Processing, Long Critical Section, Busy Waiting

Aké sú taktiky pre performance?::Použiť profiler, znížiť zložitosť a frekvenciu výpočtov, concurrency, riadiť zdroje (cache, load balancing, replikácia)

Aké sú taktiky pre reliability?::Monitoring, dôsledné spracovanie výnimiek, fault tolerance (redundancia), restart/recovery, žiadny single point of failure

Čo najviac kazí testovateľnosť a ako to riešiť?::Global state. Rieši sa dependency injection, explicitnými závislosťami a oddelením factories od business logiky.

Uveď príklady konfliktov medzi atribútmi kvality.::Usability × Security, Performance × Maintainability, Performance × Reliability

## Clean Code, SOLID, refaktoring

Vysvetli SOLID.
?
**S:** jedna zodpovednosť
**O:** otvorené rozšíreniu, uzavreté modifikácii
**L:** podtrieda musí byť zameniteľná za nadtriedu
**I:** malé súdržné rozhrania
**D:** závislosť od abstrakcií, nie od konkrétnych implementácií

Aký je klasický príklad porušenia Liskovej princípu?::Square ako podtyp Rectangle

True vs. false duplication?::True: zmena jednej kópie vynucuje zmenu ostatných, odstrániť. False: kód vyzerá rovnako, ale vyvíja sa nezávisle, nechať.

Čo je refaktoring a kedy ho robiť?::Zmena štruktúry kódu malými krokmi bez zmeny správania. Robí sa, keď treba kód meniť a štruktúra tomu bráni.

Vymenuj aspoň 5 code smells.::Large Class, Long Function, Long Parameter List, Primitive Obsession, Shotgun Surgery, Repeated Switches

## Testovanie

Verifikácia vs. validácia?::Verifikácia: robíme veci správne (proti návrhu). Validácia: robíme správne veci (proti potrebám používateľa).

Error vs. fault vs. failure?::Error je ľudský omyl, fault (bug) je vada v artefakte, failure je zlyhanie za behu

Ktoré úrovne V-modelu si zodpovedajú?
?
- Detailný návrh ↔ unit testy
- High-level návrh ↔ integračné testy
- Požiadavky a špecifikácia ↔ systémové a akceptačné testy

Kto robí ktoré testy?::Unit a integračné vývojári, systémové testeri/QA, akceptačné zákazník

Čo je AAA a FIRST?::Arrange–Act–Assert. Fast, Independent, Repeatable, Self-checking, Timely.

Vymenuj 5 typov test doubles.
?
**Dummy:** len výplň parametra
**Fake:** zjednodušená funkčná implementácia (in-memory DB)
**Stub:** predpripravené odpovede
**Spy:** stub, ktorý zaznamenáva volania
**Mock:** má vopred dané očakávané volania

Top-down vs. bottom-up integrácia?::Top-down začína kostrou a chýbajúce moduly nahrádzajú stuby. Bottom-up začína modulmi a volajú ich drivery.

Smoke vs. sanity vs. regression test?::Smoke: kritické funkcie nestabilného buildu. Sanity: rýchle overenie stabilného buildu. Regression: zmena nerozbila to, čo fungovalo.

Black box vs. white box a ich techniky?::Black box ide proti špecifikácii (equivalence partitioning, boundary values). White box proti štruktúre (pokrytie príkazov, vetiev, ciest).

Je code coverage mierou kvality testov?::Nie, ukazuje len nepokryté miesta. Lepšia miera je mutation testing.

Aký je cyklus TDD?::Zlyhávajúci test, kód, ktorý ho splní, refaktoring (red-green-refactor)

## Výkon a proces

Profiling vs. benchmarking?::Profiling hľadá, čo je pomalé. Benchmarking meria, ako dlho niečo trvá.

Response time vs. throughput?::Response time je čas vybavenia jednej požiadavky. Throughput je množstvo práce za jednotku času.

Load vs. stress testing?::Load: očakávaná záťaž. Stress: extrémna záťaž, hľadanie medzí.

Vymenuj 5 úrovní CMM.::Počiatočná, opakovateľná, definovaná, riadená, optimalizujúca

Inšpekcia vs. recenzia vs. prehliadka?::Inšpekcia je najformálnejšia a hľadá všetky defekty, recenzia je formálna odborná, prehliadka (walkthrough) je neformálna

Aké sú roly pri inšpekcii a hlavné pravidlo?::Moderátor, zapisovateľ, autor, inšpektori. Skúma sa produkt, nie autor, a problémy sa uvádzajú, neriešia.
