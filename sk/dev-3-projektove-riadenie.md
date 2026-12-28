# DEV 3 Projektové riadenie

> [!abstract] Zadanie otázky
> **Plánovanie, riadenie rizík, rola modelov v projektovom riadení. Ganttove diagramy, sieťová analýza, metóda kritickej cesty (CPM), Program Evaluation and Review Technique (PERT). Medzinárodné štandardy a metodiky projektového riadenia (PMI Project Management Body of Knowledge, PRINCE 2). Príklady z praxe pre všetko vyššie uvedené.**

> [!tip] Na čo sa komisia reálne pýta (zhrnutie z protokolov)
>
> - **CPM a PERT** – jednoznačne najčastejšie. Nakresliť sieťový diagram (väčšinou AON), spočítať kritickú cestu (dopredný + spätný prechod), určiť rezervy (float). Vedieť to **na tabuli**.
> - **Typy väzieb FS / FF / SS / SF** + príklady a ako ovplyvňujú časy. Ráček rád zadáva aj iné väzby než klasické Finish-to-Start.
> - **Vzorec PERT** `te = (o + 4m + p)/6` a na čo slúži (odhad doby trvania).
> - **WBS** – čo to je, čo je _work package_, že **MD je jednotka úsilia, nie času**.
> - **Gantt** – čo je na osiach, čím sa dá obohatiť, prevod Gantt ↔ CPM.
> - **Riadenie rizík** – 3 dimenzie dopadu (čas/rozpočet/scope), identifikácia, hodnotenie (pravdepodobnosť × dopad), 4 stratégie reakcie, risk register.
> - **Štandardy** – rozdiely PRINCE2 vs. PMBOK vs. IPMA; rozdiel projekt/program/portfólio, projekt vs. produkt.
> - **PPP** = Project, Programme, Portfolio.

---

## 1. Základy projektového riadenia

### 1.1 Čo je projekt

Definície sa v jednotlivých štandardoch mierne líšia, ale jadro je rovnaké:

- **PMI PMBOK:** _dočasné úsilie podniknuté s cieľom vytvoriť unikátny produkt, službu alebo výsledok._
- **PRINCE2:** _dočasná organizácia vytvorená s cieľom dodať jeden či viac produktov podľa dohodnutého business case._
- **IPMA ICB:** _unikátne, dočasné, multidisciplinárne a organizované úsilie realizovať dohodnuté výstupy v rámci preddefinovaných požiadaviek a obmedzení._

### 1.2 Štyri hlavné charakteristiky projektu

|Charakteristika|Význam|
|---|---|
|**Temporary (dočasný)**|Má definovaný začiatok a koniec, má životný cyklus.|
|**Change-driving (prináša zmenu)**|Dodáva _hodnotu_ (value) v prospech _stakeholderov_; opodstatnenie je v _business case_.|
|**Uncertain (neistý)**|Nesie riziká (deadliny, zmena, niečo robíme prvýkrát).|
|**Unique (unikátny)**|Nie je rutina; unikátna kombinácia požiadaviek, výstupov, tímu, času…|

> [!note] Kľúčové definície
>
> - **Value (hodnota):** kvantifikovateľný prínos, ktorý projekt dodáva.
> - **Business case:** informácie určujúce, či sa projekt oplatí robiť.
> - **Stakeholder:** ktokoľvek, kto môže projekt ovplyvniť alebo ním byť ovplyvnený (vedenie, používatelia, zákazníci, dodávatelia…).
> - **Project risk:** neistá udalosť/podmienka, ktorá môže ovplyvniť dosiahnutie cieľov.

### 1.3 Projekt vs. proces

|Projekt|Proces|
|---|---|
|Unikátny, prebehne len raz|Opakovaný, mnoho inštancií|
|Naplánovaný (scheduled)|Riadený udalosťami (event-driven)|
|Riadiť = držať veci „on track“|Riadiť = robiť veci lepšie a rýchlejšie|
|Vizualizácia: **Ganttov diagram**|Vizualizácia: **flow chart (vývojový diagram)**|

Projekt obsahuje opakovateľné prvky = procesy (napr. _Define scope_, _Create WBS_, _Create project plan_). Projekt je v podstate unikátna množina procesov.

### 1.4 PPP – Portfólio · Program · Projekt

> [!important] Často sa pýtajú na rozdiel!
>
> - **Projekt** – dočasné úsilie na vytvorenie unikátneho výstupu.
> - **Program** – dočasná množina **navzájom závislých** projektov riadená ako celok na dosiahnutie spoločných cieľov (rieši konflikty a obmedzenia medzi projektmi, rozdeľuje scope do projektov, riadi riziká programu).
> - **Portfólio** – **trvalá** (ongoing) množina projektov a programov riadená ako skupina na dosiahnutie **strategických cieľov** (pridáva hodnotu biznisu, monitoruje výkonnosť, prioritizuje a vyberá projekty/programy).

**Príklad:** Portfólio „IT projekty a služby“ → program „SW development“ + program „IT maintenance“ → projekty „Nový ERP“, „Web pre HR“, „Virtualizácia serverov“, „Výmena siete“.

### 1.5 Čo je projektové riadenie

_Aplikácia znalostí, zručností, nástrojov a techník na aktivity projektu s cieľom splniť požiadavky projektu_ (PMBOK). Zahŕňa plánovanie, delegovanie, monitoring a kontrolu všetkých aspektov + motiváciu ľudí.

### 1.6 Trojimperatív (triple constraint) – „PICK TWO“

