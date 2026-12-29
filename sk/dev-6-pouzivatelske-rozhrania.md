# DEV 6 Používateľské rozhrania

> [!abstract] Zadanie otázky
> **Princípy návrhu a vývoja používateľského rozhrania v moderných softvérových systémoch, vrátane webových, mobilných. Proces vývoja používateľského rozhrania a zásady kvality. User experience (UX), interaction design, prototypovanie, wireframovanie, používateľský výskum, testovanie použiteľnosti. Technológie a nástroje. Príklady z praxe pre všetko vyššie uvedené.** (PV252 || PV247 || PV278 || PV182)

> [!tip] Ako na to pred komisiou (zhrnutie zo skúseností študentov)
>
> - Komisia (Ošlejšek, Batko, Bártek, Oujezský, Spurný) **nechce „bodový výpočet z hlavy“** – chce, aby si o téme vedel **hovoriť vlastnými slovami**, prepojiť ju s vlastnou diplomovkou a uviesť **príklady**.
> - Najčastejšie padá: **čo je UX vs. UI**, **princípy návrhu (CRAP)**, **fázy vývoja UI**, **prototyp vs. wireframe**, **user research**, **kvalitatívne vs. kvantitatívne testovanie**, **rozdiely desktop/mobil/web**, **SUS skóre**, **A/B testovanie**, **eye-tracking/heatmapy**.
> - Kľúčové slovo „**iteratívnosť**“ – návrh UI je cyklický proces, nie lineárny.

---

## 1) Základy – UX vs UI

### User Experience (UX)

**UX = ako používateľ interaguje s produktom / systémom / službou (aj firmou) a ako ju prežíva.** Zahŕňa vnímanie _užitočnosti, ľahkosti použitia a efektivity_, ale aj **všetky emócie a pocity pred, počas a po** kontakte s produktom.

- **UX design** = proces tvorby _end-to-end_ skúsenosti medzi používateľom a produktom.
- UX je širšie než „obrazovka“ – patrí sem aj obal, zákaznícka podpora, čakanie na doručenie, pocit pri reklamácii.
- Mantra: **„Don't make me think!“** – dobrý produkt nenúti používateľa premýšľať, ako ho ovládať.
- _„Everything is designed. Few things are designed well.“_ (Brian Reed) – všetko je navrhnuté, ale málo vecí dobre.

### User Interface (UI)

**UI = priestor, kde dochádza k interakcii medzi človekom a strojom.** Konkrétna vizuálna a interaktívna vrstva: tlačidlá, formuláre, ikony, farby, typografia, layout.

### Rozdiel UX × UI (obľúbená otázka)

UI je **„špička ľadovca“** – to viditeľné. UX je **celá masa pod hladinou** – to, čo rozhoduje o úspechu.

| |**UI**|**UX**|
|---|---|---|
|Čo rieši|vzhľad a ovládacie prvky|celkový zážitok a zmysluplnosť|
|Príklady činností|vizuálny dizajn, typografia, ikony, farby|výskum, IA, interaction design, testovanie|
|Otázka|„Vyzerá to dobre a dá sa to ovládať?“|„Vyriešilo to používateľov problém?“|
|Pozn.|UI je **súčasť** UX|UX je nadradené|

### UX Honeycomb (Peter Morville)

Sedem faziet hodnotnej skúsenosti. Stredobod = **Valuable** (hodnotné).

- **Useful** – užitočné, plní reálnu potrebu
- **Usable** – ľahko použiteľné
- **Desirable** – žiaduce, emočne príťažlivé (estetika, branding)
- **Findable** – nájditeľné, dobrá navigácia/IA
- **Accessible** – prístupné aj ľuďom s hendikepom (a11y)
- **Credible** – dôveryhodné
- **Valuable** – hodnotné pre používateľa aj biznis

### UX roly / profesie (pre kontext)

Doing: UX/UI Designer, UX Researcher, Interaction Designer, Visual Designer, UX Writer, Product Designer, Content Strategist, UX Engineer, Service Designer, Motion Designer. Leading: UX Manager, UX Strategist, UX Director, UX Product Manager.

