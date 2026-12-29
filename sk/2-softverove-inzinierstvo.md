# 2 Softvérové inžinierstvo

> [!abstract] Zadanie otázky
> **Životný cyklus SW, proces vývoja a riadenie softvérového vývoja. Metodika (Rational) Unified Process (UP, RUP), agilné metodiky a princípy agilného vývoja SW. Nasadenie a prevádzka softvérových systémov. Údržba softvérových systémov, znovupoužiteľnosť. Príklady z praxe pre všetko vyššie uvedené.**

> [!tip] Ako na to pri skúške
> Otázka má 5 logických blokov. Drž sa osnovy: **(1) ŽC + proces + riadenie → (2) UP/RUP → (3) agile → (4) nasadenie/prevádzka → (5) údržba + znovupoužiteľnosť**, do každého bloku pridaj konkrétny príklad. Kľúčová červená niť celej otázky: _čím neskôr sa chyba odhalí, tým drahšia je oprava_ → preto iterácie, validácia a inšpekcie.

---

## 0. Základy: čo je softvér a SW inžinierstvo

**Softvér** = súhrn počítačových programov, procedúr, pravidiel, dokumentácie, školiacich materiálov a dát (konfigurácia, vzorky) relevantných pre prevádzku počítačového systému. **Nie je to len kód.** SW produkt je komodita odovzdávaná zákazníkovi.

**Vlastnosti SW:**

- Navrhuje a vyvíja sa inžinierskymi technikami, _nevyrába_ sa v tradičnom zmysle.
- Fyzicky sa neopotrebúva (na rozdiel od HW).
- Väčšinou je „šitý na mieru“, menšina je „out-of-box“.

**Dva typy produktov:**

- **Generické (krabicové)** – tvorí výrobca a predáva na voľnom trhu; špecifikáciu určuje interne (obchodné oddelenie).
- **Zmluvné (zákazkové)** – objedná konkrétny zákazník, vyvíja dodávateľ viazaný zmluvou; špecifikácia je súčasťou zmluvy, zmeny sa schvaľujú a premietajú do ceny.

**Softvérové inžinierstvo** = samostatná inžinierska disciplína, ktorá aplikuje **systematický prístup k vývoju, prevádzke, údržbe a náhrade** softvéru. Uznané ako certifikovaný odbor 1997 (USA). Chýba jednotná teória, terminológia sa líši – používa sa kolekcia techník, ktoré fungujú.

> [!note] Znaky dobre dodaného SW
> **Maintainability** (udržiavateľnosť) · **Reliability** (spoľahlivosť, bezpečnosť, ochrana dát) · **Efficiency** (neplytvá HW zdrojmi) · **Usability** (prívetivé GUI + dokumentácia).

**Kritické faktory produktivity SW:** zložitosť · veľkosť (_programming-in-the-large_ vs. _-in-the-small_) · komunikácia · čas a plán práce · **„neviditeľnosť“ softvéru**.

|Programming-in-the-small|Programming-in-the-large|
|---|---|
|Malé (one-man) projekty|Plánovanie, deľba práce, zdroje|
|Top-down, štruktúrované kódovanie, postupné zjemňovanie|Dokumentovaná špecifikácia|
|Inšpekcia logiky a kódu|Štruktúrované tímy|
|Nástroje: kompilátory, debuggery|Formalizované testy a inšpekcie|

---

## 1. Životný cyklus SW

### 1.1 Proces vývoja SW

Vývoj je proces transformácie:

> používateľské potreby → **požiadavky** → **návrh (design)** → **kód** → otestované, zdokumentované a certifikované na prevádzku.

**Základné aktivity vývoja (Sommerville):**

1. **Špecifikácia** – definícia funkcionality a prevádzkových obmedzení.
2. **Vývoj (development)** – tvorba SW spĺňajúceho špecifikáciu.
3. **Validácia** – overenie (inšpekcia), že SW robí presne to, čo sa požaduje.
4. **Evolúcia** – ďalší vývoj podľa meniacich sa požiadaviek zákazníka.

**Viditeľné výstupy vývoja:** _artefakty_ (výpisy programov, dokumentácia, dáta, zdrojový kód) a _procesy_ (pracovné postupy, rules-of-thumb, interakcie členov tímu).

> [!note] Vlastnosti dobrého vývojového procesu
> **Comprehensiveness** (zrozumiteľnosť definície) · **Visibility** (identifikovateľné výstupy) · **Reliability** (eliminuje/odhalí chyby skôr) · **Acceptability** (prijateľný pre inžinierov) · **Robustness** (prežije neočakávané) · **Maintainability** (vie sa vyvíjať) · **Speed** · **Supportability** (podpora CASE nástrojmi).

### 1.2 Modely životného cyklu

> [!important] Pre každý projekt sa musí zvoliť vhodný životný cyklus.

#### Vodopád (Waterfall)

Sekvenčné fázy; integrácia a testovanie celku naraz.

- **Výhody:** lightweight, najnižšia administratívna réžia, vhodný pre malé/jednoduché projekty s nízkym rizikom, elegantný návrh (vzniká naraz), _manažéri ho majú radi_.
- **Problémy:** reálne projekty nedodržiavajú pevné poradie krokov; používateľ spočiatku nevie presne opísať požiadavky; zákazník musí byť trpezlivý (žiadne iterácie); **neskoré odhalenie problémov ohrozí celý projekt**.
- **Viditeľnosť = dokumenty:** každá aktivita produkuje dokument (Feasibility Study, Catalogue of Requirements, Functional Specification, Architecture Specification, Units Specification, Source Code, testovacie protokoly, Acceptance Testing → finálny systém + dokumentácia).

#### Inkrementálny (Incremental)

Vývoj podľa všeobecných („general“) požiadaviek, zákazník dostáva **prírastky** počas projektu.

- Problémy: general requirements vs. realita, väčšia réžia a vyššia cena, dokumentácia môže zastarať, údržba zvyšuje entropiu.

#### Implementácia podľa všeobecných požiadaviek

Potreba veľmi talentovaných jednotlivcov, priemerný tím nestačí; úspešné produkty robili malé špičkové tímy. Systémy bývajú zle štruktúrované (opakované zmeny ničia štruktúru → evolúcia je drahá). Proces je neviditeľný.

#### Prototypovanie (Prototyping)

Vhodné pre menšie projekty s nejasnými požiadavkami. „Ľudia radi kritizujú“ → prototyp slúži na zber znalostí. Odporúčajú sa 1–2 iterácie prototypu; prototypy sa po špecifikácii väčšinou zahodia (dôraz na nízku cenu). Špecifikácia vzniká zo spätnej väzby na prototyp.

#### Výskumnícky (Researcher)

Trial-and-error, neexistujúca/neplatná dokumentácia, členov nemožno nahradiť, experimentovanie s nepredikovateľným výstupom. → **Nevhodný pre kritickú infraštruktúru.**

#### Špirálový (Spiral, Boehm 1988)

Iteratívny model riadený rizikom (každá slučka = analýza rizík, vývoj, plánovanie ďalšej iterácie).

> [!tip] Voľba životného cyklu (zhrnutie)
>
> - **Iteratívny** – veľký projekt s relatívne jasnými požiadavkami
> - **Prototyp** – menší projekt s nejasnými požiadavkami
> - **Vodopád** – malý projekt s veľmi jasnými požiadavkami
> - **Researcher** – špecifický projekt s biznis cieľom, ale veľmi všeobecnými požiadavkami

---

## 2. Riadenie softvérového vývoja

### 2.1 IT projekt a project management

IT projekt = ako každý projekt: **dočasný · riadený zmenou · neistý · unikátny**. Rozdiel: výstupy sa tvoria a prevádzkujú pomocou IT.