Trojuholník **Time – Cost – Scope** definuje hranice projektu. Za ich vyváženie zodpovedá projektový manažér. Zmenšenie jednej strany zvyšuje tlak na zvyšné dve.

- **Fast + Cheap** → nebude to dobré
- **Good + Cheap** → nebude to rýchle
- **Good + Fast** → nebude to lacné

> [!tip] Spurný sa pýta priamo na „Price – Scope – Time“
> Kvalita (Quality) sa zvykne uvádzať ako stred/štvrtý rozmer.

---

## 2. Plánovanie projektu

Plánovanie odpovedá na otázky **WHAT, WHEN, WHO a HOW MUCH** celého projektu. Postup tvorby plánu (Project Plan):

1. **Vytvoriť WBS** (Work Breakdown Structure) a určiť _work packages_.
2. **Spočítať odhady úsilia a nákladov** work packages (napr. pomocou PERT).
3. **Definovať aktivity** – ich závislosti, počiatočné/koncové dátumy, zodpovednosti.
4. **Vytvoriť harmonogram** (Gantt alebo sieťový diagram) s míľnikmi a fázami.

### 2.1 WBS – Work Breakdown Structure

> [!important] WBS = hierarchický rozklad všetkej práce, ktorú treba v projekte urobiť
> Základ (foundation) pre harmonogram.

- Forma: diagram alebo hierarchický zoznam výstupov a aktivít.
- Postup: vyjsť z _Product Specification_ → určiť hlavné výstupy (systémy, subsystémy, komponenty) → rozložiť na work packages.
- **Pravidlá WBS:**
    - Každá dekomponovaná úroveň musí tvoriť **100 %** nadradenej úrovne (pravidlo 100 %).
    - Prvky na danej úrovni sa **vzájomne vylučujú** (mutually exclusive).
    - Každý work package by mal zodpovedať reportovaciemu obdobiu.

**Work package** = úloha na najnižšej úrovni WBS:

- Dá sa odhadnúť (čas, náklady).
- Nemá zmysel ju ďalej deliť.
- Produkuje merateľný výstup.
- Tvorí unikátny balík práce.

> [!warning] MD = Man-Day = jednotka **úsilia (effort)**, NIE času!
> Komisia (Ráček 2026) to explicitne testuje. 10 MD neznamená 10 pracovných dní – záleží na tom, koľko ľudí a na aký úväzok na úlohe pracuje.

![wbs|524](../claude/img/wbs.avif)

### 2.2 Odhad úsilia a nákladov

- Z odhadu PERT (te) → prepočet na _Effort per wage level_ (analytik, dizajnér, architekt…) → _Expected duration_ v pracovných dňoch.
- **Estimated effort (MD) ≠ počet pracovných dní potrebných na dokončenie** – musíme zohľadniť počet členov tímu na úlohe a ich denné vyťaženie (full-time/half-time).
- Ďalšie techniky odhadu (z praxe / ďalších prednášok): expertný odhad, analógia, odhad zhora nadol a zdola nahor, **COCOMO / COCOMO II**, **Function Points (FP)**, **Putnamova rovnica** (viaže produktivitu, prácnosť a dĺžku projektu).

### 2.3 Definovanie aktivít a závislostí

- Závislosti pomocou **PDM (Precedence Diagramming Method)**.
- Počiatočné a koncové dátumy.

### 2.4 Priradenie zdrojov a zodpovedností – RACI / Resource Assignment Matrix

Matica prepája work packages (aktivity) s členmi tímu.

> [!note] RACI chart
>
> - **R = Responsible** – kto prácu vykonáva
> - **A = Accountable** – vlastník/schvaľovateľ, **vždy práve jedna osoba**
> - **C = Consulted** – poskytuje vstup
> - **I = Informed** – musí byť informovaný

---

## 3. Ganttove diagramy

> [!important] Ganttov diagram = harmonogramový model zobrazujúci plánované aktivity (úlohy) ako **pruhy (bary)** so začiatkom a koncom
>
> - **Aktivity → zvislá os**
> - **Dátum/čas → vodorovná os**

Dá sa obohatiť o:

- **Míľniky (milestones)** – významné výstupy (zobrazované ako kosoštvorce/body).
- **Zdroje** (kto čo robí).
- **Postup (progress)** plnenia.
- **Väzby PDM** (šípky medzi pruhmi).
- **Zvýraznenie kritickej cesty** (typicky červenou) a zobrazenie **rezervy (slack/float)**.

Gantt je najlepší nástroj na vizualizáciu **projektu** (na rozdiel od procesu = flow chart).

![gantt](../claude/img/gantt.webp)

---

## 4. Sieťová analýza (network analysis) a typy väzieb

Sieťový diagram zobrazuje aktivity ako sekvenciu uzlov prepojených logickými vzťahmi. Slúži na výpočet kritickej cesty, rezerv a celkovej doby trvania projektu.

### 4.1 Dve notácie: AON vs. AOA

| |**AON** (Activity-on-Node)|**AOA** (Activity-on-Arrow)|
|---|---|---|
|Aktivita|v **uzle**|na **hrane/šípke**|
|Uzly|aktivity|udalosti/míľniky|
|Použitie|dnes prevažuje, používa PDM|staršia, vyžaduje „dummy“ aktivity|
|Výhoda|ľahko čitateľná, podporuje všetky typy väzieb|**dobre zobrazuje míľniky priamo v uzloch** (zmieňuje Ráček)|

> [!tip] Komisia (Ráček 2016)
> „AOA má výhodu, že sa v ňom dobre zobrazuje milestone práve v tých Node-och.“