---

## 2) Princípy návrhu UI

### CRAP princípy (komisia sa pýta explicitne!)

Štyri základné princípy vizuálneho dizajnu (Robin Williams). Pred komisiou stačí popísať **vlastnými slovami**:

- **C – Contrast (kontrast):** odlišuj prvky, ktoré sa líšia (farba, veľkosť, hrúbka písma). Vytvára vizuálnu hierarchiu a priťahuje pozornosť k dôležitému.
- **R – Repetition (opakovanie):** opakuj vizuálne prvky (farby, fonty, štýly tlačidiel) → konzistencia a jednota naprieč rozhraním.
- **A – Alignment (zarovnanie):** nič neumiestňuj „náhodne“; všetko má mať vizuálne spojenie s niečím ďalším → usporiadanosť, čistota.
- **P – Proximity (blízkosť):** súvisiace prvky umiestni k sebe → vznikajú logické skupiny, znižuje sa kognitívna záťaž.

### „Dobrý dizajn“ – 10 princípov (Dieter Rams)

Dobrý dizajn je: **inovatívny · robí produkt užitočným · estetický · zrozumiteľný · nevtieravý (unobtrusive) · poctivý (honest) · dlhotrvajúci · dôsledný do detailu · šetrný k prostrediu · čo najmenej dizajnu** (_„as little design as possible“_).

### Ďalšie osvedčené zásady (všeobecná znalosť – dobré spomenúť)

- **Konzistencia** (vnútorná aj s konvenciami platformy).
- **Spätná väzba** – systém vždy dá najavo, čo sa deje (loading, potvrdenie).
- **Prevencia chýb** > hlásenie chýb.
- **Rozpoznanie namiesto spomínania** (recognition over recall).
- **Affordance & signifiers** (Norman) – prvok napovedá, ako sa používa.
- **Mapping** – logický vzťah ovládanie ↔ efekt.
- **Hickov zákon** – viac volieb = dlhšie rozhodovanie; **Fittsov zákon** – väčší/bližší cieľ = rýchlejší zásah.

---

## 3) Zásady kvality a použiteľnosti

### 5 atribútov použiteľnosti (Jakob Nielsen)

> [!quote] Definícia použiteľnosti
> Použiteľnosť = ako ľahko a príjemne sa rozhranie používa. Meria sa 5 atribútmi:

1. **Learnability (naučiteľnosť):** ako ľahko zvládne používateľ základné úlohy **na prvýkrát**?
2. **Efficiency (efektivita):** ako rýchlo potom úlohy vykonáva, keď sa to naučil?
3. **Memorability (zapamätateľnosť):** ako ľahko sa vráti k plnej zručnosti po pauze?
4. **Errors (chyby):** koľko chýb robí, aké sú vážne a ako ľahko sa z nich zotaví?
5. **Satisfaction (spokojnosť):** aké príjemné je rozhranie používať?

> [!note] Pozn.
> **Utility** (robí to, čo potrebujem) + **Usability** (dá sa to dobre používať) = **Usefulness** (užitočnosť).

### 10 Nielsenových heuristík (všeobecná znalosť – bonus)

Viditeľnosť stavu systému · zhoda systému s reálnym svetom · používateľská kontrola a sloboda (undo) · konzistencia a štandardy · prevencia chýb · rozpoznanie namiesto spomínania · flexibilita a efektivita · estetický a minimalistický dizajn · pomoc s rozpoznaním chýb a zotavením z nich · nápoveda a dokumentácia.

---

## 4) Proces vývoja UI – Design thinking & UCD

### Design Thinking

Prístup k **praktickému a kreatívnemu riešeniu problémov**; možno ho aplikovať na akýkoľvek odbor (nielen dizajn). Je **extrémne user-centric** – pochopiť potreby ľudí a nájsť efektívne riešenie.

**5 fáz (Stanford d.school):**

