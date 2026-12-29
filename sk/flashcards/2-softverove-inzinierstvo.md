#flashcards/2-softverove-inzinierstvo

# Kartičky: 2 Softvérové inžinierstvo

Poznámky: [2 Softvérové inžinierstvo](../2-softverove-inzinierstvo.md)

## Životný cyklus

Aké sú 4 základné aktivity vývoja podľa Sommervilla?::Špecifikácia, vývoj, validácia, evolúcia

Kedy zvoliť vodopád, iteratívny model, prototyp a špirálu?
?
**Vodopád:** malý projekt s veľmi jasnými požiadavkami
**Iteratívny:** veľký projekt s relatívne jasnými požiadavkami
**Prototyp:** menší projekt s nejasnými požiadavkami
**Špirála:** dôraz na analýzu rizík

Aká je hlavná nevýhoda vodopádu?::Problémy sa odhalia neskoro a ohrozia celý projekt

Funkčné vs. nefunkčné požiadavky?::Funkčné: čo systém robí. Nefunkčné: aký má byť (výkon, bezpečnosť, použiteľnosť, spoľahlivosť).

## Riadenie a odhady

Čo hovorí Brooksov zákon?::Pridanie ľudí do oneskoreného projektu ho ešte viac oneskorí (zaučenie a komunikácia)

Čo vyplýva z Putnamovej rovnice pre skracovanie termínu?::Skrátenie termínu na 83 % zhruba zdvojnásobí prácnosť. Pod určitú medzu sa skrátiť nedá.

Aké sú vzorce COCOMO?::E = a · KSLOC^b (úsilie v človekomesiacoch), T = c · E^d (doba)

Aké sú 3 módy COCOMO?
?
**Organic:** malé projekty, do 50 KSLOC, jasné požiadavky
**Semidetached:** stredné, do 300 KSLOC
**Embedded:** veľké, tesné obmedzenia, RT systémy

Čo je korekčný faktor v COCOMO?::Súčin 15 cost drivers (atribúty produktu, HW, tímu a projektu), E = Fc · En

Aké sú 3 modely COCOMO II?::Application Composition, Early Design, Post-Architecture

Čo je RUSE?::Faktor COCOMO II pre požadovaný stupeň znovupoužiteľnosti. Vyšší znamená drahší vývoj.

Vysvetli EI, EO, EQ, ILF, EIF s príkladmi.
?
**EI:** vstup meniaci dáta (formulár novej objednávky)
**EO:** výstup s výpočtom (mesačný report tržieb)
**EQ:** dopyt bez výpočtu (nájdenie zákazníka podľa ID)
**ILF:** vlastné dáta (tabuľka objednávok)
**EIF:** dáta cudzieho systému (číselník mien)

Aká je hlavná výhoda funkčných bodov oproti LOC?::Nezávisia od jazyka a dajú sa určiť už z návrhu

Ako sa počítajú upravené funkčné body?::FP = (0,65 + 0,01 · súčet 14 charakteristík) × neupravené FP

Aké sú 3 triedy metrík a príklady?
?
**Procesné:** prácnosť, doba, defekty na fázu
**Produktové:** LOC, cyklomatická zložitosť, FP
**Zdrojové:** skúsenosť tímu, cena, výkon HW

Ako rastie cena opravy defektu po fázach?::Návrh 1, kódovanie 1,5, testovanie 3, systémové testy 10, prevádzka 60–100

Môžeme testovaním zaručiť bezchybný program?::Nie, testy ukazujú prítomnosť chýb, nie neprítomnosť. Inak sa overuje statickou analýzou, inšpekciou a formálnymi metódami.

## UP

Aké sú 4 charakteristiky UP?::Iteratívny a inkrementálny, risk-driven, architecture-centric, use-case driven

Čo sú stĺpce, riadky a vlnky v UP diagrame?::Stĺpce sú fázy v čase, riadky disciplíny (workflows), vlnky intenzita úsilia

Vymenuj 6 workflows UP.::Business Modelling, Requirements, Analysis & Design, Implementation, Test, Deployment

Je fáza UP to isté čo iterácia?::Nie. 4 fázy pokrývajú celý projekt a každá má jednu alebo viac iterácií.

UP vs. RUP?::UP je všeobecný rámec, RUP jeho komerčná a detailne rozpracovaná verzia

## Agilný vývoj

Aké sú 4 hodnoty agilného manifestu?
?
- Jednotlivci a interakcie pred procesmi a nástrojmi
- Fungujúci softvér pred obsiahlou dokumentáciou
- Spolupráca so zákazníkom pred vyjednávaním o zmluve
- Reakcia na zmenu pred plnením plánu

Aké sú 3 spoločné črty agilných metodík?::Krátke iterácie, komunikácia so zákazníkom, priebežné automatizované testovanie

Aké agilné metodiky poznáš?::XP (párové programovanie), FDD (vývoj po features), Scrum, TDD

Kto spravuje Product Backlog?::Product Owner

Sprint Review vs. Sprint Retrospective?::Review hodnotí produkt (demo a spätná väzba). Retrospective zlepšuje proces.

Čo je story point?::Relatívna jednotka prácnosti, ktorú si definuje tím. Nemá objektívnu hodnotu.

Ako naceniť agilný projekt?::Jadro za pevnú cenu, priebežne dodávanú funkcionalitu podľa veľkosti tímu (Time & Material)

## Prevádzka a údržba

Čo je IT služba podľa ITIL?::Prostriedok dodania hodnoty zákazníkovi bez toho, aby vlastnil konkrétne náklady a riziká

Vymenuj 5 fáz ITIL s príkladom procesu.
?
1. Service Strategy (financial, demand management)
2. Service Design (service level management, SLA)
3. Service Transition (change, release & deployment)
4. Service Operation (incident, problem management)
5. Continual Service Improvement (7-step improvement)

Čo treba urobiť pri nasadení systému?::Test v prostredí blízkom produkcii, príprava prostredia, logovanie a monitoring, kontrola dokumentácie, školenie používateľov

Aké sú typy údržby?
?
**Korektívna:** oprava chýb
**Adaptívna:** zmena prostredia alebo zákonov
**Perfektívna:** vylepšenia na žiadosť
**Preventívna:** znižuje budúce náklady

Vymenuj Lehmanove zákony.::Trvalá zmena, rastúca zložitosť, samoregulácia, invariantná pracovná rýchlosť, zachovanie známosti

Prečo znovupoužiteľnosť nie je zadarmo?::Komponent musí byť všeobecnejší, lepšie zdokumentovaný a otestovaný. Oplatí sa až pri viacerých použitiach.