### 4.2 Typy väzieb (PDM – Precedence Diagramming Method)

> [!important] Komisia sa pýta VEĽMI často – poznať všetky 4 + príklad!
>
> - **FS (Finish-to-Start)** – nasledovník nemôže _začať_, kým predchodca neskončí. _Najčastejšia._ Pr.: ceremoniál nemôže začať, kým neskončia preteky.
> - **FF (Finish-to-Finish)** – nasledovník nemôže _skončiť_, kým predchodca neskončí. Pr.: editáciu dokumentu nemožno dokončiť skôr, než je dokončené jeho písanie.
> - **SS (Start-to-Start)** – nasledovník nemôže _začať_, kým predchodca nezačal. Pr.: zarovnávanie betónu nemôže začať skôr, než sa začne liatie základov.
> - **SF (Start-to-Finish)** – nasledovník nemôže _skončiť_, kým predchodca nezačal. **Veľmi vzácna.**

Zmena typu väzby mení výpočet časov v sieti (Ráček rád zadá napr. prepočet kritickej cesty pri zmene FS → SS).

---

## 5. Metóda kritickej cesty (CPM – Critical Path Method)

> [!important] Definícia
> **ČO:** metóda na určenie **najdlhšieho reťazca závislých aktivít** v harmonograme.
> **PREČO:** zistiť, ktoré aktivity sú **kritické** (musia byť dokončené včas) a ktoré možno oneskoriť bez predĺženia projektu.
> **Komponenty:** zoznam aktivít (WP), závislosti (PDM), logický začiatok a koniec.

### 5.1 Čo potrebujeme vedieť o aktivite

- **Dobu trvania (DUR)**
- **Závislosti** (predchodcovia/nasledovníci)
- Logické body **start a end**

### 5.2 Algoritmus – dopredný a spätný prechod

Každý uzol obsahuje tieto hodnoty:

```
┌──────┬───────┬──────┐
│  ES  │  DUR  │  EF  │   ES = Earliest Start (najskorší začiatok)
├──────┼───────┼──────┤   EF = Earliest Finish = ES + DUR
│  LS  │  TF   │  LF  │   LS = Latest Start = LF − DUR
└──────┴───────┴──────┘   LF = Latest Finish (najneskorší koniec)
```

**1) Dopredný prechod (forward pass)** – počíta ES a EF zľava doprava:

- ES prvej aktivity = 0 (alebo 1 podľa konvencie).
- `EF = ES + DUR`
- ES nasledovníka = **max** z EF všetkých predchodcov (musíme počkať na najneskoršieho).

**2) Spätný prechod (backward pass)** – počíta LF a LS sprava doľava:

- LF poslednej aktivity = jej EF (= celková doba projektu).
- `LS = LF − DUR`
- LF predchodcu = **min** z LS všetkých nasledovníkov.

**3) Total Float (celková rezerva):** `TF = LS − ES = LF − EF`

- **Aktivity na kritickej ceste majú TF = 0** → nesmú sa oneskoriť, inak sa predĺži celý projekt.
- Kritická cesta = najdlhšia cesta sieťou = najkratšia možná doba realizácie projektu.

> [!note] Doplnkové pojmy
>
> - **Free float** – o koľko možno aktivitu oneskoriť bez toho, aby to ovplyvnilo ES nasledovníka.
> - **DRAG** (na obrázku) – „delay amount“, o koľko daná kritická aktivita predlžuje projekt (koľko by sa ušetrilo jej skrátením).

### 5.3 Otázky komisie na CPM

- Čo sa stane, keď sa oneskorí úloha **mimo** kritickej cesty? → Nič, kým oneskorenie ≤ jej rezerva (float).
- O koľko sa môže taká úloha oneskoriť? → O veľkosť jej **total floatu**.
- Prepočítať kritickú cestu pri zmene typu väzby (FS → SS).

![cpm_aon|697](../claude/img/cpm_aon.png)

### 5.4 Vypočítaný príklad

> [!info] Doplnené pri preklade
> Zadanie (FS) je z pôvodného `3_projektove_rizeni.md`. Tabuľky a variant so SS sú dopočítané.

Vývoj e-shopu: A analýza (5 dní) → B databáza (3) → D backend (8); A → C dizajn UI/UX (4) → E frontend (6); D aj E → F integrácia (3) → G testovanie (4). Všetky väzby sú FS.

|Aktivita|DUR|ES|EF|LS|LF|TF|
|---|---|---|---|---|---|---|
|**A**|5|0|5|0|5|**0**|
|**B**|3|5|8|5|8|**0**|
|C|4|5|9|6|10|1|
|**D**|8|8|16|8|16|**0**|
|E|6|9|15|10|16|1|
|**F**|3|16|19|16|19|**0**|
|**G**|4|19|23|19|23|**0**|

- **Kritická cesta:** A → B → D → F → G, **23 dní**.
- Rezerva 1 deň je pre C a E **spoločná**: ak ju minie C, na E už nezostane. Preto má C free float 0 a E free float 1.

**Čo ak sa väzba B → D zmení z FS na SS?** D môže začať, hneď ako začne B, teda ES(D) = ES(B) = 5 a EF(D) = 13. Integrácia potom čaká na E: ES(F) = max(13, 15) = 15.

- **Nová kritická cesta:** A → C → E → F → G, **22 dní**. D má teraz TF = 2.
- Projekt sa skrátil len o 1 deň, hoci D začína o 3 dni skôr, lebo kritickou sa stala druhá vetva.

---