1. **Empathize** – _Understanding people_: spoznať používateľa (rozhovory, pozorovanie).
2. **Define** – _Figuring out the problem_: definovať skutočný problém / „point of view“.
3. **Ideate** – _Generating ideas_: generovať čo najviac nápadov (brainstorming „go crazy, go wild“).
4. **Prototype** – _Creation & experimentation_: rýchle lacné prototypy.
5. **Test** – _Refining the product_: testovať s používateľmi, zbierať spätnú väzbu, **iterovať**.

> [!important] Kľúčové
> Proces je **iteratívny a nelineárny** – po teste sa vraciame, predefinujeme problém, vylepšujeme prototyp.

### User-Centered Design (UCD) – prienik 3 hľadísk (IDEO)

Dobré (a inovatívne) riešenie leží v **prieniku** troch kruhov:

- **Desirability (People)** – chcú to ľudia? (UX hľadisko)
- **Viability (Business)** – dáva to biznisový zmysel, je to udržateľné?
- **Feasibility (Technology)** – sme to technicky schopní postaviť?

### Double Diamond (všeobecná znalosť – častý model procesu)

Dve „diamantové“ fázy divergencie/konvergencie:

1. **Discover → Define** (nájsť _správny problém_),
2. **Develop → Deliver** (nájsť _správne riešenie_).

### Cyklus / fázy vývoja UI (komisia: „postup vývoja UI“)

Praktický zreťazený postup, ktorý stačí vedieť popísať:

1. **Výskum a analýza** – user research, definícia cieľovej skupiny, požiadavky, IA.
2. **Návrh konceptu** – user flows, sketche, **wireframy**.
3. **Prototypovanie** – interaktívny **prototyp** (low-fi → hi-fi).
4. **Vizuálny dizajn** – UI kit, farby, typografia, komponenty.
5. **Testovanie použiteľnosti** – s reálnymi používateľmi, iterácia.
6. **Implementácia** – vývoj front-endu.
7. **Nasadenie, meranie, údržba** – analytika, A/B testy, ďalšia iterácia.

---

## 5) Používateľský výskum (user research)

> [!info] Prečo
> Cieľom je **pochopiť používateľa, jeho potreby, správanie a kontext** skôr, než začneme navrhovať. Šetrí náklady (chybu odhalíme skôr).

### Metódy (komisia spomína interview, pozorovanie, „hovorenie nahlas“, prototypy)

- **Interview (rozhovor)** – štruktúrované / pološtruktúrované / neštruktúrované.
- **Pozorovanie (observation)** – sledovanie používateľa v reálnom kontexte; _contextual inquiry_.
- **Think-aloud („hovorenie nahlas“)** – používateľ počas úlohy nahlas komentuje, čo robí a čo čaká → odhaľuje mentálny model a miesta, kde to drhne.
- **Dotazníky / surveys** – škálovateľné, kvantitatívne.
- **Card sorting** – na návrh informačnej architektúry.
- **Analýza dát / analytika** – správanie reálnych používateľov (kliky, funnely).
- **Desk research** – existujúce reporty, predchádzajúce výskumy.

### Výstupy výskumu

- **Persona** – fiktívny zástupca typického používateľa (ciele, potreby, frustrácie). Na začiatku možno aj _assumptive personas_.
- **User journey map** – cesta používateľa naprieč dotykovými bodmi, vrátane emócií.
- **Empathy map** – čo používateľ hovorí / myslí / robí / cíti.

### Kvalitatívny vs. kvantitatívny výskum (dôležité!)

| |**Kvalitatívny**|**Kvantitatívny**|
|---|---|---|
|Otázka|**prečo / ako**|**koľko / ako veľmi**|
|Vzorka|malá (≈ 5 používateľov odhalí ~85 % problémov)|veľká|
|Dáta|pozorovania, citácie, pocity|čísla, metriky|
|Príklady metód|interview, think-aloud, usability test 1v1|analytika, A/B test, dotazník (SUS)|

---