- **Závislosť projektov v portfóliu** – zlyhanie jedného má kaskádový efekt; sleduj kritický projekt.
- **Význam risk managementu** – unikátnosť, časté zmeny požiadaviek a nestabilné zdroje = vyššie riziko; riadenie rizík sa zvykne podceňovať.
- **Trojimperatív (triple constraint):** rozsah × čas × náklady (kvalita).

**Typy IT projektov:** SW development (najčastejší) · IT procurement · IT network & infrastructure · system integration.

### 2.2 Dva hlavné prístupy

|Prediktívny (plánovaný)|Agilný|
|---|---|
|Rigidnejší, **focus na procesy**|Flexibilný, **focus na ľudí**|
|Fixný rozsah / požiadavky|Priebežne aktualizované požiadavky|
|Dôkladné plánovanie vopred|Minimálne plánovanie vopred|
|Príklad: **Unified Process**|Príklad: **SCRUM**|

### 2.3 Komunikácia v tíme (model SW fyziky)

- `PP = LOC / E` (produktivita programátora; riadky/mesiac)
- N programátorov → `N(N−1)/2 ≈ N²` interakcií; `λN²` = réžia na komunikáciu.
- `GPP = LOC / (E + λN²)` (skupinová produktivita) → `GPP/PP = E / (E + λN²)`.

> [!warning] Brooksov zákon
> Pridanie člena do oneskoreného projektu môže oneskorenie **ešte zväčšiť** – náklady na zaučenie nového člena bývajú vyššie než jeho prínos.

### 2.4 Softvérová fyzika (Putnamova rovnica)

- S rastúcou dĺžkou programu **klesá** produktivita programátorov.
- `N = c · T^(1/3) · D^(4/3)` (N = dĺžka v SLOC, T = prácnosť v človekomesiacoch, D = doba realizácie).
- **Dôsledok:** programy písané v zhone sú dlhšie. Pri skrátení termínu na 83 % je **prácnosť dvojnásobná**.
- Existuje **„nedosiahnuteľná oblasť“** (dobu nemožno skrátiť pod určitú medzu) a **oblasť stability**.
- Rozloženie riešiteľskej kapacity v čase ≈ **Rayleighova vlna**; vo vrchole počtu pracovníkov je hotových ~40 % práce.

### 2.5 Odhadovanie ceny: COCOMO