## 6. PERT (Program Evaluation and Review Technique)

> [!important] PERT = **pravdepodobnostná technika na odhad doby** potrebnej na dokončenie úlohy (aktivity, work package)

Pre úlohu sa zadajú **tri odhady času**:

- **o** = optimistický (minimálny možný)
- **m** = najpravdepodobnejší (best estimate / most likely)
- **p** = pesimistický (maximálny možný)

**Očakávaná doba (expected time):**

$$ t_e = \frac{o + 4m + p}{6} $$

(vážený priemer s váhou 4 na najpravdepodobnejšom odhade → tzv. beta rozdelenie)

**Príklad z prednášky:**

|Work package|o|m|p|te|
|---|---|---|---|---|
|Request Analysis|3|4|8|(3+16+8)/6 = **4,50**|
|Layout design|8|10|20|(8+40+20)/6 = **11,33**|

> [!note] Doplnok (všeobecná znalosť)
>
> - **Smerodajná odchýlka** aktivity: `σ = (p − o)/6`, rozptyl `σ² = ((p−o)/6)²`.
> - PERT sa používa na **ohodnotenie uzlov (dôb trvania) v sieťovom diagrame**, z ktorých sa potom počíta CPM. → **Vzťah PERT ↔ CPM:** PERT dodá odhady dôb trvania, CPM z nich spočíta kritickú cestu. Na túto súvislosť sa komisia pýta (Ráček 2025).
> - Rozdiel oproti CPM: CPM pracuje s **deterministickými** dobami, PERT s **pravdepodobnostnými** (tri odhady).

---

## 7. Riadenie rizík (risk management)

> [!important] **Project risk** = neistá udalosť alebo podmienka, ktorá môže ovplyvniť dosiahnutie cieľov projektu
> Dopad rizika sa prejaví v **3 dimenziách trojimperatívu** (Ráček 2025 to chce počuť):
>
> - **Čas** – riziko môže projekt oneskoriť
> - **Rozpočet** – môže projekt predražiť
> - **Scope/funkcionalita** – môže zmeniť rozsah

IT projekty sú rizikovejšie (unikátnosť, časté zmeny požiadaviek, nestabilné zdroje). Riadenie rizík sa zvykne podceňovať.

### 7.1 Proces riadenia rizík (4–5 krokov)

**1. Identifikácia rizík**

- Hľadať _lessons learned_, použiť techniku **what/why** („Čo sa môže stať?“ „Prečo by sa to stalo?“).
- Časté zdroje: nové technológie/procesy/dodávatelia, **závislosti**.
- ⚠️ **Častá chyba:** prekročenie rozpočtu/času/kvality NIE SÚ riziká, ale **dôsledky** rizík!

**2. Hodnotenie rizík (assess)**

- Ohodnotiť **pravdepodobnosť (probability)** a **dopad (impact)**, typicky na stupnici Low/Medium/High (1–3).
- **Skóre = pravdepodobnosť × dopad** (matica rizík).
- Definovať dôsledky (consequences).

**3. Reakcia na riziká (risk responses) – 4 stratégie**

|Stratégia|Popis|
|---|---|
|**Accept (prijať)**|Neurobiť teraz nič, riešiť, až keď nastane (riziká s nízkym skóre).|
|**Avoid (vyhnúť sa)**|Zmeniť plány tak, aby situácia vôbec nenastala.|
|**Transfer (preniesť)**|Preniesť dopad na tretiu stranu (poistenie, zmluva s dodávateľom).|
|**Reduce (zmierniť)**|Znížiť pravdepodobnosť alebo dopad rizika.|

> [!tip] Praktický tip z protokolu
> Nízka pravdepodobnosť + veľká finančná strata → **poistenie** (transfer). Pripraviť aj **kontingenčný / fallback plán**, ak zvolená reakcia nezaberie.

**4. Monitoring rizík**

- Kto je zodpovedný, kde sú riziká definované (risk register), kedy sa revidujú (napr. každý Sprint Review).

**5. Risk register** – záznam identifikovaných rizík, ich stavu a histórie. Obsahuje: identifikátor, popis, pravdepodobnosť, dopad, skóre, reakciu, opatrenie (measure), zodpovednú osobu, dátum aktualizácie, **reziduálne riziko**.

> [!note] Roly v riadení rizík (PRINCE2)
>
> - **Risk owner** – zodpovedný za dané riziko.
> - **Risk actionee** – pridelený na vykonanie reakcie na riziko.

### 7.2 Dimenzie SW rizík (zdroje rizík)

User · Requirements · Project complexity · Planning and control · Team · Organizational environment.

Najčastejšie SW riziká: nedostatok personálu, nereálne odhady času/nákladov, nepochopenie požiadaviek, neangažovanosť používateľa, slabé PM, problémy s externými komponentmi, neskoré zmeny požiadaviek.

![risk_matrix|423](../claude/img/risk_matrix.webp)

---

## 8. Rola modelov v projektovom riadení

V projektovom riadení používame rôzne typy **modelov**, ktoré slúžia na plánovanie, komunikáciu, analýzu a kontrolu. „Rolu modelov“ možno chápať vo viacerých rovinách:

### 8.1 Modely životného cyklu (lifecycle models)

- **Waterfall (vodopád):** vznikol v stavebníctve; jednoduchý, lineárny, **nepružný**, ťažko sa menia požiadavky → **nevhodný pre SW**.
- **Spiral (špirálový):** **inkrementálny** (postupne pridávame) + **iteratívny** (návrh v opakovaných cykloch) → vhodnejší pre SW, väčšina SW frameworkov je jeho variáciou.
- **Iteratívny vs. inkrementálny:** iterácia = opakované cykly zlepšovania; inkrement = prírastok medzi dvoma iteráciami. (Komisia tento rozdiel testuje.)