## 6) Wireframing a prototypovanie

### Wireframe vs. mockup vs. prototyp (komisia: rozdiel wireframe × prototyp!)

- **Wireframe** – **statický „drôtený model“** rozloženia obrazovky. Bez farieb/grafiky, rieši **štruktúru, hierarchiu a rozmiestnenie** prvkov. Rýchly, lacný, low-fidelity.
- **Mockup** – **statický, ale vizuálne verný** návrh (farby, typografia, obsah). Ukazuje, _ako to bude vyzerať_. Nie je interaktívny.
- **Prototyp** – **interaktívny** model; možno v ňom „preklikať“ tok (flow). Simuluje správanie. Môže byť **low-fi** (papier, klikacie wireframy) aj **hi-fi** (takmer na nerozoznanie od finálneho produktu).

![sketch_wireframe_mockup_prototype](../claude/img/sketch_wireframe_mockup_prototype.jpg)

### Prečo prototypovať skôr než kódiť (komisia sa pýta explicitne!)

- **Lacné a rýchle overenie** nápadu – chybu opravím v prototype za minúty, v kóde za dni.
- **Otestujem UX s používateľmi** ešte pred investíciou do vývoja.
- **Komunikácia** – zjednotí tím, klienta aj stakeholderov na spoločnej predstave.
- **Iterácia** – ľahko skúšam varianty (aj na A/B test).
- Kód je drahý „záväzok“; prototyp je **jednorazový experiment**.

### Nástroje

**Figma** (+ pluginy), Sketch, Adobe XD, Balsamiq (low-fi), InVision, Axure; na papierové prototypy stačí ceruzka a papier.

---

## 7) Testovanie použiteľnosti

> [!info] Cieľ
> Overiť s **reálnymi používateľmi**, či rozhranie zvládnu používať – odhaliť miesta, kde to drhne, nie „obhájiť“ návrh.

### Kvalitatívne testovanie (komisia: „1v1, skupina, pocity, dotazník“)

- **Moderované 1:1** – facilitátor zadáva úlohy, používateľ **think-aloud**, pozorujeme správanie a **pocity**.
- **Testovanie na skupine** účastníkov.
- Na záver **krátky dotazník / hodnotenie** (vrátane SUS, viď nižšie).
- Hľadáme, **prečo** niečo nefunguje.

### Kvantitatívne testovanie (komisia: „čas, ako dlho komu čo trvalo“)

Meriame **metriky**:

- **Task success rate** (úspešnosť úlohy),
- **Time on task** (čas na úlohu),
- **Error rate** (počet chýb),
- **Conversion / completion rate**.

### A/B testovanie (komisia sa pýta!)

Dva (alebo viac) **varianty** tej istej stránky/prvku sa pustia súčasne rôznym skupinám používateľov; meria sa, **ktorý dosahuje lepšiu metriku** (napr. konverzie). Štatisticky podložené rozhodnutie namiesto dohadov. Vyžaduje dostatočnú návštevnosť (signifikancia).

### Eye-tracking & heatmapy (komisia: „pohyb očí → heatmap“)

- **Eye-tracking** – sledovanie **pohybu očí**: kam sa používateľ pozerá, v akom poradí, kde sa „zasekne“.
- **Heatmapa** – agregovaná „teplotná“ vizualizácia pozornosti / klikov / scrollu (červená = najviac pozornosti). Možno ju získať z eye-trackingu aj z klikových dát.

### SUS – System Usability Scale (komisia: „čo je SUS skóre?“)

- **Štandardizovaný dotazník s 10 otázkami**, 5-bodová Likertova škála (súhlasím – nesúhlasím).
- Výsledkom je **skóre 0–100** (nie je to percento!).
- **≈ 68 = priemer**; nad 68 nadpriemerná použiteľnosť, ~80+ výborná.
- Rýchly, lacný, porovnateľný nástroj na **kvantitatívne** hodnotenie vnímanej použiteľnosti.

### Automatizované testovanie UI (pýta sa na to Ošlejšek!)

