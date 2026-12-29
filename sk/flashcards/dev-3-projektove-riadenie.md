#flashcards/dev-3

# Kartičky: DEV 3 Projektové riadenie

Poznámky: [DEV 3 Projektové riadenie](../dev-3-projektove-riadenie.md)

## Základy

Aké sú 4 hlavné charakteristiky projektu?::Temporary (dočasný), change-driving (prináša zmenu), uncertain (neistý), unique (unikátny)

Čím sa líši projekt od procesu?::Projekt je unikátny, prebehne raz a je naplánovaný (Gantt). Proces sa opakuje a je riadený udalosťami (flow chart).

Čo znamená PPP a aký je medzi nimi rozdiel?
?
**Projekt:** dočasné úsilie na vytvorenie unikátneho výstupu.
**Program:** dočasná množina navzájom závislých projektov so spoločnými cieľmi.
**Portfólio:** trvalá množina projektov a programov pre strategické ciele.

Čo je trojimperatív?::Time – Cost – Scope. Zmenšenie jednej strany zvyšuje tlak na zvyšné dve („pick two“).

Projekt vs. produkt?::Projekt je dočasný a má unikátny výstup. Produkt je dlhodobý výsledok, ktorý projekt vytvorí a ktorý sa ďalej spravuje.

## Plánovanie

Aké sú 4 kroky tvorby plánu projektu?
?
1. Vytvoriť WBS a určiť work packages
2. Odhadnúť úsilie a náklady (napr. PERT)
3. Definovať aktivity, závislosti a zodpovednosti
4. Vytvoriť harmonogram (Gantt alebo sieťový diagram)

Čo je WBS a aké má pravidlá?
?
Hierarchický rozklad všetkej práce v projekte.
- Každá úroveň tvorí 100 % nadradenej úrovne
- Prvky na jednej úrovni sa vzájomne vylučujú
- Work package zodpovedá reportovaciemu obdobiu

Čo je work package?::Úloha na najnižšej úrovni WBS: dá sa odhadnúť, má merateľný výstup a nemá zmysel ju ďalej deliť

Znamená 10 MD desať pracovných dní?::Nie. MD je jednotka úsilia, nie času. Záleží na počte ľudí a ich úväzku.

Čo znamená RACI a kde musí byť práve jedna osoba?::Responsible, Accountable, Consulted, Informed. Práve jedna osoba je Accountable.

Čo je na osiach Ganttovho diagramu a čím sa dá obohatiť?::Zvislo aktivity, vodorovne čas. Obohatenie: míľniky, zdroje, postup, väzby PDM, kritická cesta a rezervy.

## Sieťová analýza a CPM

AON vs. AOA?::AON má aktivitu v uzle a dnes prevažuje. AOA má aktivitu na šípke, uzly sú udalosti/míľniky a potrebuje dummy aktivity.

Vysvetli 4 typy väzieb (FS, FF, SS, SF).
?
**FS:** nasledovník nezačne, kým predchodca neskončí (najčastejšia)
**FF:** nasledovník neskončí, kým predchodca neskončí
**SS:** nasledovník nezačne, kým predchodca nezačne
**SF:** nasledovník neskončí, kým predchodca nezačne (veľmi vzácna)

Čo je kritická cesta?::Najdlhšia cesta sieťou, teda najkratšia možná doba projektu. Jej aktivity majú total float 0.

Ako sa počíta dopredný prechod?::ES = max(EF predchodcov), EF = ES + DUR

Ako sa počíta spätný prechod?::LF = min(LS nasledovníkov), LS = LF − DUR

Total float vs. free float?::Total float (LS − ES) je oneskorenie, ktoré nepredĺži projekt. Free float je oneskorenie, ktoré neovplyvní ES nasledovníka.

Čo sa stane, keď sa oneskorí úloha mimo kritickej cesty?::Nič, kým oneskorenie nepresiahne jej total float

A(5) → B(3) → D(8), A → C(4) → E(6), D aj E → F(3) → G(4), všetko FS. Nájdi kritickú cestu, dĺžku a rezervu C a E.
?
Kritická cesta A → B → D → F → G, **23 dní**.
C a E majú TF = 1, je to spoločná rezerva.

Ten istý príklad, ale B → D je SS. Čo sa zmení?
?
ES(D) = 5, EF(D) = 13, ES(F) = max(13, 15) = 15.
Kritická cesta je A → C → E → F → G, **22 dní**.

## PERT

Aký je vzorec PERT a čo znamenajú premenné?::te = (o + 4m + p) / 6, kde o = optimistický, m = najpravdepodobnejší, p = pesimistický odhad

Spočítaj PERT pre o = 8, m = 10, p = 20.::(8 + 40 + 20) / 6 = 11,33

Aký je vzťah medzi PERT a CPM?::PERT odhadne doby trvania (pravdepodobnostne), CPM z nich spočíta kritickú cestu (s pevnými dobami)

## Riziká

Čo je riziko projektu a v čom sa prejaví jeho dopad?::Neistá udalosť, ktorá môže ovplyvniť ciele projektu. Dopad je na čas, rozpočet alebo scope.

Je prekročenie rozpočtu riziko?::Nie, je to dôsledok rizika

Aké sú 4 stratégie reakcie na riziko? Uveď, čo znamenajú.
?
**Accept:** prijať a riešiť, až keď nastane
**Avoid:** zmeniť plán, aby nenastalo
**Transfer:** preniesť dopad na tretiu stranu (napr. poistenie)
**Reduce:** znížiť pravdepodobnosť alebo dopad

Ako sa počíta skóre rizika?::Pravdepodobnosť × dopad

Risk owner vs. risk actionee?::Owner za riziko zodpovedá, actionee vykonáva reakciu naň

## Štandardy

Porovnaj PRINCE2, PMBOK a IPMA ICB.
?
**PRINCE2:** preskriptívna metóda, 7 princípov, 7 tém, 7 procesov
**PMBOK 6:** procesná príručka, 5 skupín, 10 oblastí, 49 procesov
**IPMA ICB:** kompetencie a soft skills, 5 + 10 + 13

Čo je „manage by exception“ v PRINCE2?::Vyššia úroveň zasahuje až vtedy, keď sa prekročí dohodnutá tolerancia

Vymenuj 5 procesných skupín PMBOK.::Initiating, Planning, Executing, Monitoring & Controlling, Closing

Čo PRINCE2 nerieši?::Manažment požiadaviek a rozpočtu

## Vývoj SW

Čo je fixné a čo premenlivé pri agilnom a prediktívnom prístupe?::Agilný: fixný čas a peniaze, premenlivý scope. Prediktívny: fixný scope.

Vymenuj fázy Unified Process a ich míľniky.
?
1. Inception (Objectives)
2. Elaboration (Architecture)
3. Construction (Operational Capability)
4. Transition (Product Release)

Iteratívny vs. inkrementálny?::Iteratívny = opakované cykly zlepšovania. Inkrementálny = postupné pridávanie prírastkov.

Čo znamená SCRUM 3-3-5?
?
**3 roly:** Product Owner, Scrum Master, Developers
**3 artefakty:** Product Backlog, Sprint Backlog, Increment
**5 udalostí:** Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective

Na čo slúžia modely v projektovom riadení?::Znižujú neistotu, uľahčujú komunikáciu so stakeholdermi a sú základom plánovania a kontroly