### 8.2 Modely na plánovanie a harmonogram

- **WBS** (model rozkladu práce), **sieťový diagram** (model závislostí), **Ganttov diagram** (model harmonogramu), **CPM/PERT** (modely času).

### 8.3 Modelovacie (UML) diagramy – rola v UP

Modely prepájajú požiadavky s implementáciou:

|Workflow|Diagramy|
|---|---|
|Business modelling|Activity diagram|
|Requirements|**Use Case diagram** (primárny kontrakt medzi vývojárom a klientom)|
|Analysis & Design|Class, Sequence, Collaboration diagram|
|Implementation|Class, Object, Component diagram|
|Test|Use Case, Class, Activity diagram|
|Deployment|Deployment diagram|

### 8.4 Modely odhadu nákladov/úsilia

COCOMO, COCOMO II, Function Points, Putnamova rovnica, PERT.

> [!tip] Ak sa opýtajú všeobecne na „rolu modelov“
> Odpovedz: modely **znižujú neistotu**, umožňujú **komunikáciu so stakeholdermi**, sú **základom plánovania a kontroly** (WBS → harmonogram) a v prediktívnom prístupe slúžia aj ako **dokumentácia a kontrakt** (UML, Product Specification).

---

## 9. Medzinárodné štandardy projektového riadenia

Prečo štandardy? Lepšie výsledky, efektívna koordinácia, transparentnosť, dôvera stakeholderov, „nevynachádzať koleso“.

Tri najpoužívanejšie generické štandardy: **PRINCE2**, **PMI PMBOK**, **IPMA ICB**.

> [!note] Analógia „paradajková polievka“ (tomato soup)
>
> - **PMBOK** = kuchárska príručka (ako uvariť vodu, nakrájať cibuľu, vypestovať bazalku).
> - **PRINCE2** = recept na paradajkovú polievku (krok za krokom).
> - **IPMA** = sprievodca kompetenciami kuchára.
>
> Vzájomne sa dopĺňajú.

### 9.1 PRINCE2 (PRojects IN Controlled Environments)

- Vydavateľ **Axelos**. **Preskriptívny** prístup – návod krok za krokom.
- Publikácia „Managing Successful Projects with PRINCE2“, ~400 strán, verzia 2017.
- **Štruktúra 7-7-7:**

**7 princípov** (vodidlá; ich nedodržanie zvyšuje šancu na neúspech):

1. Continued business justification (trvalé opodstatnenie)
2. Learn from experience (uč sa zo skúseností)
3. Defined roles and responsibilities (definované roly a zodpovednosti)
4. Manage by stages (riadenie po etapách)
5. **Manage by exception** (riadenie výnimkou – prekročenie tolerancie sa eskaluje vyššie)
6. Focus on products (zameranie na produkty)
7. Tailor to suit the project (prispôsobenie projektu)

**7 tém** (disciplíny riešené priebežne): Business case (WHY), Organization (WHO), Quality (WHAT), Plans (HOW/WHEN/HOW MUCH), Risk (WHAT IF), Change (impact), Progress (kde sme).

**7 procesov** (postup životným cyklom): Starting up a Project (SU) → Directing a Project → Initiating a Project (IP) → Controlling a Stage → Managing Product Delivery → Managing a Stage Boundary (SB) → Closing a Project (CP).

**3 úrovne riadenia / zodpovednosť za procesy:**

- **Directing** – Project Board (Executive, Senior User, Senior Supplier)
- **Managing** – Project Manager
- **Delivering** – Team Manager

> [!warning] PRINCE2 **nerieši** manažment požiadaviek a rozpočtu → vhodné doplniť iným štandardom
> Doslovné dodržiavanie vytvára veľkú dokumentačnú záťaž.
> **Vhodné, keď:** firma vyžaduje rozsiahly reporting/dokumentáciu, „command and control“ riadenie, veľký diverzifikovaný tím, neskúsený PM.

### 9.2 PMI PMBOK (Project Management Body of Knowledge)

- Vydavateľ **Project Management Institute (PMI)**. **Procesne orientovaný** – rozsiahly sprievodca dobrou praxou (nie návod krok za krokom).
- Publikácia „A Guide to the PMBOK“, ~530 strán, 6. edícia (2017).
- **Štruktúra:** **49 procesov** → zoskupené do **5 procesných skupín** a **10 znalostných oblastí**.
- Každý proces má definované **vstupy, výstupy, nástroje a techniky**.

**5 procesných skupín:** Initiating · Planning · Executing · Monitoring & Controlling · Closing.

**10 znalostných oblastí:** Integration · Scope · Schedule · Cost · Quality · Resource · Communication · **Risk** · Procurement · Stakeholder.

**Talent Triangle:** Technical PM + Leadership + Strategic & Business management.

> [!tip] **Vhodné, keď:**
> PM potrebuje detaily, aké **nástroje a techniky** použiť pre kľúčové oblasti; je dôraz na procesy. Použiteľné kedykoľvek ako príručka.

### 9.3 IPMA ICB (Individual Competence Baseline)