- Píšu sa **end-to-end / interaction testy**, ktoré bežia v **reálnom prehliadači** (napr. **Playwright**, Cypress, Selenium).
- Lokátory ideálne podľa **atribútov prístupnosti** (`getByRole`, `getByText`) – nie krehké CSS selektory.
- **Nevýhody:** časovo náročné na údržbu, horšie sa definujú (musia dodržať _login flow_, stav), krehké pri zmenách UI.
- **Pozn.:** automatizácia overí _funkčnosť_ toku, ale **nenahradí** kvalitatívne testovanie s ľuďmi (to odhalí _zážitok_ a porozumenie).

---

## 8) Platformy – desktop vs mobil vs web

> [!important] Komisia (Batko) chce hlavne počuť rozdiely v interakcii a možnostiach HW.

- **Vstup:** mobil = **dotyk** (gestá, väčšie klikacie ciele, palec), desktop = **myš + klávesnica** (hover, pravý klik, presnosť).
- **Senzory / HW:** mobil môže pristupovať ku **kamere, GPS/polohe**, akcelerometru, notifikáciám, biometrii → kontextové funkcie.
- **Veľkosť a orientácia obrazovky:** mobil malý/portrét, desktop veľký/landscape → iná informačná hustota.
- **Web** musí byť **responzívny** (jeden kód pre veľa veľkostí), rieši kompatibilitu prehliadačov, latenciu siete.
- **Kontext použitia:** mobil „na cestách“, krátke interakcie, rušivé prostredie; desktop dlhá sústredená práca.
- **Konvencie platformy** – iOS Human Interface Guidelines, Android Material Design, webové zvyklosti.

> [!example] Čo odpovedať stručne
> „Hlavný rozdiel je **dotyk vs. myš** a pri mobile **prístup k HW (kamera, poloha)**; návrh preto musí rátať s väčšími cieľmi, gestami, responzivitou a kontextom použitia.“

---

## 9) Technická architektúra UI

_(z prednášky – „ako UI funguje vnútri“; dobré na doplňujúce otázky)_

### Element hierarchy (strom prvkov)

- UI = **strom elementov** (widgets/views): okno → panely → tlačidlá, texty, ikony…
- Každý element vie, **ako vykresliť** svoj kus informácie (`draw(canvas)`).

### Udalosti (events)

- Generované vstupnými zariadeniami / externými podnetmi; platforma (browser/OS) ich doručí elementu podľa pozície, focusu…
- **Capturing** – udalosť putuje **zhora nadol** k cieľu.
- **Bubbling** – ak ju element nespotrebuje, **prebubláva nahor** stromom k rodičom.
- Element udalosť buď **spotrebuje (consume)**, alebo prepustí ďalej.

### Stav aplikácie (3 druhy)

|Typ|„Stratíš, keď…“|Príklad|Kde je uložený|
|---|---|---|---|
|**Element state**|…odstrániš element|pozícia, scroll, hodnota inputu|jednotlivé UI elementy|
|**Session state**|…zavrieš okno|košík, prihlásenie, navigácia|browser / server (session cookie)|
|**Persistent state**|…zlyhá disk|účet, nastavenia, obsah|súbory/DB lokálne aj na serveri|

Zjednodušene: Element = _„ako UI vyzerá teraz“_, Session = _„čo používateľ práve robí“_, Persistent = _„čo má uložené“_.

### Client-side vs. server-side rendering

- **Rendering** = _„kde sa stav mení na HTML“_.
- **Server-side** (ASP.NET, Spring, Django, Rails, Laravel): server vracia hotové HTML. Centralizované, menej práce na klientovi, viac výpočtov/bandwidth.
- **Client-side** (React, Vue, Svelte…): klient stavia UI z lokálneho stavu + dát z **API (REST, GraphQL)**. Bohatšie interakcie, offline, modulárne; viac logiky v JS.
- Veľké projekty obvykle **kombinujú oboje**.