**COCOMO** (Constructive Cost Model, B. Boehm 1981) – cena vývoja priamo závisí od veľkosti (#SLOC). Presnosť odhadu veľkosti rastie s etapou (v raných fázach až 4:1 oboma smermi).

- **3 úrovne modelu:** Základná (hrubý odhad z KSLOC) · Stredná (vplyv ďalších faktorov) · Pokročilá (vplyv vývojových etáp).
- **3 vývojové módy:**
    - **Organický** – malé projekty (<50 KSLOC), plné porozumenie požiadavkám (vedecké/jednoduché obchodné aplikácie).
    - **Semidetached (čes. bezprostřední)** – stredné (<300 KSLOC) (transakčné spracovanie, OS/prekladač).
    - **Embedded (čes. vázaný)** – veľké, tesné obmedzenia, RT systémy, povelové a riadiace systémy.
- **Vzorce:** `E = a·(KSLOC)^b`, `T = c·E^d` (a, b, c, d podľa úrovne a módu; napr. základná/semidetached: a=3.0, b=1.12, c=2.5, d=0.3).
- **Korekčný faktor Fc** = súčin **15 cost drivers** (atribúty produktu RELY/DATA/CPLX, HW atribúty TIME/STOR/VIRT/TURN, atribúty tímu ACAP/PCAP/AEXP/VEXP/LEXP, atribúty projektu MODP/TOOL/SCED) na škále _veľmi nízky … extrémne veľký_. `E = Fc · En`.
- **Modifikácia existujúceho SW:** `ESLOC = ASLOC·(0,4·DM + 0,3·CM + 0,3·IM)` (DM = % modifikácie návrhu, CM = % modifikácie kódu, IM = integračné úsilie).

### 2.6 COCOMO II (1995)

Dôvody zmeny: nové procesy, nové meranie veľkosti, **znovupoužitie SW**, rozhodovanie pri neúplnej informácii.

- **3 modely podľa etapy:** ACM (Application Composition, moderné nástroje/GUI) · EDM (Early Design, hrubé odhady) · PAM (Post-Architecture, po špecifikácii architektúry).
- Veľkosť: KSLOC · UFP (neupravené funkčné body) · EKSLOC.
- **Mierkový exponent** (1.01–1.26) riadený 5 drivermi: nadväznosť na predchádzajúce výsledky, flexibilita vývoja, riešenie architektúry/rizík, kohézia tímu, **vyspelosť procesu (SEI CMM)**.
- Nové atribúty EM: **RUSE** (požadovaný stupeň znovupoužiteľnosti), DOCU, RCPX, PVOL, PERS, PREX, PCON, SECU, **SITE** (vývoj na viacerých miestach)…
- Modifikácia: `ESLOC = ASLOC·(AA + SU + 0,4·DM + 0,3·CM + 0,3·IM)` (AA = posúdenie použiteľnosti modulu, SU = pochopenie/čitateľnosť SW).

### 2.7 Funkčné body (FPA)

Normalizovaná metrika domény: **meria aplikačné funkcie a dáta, nie kód** (IFPUG).

- **Transakčné funkcie:** Externé vstupy (EI), Externé výstupy (EO), Externé dopyty (EQ).
- **Dátové funkcie:** Vnútorné logické súbory (ILF), Súbory vonkajšieho rozhrania (EIF).
- Každá položka sa klasifikuje (nízka/priemerná/vysoká) podľa matice **DET × FTR/RET**, vynásobí váhou a sčíta → **neupravené FP**.
- **Faktor technickej zložitosti:** 14 všeobecných charakteristík (0–5), `FP = [0,65 + 0,01·Σ] × neupravené FP`.
- **Praktické prepočty (Capers Jones):** 1 FP ≈ 128 príkazov v C, 107 COBOL, 13 SQL; `FP^1.2` ≈ počet test. prípadov; `FP/150` ≈ vývojári, `FP/750` ≈ udržiavatelia. Veľkosti: vstup objednávky ~1 250 FP, rezervácia leteniek ~25 000 FP, Windows 95 ~85 000 FP.

> [!example] Príklad z praxe (FI MU, 2005)
> Zmeraných 7 študentských projektov (C/C++/Java/Delphi). Z FP prepočítaná veľkosť kódu (porovnané so skutočnosťou) a odhadnutá doba riešenia cez COCOMO aj FPA → výsledky porovnané. Ukázalo to, ako sa odhady líšia podľa zvoleného jazyka.

### 2.8 Kvalita SW

**Kvalita** (IEEE 610.12): stupeň, do akej miery systém spĺňa špecifikované požiadavky a potreby/očakávania používateľa. Aspekty: odchýlky od požiadaviek, nedodržanie štandardov, odchýlky od implicitných zvyklostí.

**Faktory kvality – McCall (1977):** korektnosť, spoľahlivosť, efektivita, integrita, použiteľnosť, udržiavateľnosť, flexibilita, testovateľnosť, prenositeľnosť, **znovupoužiteľnosť**, schopnosť spolupráce. (Priamo merateľné: #chýb/KLOC/čas; nepriamo: použiteľnosť, udržiavateľnosť.)

**Globálne hodnotenie vyspelosti výroby:**

- **CMM (Capability Maturity Model, SEI):** 1 Počiatočný (chaotický; čes. Výchozí) → 2 Opakovateľný (riadené požiadavky, plánovanie, QA, konfigurácia) → 3 Definovaný (org. proces, školenia, inžinierske metódy) → 4 Riadený (kvantitatívny, štatisticky riadená kvalita) → 5 Optimalizujúci (prevencia chýb, inovácie, riadené zmeny procesu).
- **ISO 9001** (systémy kvality – 20 prvkov: zodpovednosť vedenia, riadenie návrhu/dokumentácie, inšpekcia a testovanie…), **ISO 9000-3** (ako aplikovať na vývoj SW).
- **MBNQA** (cena kvality).

**Ako začať SQA:** hypotéza → výber metrík → zber dát → interpretácia → akcia na zlepšenie → iterácia.

### 2.9 Testovanie

> [!quote] Definícia
> Testovanie je proces spustenia programu **s cieľom nájsť chybu**. Úspešný test je ten, ktorý odhalí dosiaľ neodhalenú chybu (Myers). Testovanie _nemôže preukázať neprítomnosť_ defektov, len ich prítomnosť.

- **Verifikácia** = „robíme veci správne“ (test proti vnútornej činnosti) × **Validácia** = „robíme správne veci“ (test proti špecifikácii).
- **Black-box** (funkčné, podľa SRS, zaujíma nás, čo robí) × **White-box** (štruktúra, pokrytie príkazov/ciest; **cyklomatická zložitosť** = rozhodnutia + 1 = hrany − uzly + 2 → počet nezávislých ciest).
- Úplné testovanie nie je realizovateľné (kombinatorická explózia ciest) → selektívne/vzorkové testovanie.
- **Testovanie je deštruktívna činnosť** → programátor nie je dobrý tester vlastného výtvoru; nutné nezávislé tímy.
- **Úrovne:** unit (vývojári, „test drivery“) → integračné → systémové → akceptačné. **V-model** páruje fázy návrhu so zodpovedajúcimi úrovňami testov.
- Zdroje defektov: ~56 % požiadavky, ~27 % návrh, ~7 % kód → väčšina chýb vzniká _pred_ kódovaním.

![v-model](../claude/img/v-model.webp)

### 2.10 Inšpekcie a recenzie

Formálnosť rastie: konverzácia → prehliadka (walkthrough) → recenzia → **inšpekcia** (najformálnejšia, najúčinnejšia). Efektivita odhalenia defektov rastie s formálnosťou (Pressman).

> [!important] Relatívna cena nájdenia a opravy defektu (normované k návrhu)
> Požiadavky 0,75 · **Návrh 1,0** · Kódovanie 1,5 · Testovanie 3,0 · Systémové testy 10,0 · **Prevádzka 60–100** → inšpekcia v raných fázach = obrovská úspora.

- **Tím inšpekcie:** moderátor (vedúci) · zapisovateľ · autor · recenzenti/inšpektori.
- **Pravidlá:** skúmaj **produkt, nie tvorcu**; pokojný tón, otázky namiesto obvinení; uvádzaj problémy, nerieš ich; vyhni sa diskusii o štýle; naplánuj ako úlohu projektu; zaznamenaj výsledky.
- IBM **ODC** (ortogonálna klasifikácia defektov) – typ defektu sa asociuje s vývojovou etapou.

### 2.11 Chyby a neúspechy projektov

- **Výsledok projektu:** úspešný (včas, v rozpočte, všetky črty) · s výhradami (prekročený rozpočet/termín, menej funkcií) · neúspešný (zastavený/zrušený). _(Standish CHAOS / Johnson 2001.)_
- **Porucha (failure)** = neschopnosť plniť funkciu × **chyba/defekt (fault)** v programe × **omyl (error)** človeka.
- **Prevencia neúspechu:** zapojenie vrcholového riadenia a používateľov, efektívny project a requirements management, inkrementálny vývoj, „všetky zmysluplné inžinierske kroky“ (dokumentácia, meranie, plánovanie, QA).

---

## 3. (Rational) Unified Process – UP / RUP

### 3.1 Čo to je

Prediktívny framework na vývoj SW. **4 charakteristiky / heslá:**

- **Iteratívny a inkrementálny**
- **Riadený rizikami** (risk-driven)
- **Architecture-centric** (zameraný na architektúru)
- **Use-case driven** (riadený prípadmi použitia / požiadavkami)

**História:** Objectory (1987–95, Ivar Jacobson) → Rational Objectory Process 4.1 (1996) → **Rational Unified Process 5.0 (1998)**; UP = zjednotenie s UML (Booch, Rumbaugh, Jacobson – „traja amigos“). RUP je komerčná, detailne rozpracovaná konkretizácia všeobecného UP.

> [!note] UP je process framework
> Nie je to jeden pevný proces – je navrhnutý na flexibilitu a rozšíriteľnosť (rôzne stratégie ŽC, rôzne artefakty, aktivity, roly).

### 3.2 Iterácie a workflows

Každá **iterácia = miniprojekt** (nemala by trvať >3 mesiace); rozdiel medzi dvoma iteráciami = **inkrement**. Každá iterácia prechádza **6 workflows (disciplínami):**

1. Business Modelling
2. Requirements
3. Analysis & Design
4. Implementation
5. Test
6. Deployment (interný/externý)

Iterácie sa zoskupujú do **fáz**. Workflows sú aktívne naprieč všetkými fázami, len s rôznou intenzitou.

![up_hump_chart](../claude/img/up_hump_chart.png)

### 3.3 Štyri fázy a míľniky

|Fáza|Cieľ|Míľnik (na konci)|
|---|---|---|
|**Inception** (Zahájenie)|vymedziť rozsah projektu, business case|Lifecycle Objectives|
|**Elaboration** (Rozpracovanie)|plán, špecifikácia čŕt, **baseline architektúry**|Lifecycle Architecture (baseline)|
|**Construction** (Konštrukcia)|postaviť produkt|Initial Operational Capability|
|**Transition** (Odovzdanie)|odovzdať produkt používateľom|Product Release|

### 3.4 Modely a UML

Každý workflow je asociovaný s jedným či viacerými **modelmi**: Use Case Model, Analysis Model, Design Model, Implementation Model, Deployment Model, Test Model. **UML diagramy poskytujú pohľady (views) do modelov** (use case, class, sequence, collaboration, statechart, activity, component, deployment, object diagrams).

- **Use-case driven:** prípady použitia riadia celý reťazec workflow (analýza → návrh → implementácia → test), viažu ich dohromady.
- **Architecture-centric:** architektúra stelesňuje kolekciu pohľadov na modely; UP predpisuje postupné vytváranie _spustiteľnej_ architektúry. „Use cases = funkcia, architektúra = forma“ – musia byť v rovnováhe.
- Základné pojmy: **Artefakt** (informácia produkovaná/menená/používaná procesom), **Aktivita** (jednotka práce), **Rola/Worker**.

### 3.5 Kedy použiť UP

- Väčšina požiadaviek musí byť špecifikovaná vopred.
- Potrebuješ plnú kontrolu nad procesom a tímom.
- Vývoj vyžaduje dôkladnú dokumentáciu (UML diagramy).

> [!example] Kontraktácia pri prediktívnom vývoji – Fixed Time, Fixed Price
> Dohoda zaplatiť za jasne vopred definovaný výstup. **+** zákazník dostane definovaný produkt, nie je nutný jeho dohľad počas projektu. **−** striktné termíny a rozpočet, ťažko sa plnia change requesty, viac času na plánovanie, zmluva musí obsahovať veľa špecifík (akceptačné kritériá, míľniky, penále).

---

## 4. Agilné metodiky a princípy agilného vývoja

### 4.1 Manifest agilného vývoja (Utah, február 2001)

> [!quote] 4 hodnoty
>
> - **Jednotlivci a interakcie** pred procesmi a nástrojmi
> - **Fungujúci softvér** pred obsiahlou dokumentáciou
> - **Spolupráca so zákazníkom** pred vyjednávaním o zmluve
> - **Reakcia na zmenu** pred plnením plánu
>
> Umožniť zmenu je efektívnejšie než sa jej brániť – treba byť pripravený reagovať na nepredvídateľné.

### 4.2 Spoločné črty všetkých agilných metodík

1. **Iteratívny a inkrementálny vývoj s krátkymi iteráciami** – funkcionalita sa dodáva po častiach; zákazník priebežne sleduje vývoj a má istotu, že nedostane niečo nechcené.
2. **Komunikácia medzi zákazníkom a vývojovým tímom** – ideálne je zákazník priamo súčasťou tímu, zúčastňuje sa návrhu, testov a dáva spätnú väzbu.
3. **Priebežné automatizované testovanie** – testy vopred pripravené (ideálne pred implementáciou), pri každej zmene sa spúšťa kompletná sada (regresia, ochrana integrácie).

### 4.3 Konkrétne metodiky

#### Extreme Programming (XP) – Beck, Cunningham, Jeffries

Pre menšie projekty/tímy, nejasné alebo rýchlo sa meniace požiadavky. Jediný exaktný, nespochybniteľný zdroj informácií = **zdrojový kód**. Osvedčené postupy doťahuje do extrému: revízia kódu → **párové programovanie**; testovanie → nepretržité (unit/funkčné/akceptačné); návrh → každodenná činnosť.

- **Princípy XP:** rýchla spätná väzba · predpoklad jednoduchosti (pridaj zložitosť, až keď je potrebná) · prírastková zmena (malé inkrementy) · využitie (vítanie) zmeny · kvalitná práca (kvalita je fixná premenná).

#### Feature-Driven Development (FDD) – De Luca, Coad

Vývoj po malých **vlastnostiach (features)** – elementárna funkcionalita s hodnotou pre používateľa. **5 fáz** (prvé 3 sekvenčné, potom iteratívne), iterácie ~2 týždne. Začína tvorbou modelu → zoznam vlastností → implementácia po vlastnostiach. Detailne plánuje a kontroluje proces, meria pokrok.

#### SCRUM – Schwaber, Beedle → viď sekciu 5

Iteratívny vývoj, sprinty ~mesiac. Nedefinuje konkrétne procesy, len zavádza každodenné schôdzky (scrum meeting). Každý sprint sa končí predvedením funkčného dema zákazníkovi.

#### Test-Driven Development (TDD) – Beck

Nerieši tvorbu špecifikácií/plánov/dokumentácie (každý tím si zvolí sám). Testy = hlavná fáza vývoja. **Základné pravidlo: písať testy skôr než kód**, implementovať len tie časti, ktoré testom prejdú (red → green → refactor).

---

## 5. SCRUM detailne

> [!abstract] Prehľad
> Najrozšírenejší agilný framework. „Simple to understand, difficult to master.“ Iteratívny a inkrementálny. Teória: **Scrum Guide** (~19 strán) – krátky, ale striktné pravidlá. _„Bez dodržania pravidiel nemáš Scrum.“_ Očakáva sa doplnenie o ďalšie metódy/nástroje.

### 5.1 Roly

- **Product Owner** – vlastní a prioritizuje Product Backlog, maximalizuje hodnotu produktu, zastupuje zákazníka/biznis.
- **Scrum Master** – zaisťuje dodržiavanie Scrumu, odstraňuje prekážky (impediments), slúži tímu (servant leader).
- **Development Team** – samoorganizujúci sa, cross-funkčný, dodáva inkrement.

### 5.2 Artefakty

- **Product Backlog** – usporiadaný zoznam všetkého, čo sa môže do produktu urobiť (user stories), spravuje PO.
- **Sprint Backlog** – položky vybrané do aktuálneho sprintu + plán ich dodania.
- **Product Increment** – funkčný prírastok na konci sprintu (spĺňa Definition of Done).

### 5.3 Udalosti (events)

- **Sprint** – časovo ohraničená iterácia (typicky ~mesiac / 2–4 týždne), kontajner pre ostatné udalosti.
- **Sprint Planning** – čo sa dodá a ako (vznik Sprint Backlogu).
- **Daily Scrum** – krátka denná schôdzka: čo som urobil, čo budem robiť, aké sú prekážky.
- **Sprint Review** – predvedenie inkrementu zákazníkovi, spätná väzba, úprava backlogu.
- **Sprint Retrospective** – zlepšenie **procesu** (čo fungovalo, čo zmeniť).

### 5.4 Odhadovanie – Planning Poker

Odhad prácnosti položky backlogu opísanej ako **user story**. Každý člen ukáže kartu (napr. 5 **story points**), karty sa odhalia naraz, diskutuje sa do konsenzu. **Story point nemá objektívnu hodnotu** – každý tím si interne definuje, koľko úsilia predstavuje.

### 5.5 Kedy použiť Scrum

- Presné požiadavky nie sú vopred k dispozícii.
- Tím je silný v komunikácii a spolupráci.
- Zákazník chce použiť nejakú formu produktu čo najskôr.

> [!example] Kontraktácia pri agilnom vývoji – Time & Material
> Platba za odpracovaný čas a zdroje (koľko ľudí, aká hodinová sadzba). **+** flexibilná, rozsah nie je známy vopred, ľahké pridávanie funkcií / change requesty, častý dohľad zákazníka buduje dôveru. **−** stále zapojenie zákazníka stojí čas, ťažko sa predvída finálny rozpočet a termín, riadenie trojimperatívu je nepretržitá výzva.

---

## 6. Nasadenie a prevádzka softvérových systémov

### 6.1 Nasadenie (Deployment)

- V **UP** je **Deployment** samostatný workflow (interné/externé nasadenie) a vyúsťuje vo fáze **Transition** s míľnikom **Product Release**; v UP existuje aj **Deployment Model** a deployment diagram (UML) opisujúci rozmiestnenie komponentov na uzly.
- Akceptačné testovanie (Acceptance Testing) → finálny systém + dokumentácia odovzdané zákazníkovi.
- FP charakteristiky systému riešia aj otázky nasadenia: _„Sú konverzia a inštalácia zahrnuté v návrhu? Je systém navrhovaný na viacnásobné inštalácie v rôznych organizáciách?“_

### 6.2 Prevádzka a služby – ITIL

> [!note] Service (definícia)
> Prostriedok dodávania hodnoty zákazníkom uľahčením výstupov, ktoré chcú dosiahnuť (napr. posielanie e-mailu), **bez vlastníctva konkrétnych nákladov** (mailserver) **a rizík** (starnutie technológie).

**ITIL** (Information Technology Infrastructure Library) = best practices na **správu IT služieb** – odpovedá na otázku _„čo sa deje pred IT projektom a po ňom?“_. Výstup projektu (deliverable) sa stáva súčasťou služieb a produktov, ktoré vyžadujú ďalšiu správu.

**5 fáz životného cyklu služby:**

1. **Service Strategy**
2. **Service Design**
3. **Service Transition** (sem zapadá nasadenie výstupu projektu)
4. **Service Operation** (bežná prevádzka, riešenie incidentov)
5. **Continual Service Improvement**

Každá fáza = procesy s jasne definovanými vstupmi a výstupmi.

### 6.3 Chyby a opotrebenie v prevádzke

- **HW** – spočiatku výkon stačí, chyby sa postupne odstraňujú; nakoniec HW „zaostáva“ za okolím → výmena.
- **SW** – naivná predstava, že časom odstrániš všetky chyby a problémy zmiznú. Realita: zákazník počas prevádzky opakovane žiada modifikácie → SW je zložitejší a vznikajú nové chyby → raz sa oplatí systém prepísať od nuly (**Lehmanov zákon**, viď sekciu 7).

---

## 7. Údržba softvérových systémov

> [!quote] Definícia
> **Údržba** = modifikácia SW produktu **po odovzdaní zákazníkovi** s cieľom odstrániť chyby, zlepšiť výkon alebo sa prispôsobiť meniacemu sa prostrediu.

**Typy údržby (klasické delenie):**

- **Korektívna** – oprava chýb.
- **Adaptívna** – prispôsobenie zmenám prostredia (OS, HW, legislatíva, tretie strany).
- **Perfektívna** – zlepšenie výkonu/funkcií na žiadosť používateľa.
- _(Preventívna – úpravy znižujúce budúce náklady na údržbu.)_

**Problémy údržby (z praxe):** zvýšená podpora hneď po odovzdaní, požiadavky na rozvoj, zmeny v naviazaných systémoch tretích strán, **zmeny zákonov**, zastaraná dokumentácia / knowledge base.

> [!important] Relatívna cena údržby
> Keď budúcu štruktúru dobre premyslíš a navrhneš, implementácia je o trochu drahšia, ale náklad sa vráti vo **fáze prevádzky**, keď sa poskytuje údržba a on-demand úpravy. _(Údržba je zvyčajne najdrahšia fáza ŽC.)_

### 7.1 Lehmanove zákony evolúcie SW

**1974:**

- **Zákon trvalej zmeny** – systém v reálnom prostredí sa neustále mení, kým nie je lacnejšie ho reštrukturalizovať alebo nahradiť novou verziou.
- **Zákon rastúcej zložitosti** – počas evolučných zmien sa program stáva menej štruktúrovaným a rastie vnútorná zložitosť (entropia); jej odstránenie vyžaduje ďalšie úsilie.
- **Zákon samoregulácie** – tempo zmien globálnych atribútov sa z dlhodobého hľadiska správa ako samoregulovaný, štatisticky opísateľný a predpovedateľný proces.

**1978:**

- **Zákon invariantnej pracovnej rýchlosti** – celkový postup vývoja je štatisticky invariantný; tempo nekoreluje s vloženými zdrojmi.
- **Zákon zachovania známosti** – používatelia aj tím musia udržiavať znalosť systému; rýchly rast bráni jej zvládnutiu → priemerný prírastok zostáva invariantný.

---

## 8. Znovupoužiteľnosť (reuse)

**Znovupoužiteľnosť** (McCall): rozsah, v akom možno program alebo jeho časti znovu použiť v inej aplikácii (funkcia a balenie). Jeden zo základných faktorov kvality.

**Kde sa v PA017 objavuje:**

- **Typy produktov:** väčšina SW je „tailor-made“, menšina je **out-of-box** (krabicový SW = forma znovupoužitia hotového riešenia).
- **COCOMO** – odhad pre **modifikáciu existujúceho SW**: `ESLOC = ASLOC·(0,4·DM + 0,3·CM + 0,3·IM)`.
- **COCOMO II** – znovupoužitie bolo jedným z hlavných dôvodov revízie; faktory **RUSE** (požadovaný stupeň znovupoužiteľnosti – vyšší RUSE = drahší vývoj, pretože komponent musí byť všeobecnejší), **AA** a **SU** pri asimilácii cudzích modulov; nelineárny model znovupoužitia (prispôsobenie modulu môže byť drahšie než lineárny predpoklad).
- **Funkčné body** – jedna zo 14 všeobecných charakteristík: _„Je kód navrhovaný s cieľom znovupoužitia?“_

**Praktické formy znovupoužitia:** knižnice a komponenty, frameworky, návrhové vzory, COTS/krabicový SW, generické produkty, znovupoužitie architektúry (v UP architecture-centric).

> [!warning] Znovupoužiteľnosť nie je zadarmo
> Návrh komponentu na opakované použitie je drahší (všeobecnosť, dokumentácia, testovanie) – preto COCOMO II zavádza faktor RUSE. Oplatí sa tam, kde sa komponent skutočne použije viackrát.

---

## 9. Príklady z praxe (zhrnutie pre otázku)

> [!example] Čo môžeš spomenúť ako „príklad z praxe“
>
> - **Voľba ŽC:** kritická infraštruktúra → nie Researcher; malá utilita s jasným zadaním → vodopád; produkt s nejasným zadaním a požiadavkou na rýchle dodanie → Scrum.
> - **UP fázy:** vývoj informačného systému cez Inception → Elaboration (baseline architektúry) → Construction → Transition (release).
> - **Scrum:** dvojtýždňové sprinty, Planning Poker na odhad user stories, demo zákazníkovi na konci sprintu.
> - **Odhady:** FI MU 2005 – 7 študentských projektov (C/C++/Java/Delphi), porovnanie FPA vs. COCOMO; vplyv voľby jazyka na odhad.
> - **Veľkosti aplikácií:** rezervácia leteniek ~25 000 FP, Windows 95 ~85 000 FP.
> - **Cena chýb:** „keby 99,9 % funkcií bolo správne“ → tisíce chybných lekárskych predpisov/hodinu, havárie letov – ilustrácia, prečo 99,9 % nestačí.
> - **Údržba:** zmena zákona (DPH, GDPR) vynúti adaptívnu údržbu IS; opakované change requesty zvyšujú entropiu (Lehman) → časom prepis.
> - **Prevádzka:** prechod projektového výstupu do ITIL Service Operation (incident management, SLA).
> - **Neúspešné projekty:** Standish CHAOS report – veľká časť IT projektov „s výhradami“ alebo neúspešných.

---

## 10. Rýchle opakovanie pred skúškou (cheat-sheet)

- **4 aktivity vývoja:** špecifikácia · vývoj · validácia · evolúcia.
- **Modely ŽC:** vodopád · inkrementálny · prototyp · researcher · špirála (Boehm) · iteratívny.
- **Prediktívny vs. agilný:** procesy/fixný rozsah/plán vopred (UP) × ľudia/meniaci sa rozsah/min. plánovanie (Scrum).
- **UP 4 heslá:** iteratívny & inkrementálny · risk-driven · architecture-centric · use-case driven.
- **UP fázy:** Inception → Elaboration → Construction → Transition (míľniky: LCO, LCA, IOC, Release).
- **UP 6 workflows:** Business Modelling · Requirements · Analysis & Design · Implementation · Test · Deployment.
- **Agile manifest:** ľudia > procesy · funkčný SW > dokumentácia · spolupráca > zmluva · zmena > plán.
- **Agile črty:** krátke iterácie · komunikácia so zákazníkom · priebežné automatizované testy.
- **Metodiky:** XP · FDD · Scrum · TDD.
- **Scrum 3-3-5:** 3 roly (PO, SM, Dev) · 3 artefakty (Product/Sprint Backlog, Increment) · 5 udalostí (Planning, Sprint, Daily, Review, Retrospective).
- **Prevádzka:** ITIL 5 fáz (Strategy, Design, Transition, Operation, CSI).
- **Údržba:** korektívna/adaptívna/perfektívna; Lehmanove zákony; najdrahšia fáza.
- **Reuse:** McCall faktor · COCOMO II RUSE · out-of-box produkty.
- **Odhady:** SW fyzika (Putnam) · COCOMO (módy + 15 driverov) · COCOMO II · FPA (EI/EO/EQ/ILF/EIF).
- **Kvalita:** McCall · CMM (5 úrovní) · ISO 9001.
- **Chyby:** cena opravy rastie s fázou (návrh 1 → prevádzka 60–100); inšpekcia = najlacnejšia prevencia; testovanie dokazuje prítomnosť, nie neprítomnosť chýb.
- **Brooksov zákon:** pridanie ľudí do oneskoreného projektu zvyšuje oneskorenie.

---

## 11. Q&A – reálne otázky komisie (PA017)

> [!info] Zdroj
> Zostavené z protokolov obhajob **2016–2026** (súbor _SSZ/SSME – okruhy členov komisie_). Nižšie sú len otázky, ktoré reálne padli k softvérovému inžinierstvu, zoskupené podľa podotázok + modelové odpovede opreté o poznámky a materiály PA017. Táto sekcia zhrňuje, čo reálne padá na komisii, a odkazuje na detaily vyššie.

### Kto skúša a na čo sa fixuje

> [!tip] Profily skúšajúcich (PA017)
>
> - **Ráček** – hlavný skúšajúci okruhu. Skoro každý rok chce **metriky** (klasifikácia procesné/produktové/zdrojové), **cyklomatickú zložitosť**, **funkčné body** (čo konkrétne sú EI/EO/EQ/ILF/EIF – _neznáša abstraktné „niečo, nejaké dáta“_), **COCOMO/COCOMO II** do hĺbky (módy, modely, vzorce), **kvalitu SW** a **testovanie**. Hovorí: _„podstatou nie je memorovanie, ale schopnosť vysvetliť podstatu a kontext a nadviazať na praktickú skúsenosť.“_
> - **Ošlejšek** – chce **ITIL**: 5 fáz, čo sa v každej deje, kľúčové procesy, príklad z každej „knihy“. Ide dosť do hĺbky.
> - **Plhák / Spurný / Oujezský / Vojnar (2024–2026)** – skôr základy a **praktické mapovanie na diplomovku**: prediktívny vs. agilný, fázy ŽC, UP, Scrum, druhy testov. Milí, navádzajú.
> - **Ročkai (2026)** – formálne metódy/verifikácia: čo je verifikácia × testovanie, _môžeme zaručiť bezchybný program?_, ako inak verifikovať než testovaním, coverage.

> [!warning] Známe chytáky (padli opakovane)
>
> - **UP fázy ≠ iterácie:** Inception/Elaboration/Construction/Transition pokrývajú **celý projekt**, každá sa skladá z 1+ iterácií. _(Ošlejšek 2026, Ráček 2020)_ – viď sekciu 3.
> - **Agile – čo je pevné a čo premenlivé:** pevný je **deadline a peniaze**, premenlivá je **funkcionalita**. _(Ošlejšek 2026)_
> - **Backlog v Scrume** spravuje **Product Owner**. _(Ráček 2022)_
> - **FP komponenty** opisuj konkrétne (EI = formulár na zadanie objednávky…), nie „nejaké dáta“. _(Ráček 2019)_
> - **Cyklomatická zložitosť** – vedieť **vzorec** aj hranicu, odkedy je to „zlé“ (klasicky **V(G) > 10**). _(Spurný 2024)_

---

### 1. Životný cyklus a fázy vývoja

**Otázka (Ráček 2017, Plhák 2024/2026, Spurný 2026): Typy modelov životného cyklu – kedy ktorý zvolíš a prečo? Popíš jednotlivé fázy vývoja.**

- Fázy (spoločné všetkým modelom): **analýza/požiadavky → návrh → implementácia → testovanie → nasadenie/prevádzka**. Modely sa líšia tým, či a ako projekt delia na menšie časti → iný spôsob riadenia.
- Voľba podľa typu projektu:
    - **Vodopád** – malý projekt, **veľmi jasné a stabilné požiadavky**.
    - **Iteratívny** – veľký projekt s relatívne jasnými požiadavkami.
    - **Inkrementálny** – chceme dodávať po častiach, skorá spätná väzba, distribúcia nákladov.
    - **Prototyp** – menší projekt s **nejasnými požiadavkami** (prototyp sa po analýze zahodí).
    - **Špirála** – dôraz na **analýzu rizík**, práca v cykloch.
    - **Researcher** – všeobecné/biznis zadanie, experiment; _nevhodné pre kritickú infraštruktúru_ (nedá sa riadiť, nie je dokumentácia, riešitelia nenahraditeľní).
- Praktická pointa pre Spurného: vedieť **namapovať fázy na vlastnú diplomovku** a uviesť **typy požiadaviek** (funkčné × nefunkčné) s príkladmi.

**Otázka (Spurný 2026): Typy požiadaviek.**

- **Funkčné** (čo systém robí) × **nefunkčné** (výkon, bezpečnosť, použiteľnosť, spoľahlivosť). Zachytenie: zaujíma nás **čo** a **prečo**, nie **ako**; rozlišuj, čo klient _hovorí_ a čo _potrebuje_.

---

### 2. Prediktívny vs. agilný + metodiky

**Otázka (mnoho skúšajúcich – Plhák, Oujezský „Waterfall a agile“, Ošlejšek 2026): Čo je prediktívny a čo agilný vývoj, ako sa líšia?**

- **Prediktívny (RUP):** rigidný, **dôraz na procesy**, fixný rozsah/požiadavky, plánovanie vopred, plná kontrola; pevné sú požiadavky, premenlivé čas/zdroje.
- **Agilný (Scrum):** flexibilný, **dôraz na ľudí**, požiadavky sa menia, minimálne plánovanie vopred; **pevný deadline + peniaze, premenlivá funkcionalita**.
- Príklady agilných metodík: **XP, Scrum** (+ FDD, TDD – viď sekciu 4).

**Otázka (Ráček 2022): Základné atribúty agilného vývoja.**

- Manifest (chce počuť hlavne): **working software over comprehensive documentation** a **individuals & interactions / communication over processes**; + reakcia na zmenu > plán, spolupráca so zákazníkom > zmluva.
- Spoločné črty: krátke iterácie, komunikácia so zákazníkom, priebežné automatizované testovanie.

> [!example] Chyták (Ráček 2022): Ako naceniť SW pri agilnom vývoji?
> Žiadaná odpoveď: **jadro systému** naceň klasicky (fixed-price podľa presnej dokumentácie a kalkulácie vopred – nech zákazník vie, do čoho ide), a na **priebežne agilne dodávanú funkcionalitu** pridaj **tarifu podľa veľkosti tímu, ktorý šprintuje** (Time & Material).

---

### 3. UP / RUP

**Otázka (Ráček 2020, Ošlejšek 2026): Popíš UP diagram (stĺpce/riadky), fázy, UML diagramy, napasuj iteratívny a inkrementálny prístup.**

- **Stĺpce** = časová os = 4 fázy (Inception, Elaboration, Construction, Transition), každá z 1+ iterácií.
- **Riadky** = disciplíny/workflows (Business Modeling, Requirements, Analysis & Design, Implementation, Test, Deployment + podporné: Config & Change Mgmt, Project Mgmt, Environment).
- **Vlnky (humps)** = intenzita úsilia danej disciplíny v čase (Requirements vysoko v Inception, Implementation vysoko v Construction).
- **Iteratívny** = každá iterácia prechádza všetkými disciplínami, produkt sa evolučne spresňuje (maliar skicuje celé plátno). **Inkrementálny** = výstup iterácie je spustiteľný, otestovaný prírastok (dom po izbách). UP je oboje zároveň.
- UML podľa workflow: Business → activity; Requirements → use case; Analysis & Design → sequence + class; Implementation → class + component; Deployment → deployment diagram.

**Otázka (Ráček 2017): Presné názvy etáp + míľniky.**

- Inception → **Lifecycle Objectives** · Elaboration → **Lifecycle Architecture** (baseline) · Construction → **Initial Operational Capability** · Transition → **Product Release**.
- **RUP** = komerčná konkretizácia všeobecného rámca **UP** (pridáva roly, postupy).

---

### 4. SCRUM

**Otázka (Ráček 2022, Ošlejšek 2026, Spurný 2026, Bühnová): Popíš Scrum – roly, artefakty, udalosti. Kto má backlog?**

- **Roly:** Product Owner (spravuje **Product Backlog**, priority, zastupuje stakeholderov), Scrum Master (dodržiavanie procesu, odstraňuje prekážky), tím vývojárov (3–9, samoorganizujúci sa, sebestačný).
- **Artefakty:** Product Backlog (user stories) · Sprint Backlog (výber do sprintu, rozpad na tasky) · Product Increment (použiteľný prírastok podľa Definition of Done).
- **Udalosti:** Sprint (≤ 1 mesiac, rovnako dlhé) · Sprint Planning · Daily Scrum (15 min) · Sprint Review (demo + úprava backlogu) · Sprint Retrospective (zlepšenie procesu).
- **Backlog spravuje Product Owner.** Odhady cez **Planning Poker** (story points, Fibonacci), tempo = **team velocity**, sledované v **burndown charte**.
- Iteratívny vs. iteračný/inkrementálny: vedieť to povedať rovnako ako pri UP (Ošlejšek sa pýta aj tu).

---

### 5. Kvalita SW

**Otázka (Ráček 2018: trojuholník kvality, ako merať, metrika udržiavateľnosti; Bühnová 2023).**

> [!note] Detaily k téme sú vyššie v sekcii 2.8.

- **Kvalita** (IEEE): miera, do akej systém spĺňa špecifikované požiadavky a očakávania používateľa.
- **Trojuholník kvality** = trojimperatív **čas × cena × rozsah** (kvalita je vnútri – je to to, čo obetuješ, keď pritiahneš ostatné vrcholy).
- **Faktory kvality (McCall):** korektnosť, spoľahlivosť, efektivita, použiteľnosť, **udržiavateľnosť**, flexibilita, testovateľnosť, prenositeľnosť, **znovupoužiteľnosť**…
- **Ako merať:** priamo merateľné (#chýb/KLOC, MTBF) × nepriamo (udržiavateľnosť, použiteľnosť).
- **Príklad metriky udržiavateľnosti:** **MTTC** (mean time to change), počet modulov zasiahnutých zmenou, alebo **cyklomatická zložitosť** ako proxy (vyššia zložitosť → horšie sa udržiava).
- Vyspelosť výroby: **CMM** (5 úrovní: Počiatočný → Opakovateľný → Definovaný → Riadený → Optimalizujúci), **ISO 9001**.

**Otázka (Ráček 2020): Ako klasifikujeme chyby?**

- **Podľa závažnosti (severity):** kritická / veľká / malá (blokuje × obmedzuje × kozmetická).
- **Ortogonálna klasifikácia defektov – ODC (IBM):** typ defektu sa asociuje s vývojovou etapou (umožní spätne spoznať, v ktorej fáze vznikla väčšina chýb).
- Pojmy: **omyl (error, človek) → defekt/chyba (fault, v programe) → porucha (failure, prejav za behu)**.

---

### 6. Testovanie

**Otázka (Ráček 2018/2021, Spurný 2024/2026, Vojnar 2026, Plhák 2026, Ročkai 2026).**

- **V-model:** Požiadavky/Use Case ↔ **akceptačné** testy · Architektúra ↔ **systémové** · Návrh komponentov ↔ **integračné** · Implementácia ↔ **jednotkové**.
- **Kto robí čo:** unit = vývojári · integračné = vývojári/test tím · systémové = test tím (aj nefunkčné požiadavky) · **akceptačné = zákazník** (validácia).
- **Verifikácia × validácia:** verifikácia = „robíme veci správne“ (proti špecifikácii/štruktúre) × validácia = „robíme správne veci“ (proti potrebám používateľa).
- **White-box** (štruktúra, pokrytie ciest) × **black-box** (funkcia podľa špecifikácie).
- **Integračné postupy:** **zhora nadol** (stuby) × **zdola nahor** (drivery) × sandwich/big-bang.
- **Kompletné × selektívne testovanie:** úplné testy nie sú realizovateľné (kombinatorická explózia) → testuje sa vzorka.
- **Ďalšie druhy** (Vojnar 2026): **regresné** (po zmene pustiť celú sadu), **smoke** (základná funkčnosť po builde), **sanity**, **fuzzing** (náhodné/neočakávané vstupy).
- **Code/flow coverage** (Lexa 2024, Ročkai 2026): % pokrytia príkazov/vetiev/ciest testami.
- _„Testovanie dokazuje prítomnosť chýb, nie ich neprítomnosť“_ → **bezchybný program nemožno zaručiť**; inak než testovaním verifikujeme **statickou analýzou, inšpekciou/recenziou, formálnymi metódami** (Ročkai).

---

### 7. Metriky

**Otázka (Ráček 2019/2020/2021 – opakovane!): Klasifikácia metrík + príklady, LOC, cyklomatická zložitosť.**

> [!note] Detaily vyššie v sekcii 2. Ráček chce metriky skoro zakaždým.

- **Klasifikácia (chce počuť presne tieto 3 + príklady):**
    - **Procesné** – o procese vývoja: prácnosť, doba, počet nájdených defektov na fázu, produktivita.
    - **Produktové** – o produkte: **LOC**, **cyklomatická zložitosť**, **funkčné body**, počet defektov.
    - **Zdrojové** – o zdrojoch: skúsenosť tímu, cena, výkon HW.
- **LOC – klady/zápory:** + jednoduché, ľahko automaticky spočítateľné; − **závislé od jazyka a programátora**, nemeria zložitosť, nedá sa zmerať skoro, motivuje písať dlhší kód.
- **Cyklomatická zložitosť V(G):** `V(G) = hrany − uzly + 2` (= počet rozhodnutí + 1 = počet nezávislých ciest = počet oblastí grafu). Na čo: white-box testy (koľko nezávislých ciest = min. počet test. prípadov) a ako miera zložitosti/udržiavateľnosti. **Hranica:** klasicky **V(G) > 10 = príliš zložité.**
- **Iná metrika založená na zložitosti** (Ráček 2021): **Halstead** (z počtu operátorov/operandov → objem, obťažnosť, prácnosť).

---

### 8. Funkčné body (FP)

**Otázka (Ráček 2019/2021): Na čo sú FP, ako sa počítajú, ich typy. Čo konkrétne reprezentujú EI/EO/EQ/ILF/EIF?**

> [!note] Detaily vyššie v sekcii 2.7. Ráček ich miluje – hovor konkrétne.

- **Na čo:** metrika veľkosti **z pohľadu funkcií a dát aplikácie, nezávislá od jazyka** (na rozdiel od LOC) → odhad veľkosti/prácnosti už z návrhu.
- **5 typov (s konkrétnym príkladom!):**
    - **EI** (External Input) – vstup meniaci dáta, napr. _formulár „pridať objednávku“_.
    - **EO** (External Output) – výstup s výpočtom, napr. _mesačný report tržieb_.
    - **EQ** (External Inquiry) – dopyt bez výpočtu (vstup + výstup), napr. _vyhľadanie zákazníka podľa ID_.
    - **ILF** (Internal Logical File) – interne udržiavané dáta, napr. _tabuľka objednávok_.
    - **EIF** (External Interface File) – dáta čítané z cudzieho systému, napr. _číselník mien z externej služby_.
- **Výpočet:** každú položku klasifikuj (nízka/priemerná/vysoká) podľa matice DET×FTR/RET → vynásob váhou → súčet = neupravené FP; potom `FP = [0,65 + 0,01·Σ(14 charakteristík)] × neupravené FP`.
- **Príklady zo 14 charakteristík:** distribuované spracovanie, výkon, znovupoužiteľnosť, jednoduchosť inštalácie/zmien…

---

### 9. Odhadovanie úsilia – COCOMO

**Otázka (Ráček 2021/2023): Aké máme spôsoby odhadovania a kedy ich použiť? COCOMO/COCOMO II do hĺbky.**

> [!note] Detaily vyššie v sekciách 2.5 a 2.6. Ráček chce vzorce a módy.

- **Spôsoby a kedy:** **expertný posudok** (skúsenosť, rýchle), **analógia** (podobný hotový projekt), **dekompozícia/WBS + PERT**, **algoritmické modely (COCOMO)**, **funkčné body** (skoro, z návrhu).
- **COCOMO** (Boehm 1981): cena priamo závisí od veľkosti (KSLOC). `E = a·KSLOC^b`, `T = c·E^d`.
    - **3 úrovne detailu:** základná / stredná / pokročilá.
    - **3 vývojové módy:** **organický** (malé, <50 KSLOC, jasné požiadavky), **semidetached** (stredné, <300 KSLOC), **embedded** (veľké, RT, tesné obmedzenia).
    - **15 cost drivers** (Fc) – atribúty produktu/HW/tímu/projektu (RELY, CPLX, ACAP, TOOL…), `E = Fc·En`.
- **COCOMO II** (1995): **3 modely podľa etapy** – Application Composition / Early Design / Post-Architecture; veľkosť v KSLOC/UFP; **scale factors** riadené aj vyspelosťou procesu (CMM); nový faktor **RUSE** (znovupoužiteľnosť).
- _Kedy ktorý:_ čím ranejšia fáza a menej informácií, tým hrubší model (Early Design); po špecifikácii architektúry Post-Architecture.

---

### 10. Inšpekcia / kontrola počas vývoja

**Otázka (Ráček 2018): Ako prebieha komisionálna kontrola počas vývoja, kto sa zúčastňuje, na čo sa zameriava?**

> [!note] = **inšpekcia/recenzia**. Detaily vyššie v sekcii 2.10.

- Rebríček formálnosti: prehliadka (walkthrough) → recenzia → **inšpekcia** (najformálnejšia, najúčinnejšia).
- **Tím:** moderátor · zapisovateľ · autor · recenzenti/inšpektori.
- **Zameranie:** hľadá sa **defekt, nerieši sa** (neopravuje na mieste); **skúma sa produkt, nie tvorca**; pokojný tón, otázky namiesto obvinení; výsledky sa zaznamenajú.
- **Prečo skoro:** relatívna cena opravy defektu rastie s fázou – **návrh 1 → kódovanie 1,5 → testy 3 → systémové testy 10 → prevádzka 60–100**. Inšpekcia v raných fázach = najväčšia úspora.

---

### 11. Nasadenie, prevádzka a ITIL

**Otázka (Ošlejšek skoro každý rok, Bühnová, Pitner, Batko, Dohnal): Čo je IT služba? Popíš ITIL – 5 fáz, čo sa v každej deje, kľúčové procesy a príklad. Kto je zodpovedný?**

> [!note] Detaily k ITIL vyššie v sekcii 6. Je to najčastejšia otázka „prevádzkovej“ časti naprieč rokmi.

- **Služba:** prostriedok dodávania hodnoty zákazníkovi (uľahčí výstup, ktorý chce) **bez toho, aby vlastnil náklady a riziká**.
- **ITIL** = best practices na **správu IT služieb (ITSM)**; rieši _„čo je pred IT projektom a po ňom“_ – výstup projektu sa stáva službou, ktorú treba ďalej spravovať.
- **5 fáz životného cyklu služby** (+ príklad procesu z každej):
    1. **Service Strategy** – stratégia a hodnota služby (proces: _Financial / Demand management_).
    2. **Service Design** – návrh služby a **SLA** (proces: **Service Level Management** – kvalitatívne aj kvantitatívne požiadavky; + Capacity, Availability).
    3. **Service Transition** – uvedenie do prevádzky = **sem patrí nasadenie** (proces: _Change management, Release & Deployment, Configuration/CMDB_).
    4. **Service Operation** – bežná prevádzka (proces: **Incident management**, Problem, Event, Access).
    5. **Continual Service Improvement** – priebežné zlepšovanie (7-step improvement).
- **Zodpovednosť** (Bühnová): za jednotlivé fázy zodpovedajú rôzne roly/útvary – stratégiu vedenie/service owner, prevádzku service desk/operations tím atď.

**Otázka (praktická časť nasadenia):** otestovať v prostredí blízkom produkčnému, **logovanie + monitoring + spätná väzba**, príprava prostredia (dá sa automatizovať PaaS/Kubernetes), kontrola (často zastaranej) dokumentácie, **školenie používateľov**, prípadne customizácia (drž ako „príklad z praxe“).

---

### 12. Údržba a znovupoužiteľnosť

**Otázka (Plhák 2024: „udržateľnosť + znovupoužiteľnosť“).**

- **Údržba** = modifikácia po odovzdaní zákazníkovi. **Typy:** **korektívna** (chyby), **adaptívna** (zmena prostredia/OS/HW, **zmena zákonov**, tretie strany), **perfektívna** (vylepšenia na žiadosť), preventívna.
- **Lehmanove zákony:** _trvalá zmena_ · _rastúca zložitosť (entropia)_ – opakované zmeny ničia štruktúru, časom sa oplatí prepísať · _samoregulácia_ · _invariantná pracovná rýchlosť_ · _zachovanie známosti_.
- **Cena:** dobre premyslená štruktúra → drahšia implementácia, ale návratnosť v prevádzke; **údržba je zvyčajne najdrahšia fáza ŽC**.
- **Znovupoužiteľnosť:** faktor kvality (McCall); formy = knižnice/komponenty, frameworky, **COTS / krabicový (out-of-box) SW**, znovupoužitie architektúry; v odhadoch **RUSE (COCOMO II)** + asimilácia cudzieho modulu (AA, SU). Pointa: **reuse nie je zadarmo** – všeobecný komponent je drahší na návrh, oplatí sa pri viacerých použitiach.

---

### Mini-checklist pred vstupom ku komisii

- [ ] **Metriky:** procesné / produktové / zdrojové + príklad ku každej _(Ráček)_
- [ ] **Cyklomatická zložitosť:** vzorec `E−N+2`, na čo, hranica >10 _(Ráček, Spurný)_
- [ ] **FP:** EI/EO/EQ/ILF/EIF + konkrétny príklad ku každému _(Ráček)_
- [ ] **COCOMO:** 3 módy, vzorec, COCOMO II 3 modely _(Ráček)_
- [ ] **Kvalita:** trojuholník, McCall, metrika udržiavateľnosti, klasifikácia chýb (severity + ODC) _(Ráček)_
- [ ] **Testovanie:** V-model, kto robí čo, verifikácia×validácia, white/black box, integrácia zhora/zdola, regresné/smoke/fuzzing _(Ráček, Vojnar, Ročkai)_
- [ ] **Inšpekcia:** tím, „produkt, nie tvorca“, cena chýb po fázach _(Ráček)_
- [ ] **ITIL:** 5 fáz + proces + príklad z každej _(Ošlejšek)_
- [ ] **Údržba:** typy + Lehman; **Reuse:** RUSE, COTS, „nie je zadarmo“ _(Plhák)_
- [ ] **Chytáky:** UP fázy = celý projekt; agile pevné = čas + peniaze; backlog = PO; agile nacenenie = fixed core + T&M tarifa

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **COCOMO, semidetached:** poznámky uvádzajú d=0.3. Boehmova základná tabuľka má pre tento mód d = 0,35 (organický 0,38, embedded 0,32), takže ide zrejme o zaokrúhlenie alebo preklep.
> - **V-model:** tu sa architektúra páruje so systémovými testami a návrh komponentov s integračnými. Kapitola 1 páruje high-level návrh s integračnými a detailný návrh s unit testami. Obe schémy sa používajú, pred komisiou sa drž jednej.
> - **Komunikácia v tíme:** N(N−1)/2 je rádovo N², presnejšie približne N²/2.
> - **ITIL:** 5 fáz zodpovedá ITIL v3. ITIL 4 (2019) je postavený inak, ale poznámky aj otázky komisie vychádzajú z v3.