- Vydavateľ **International Project Management Association (IPMA)**. **Kompetenčne orientovaný** prístup.
- Verzia ICB4 (2015), ~400 strán, rozdelené na Project/Programme/Portfolio.
- **Kompetencia** = aplikácia **znalostí (knowledge) + zručností (skills) + schopností (abilities)**.
    - _Knowledge:_ rozumieť konceptu Ganttovho diagramu.
    - _Skills:_ vedieť Ganttov diagram zostaviť.
    - _Abilities:_ úspešne riadiť harmonogram projektu.
- **Štruktúra troch oblastí kompetencií:**
    - **5 Perspective** (stratégia, governance, compliance, power & interest, kultúra)
    - **10 People** (soft skills – komunikácia, leadership, teamwork, vyjednávanie, riešenie konfliktov…)
    - **13 Practice** (scope, time, quality, finance, resources, risk & opportunity, stakeholders…)

> [!tip] **Vhodné, keď:**
> kľúčové sú **soft skills**, skúsený PM. Jediný zo štandardov s dôkladnou sekciou o soft skills.

### 9.4 Porovnanie štandardov (cheat sheet)

| |PRINCE2|PMBOK|IPMA ICB|
|---|---|---|---|
|Vydavateľ|Axelos|PMI|IPMA|
|Prístup|preskriptívny (metóda)|procesný (príručka)|kompetenčný|
|Štruktúra|7 princípov/tém/procesov|5 skupín, 10 oblastí, 49 procesov|5+10+13 kompetencií|
|Hlavná sila|návod krok za krokom|nástroje a techniky|soft skills|
|Certifikácia|Foundation / Practitioner|PMP|level A–D|

> [!note] IPMA nie je v zadaní otázky menovite uvedená, ale komisia (Ráček) ju zmieňuje pri porovnaní
> Pozor: **IPMA** ≠ PMI ≠ PRINCE2.

![pm_standards](../claude/img/pm_standards.png)

---

## 10. Prístupy k vývoju SW – príklady z praxe

> [!important] **Predictive vs. Agile**
> Komisia (Ošlejšek) sa pýta, čo je pri agilnom _fixné_ a čo _premenlivé_: **fixné = deadline a peniaze (čas + náklady), premenlivá = funkcionalita (scope).** Pri prediktívnom je naopak fixný scope.

| |**Predictive (prediktívny)**|**Agile (agilný)**|
|---|---|---|
|Charakter|rigidnejší, zameraný na **procesy**|flexibilný, zameraný na **ľudí**|
|Požiadavky|fixné, vopred dané|pravidelne aktualizované|
|Plánovanie|dôkladné vopred (upfront)|minimálne vopred|
|Príklad|**Unified Process**|**SCRUM**|
|Kontrakt|Fixed time, fixed price|Time and means|

### 10.1 Unified Process (UP) – prediktívny framework

- **Iteratívny a inkrementálny**, **risk-driven**, **architecture-centric**, **use-case (requirements) driven**.
- Iterácia = miniprojekt (max. ~3 mesiace); rozdiel medzi dvoma iteráciami = **increment**.
- 6 workflows v iterácii: Business Modelling, Requirements, Analysis & Design, Implementation, Test, Deployment.
- **4 fázy (komisia chce presné názvy!):**
    1. **Inception** – feasibility, business case, esenciálne požiadavky, kritické riziká → _míľnik: Objectives_
    2. **Elaboration** – architektonický baseline, zber požiadaviek, UML modely → _míľnik: Architecture_
    3. **Construction** – dokončenie návrhu, build & test → _míľnik: Operational Capability_
    4. **Transition** – oprava defektov, používateľské manuály, **školenie používateľov**, odovzdanie → _míľnik: Product Release_

> [!tip] Spurný (2025) a Ošlejšek (2026)
> V **Transition** odovzdávame aj inú než projektovú dokumentáciu (administrátorskú) a dôležité je **školenie zamestnancov** (Spurný). Pozor: Inception/Elaboration/Construction/Transition je **celý projekt**, jednotlivá iterácia prebieha vnútri fázy (Ošlejšek).

### 10.2 SCRUM – agilný framework

- Najbežnejší agilný framework. „The Scrum Guide“ (~19 strán), striktné pravidlá.
- **3 roly:** Product Owner (reprezentuje stakeholderov, spravuje Product Backlog, hlavná zodpovednosť: komunikácia) · Scrum Master (riadi proces, odstraňuje prekážky) · Team of Developers (3–9, cross-funkčný, samoorganizovaný, dodáva produkt).
- **3 artefakty:** Product Backlog (scope, User Stories, Story Points) · Sprint Backlog (podmnožina pre sprint, úlohy v hodinách) · Product Increment (musí byť v použiteľnom stave, spĺňať definíciu „Done“).
- **5 udalostí:** Sprint Planning (8 h) · Sprint (iterácia ≤ 1 mesiac, rovnaká dĺžka) · Daily Scrum (15 min) · Sprint Review (4 h, kontrola inkrementu) · Sprint Retrospective (3 h, zlepšenie procesu).
- **Planning Poker** – odhad prácnosti User Story v Story Points.

### 10.3 ITIL (rámec pre IT služby – kontext okolo projektu)

Best practices pre správu IT služieb, rieši „čo je pred IT projektom a po ňom“. 5 fáz životného cyklu služby: Service Strategy · Service Design · Service Transition · Service Operation · Continual Service Improvement.

---

## 11. Príklady z praxe (z prednášok PA179)

Kurz stavia na **dvoch kontrastných projektoch** s rovnakým PM:

- **Projekt 1 – „IS pre hendikepovaných študentov“:** malý co-located tím, zákazník = Centrum pre hendikepovaných, časté zapojenie, len nevyhnutná dokumentácia → **Agile: SCRUM + IPMA ICB**.
- **Projekt 2 – „SW pre mestské informačné kiosky“:** veľký diverzifikovaný tím, zákazník = úrad s rigidnou politikou, striktné deadliny a rozpočet, detailná špecifikácia vopred → **Predictive: PRINCE2 + UP**.

> [!note] Hlavné lessons learned
>
> - **Neexistuje jediný správny prístup.** „Karty v ruke“ (firma, tím, typ projektu) určujú stratégiu (životný cyklus, plánovanie, zapojenie zákazníka).
> - Zlá voľba prístupu je častou príčinou zlyhania projektu.
> - **Faktory úspechu:** silný business case, podpora vedenia, kompetentný PM, schopný tím, efektívne riadenie zmien/rizík/kvality, silný a aktuálny plán, realistický harmonogram, dobre alokované zdroje, dobrá komunikácia, správna voľba nástrojov.

Kombinovanie štandardov: PM štandardy (PRINCE2/PMBOK/IPMA) riešia netechnické aspekty (stakeholderi, riziká), SW štandardy (UP/SCRUM) riešia požiadavky, vývoj, testovanie. Reálny SW projekt zvyčajne **kombinuje viac štandardov**.

---

## 12. Q&A – otázky komisie a odpovede

> [!question] Ráček: Čo je to PPP? (skratka + definícia)
> **PPP = Project, Programme, Portfolio.** Projekt = dočasné úsilie na unikátny výstup; program = množina závislých projektov pre spoločné ciele; portfólio = trvalá množina projektov/programov pre strategické ciele. _(Často nasleduje project planning a jeho časti.)_

> [!question] Ráček: Porovnanie štandardov IPMA, PMI, PRINCE2. Rozdiely program / portfólio / proces / projekt.
> Viď sekcie 9.4 a 1.4. PRINCE2 = preskriptívna metóda (7-7-7), PMBOK = procesná príručka (5/10/49), IPMA = kompetenčná (soft skills).

> [!question] Ráček/Bühnová: Project management – WBS, Gantt, sieťové diagramy, PERT, CPM, riziká.
> Prejdi celý workflow plánovania: WBS → odhady (PERT) → závislosti (PDM) → harmonogram (Gantt/sieť) → kritická cesta (CPM). Riziká: 3 dimenzie (čas/rozpočet/scope), úbytok zdrojov (ľudia, fyzické zdroje). V Gantte nemusia všetky aktivity nadväzovať tesne práve kvôli riadeniu rizík (rezerva na nejasný koniec predchádzajúcej aktivity).

> [!question] Ráček: Nakresli sieťový diagram a spočítaj kritickú cestu (aj s inými väzbami než F→S).
> Nakresli **AON** diagram, doplň DUR, urob **dopredný prechod** (ES/EF = max z predchodcov), **spätný prechod** (LF/LS = min z nasledovníkov), spočítaj **TF = LS−ES**. Kritická cesta = uzly s TF = 0. Pri zmene väzby (FS → SS) prepočítaj časy. Viď sekciu 5 a príklad v 5.4.

> [!question] Ráček: Typy väzieb v sieťovom diagrame + príklady, ako ovplyvňujú časy.
> **FS, FF, SS, SF** – viď sekciu 4.2. FS najčastejšia, SF vzácna. Zmena väzby mení ES/EF/LS/LF nasledovníka.

> [!question] Ráček/Bühnová/Spurný: Čo je PERT, na čo je, vzorec.
> Pravdepodobnostná technika odhadu doby trvania úlohy. `te = (o + 4m + p)/6`. Dodáva odhady dôb trvania pre uzly sieťového diagramu → vstup pre CPM. Vzťah PERT ↔ CPM: PERT odhadne časy, CPM z nich spočíta kritickú cestu.

> [!question] Spurný/Ráček: CPM a PERT detailne – nielen AKO, ale aj PREČO.
> **CPM prečo:** zistiť kritické aktivity (musia byť včas) a rezervy pri nekritických; určiť najkratšiu možnú dobu projektu. **PERT prečo:** zvládnuť neistotu odhadu (tri scenáre namiesto jedného čísla). Spolu: realistický harmonogram + identifikácia, kde sa nesmie meškať.

> [!question] Šimková: Gantt, míľniky (nakresliť na tabuli), CPM, PERT, PPP.
> Gantt = pruhy aktivít (os Y = aktivity, os X = čas), míľniky ako kosoštvorce, kritická cesta červenou. Viď sekcie 3, 5, 6 a 1.4.

> [!question] Batko: Procesy a životný cyklus projektu (úvodná fáza, plánovanie, záverečná fáza).
> Fázy: **Pre-project → Initiation → Execution → Close**. Úvodná fáza: zmluva, business case, project brief. Plánovanie: WBS, odhady, PERT, CPM. Záverečná fáza: dokumentácia, reklamácie, hlásenie chýb, odovzdanie, lessons learned (PRINCE2: Closing a Project, End project report).

> [!question] Ráček: Typy modelov životného cyklu; SCRUM a RUP (presné názvy etáp); iteratívny vs. inkrementálny.
> Waterfall (lineárny, nevhodný pre SW) vs. Spiral (iteratívny + inkrementálny). Fázy UP/RUP: **Inception, Elaboration, Construction, Transition**. SCRUM = agilný, sprinty. _Iteratívny_ = opakované cykly zlepšovania; _inkrementálny_ = pridávanie prírastkov. Viď sekcie 8 a 10.