### Návrhové vzory na oddelenie stavu/logiky/UI

- **MVC (Model–View–Controller):** View vykresľuje, Controller mení model podľa udalostí, Model = dáta + validácia/perzistencia. View býva „aktívny“ (generuje celú hierarchiu).
- **MVP (Model–View–Presenter):** View je **pasívny**, všetko aktualizuje **Presenter** (imperatívne). Odstraňuje nejednoznačnosť „kto aktualizuje View“.
- **MVVM (Model–View–ViewModel):** vzťah View↔ViewModel je **deklaratívny cez data binding** (nie imperatívny). Menej boilerplate, robustnejšie voči zmenám View. Sem patrí väčšina moderných JS frameworkov (React, Vue, Svelte).

### Komponentový návrh (component-based design)

- **Komponent** zapuzdrí zložitú, ale samostatnú hierarchiu elementov → **znovupoužiteľný**, navonok vyzerá ako jeden element.
- Prevádza časť „session-like“ stavu na čistý **element state**.
- Popularizované **Reactom**.

### WebComponents (webový štandard)

- Štandard prehliadača pre komponenty; každý je **HTML element s vlastným tagom** (musí obsahovať `-`).
- **Shadow DOM** – vnútorná hierarchia skrytá pred vonkajším DOM aj CSS (`attachShadow({mode:"open"})`).
- **`<template>` + `<slot>`** – deklaratívna šablóna; sloty určujú, kam sa vložia potomkovia.
- **Lifecycle:** `connectedCallback`, `disconnectedCallback`, `adoptedCallback`.

### Výkon: príliš veľa elementov → Virtual/Lazy list

- V praxi už **800–1400 elementov** trápi výkon. Veľa dát (timeline, e-shop, Google Photos/Sheets, GitHub stromy) → tisíce elementov.
- Riešenia:
    - **Stránkovanie / hierarchická navigácia** – funguje, ale „immersion breaking“ a problém pri spojitých dátach (tabuľky).
    - **Virtual / Lazy list („windowing“)** – v DOM je len **fixný počet** viditeľných položiek; pri scrollovaní sa elementy **pridávajú/odoberajú**, dáta zostávajú v pamäti.
- Úskalia: položky musia byť +- rovnakého typu/výšky; rozbíja browserové funkcie (Ctrl+F, `::last-child`).

---

## 10) Technológie a nástroje

_(zo seminárov – front-end tooling; dobré ako „technológie a nástroje“)_

> [!note] Prečo tooling, keď sa JS/HTML/CSS „nekompilujú“?
> **Kompatibilita** (transpile pre staršie prehliadače), **Performance** (minifikácia), **Safety** (typy, lintery, testy).

|Nástroj|Rola|
|---|---|
|**npm**|správca balíčkov; `package.json`, `package-lock.json` (reprodukovateľnosť), sémantické verziovanie, skripty|
|**webpack**|**bundler** – rieši importy a assety, balí do súborov; loaders, rules, plugins, entry/output, content-hash v názve (cache)|
|**babel**|„kompilátor“ – moderný JS → kompatibilný JS (`babel-loader`, presety)|
|**TypeScript (tsc)**|typové rozšírenie JS; postupné typovanie; `tsconfig.json` (webpack defaultne typy nekontroluje!)|
|**LESS / SASS**|rozšírenie CSS (premenné, vnáranie, mixiny) kompilované do CSS|
|**prettier**|automatické formátovanie kódu (čitateľnosť, konzistencia)|
|**eslint**|linter – odhalí časté chyby v JS/TS|
|**jest**|unit testy (`expect` + matchery) – hlavne pre biznis logiku|
|**playwright**|E2E/interaction testy v reálnom prehliadači; lokátory `getByRole`/`getByText`|
|**istanbul (+nyc)**|code coverage|
|**CI**|spúšťa formátovanie, typy, testy automaticky na každý commit|

> [!tip] UI/UX nástroje
> Návrh & prototypovanie: **Figma** (+ pluginy), Sketch, Adobe XD, Balsamiq. AI v UX/UI: ChatGPT (brainstorming, UX copy, scenáre, plány testov), Notion AI (organizácia, persony, journey mapy), generatívne obrázky (Midjourney, Adobe Firefly, Leonardo), Looka (logo). Použitie: sumarizácia, analýza textu, generovanie nápadov, wireframy/prototypy, syntetický výskum, kritika návrhov.

---

## 11) Príklady z praxe

> [!example] Dobré × zlé UX
>
> - **Apple Magic Mouse** – nabíjací port **na spodnej strane** → pri nabíjaní sa nedá používať. Klasický príklad, keď estetika porazila použiteľnosť.
> - **Električka / MHD** – kúpa lístka, orientácia na zastávke: kde som, kde vystúpiť, ako zaplatiť – celé UX, nielen automat.
> - **Automat na kávu** – _„Kedy vyberiem množstvo cukru? Ako spoznám, koľko som vybral?“_ – chýbajúca spätná väzba a nejasný mapping.
> - **Food-delivery app** (projekt z PV252) – discoverability jedál/reštaurácií (search/list/odporúčanie) a ľahké vytvorenie objednávky pre konkrétnu cieľovú skupinu.

> [!example] Vlastná diplomovka
> Komisia **veľmi často** napája otázku na tvoju DP (Ošlejšek, Spurný, Batko). Priprav si: aké UI si robil, ako si ho navrhoval (wireframe/prototyp – low-fi?), ako si ho **testoval** a čo z toho vzišlo.

---

## 12) Q&A – reálne otázky komisie

_(Zdroj: tabuľka SZZ – kód otázky **DEV4 / DEV5 = PV182·PV247·PV278**. Roky 2024–2026.)_

> [!question] Ošlejšek (2024): „Čo je UX? Popíš CRAP. Testovanie UI – kvalitatívne vs. kvantitatívne. Automatizované testovanie UI.“
> **UX** = celkový zážitok interakcie používateľa s produktom (užitočnosť, ľahkosť, emócie). **CRAP** = Contrast, Repetition, Alignment, Proximity (viď §2). **Kvalitatívne testovanie** = 1v1 / na skupine, think-aloud, sledujeme pocity, záverečný dotazník → odhalí _prečo_. **Kvantitatívne** = meriame čas na úlohu, úspešnosť, počet chýb → _koľko_. **Automatizované UI testy** = E2E v reálnom prehliadači (Playwright/Cypress/Selenium), dodržujú login flow, sú časovo náročné a krehké, neoveria zážitok.

> [!question] Batko (2024): „Cyklus vývoja UI, princípy tvorby UI, na čo sa zamerať pri desktop/mobil/web UI, techniky (interview, pozorovanie, think-aloud, prototypy).“
> **Cyklus:** výskum → wireframy → prototyp → vizuálny dizajn → testovanie → implementácia → meranie/iterácia (iteratívny!). **Princípy:** CRAP, konzistencia, spätná väzba, prevencia chýb, „don't make me think“. **Platformy:** dotyk vs. myš, pri mobile HW (kamera, poloha), responzivita. **Techniky:** interview, pozorovanie, think-aloud, prototypy.

> [!question] Batko (2024): „UI všeobecne – ako k nemu pristupovať. Wireframe, prototypovanie, A/B testovanie, CRAP. Čím sa líši UI pre telefón/web/desktop?“
> Postup návrhu (viď vyššie). **Wireframe** = statické rozloženie; **prototyp** = interaktívny preklikateľný model. **A/B test** = dva varianty → meriam lepšiu metriku. **CRAP** = 4 princípy. **Rozdiel platforiem:** hlavne **dotyk namiesto myši** a prístup ku **kamere/polohe** pri mobile.