> [!question] Ráček: PPP, príklady agilných metodík, aký štandard pre SCRUM, rozdiel PMBOK vs. PRINCE2, projekt vs. produkt.
> Agilné: **SCRUM, XP**. Na riadenie projektu so SCRUMom možno zvoliť **PMBOK**. PMBOK = procesná príručka (znalostné oblasti, nástroje), PRINCE2 = preskriptívna metóda krok za krokom. **Projekt** (dočasný, unikátny výstup) vs. **produkt** (dlhodobý výsledok/služba, ktorú projekt vytvára a ktorá sa ďalej spravuje). Program vs. portfólio viď sekciu 1.4.

> [!question] Ráček: Čo je prvé pri plánovaní? Ako „naceniť“ časti? Čo je Gantt a čo je na jeho osiach? Prevod Gantt → CPM.
> Najprv **WBS**. Nacenenie cez **PERT** (`te = (o+4m+p)/6`). Gantt: os Y = aktivity, os X = čas. Prevod na CPM: z pruhov a ich väzieb zostaviť sieťový diagram a spočítať kritickú cestu. Pozor na zápis šípok pri jednotlivých väzbách a na to, že **MD je jednotka úsilia, nie času**.

> [!question] Ráček (2025): Riadenie rizík – čo sú riziká, ako ich riešiť, PERT, kritická cesta, vzťah PERT–CPM.
> Riziko = neistá udalosť ovplyvňujúca ciele, prejaví sa v **3 zložkách: čas, rozpočet, scope**. Reakcie: **Accept / Avoid / Transfer / Reduce** (+ príklady). PERT odhadne doby, CPM z nich určí kritickú cestu. Viď sekcie 6 a 7.

> [!question] Spurný (2024/2026): Sieťová analýza, PERT, CPM (nakresliť a spočítať), väzby F-S/F-F/S-S/S-F, Gantt.
> Kompletne sekcie 4–6 (a 3 pre Gantt). Vedieť nakresliť AON, spočítať CP na tabuli, vymenovať a vysvetliť všetky 4 väzby s príkladmi.

> [!question] Spurný (2025): Price–Scope–Time, Unified Process, dokumentácia v Transition.
> Trojimperatív viď sekciu 1.6. V **Transition** sa okrem projektovej odovzdáva aj **administrátorská dokumentácia** a prebieha **školenie zamestnancov**.

> [!question] Ošlejšek (2026): Agilný vývoj a čím sa líši; SCRUM; iteratívny vs. iterácia; fázy UP; čo je pri agilnom fixné/premenlivé.
> Agile = flexibilný, zameraný na ľudí, časté zmeny (vs. predictive = procesy, fixné požiadavky). SCRUM = roly/udalosti/artefakty. Riadky/stĺpce UP = workflows × fázy; **Inception/Elaboration/Construction/Transition = celý projekt** (nie jedna iterácia). Pri agilnom je **fixný deadline + peniaze, premenlivá funkcionalita.**

> [!question] Ráček (2023): Odhadovanie úsilia na projekte – metódy, COCOMO, COCOMO II, FP, WBS, PERT.
> Metódy odhadu: expertný, analógia, zhora nadol / zdola nahor, **COCOMO (módy, modely, vzorce), COCOMO II, Function Points, PERT, WBS**. Voľba podľa fázy a dostupných dát. _(Detaily COCOMO presahujú prednášky PA179 – patria skôr k SW inžinierstvu.)_

---

## 13. Rýchle opakovanie pred skúškou

Kartičky na skúšanie: [flashcards/dev-3-projektove-riadenie.md](flashcards/dev-3-projektove-riadenie.md)

- **4 charakteristiky projektu?** Temporary, Change-driving, Uncertain, Unique.
- **Trojimperatív?** Time – Cost – Scope (PICK TWO).
- **PPP?** Project, Programme, Portfolio.
- **WBS work package?** Najnižšia úloha, dá sa odhadnúť, merateľný výstup, ďalej nedeliť.
- **Vzorec PERT?** `te = (o + 4m + p)/6`.
- **Kritická cesta CPM?** Najdlhšia cesta sieťou; aktivity s **Total Float = 0**.
- **TF?** `LS − ES = LF − EF`.
- **Forward pass?** ES = max(EF predchodcov), EF = ES + DUR.
- **Backward pass?** LF = min(LS nasledovníkov), LS = LF − DUR.
- **4 typy väzieb?** FS, FF, SS, SF.
- **4 reakcie na riziko?** Accept, Avoid, Transfer, Reduce.
- **PRINCE2?** 7 princípov / 7 tém / 7 procesov; preskriptívny; Axelos.
- **PMBOK?** 5 skupín / 10 oblastí / 49 procesov; procesný; PMI.
- **IPMA ICB?** 5 perspective / 10 people / 13 practice; kompetenčný.
- **Fázy UP?** Inception, Elaboration, Construction, Transition.
- **SCRUM 3-3-5?** 3 roly, 3 artefakty, 5 udalostí.
- **MD?** Man-Day = jednotka **úsilia**, nie času!

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **Vydania štandardov:** poznámky opisujú PRINCE2 (2017) a PMBOK 6 (2017). Existujú už novšie vydania (PRINCE2 7, PMBOK 7 a 8). Over v PA179, z ktorého sa učí.
> - **SCRUM:** údaje (3–9 vývojárov, „roly“) zodpovedajú Scrum Guide 2017. Existuje verzia z roku 2020.
> - **„Time and means“** (tabuľka v sekcii 10): bežný názov takej zmluvy je _time and materials_. Pravdepodobne ide o preklep v origináli.