> [!question] Oujezský (2024): „Čo by malo dobré UI spĺňať a aký je postup vývoja UI (fázy)?“
> **Dobré UI:** použiteľné (5 Nielsenových atribútov: learnability, efficiency, memorability, errors, satisfaction), konzistentné, zrozumiteľné, s dobrou spätnou väzbou, prístupné, estetické (CRAP, Rams). **Fázy:** výskum → návrh (wireframe) → prototyp → vizuál → testovanie → implementácia → iterácia.

> [!question] Bártek (2024): „Používateľské rozhrania“ (všeobecne)
> Hovor o UX vs. UI, princípoch návrhu (CRAP, použiteľnosť), procese (design thinking, iterácia), výskume, prototypovaní a testovaní. Nechaj sa naviesť – Bártek upresní, čo chce počuť; pokojne odbočuj a uvádzaj príklady.

> [!question] Spurný (2025): „Rozdiel prototyp × wireframe. Prečo robiť prototyp skôr než kódiť? User research – ako a na čo. Čo sleduješ pri interaktívnom prototype (eye-tracking → heatmap)? Čo je SUS skóre?“
> **Wireframe** = statické low-fi rozloženie; **prototyp** = interaktívny model (môže byť low-fi aj hi-fi). **Prečo prototyp:** lacné/rýchle overenie, test s používateľmi pred investíciou do kódu, komunikácia v tíme, ľahká iterácia. **User research:** interview, pozorovanie, think-aloud, dotazníky → pochopiť potreby; robíme ho na začiatku aj priebežne. **Pri prototype sledujem:** správanie, kde sa zasekne, **pohyb očí (eye-tracking)** → agregácia do **heatmapy**. **SUS** = System Usability Scale, 10 otázok, 5-bodová škála, skóre 0–100, priemer ≈ 68.

> [!question] Ráček (2025): „Unified Process – fázy, iterácie, workflows, míľniky, grafy. + Prototypovanie.“
> **UP** = iteratívny/inkrementálny proces; fázy **Inception → Elaboration → Construction → Transition**, naprieč nimi workflows (requirements, analysis & design, implementation, test…), každá iterácia má míľniky. **Prototypovanie** zapadá najmä do skorých fáz (overenie požiadaviek/architektúry) – viď §6.

> [!question] Batko (2026): „UI/UX – návrh a princípy so zameraním na rôzne platformy (desktop vs mobil).“
> Kombinácia predchádzajúceho: UX/UI rozdiel, princípy návrhu a použiteľnosti, proces, a hlavne **rozdiely platforiem** (dotyk vs. myš, HW prístup, responzivita, kontext použitia). Dopytuje sa na detaily, ale pomáha dôjsť k odpovedi.

> [!summary] TL;DR pre komisiu
> Vedz **vlastnými slovami**: UX×UI (ľadovec), **CRAP**, **5 atribútov použiteľnosti**, **design thinking + iterácia**, **wireframe×prototyp** a **prečo prototypovať**, **user research** (interview/pozorovanie/think-aloud), **kval×kvant testovanie**, **A/B**, **eye-tracking/heatmapy**, **SUS**, **automatizované UI testy** (Playwright), **rozdiely desktop/mobil/web** (dotyk, kamera, poloha). Všetko **prepoj s vlastnou diplomovkou a príkladmi**.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **React medzi MVVM frameworkami:** zaradenie je zjednodušené. React má jednosmerný tok dát a sám seba opisuje ako knižnicu na UI, data binding v zmysle MVVM majú skôr Vue, Svelte alebo Angular. Over v PV247.
> - **Míľniky v Unified Process:** hlavné míľniky majú **fázy**, iterácie končia vlastným menším míľnikom a releasom. Viac v okruhu 2 a DEV 3.
> - **`::last-child`:** správny zápis pseudotriedy je s jednou dvojbodkou, `:last-child`.
> - **Nástroje:** InVision ukončil službu koncom roka 2024 a Adobe XD sa už aktívne nevyvíja. Ako príklad je najistejšia Figma.
> - **Miesta na doplnenie z prednášok:** prístupnosť (WCAG), responzívny dizajn a vývoj mobilných aplikácií sú tu len spomenuté.
