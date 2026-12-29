# DEV 2 Analýza a návrh systémov

> [!abstract] Zadanie otázky
> **Objektové metódy návrhu informačných systémov. Špecifikácia a riadenie požiadaviek. Softvérové architektúry, komponentové systémy. Návrhové a architektonické vzory. Rozhrania komponentov, kontrakty na úrovni rozhrania, OCL. Modely softvérových systémov, jazyk UML. Príklady z praxe pre všetko vyššie uvedené.** (PA103, PV167 || PV258 || PV293)

---

## 0. Ako sa to reálne skúša (insight z komisií)

Z reálnych zápisov zo skúšania vyplýva, na čo sa členovia komisie najčastejšie pýtajú. Stručne, aby si vedel, kam smerovať prípravu:

- **Ošlejšek** – najčastejšie **Use Case diagram** do hĺbky (typy aktérov, include/extend/generalizácia, extension points, _ako sa špecifikuje jeden use case_ – štruktúrovaným textom alebo sekvenčným diagramom, a **prečo textom namiesto diagramu – pretože je to kratšie**). Ďalej **interakčné diagramy** (sekvenčný vs. komunikačný, podmienky/cykly, vznik a zánik objektu za behu), **stavový diagram**, **object diagram vs. ERD**, **komponenty / kontrakty / rozhrania**, funkčné vs. nefunkčné požiadavky.
- **Bühnová** – UML všeobecne (nakresliť class diagram + popísať väzby), modely procesov a **vyvažovanie (balancing) modelov**, architektonické a návrhové vzory (vyberie MVC, aby si ho nakreslil; SOA + ako fungujú rozhrania), cloud/SOA/MVC všeobecne.
- **Batko** – **UML základné delenie (structural vs. behavioral, statické vs. dynamické)**, väzby v class diagrame (presné názvy aggregation/composition + značenie), **komponentové systémy** (ako komponent komunikuje s okolím, dependency injection, signatúra komponentu), **architektúry od monolitu cez layered po SOA** (chce počuť, že SOA je distribuovaná), Clean Code + SOLID + refaktoring + testovanie.
- **Ráček** – UML diagramy mapované na fázy **Unified Process**, **agilný vs. prediktívny vývoj, SCRUM, iteratívny/inkrementálny**, procesné diagramy (activity, BPMN, use case), porovnanie Class diagramu a E-R diagramu, normalizácia.
- **Spurný** – typy požiadaviek (FP/NFP + príklady), use case (aktér, include/extends, dedičnosť), **user stories**, životný cyklus SW a mapovanie fáz na diplomovku, BPM (a aká je UML alternatíva k BPM), používateľské rozhrania (prototyp vs. wireframe).
- **Dohnal** – MVC, SOA (prečo, praktická aplikácia), softvérové architektúry a návrhové vzory s príkladom na každý typ, BPM/BPMN.
- **Jakubíček / Rambousek / Macák / Plhák / Pastva / Lexa / Bártek** – návrhové vzory (rozdelenie, vyber dva a popíš s príkladom), MVC vs. MVVM (data binding), 4-vrstvová architektúra (DAL, Infrastructure, Business, Presentation), ORM a lazy loading, middleware, REST vs. SOAP, fázy vývoja, používateľské rozhrania.

> [!tip] Univerzálna rada
> Komisia väčšinou navádza a nechce „nachytať“. Chce **presné názvy**, schopnosť **nakresliť** diagram a **uviesť príklad z praxe** (najlepšie z vlastnej diplomovky). Stačí poznať veci z materiálov + logicky odvodiť.

---

## 1. Objektové metódy návrhu informačných systémov

### 1.1 Prečo vôbec návrh a dekompozícia?

Hlavná výzva SW vývoja **nie je** dodať softvér spĺňajúci funkčné požiadavky, ale:

- **Maintainability (udržiavateľnosť)** – schopnosť upravovať kód kvôli opravám chýb a novým požiadavkám.
- **Quality (kvalita)** – splnenie kvalitatívnych aspektov: efektivita, bezpečnosť, spoľahlivosť.

Prečo je to ťažké:

- **Complexity** – dnešné systémy sú príliš veľké na to, aby sa riadili ako celok → riešením je **dekompozícia** systému na menšie súdržné časti (dajú sa lepšie udržiavať a merať ich kvalitu).
- **Changing requirements** – požiadavky sa menia aj počas vývoja → dekompozícia (malé izolované časti s jasnou zodpovednosťou a komunikačnými protokolmi) lokalizuje zmeny; **process management** (riadenie požiadaviek, vývoja, testov); **quality assurance**.

Tri piliere riešenia: **Process management**, **Quality assurance**, **System decomposition**.

### 1.2 Štruktúrovaný vs. objektový prístup

- **Štruktúrovaný program** – procedúry alokované v pamäti pred spustením; čítajú/zapisujú dáta z dátových segmentov a volajú iné procedúry. Oddelené funkčné a dátové modely (kontextový diagram, DFD, ERD…), zložité vzťahy hlavne medzi funkčným a dátovým modelom.
- **Objektový program** – objekty/komponenty spolupracujú tým, že si posielajú správy (volajú metódy a čakajú na odpoveď); objekty môžu vytvárať iné objekty; dáta a zodpovednosti sú rozprestreté medzi objekty, ktoré dynamicky vznikajú/zanikajú v pamäti. **Zapuzdrenie** dát a operácií → tesná väzba dáta↔funkcie je skrytá vnútri, medzi časťami je voľná väzba.

> [!note] Identita
>
> - V **ERD**: identita = primárny kľúč.
> - V **class diagrame**: identita = adresa objektu v pamäti (dá sa však zmeniť). Na rozdiel od ER modelu nie sú M:N vzťahy problém (možno mať pole odkazov na oboch stranách), ale riešenia sa líšia v udržiavateľnosti a efektivite.

### 1.3 Objektové základy

- **Objekt** – najmenšia behová entita ukladajúca dáta za vrstvou verejných metód/rozhraní.
- **Trieda** – statický pohľad (design-time) na svoje objekty.
- **Stav** – konkrétne hodnoty atribútov (polí).
- **Správanie** – definované metódami; môže byť ovplyvnené stavom.
- **Identita** – daná adresou objektu (default).

### 1.4 Abstrakcia

**Abstrakcia** = klasifikácia objektov a tried (čo reálne reprezentujú v systéme). Existuje veľa možných (správnych) abstrakcií; najlepšia závisí od požiadaviek systému (aplikačnej domény). Voľba abstrakcie je kľúčová, pretože ovplyvňuje **rozdelenie zodpovedností**.

Abstrakciu jednej triedy ovplyvňujú: **atribúty** (možné stavy), **metódy** (správanie), **okolitý kontext** (susedné triedy/objekty).

> [!warning] Častá chyba
> Generická abstrakcia kvôli znovupoužiteľnosti triedy naprieč systémami zavádza nepoužívanú funkcionalitu → znižuje udržiavateľnosť. **Reusability funguje pre komponenty, NIE pre triedy/objekty** – triedy sú tesne zviazané so susedmi, komponenty len voľne cez kontrakty.

### 1.5 Dedičnosť vs. asociácia (agregácia)

- **Dedičnosť** – „každý cicavec je zviera“; objekty **nikdy nemenia** príslušnú triedu (typ) počas života.
- **Asociácia** – flexibilnejšia, väzby vznikajú a menia sa za behu.
- Pravidlo: **Nikdy nepoužívaj dedičnosť, ak sa rola objektu môže meniť v čase.** Dedičnosť možno vždy nahradiť asociáciou. Reálna dekompozícia oba princípy mixuje.

### 1.6 SOLID princípy

Návrhové princípy pre zrozumiteľnejší, flexibilnejší a udržiavateľnejší softvér:

|Princíp|Význam|
|---|---|
|**S** – Single Responsibility|Každý modul/trieda/funkcia má zodpovednosť za **jednu** časť funkcionality a zapuzdruje ju. → viac menších tried s úzko zameranými metódami.|
|**O** – Open/Closed|Entity sú **otvorené pre rozšírenie, uzavreté pre modifikáciu**. Nová funkcionalita = nové metódy/triedy, nie zmeny existujúceho kódu.|
|**L** – Liskov Substitution|Kdekoľvek sa očakáva inštancia triedy, možno dosadiť inštanciu jej podtriedy bez narušenia vlastností programu. (viď obmedzenia na signatúry a správanie – kap. 7)|
|**I** – Interface Segregation|Rozdeľ veľké rozhrania na menšie a špecifické, aby klienti poznali len metódy, ktoré ich zaujímajú.|
|**D** – Dependency Inversion|Závis od **abstrakcií, nie od konkrétnych implementácií**.|

**Liskov – pravidlá pre signatúry:**

- Argumenty podtried musia byť **kontravariantné** (rovnako alebo viac generické než pri bázovej triede).
- Návratový typ musí byť **kovariantný** (rovnako alebo menej generický, t. j. viac odvodený).
- Podtyp nesmie vyhadzovať nové výnimky (len podtypy výnimiek nadtypu).

**Liskov – behaviorálne podmienky (History constraint):** nové/upravené členy nesmú meniť stav objektu spôsobom, ktorý by bázová trieda nedovolila (klasický príklad: `MechanicalDuck`, ktorá nezakváka bez batérie, porušuje očakávania).

> [!note] Polymorfizmus
> Produkt dedičnosti a dynamického viazania. Podtrieda dedí meno metódy, ale môže mať inú implementáciu. (Klasická otázka: aký je výstup `ClassA o = new ClassB(); o.print();` → použije sa implementácia z `ClassB`.)

---

## 2. Modely softvérových systémov, jazyk UML

### 2.1 Prehľad UML diagramov

UML diagramy sa delia na dve hlavné skupiny (obľúbená otázka **Batka**):

**Štrukturálne (statické):**

- **Class diagram** (hlavný model), Object diagram, Component diagram, Deployment diagram, Package diagram, Composite structure, Profile.

**Behaviorálne (dynamické):**

- **Use Case diagram**, **Sequence diagram**, **Communication diagram**, **State machine diagram**, **Activity diagram**, Timing, Interaction overview.

> [!tip] Statický × dynamický pohľad
> Class diagram je statický model, ale **v analytickej fáze sa používa hlavne na vyjasnenie správania** (funkčných požiadaviek). Sequence/Activity/State zachytávajú dynamiku.

### 2.2 Class diagram (väzby – obľúbené u komisie)

Vzťahy medzi triedami (komisia chce **presné názvy a grafické značenie**):

|Vzťah|Význam|Notácia|
|---|---|---|
|**Asociácia**|štrukturálny vzťah, „pozná/používa“|čiara|
|**Agregácia**|„má“ / celok-časť, slabá (zdieľanie častí)|prázdny kosoštvorec ◇|
|**Kompozícia**|silné vlastníctvo, časť neprežije celok|plný kosoštvorec ◆|
|**Generalizácia / dedičnosť**|„je“|prázdna trojuholníková šípka ▷|
|**Závislosť**|dočasná väzba (parameter, lokálna premenná)|čiarkovaná šípka|
|**Realizácia**|implementácia rozhrania|čiarkovaná trojuholníková šípka|

Ďalej: **multiplicita** (0..1, 1, 0..\*, 1..\*), **navigovateľnosť**, **role names**, atribúty `viditeľnosť name : Type`, metódy (v class diagrame sú to **metódy**, nie funkcie/procedúry – pozn. Ráček).

![uml_notation|322](../claude/img/uml_notation.png)

### 2.3 Object diagram vs. ERD (Ráček)

- **Object diagram** = snímka konkrétnych inštancií v určitom okamihu (objekty + linky + hodnoty atribútov).
- **Class diagram vs. ERD**: Class diagram má navyše **metódy** (správanie), zatiaľ čo ERD popisuje len dáta; identita v ERD = primárny kľúč, v OO = adresa v pamäti. Class umožňuje M:N priamo (pole na oboch stranách), ERD potrebuje väzobnú entitu. Súvisí aj **normalizácia** (1NF–4NF) pri ERD/dátovom modeli.

### 2.4 Use Case diagram (Ošlejšek – do hĺbky!)

**Prvky:**

- **Systém** (rámček = hranica systému, _system boundary_).
- **Aktéri** – **3 typy**: (1) osoby/používatelia (používateľské roly), (2) externé systémy, (3) **čas / časované akcie** (časovač). Medzi aktérmi môže byť **generalizácia**.
- **Prípady použitia (use cases)** – elipsy.

**Vzťahy:**

- **`<<include>>`** – UC vždy zahŕňa iný UC (povinné, spoločné správanie vyňaté von).
- **`<<extend>>`** – rozširuje funkcionalitu **podmienene**; jej použitie je „na uváženie“ – ale POZOR, samotná odpoveď „rozširuje funkčnosť“ Ošlejškovi **nestačí**: extend sa používa v špecifických prípadoch, má **extension points** (body rozšírenia) a môže mať dodatočné atribúty/podmienky.
- **Generalizácia** – medzi UC aj medzi aktérmi.

**Ako sa špecifikuje jeden use case** (kľúčová podotázka):

- **Štruktúrovaným textom** (scenár: hlavný tok, alternatívne toky, predpoklady, výsledok) – **ALEBO**
- **sekvenčným diagramom**.
- **Prečo radšej text než diagram?** Nie je potrebné byť úplne formálny vzhľadom na účel UC diagramu a **textový opis je kratší** (to chce Ošlejšek počuť).

![use_case_diagram|425](../claude/img/use_case_diagram.webp)

### 2.5 Interakčné diagramy (Sequence / Communication)

- **Sequence diagram** – časová os, lifelines, správy (synchrónne/asynchrónne/návratové), aktivácia.
    - **Vznik objektu za behu**: `<<create>>`; **zánik**: `<<destroy>>` (krížik na konci lifeline).
    - **Podmienky a cykly** – pomocou **combined fragments**: `alt` (podmienka/vetvenie), `opt` (voliteľné), `loop` (cyklus), `par`, `ref`.
- **Communication (collaboration) diagram** – rovnaká informácia ako sequence, ale zdôrazňuje **štruktúru väzieb** medzi objektmi; správy číslované (1, 1.1, 1.2…). **Sekvenčný a komunikačný sa dajú vzájomne mapovať** a veľmi sa nelíšia (len dôraz: čas vs. štruktúra).

![sequence_diagram|494](../claude/img/sequence_diagram.webp)

### 2.6 State machine diagram (stavový diagram)

- **Stavy** (states), **prechody** (transitions), **udalosti** (events) spúšťajúce prechody, **akcie** (actions), **strážne podmienky** (guards).
- **Determinizmus** – z daného stavu pri danej udalosti vedie najviac jeden prechod.
- **Podstavy (substates) a dedičnosť** – z ľubovoľného podstavu sa dá dostať mimo rodičovského stavu.
- Vhodný na zachytenie **vnútorných stavov komponentov**.

![uml_state_diagram](../claude/img/uml_state_diagram.webp)

### 2.7 Activity diagram

- Tok aktivít/akcií, vetvenie (decision/merge), súbeh (fork/join), swimlanes (oddiely zodpovednosti). Vhodný na opis správania poskytovaných služieb a procesov. Dá sa mapovať na sekvenčný diagram.

![uml_activity_diagram|327](../claude/img/uml_activity_diagram.webp)

### 2.8 Konceptuálny (analytický) class diagram

Tzv. **problem domain model** – používa termíny/koncepty aplikačnej domény (nie triedy programovacieho jazyka). Popisuje doménu pomocou termínov (tried), ich vlastností (atribútov) a kontextu (asociácie s multiplicitou). Tri úrovne detailu: **Conceptual Information Model → Information Design Model → Class Design Model** (konkrétny jazyk).

### 2.9 BPMN / BPM (Spurný, Dohnal, Ráček)

**BPMN** (Business Process Model and Notation) – modelovanie biznis procesov. Základné kategórie prvkov:

- **Flow Objects**: Events (start/intermediate/end), Activities (task, sub-process), Gateways (rozhodovacie – XOR, AND, OR).
- **Connecting Objects**: Sequence Flow (riadi poradie – POZOR, **neprenáša dáta**!), Message Flow, Association.
- **Swimlanes**: Pools a Lanes (kto čo robí).
- **Artifacts**: Data Objects, Groups, Annotations.

**UML alternatíva k BPM** = **Activity diagram**. Na čo BPM: zrozumiteľná komunikácia procesov medzi biznisom a vývojom; konzistencia s ostatnými diagramami.

![uml_bpmn](../claude/img/uml_bpmn.png)

### 2.10 Konzistencia a vyvažovanie modelov (Bühnová)

- **Konzistencia vnútri modelu** a **konzistencia medzi modelmi** (napr. use case ↔ class ↔ sequence).
- **Vyvažovanie modelov (balancing)** – priebežné dopracúvanie a synchronizácia; iteratívne modelovanie pomáha riešiť zložitý životný cyklus.

---

## 3. Špecifikácia a riadenie požiadaviek

### 3.1 Typy požiadaviek (Spurný, Ošlejšek)

|Typ|Opis|Plán implementácie v…|
|---|---|---|
|**Funkčné (FP)**|čo systém robí; vzťahuje sa na requirements analysis a use case modeling. V komponentových systémoch aj vnútorná funkčnosť komponentov a medzikomponentová spolupráca (kontrakty).|system **design**|
|**Nefunkčné (NFP)**|obmedzenia na použité technológie (HW/SW kompatibilita, middleware).|(technológie)|
|**Extra-funkčné**|kvalitatívne obmedzenia: response time v X % volaní (performance), dostupnosť X % mesačne (reliability).|system **architecture**|

> Príklady FP: „Po naskenovaní čiarového kódu sa pridá položka na účtenku.“ NFP: „Musí bežať na PostgreSQL aj Oracle.“ Extra-funkčné: „99,9 % volaní odpovie do 10 ms.“

### 3.2 User stories (Spurný)

Krátky formát z pohľadu používateľa: **„Ako `<rola>` chcem `<cieľ>`, aby som `<prínos>`.“** Doplnené **akceptačnými kritériami** (často Given–When–Then). Vhodné na agilný vývoj; hrubšie než plný textový use case, podporujú diskusiu.

### 3.3 Use cases vs. user stories

- **Use case** = detailný scenár interakcie (hlavný + alternatívne toky), formálnejší.
- **User story** = stručná, zameraná na hodnotu, rozpracúvaná v konverzácii s product ownerom.

---

## 4. Návrhové vzory (Design Patterns) a analytické vzory

### 4.1 Čo je vzor a história

- **Christopher Alexander (1977–79)** – pojem „pattern“ pre architektúru budov/miest; _pattern language_. Definícia: „Každý vzor popisuje problém, ktorý sa opakuje, a jadro jeho riešenia tak, že ho možno použiť miliónkrát, nikdy nie rovnako.“
- **GoF (Gamma, Helm, Johnson, Vlissides), 1995** – _Design Patterns: Elements of Reusable Object-Oriented Software_.
- **Martin Fowler, 1997** – _Analysis Patterns_.

**Úrovne vzorov:** kódové (coding) → návrhové (design) + analytické/biznis → architektonické. Spoločný cieľ: zlepšiť kvalitu návrhu (špecifickú alebo udržiavateľnosť).

### 4.2 Vlastnosti a riziká vzorov

- Vzor **nie je hotový návrh**, je to meta-model, ktorý treba **inštanciovať**, zvážiť kompromisy a kombinovať s inými. Použitie je **kreatívny proces**, nie mechanický.
- Spoločný slovník („tu použijeme Observer“) → lepšia komunikácia, rýchlejší návrh.
- **Riziká**: aplikácia čo najviac vzorov ≠ dobre; riešenie nesprávneho problému; podobná vizuálna štruktúra rôznych vzorov (State vs. Strategy).

### 4.3 Elementy opisu vzoru (GoF)

Essential: **Pattern name, Problem (kedy aplikovať), Solution (prvky a vzťahy), Consequences (výsledky a kompromisy)**. Plný GoF formát navyše: Intent, Motivation, Applicability, Structure, Participants, Collaborations, Implementation, Sample Code, Known Uses, Related Patterns.

### 4.4 Klasifikácia GoF vzorov

|Účel ↓ / Scope →|**Class**|**Object**|
|---|---|---|
|**Creational**|Factory Method|Abstract Factory, Builder, Prototype, Singleton|
|**Structural**|Adapter (class)|Adapter (object), Bridge, Composite, Decorator, Facade, Flyweight, Proxy|
|**Behavioral**|Interpreter, Template Method|Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Visitor|

- **Creational** – inicializácia a konfigurácia objektov; skrývajú proces tvorby.
- **Structural** – oddeľujú rozhranie od implementácie; skladajú triedy/objekty.
- **Behavioral** – dynamické interakcie; rozdelenie behaviorálnej zodpovednosti.

### 4.5 Creational vzory

**Singleton** – jediná inštancia s globálnym prístupovým bodom.

- _Použitie_: musí existovať práve jedna inštancia dostupná z dobre známeho bodu.
- _Dôsledky_: kontrolovaný prístup, redukcia globálnych premenných, možno z neho odvodiť podtriedu.
- _Kritika (anti-pattern)_: globálny stav (code smell), porušuje SRP, zle sa testuje, problémy s konkurenciou. Riešenie: **dependency injection + ORM** (Spring).

![dp_singleton](../claude/img/dp_singleton.png)

**Factory Method** – deleguje vytvorenie produktu na podtriedy (`createDocument()`). Použi, keď trieda nepozná vopred triedu objektov, ktoré tvorí.

![dp_factory_method](../claude/img/dp_factory_method.png)

**Builder** – postupne (per partes) vytvára zložitý produkt; oddeľuje konštrukciu od reprezentácie. **Director** riadi, **ConcreteBuilder** stavia. Príklad: `StringBuilder`, `DocumentBuilder`.

![dp_builder](../claude/img/dp_builder.png)

**Abstract Factory** – vytvára **rodiny kompatibilných produktov** (napr. iOS vs. Android widgety). Konkrétna factory býva Singleton.

![dp_abstract_factory](../claude/img/dp_abstract_factory.png)

**Prototype** – nové inštancie klonovaním vzorového objektu (`clone()`).

![dp_prototype](../claude/img/dp_prototype.png)

### 4.6 Structural vzory

**Adapter (Wrapper)** – prevádza rozhranie existujúcej triedy na to, ktoré potrebujeme.

![dp_object_adapter](../claude/img/dp_object_adapter.png)

- **Class adapter** (viacnásobná dedičnosť) vs. **Object adapter** (delegácia na adaptee – funguje aj pre podtriedy adaptee).

![dp_class_adapter](../claude/img/dp_class_adapter.png)

**Bridge** – oddeľuje **abstrakciu od implementácie**, aby sa dali meniť nezávisle (napr. TV × ovládač). Rozdiel od Adaptera: Bridge sa navrhuje vopred pre nezávislú variabilitu, Adapter mení rozhranie existujúceho objektu (ex post).

![dp_bridge](../claude/img/dp_bridge.png)

**Composite** – strom celok-časť; klient zaobchádza s listami aj kompozitmi **jednotne** (`operation()`, `add`, `remove`). Príklad: `java.awt.Container#add`.

![dp_composite](../claude/img/dp_composite.png)

**Decorator** – dynamicky pridáva zodpovednosti objektu (alternatíva k explózii podtried). Príklad: `BufferedWriter(new FileWriter(...))`. Rozdiel od Strategy: decorator mení „šupku“ (rozširuje správanie), strategy mení „vnútro“ (vymieňa správanie).

![dp_decorator](../claude/img/dp_decorator.png)

**Facade** – jednoduché rozhranie k zložitému subsystému; znižuje väzby klient↔subsystém.

![dp_facade](../claude/img/dp_facade.png)

**Flyweight** – zdieľanie mnohých jemných objektov (úspora pamäte). **Intrinsic state** (zdieľaný, nezávislý od kontextu) vs. **extrinsic state** (závisí od kontextu, odovzdáva klient). Príklad: `Integer.valueOf()` cachuje −128..127.

![dp_flyweight](../claude/img/dp_flyweight.png)

**Proxy** – zástupca reálneho objektu (remote / virtual / protection / smart reference). Príklad: `Collections.unmodifiableList()`.

![dp_proxy](../claude/img/dp_proxy.png)

> [!note] Podobné vzory zavádzajúce medzičlánok
> **Decorator** (reťazí správanie) × **Object Adapter** (mení rozhranie) × **Proxy** (vloží kód pred volanie – bezpečnosť, vzdialené pripojenie).

### 4.7 Behavioral vzory

**Iterator** – jednotný prechod kolekciou bez odhalenia vnútornej reprezentácie (`first/next/hasNext/current`). Bez iterátora by v Jave nebol for-each.

![dp_iterator](../claude/img/dp_iterator.png)

**Strategy** – rodina zameniteľných algoritmov; eliminuje switch-case; alternatíva k tvorbe podtried. Context drží stratégiu ako parameter.

![dp_strategy](../claude/img/dp_strategy.png)

**State** – objekt mení správanie pri zmene vnútorného stavu; robí prechody stavov explicitnými.

> [!tip] State vs. Strategy (obľúbené porovnanie)
>
> - State drží odkaz na **context**, Strategy nie.
> - State sa môže **sám nahradiť** (zmeniť stav contextu), Strategy nie.
> - Strategy sa odovzdáva ako **parameter**, State si vytvára context sám.
> - Strategy rieši **jednu konkrétnu úlohu**, State poskytuje implementáciu pre (skoro) všetko, čo context robí.

![dp_state](../claude/img/dp_state.png)

**Observer** (publish-subscribe) – závislé objekty sa aktualizujú pri zmene subjektu (`attach/detach/notify` → `update`). „Hollywood principle: Don't call me, I'll call you.“ Príklad: `java.util.Observer/Observable`, `EventListener`.

![db_observer](../claude/img/db_observer.png)

**Memento** – uloží a obnoví stav objektu bez porušenia zapuzdrenia (Originator, Memento, Caretaker). Príklad: serializácia, `Date#getTime/setTime`.

![dp_memento](../claude/img/dp_memento.png)

**Visitor** – pridáva nové operácie ako externé triedy nad štruktúrou objektov (double dispatch: `accept(visitor)` → `visitElementX(this)`). Ľahké pridávať operácie, ťažké pridávať nové prvky.

![db_visitor](../claude/img/db_visitor.png)

**Command** – požiadavka ako objekt (možno radiť do frontu, logovať, undo). **Chain of Responsibility** – požiadavka delegovaná po reťazci zodpovedných. **Mediator** – koordinuje interakcie medzi objektmi. **Template Method** – kostra algoritmu s krokmi doplnenými podtriedou. **Interpreter** – interpret malej gramatiky.

![db_command](../claude/img/db_command.png)

### 4.8 Analytické vzory (Fowler)

Používajú sa v **analytickej fáze** na konceptuálnom (problem domain) modeli; umožňujú zachytiť funkčné požiadavky „efektívne“ (bez stáleho prekresľovania) a **riadia kladenie otázok** analytikom. Založené na data modelingu (ERD / class diagram). Kľúčové UML modely pre analýzu: **Use Case** (používateľské požiadavky) + **konceptuálny class diagram**.

**9 kolekcií (65 vzorov + 21 podporných):**

1. **Accountability** – organizačná štruktúra a zodpovednosti.
2. **Observations and Measurements** – merané hodnoty (základ dátových štruktúr).
3. **Observations for Corporate Finance** – finančné analýzy.
4. **Referring to Objects** – identifikácia objektov.
5. **Inventory and Accounting** – pohyb zdrojov medzi „vreckami“.
6. **Planning, Trading, Derivative Contracts, Trading Packages** – plány, obchod, financie.

**Vybrané vzory:**

- **Party** – zjednotený nadtyp osoby a organizácie (subjektov vo vzťahu zodpovednosti).
- **Organization Hierarchies** – rekurzívny vzťah parent–children (flexibilná hierarchia); pridanie novej úrovne = nová podtrieda + OCL pravidlo, nie prekreslenie.
- **Organization Structure** – viac paralelných hierarchií / meniacich sa v čase (dôraz na pravidlá, TimePeriod).
- **Accountability** = kombinácia Party + Organization Structure; `AccountabilityType` určuje povahu vzťahu.
- **Accountability Knowledge Level** – connection rules obmedzujúce platné páry parent/child (knowledge level konfiguruje operational level).
- **Quantity / Conversion Ratio / Compound Units** – hodnoty + jednotky + prevody (motivácia: Mars Climate Orbiter – zámena jednotiek za 327 M$).
- **Measurement** (kvantitatívne) vs. **Observation** (kvalitatívne – PhenomenonType + Phenomenon).
- **Name / Identification Scheme** – identifikácia objektov (viac schém: meno, rodné číslo, čiarový kód…).
- **Account / Transaction** (Inventory & Accounting) – princíp zachovania: položku nemožno vytvoriť/zničiť, len presunúť; `balance = sum(entries.amount)`, pri transakcii `sum(entries.amount)=0`.

> **Analytické vs. design vzory**: analytické zachytávajú funkčné požiadavky na konceptuálnom modeli (termíny domény); design vzory riešia udržiavateľnú dekompozíciu tried na úrovni atribútov, metód a presných vzťahov.

---

## 5. Softvérové architektúry a architektonické vzory

### 5.1 Čo je SW architektúra

> „Software architecture are those decisions that are hard to change.“ – M. Fowler

Architektúra = množina **základných návrhových rozhodnutí** o systéme; štruktúra zložená zo SW prvkov, ich navonok viditeľných vlastností a vzájomných vzťahov (Bass et al.), + princípy návrhu a vývoja. **Robert C. Martin**: dobrý architekt **maximalizuje počet rozhodnutí, ktoré nemusí urobiť** (odložiť rozhodnutia o UI, DB, frameworku).

### 5.2 Stavebné prvky

- **Modules (moduly)** – kusy SW realizujúce funkcionalitu (komponenty, mikroslužby, procesy, vlákna, subsystémy). Často bežia paralelne → modelujeme **distribuované systémy**.
- **Connectors (konektory)** – komunikačné kanály a rozhrania modulov (volanie metód, kanály správ, publish-subscribe, protokoly); majú vlastnú vnútornú logiku; v komponentových systémoch ich realizuje **framework**.
- **Deployment (nasadenie)** – mapovanie modulov a konektorov na HW/SW zdroje (servery, OS, cloud).

### 5.3 Štýly vs. vzory

- **Architektonický štýl** – súhrnné architektonické princípy ovplyvňujúce kód (plytšia znalosť domény, všeobecné pravidlá).
- **Architektonický vzor** – generické riešenie návrhu architektúry pre opakujúci sa problém, parametrizovateľné kontextom (hlbšia znalosť domény).

### 5.4 Client-Server a P2P

- **Server** – reaktívna entita (len odpovedá), **Client** – aktívna (iniciuje). Dôvody: rôzne HW/SW nároky, rôzni dodávatelia, horizontálna (viac klientov) a vertikálna (silnejší server) škálovateľnosť.
- **P2P (peer-to-peer)** – peers sú rovnocenní (poskytujú aj žiadajú služby); zovšeobecnenie client-server. Príklady: BitTorrent, Skype.
- **Tiers**: 2-tier → 3-tier → N-tier (distributed presentation / presentation / application / data management).

### 5.5 Vrstvená architektúra (Layered) – obľúbená u komisie

Štruktúruje aplikáciu do **vrstiev na rôznych úrovniach abstrakcie**.

**Pravidlá:**

- Vyššia vrstva = vyššia abstrakcia.
- Vrstva N poskytuje služby vrstve N+1, deleguje podúlohy na N−1.
- Služby vrstvy N používa **len** vrstva N+1 (jednosmerne – to chce počuť Batko!).

**Dynamika:** top-down (klient → nadol), bottom-up (driver → nahor), cez podmnožinu vrstiev (cache).

**Dôsledky:** + znovupoužiteľnosť, štandardizácia, lokálne závislosti (testovateľnosť), zameniteľnosť vrstiev (Proxy pre remote, Adapter na adaptáciu rozhrania, Bridge na dynamickú výmenu). − kaskády zmien, nižšia efektivita (overhead), náročná granularita vrstiev.

**Varianty:** Relaxed Layered (vrstva smie použiť všetky nižšie – open/closed layers, fast-lane reader), Layering Through Inheritance.

**Klasické vrstvy:** Presentation → Business → Persistence → Database.

**4-vrstvová / iDesign Method (Macák):**

- **Presentation** – komunikácia s klientom, žiadna biznis logika (kto žiada).
- **Service** – orchestruje use cases, workflow (čo treba urobiť).
- **Domain model** – vykonáva biznis logiku naprieč use cases (ako to implementovať).
- **Resource Access** – prístup k zdrojom (DB, REST endpointy – odkiaľ dáta).
- **Utilities** – cross-cutting concerns (security, logging, reporting).

### 5.6 Repository

Interakcia s dátami cez **centrálny repository**, ktorý sprostredkúva prístup medzi dátovou vrstvou a biznis vrstvami. Izoluje doménové objekty od kódu prístupu k DB; mapuje slabo typované dáta (DB) na silne typované doménové entity; funguje aj ako cache.

### 5.7 MVC, MVP, MVVM (Bühnová, Dohnal, Macák)

**MVC (Model-View-Controller):**

- **Model** – funkčné jadro + dáta; registruje a notifikuje závislé View/Controller (Observer!).
- **View** – prezentácia; každý View si vytvára **Controller** (1:1).
- **Controller** – prijíma vstupné udalosti, prekladá ich na požiadavky pre Model alebo View.
- Striktne oddeľuje vstup a výstup. Použitie: webové aplikácie (Spring MVC, ASP.NET MVC). + viac pohľadov na jeden model, synchronizácia, vymeniteľnosť. − zložitosť, tesná väzba View↔Controller a na Model.

**MVP (Model-View-Presenter):** variant pre „widget“ a moderný web; **Presenter** manipuluje model aj aktualizuje view.

**MVVM (Model-View-ViewModel):** View **nepristupuje k modelu priamo**; **ViewModel** vystavuje properties/commands a zaisťuje **data binding** (to chce Macák počuť). Známe z WPF/Angular/Vue.

![mvc_mvp_mvvm](../claude/img/mvc_mvp_mvvm.png)

> [!tip] MVC vs. tiers/layers (Ošlejšek)
> MVC je vzor pre **interakciu/prezentáciu** (typicky v presentation layer), zatiaľ čo layered/tiered architektúra delí celý systém na **vrstvy abstrakcie**. Dajú sa kombinovať (MVC klient + vrstvený server). **Layered** = logické vrstvy; **tiered** = fyzické rozdelenie (deployment).

### 5.8 Broker

Štruktúruje **distribuované** systémy s oddelenými komponentmi komunikujúcimi cez vzdialené volanie. **Broker** koordinuje komunikáciu (nájde server, odovzdá správu). Prvky: Clients, Servers, Broker, **Client-side / Server-side proxy**, Bridges (prepojenie dvoch brokerov). Príklady: **CORBA, ESB (Enterprise Service Bus)**, Apache Camel, Mule. + lokačná transparentnosť, interoperabilita. − efektivita, fault tolerance, ladenie.

![broker_architecture](../claude/img/broker_architecture.png)

### 5.9 Microkernel (Plug-in)

Jadro = **minimálna funkcionalita** + **plug-in komponenty** (samostatné, ideálne bez vzájomných závislostí, dajú sa pridávať/odoberať za behu). Registry plug-inov (meno, kontrakt, protokol). Príklady: Eclipse, VS Code, webové prehliadače, IDE. + prenositeľnosť, rozšíriteľnosť, oddelenie mechanizmov (jadro) a politík (plug-iny). − viac medziprocesovej komunikácie.

![microkernel_architecture](../claude/img/microkernel_architecture.png)

### 5.10 Pipes & Filters (Pipeline)

Spracovanie **prúdu dát**; každý krok = **filter**, prepojené **pipes**. Filtre: **Producer (source)**, **Transformer (map)**, **Tester (reduce)**, **Consumer (sink)**. Filtre sú samostatné, väčšinou bezstavové, robia jednu úlohu. Aktívny vs. pasívny filter; push-only / pull-only / pull-push pipeline. Príklady: UNIX shell rúry, OpenGL pipeline, Java streams, MapReduce, CEP. + flexibilita, znovupoužitie, paralelizácia. − zdieľanie stavu, overhead transformácie dát.

![pipes_and_filters_architecture](../claude/img/pipes_and_filters_architecture.jpg)

### 5.11 Blackboard

Pre problémy bez deterministickej stratégie. **Blackboard** (centrálne úložisko + slovník), **Knowledge sources** (nezávislé subsystémy komunikujúce len cez blackboard), **Control** (monitoruje a plánuje). Príklady: AI systémy, Bayesovské siete. + experimentovanie, znovupoužitie. − testovanie, nezaručené riešenie, efektivita.

### 5.12 Monolit → SOA → Microservices (Batko, Dohnal)

**Monolitická architektúra** – celá aplikácia ako jeden nasaditeľný celok. Zahŕňa štýly: **layered, pipeline, microkernel**.

- nízke náklady, jednoduchosť, dobrá voľba pre malé apps / štartovací bod / nejasné požiadavky.
- pád jednej časti zhodí celok, dlhý startup, zlá škálovateľnosť, horšia modularita/elasticita.

**SOA (Service-Oriented Architecture)** – systém zložený zo **služieb** s definovanými rozhraniami; **distribuovaná** (to chce Batko počuť – rozdiel od layered). Prístupy budovania: **top-down** vs. **bottom-up**. Komunikácia SOAP/REST, často cez **ESB**.

**Microservices** – jemne granulované, nezávisle nasaditeľné a škálovateľné služby, vlastný data store; vhodné s **DDD bounded contexts**.

**Vrstvená vs. SOA:** vrstvená je typicky monolitická a komunikuje jednosmerne medzi vrstvami; SOA je **distribuovaná**, služby komunikujú cez sieťové rozhrania.

![monolith_soa_microservices](../claude/img/monolith_soa_microservices.png)

### 5.13 Domain-Driven Design – strategický návrh (PV293)

**DDD** = prístup k návrhu, ktorý modeluje softvér podľa domény na základe vstupu **doménových expertov**; iteratívna spolupráca inžinierov a expertov.

**Kľúčové pojmy:**

- **Ubiquitous Language** – spoločný rigorózny jazyk vývojárov a používateľov; doménový model na ňom stojí; vyvíja sa v čase.
- **Bounded Context** – explicitne vymedzený rozsah, v ktorom platí **jeden** model (napr. „product“ v sklade vs. v košíku). Musí byť čo najviac jednotný. **Bounded Context ≠ Module** (moduly len vytvárajú menné priestory).
- **Context Map** – diagram bounded contextov a ich prepojení.
- **Subdomains**: **Core domain** (kde musí firma vynikať – strategická investícia), **Supporting subdomain** (dôležitá, ale nie core – custom/outsourcing), **Generic subdomain** (off-the-shelf).
- **Big Ball of Mud** – antipattern, ktorému sa vyhýbame.

**Context Mapping patterns (vzťahy tímov/kontextov):**

- **Partnership** – dva tímy uspejú/zlyhajú spoločne, synchronizácia.
- **Shared Kernel** – zdieľaný malý spoločný model (ťažko sa udržiava).
- **Customer-Supplier** – upstream (U) dodávateľ, downstream (D) zákazník.
- **Conformist** – downstream sa prispôsobí upstream modelu (upstream nemá motiváciu pomáhať).
- **Anticorruption Layer (ACL)** – najviac defenzívne; prekladová vrstva izolujúca downstream model od cudzích konceptov.
- **Open Host Service** – otvorený protokol/API ku kontextu ako sada služieb.
- **Published Language** – dobre dokumentovaný jazyk výmeny (JSON Schema, Swagger, Protobuf, Avro).
- **Separate Ways** – integrácia by nepriniesla úžitok.

### 5.14 DDD – taktický návrh (PV293)

- **Entity** – modeluje individuálnu vec s **unikátnou identitou (ID)**; obvykle **mutable** (stav sa mení v čase); rovnosť podľa identity; dlhší životný cyklus (perzistencia v DB).
- **Value Object** – **immutable** koncepčný celok **bez identity**; rovnosť podľa hodnôt atribútov; popisuje/kvantifikuje entitu; kratší životný cyklus.
- **Aggregate** – zhluk doménových objektov ako **jeden celok**; jedna entita je **Aggregate Root**; môže obsahovať Value Objects. Aggregate je základná jednotka načítania/ukladania; **transakcia nesmie prekračovať hranice agregátu**.
- **Domain Event** – niečo, čo sa stalo v minulosti (sloveso v minulom čase), o čom chcú vedieť iné časti domény; implementuje side-effects naprieč agregátmi; pre škálovateľnosť **eventual consistency**.
- **Command** – inštrukcia na vykonanie operácie medzi agregátmi (môže byť odmietnutá validáciou).
- **Event Sourcing** – namiesto ukladania stavu agregátu sa ukladajú **všetky domain events** (event store). **Projection** = read-only denormalizovaný pohľad odvodený z eventov (často cachovaný); môže ich byť viac. **Snapshot** kvôli výkonu.

**Štyri pravidlá agregátov:**

1. Chráň biznis invarianty vnútri hraníc agregátu.
2. Navrhuj malé agregáty (rýchlo sa načítajú, menej pamäte).
3. Odkazuj na iné agregáty **len cez identitu (ID)**.
4. Aktualizuj iné agregáty cez **eventual consistency**.

**Event Storming** – rýchla technika návrhu zapájajúca doménových expertov aj vývojárov; lepiace lístky podľa farieb (oranžová = domain event/minulý čas, modrá = command, žltá = aktér, fialová = policy/process, ružová = bounded context). Modeluje sa zľava doprava v čase. **CQRS** (Command Query Responsibility Segregation) a SWOT analýza súvisia.

---

## 6. Komponentové systémy (Batko)

### 6.1 Komponenty vs. objekty/triedy

| |Objekty / triedy|Komponenty|
|---|---|---|
|Povaha|design units|„executable“ jednotka bežiaca v runtime prostredí (middleware)|
|Prístup|priamy (rozhranie voliteľné), white-box|nepriamy cez rozhrania/konektory, **black-box / gray-box**|
|Rozhranie|voliteľné, viac rozhraní|dobre definované komplexné kontrakty (IDL, WSDL)|
|Zdroj|viditeľný kód, kompilovaný s kontextom|bez viditeľného kódu, vyvíjaný nezávisle|
|Životný cyklus|jednoduchý (kód→kompilácia→inštancia)|zložitý (špecifikácia→implementácia→assembly→deployment→inštancia)|

- **Black-box** = len dokumentované rozhrania; **Gray-box** = + prehľad vnútornej architektúry.

### 6.2 Prečo komponenty

- **Reusability (znovupoužiteľnosť)** – návrh raz, použitie mnohokrát (ambiciózny „Holy Grail“); záležitosť jednotlivého komponentu a jeho rozhraní.
- **Replaceability (zameniteľnosť)** – dnes primárny cieľ; veci sa menia → komponent sa musí dať ľahko vymeniť; záležitosť **architektúry celého systému**.

### 6.3 Komponentové modely a frameworky

- **Modely/štandardy**: komerčné (CCM/CORBA, EJB/J2EE, COM+/.NET), akademické (Fractal, KobrA, PCM, SOFA, Darwin, Koala…). Líšia sa v: run-time vs. design-time, dynamické vs. statické, stateful vs. stateless, definícia služieb (signatúry / komunikačné protokoly / pre-post podmienky / behaviorálny opis), assembly (synchrónne vs. asynchrónne, flat vs. hierarchické, simple vs. multiple prepojenie).
- **Component framework (middleware/runtime)** – prostredie podporujúce komponenty daného štandardu, riadi ich interakciu. Príklady: JBoss, GlassFish, Liferay.

### 6.4 UML komponentové diagramy

- **Komponent** – zameniteľná časť systému poskytujúca realizáciu sady operácií.
- **Rozhranie** – kolekcia operácií poskytovaných (provided) alebo požadovaných (required) komponentom. Notácia: **class-style** vs. **lollipop** (lízanka: krúžok = provided, polkrúžok = required).
- **Port** – má **identitu**; iný komponent komunikuje cez konkrétny port; môže mať multiplicitu; pripojené provided aj required rozhrania.
- **Part** – jednotka implementácie komponentu (meno + typ + multiplicita).
- **Konektory**: by interfaces (cez kompatibilné provided/required), direct (priame prepojenie), **delegation** (prepojenie vnútorných a vonkajších portov – šípka).

![uml_component](../claude/img/uml_component.png)

### 6.5 Kontrakty a úrovne špecifikácie

Dva typy kontraktov (oba podporujú **replaceability**, čím formálnejšie, tým lepšie → **OCL**):

- **Usage** – medzi rozhraním komponentu a jeho klientmi (runtime kontrakt).
- **Realization** – medzi špecifikáciou komponentu a jeho implementáciou (design-time kontrakt).

**Úrovne:** Component Specification → Component Interface (1..\*) → Component Implementation → Installed Component → Component Object (inštancia).

**Component Interface** – runtime kontrakt s klientom; operácie často s **pre/post podmienkami**; viac rozhraní znižuje dopad zmien (klient závisí len od časti funkcionality).

### 6.6 Od tried ku komponentom (bottom-up)

- **Vertikálna** modularizácia (vrstvy abstrakcie) × **horizontálna** (v rámci jednej úrovne, NIE hierarchická).
- **Balíčky (packages)** – logické zoskupenie podľa funkcionality (use cases), vysoká vnútorná súdržnosť, nízka vonkajšia väzba.
- **„Dátová“ asociácia** (asociujem, pretože objekt spravujem – často agregácia) → rieš referenciu na nižšej dátovej vrstve (napr. `OrderItemLine` drží len ID a inštanciu dodá DB / framework cez **dependency injection**).
- **„Funkčná“ asociácia** (asociujem, pretože potrebujem volať) → presuň službu do **provided interface** komponentu; objekty identifikované cez ID.
- **Dedičnosť** → reorganizuj, alebo aplikuj **Object Adapter** (možno chápať aj ako Proxy).

**Generické pravidlá dekompozície:** vyhni sa cyklom závislostí, drž rozumný počet komponentov na úrovni (**5–10, ideálne 7** – kognitívny limit), použi vertikálne štruktúrovanie / hierarchické komponenty.

> [!note] Čo chce Batko počuť
> Ako komponent komunikuje s okolím (cez rozhrania/konektory), ako ho používam (cez **dependency injection**), čo treba zaistiť (že existuje a je dostupný), a **signatúra komponentu** (čo musí obsahovať, na čo je, ako sa generuje a kde sa ukladá/poskytuje).

---

## 7. Rozhrania, kontrakty na úrovni rozhrania, OCL

### 7.1 Rozhranie

Preťažený pojem – rôzne úrovne: GUI (človek↔počítač), API knižníc, **rozhranie komponentov**, **nízkoúrovňové rozhranie objektov/tried**.

Vlastnosti rozhraní objektov a komponentov: „tabuľa“ so zoznamom služieb (signatúra = operácie + vstupné/výstupné parametre), kontakt s okolím, **verejná viditeľnosť**, môžu špecifikovať **kontrakty** (obmedzenia použitia), musia byť dobre dokumentované.

**V UML:** trieda so stereotypom `<<interface>>`; **realizácia** (vs. špecializácia/dedičnosť); class-style vs. lollipop. **Provided** (krúžok) vs. **required** (polkrúžok) rozhrania.

### 7.2 Kontrakt (Design by Contract)

**Kontrakt** = právna dohoda dvoch strán, kde obe prijímajú záväzky a zakladajú na nich práva. OO kontrakt umožňuje volajúcemu a poskytovateľovi zdieľať rovnaké predpoklady o triede/komponente.

**Kontrakt = dokumentácia operácií + parametre + obmedzenia.** Pri formulácii služby sa zameraj na: podmienky, za ktorých je služba poskytnutá, a výsledok.

### 7.3 Typy podmienok

|Podmienka|Kedy platí|Význam|
|---|---|---|
|**Invariant**|vždy, po celý čas života inštancie|vlastnosť, ktorá sa nikdy nemení|
|**Precondition**|**pred** volaním operácie|„práva“ kontraktu – keď platí, klient môže službu použiť|
|**Postcondition**|**po** vykonaní operácie|„záväzky“ kontraktu – poskytovateľ garantuje splnenie|

Ak precondition nie je splnená, správanie (výsledok) je nepredvídateľné.

### 7.4 Dedičnosť kontraktov (Liskov)

- **Invariant** sa vždy dedí; podtrieda ho môže **zosilniť (strengthen)**, nie zoslabiť.
    - `Flight inv: duration < 4` → `JetFlight inv: duration < 2` OK; `< 5` ZLE.
- **Precondition** môže byť v podtriede **zoslabená (weakened) – kontravariancia**.
    - `Super::foo pre: i > 1000` → `Sub::foo pre: i > 0` OK (zvládne rovnaké vstupy).
- **Postcondition** môže byť v podtriede **zosilnená (strengthened) – kovariancia**.
    - `Super::foo post: result > 0` → `Sub::foo post: result > 1000` OK (volajúci dostane vždy > 0).

### 7.5 OCL (Object Constraint Language)

**OCL** = jazyk na formuláciu obmedzení s formálnou silou matematickej notácie a zrozumiteľnosťou prirodzeného jazyka. Dopĺňa UML modely o informácie; presná špecifikácia kontraktov; **silne typovaný, deklaratívny** jazyk. Komentár začína `--`.

- **História**: 1995 (IBM, IBEL, poisťovníctvo); OCL definuje samotné UML od 1.2.
- **Účel**: doplniť informácie k modelu, presná špecifikácia kontraktov, testovacie požiadavky, spresnenie sémantiky UML.

**Štruktúra výrazu:** **context** prepája obmedzenie s prvkom modelu (trieda, association class, interface). Tri druhy: invariant, pre-condition, post-condition. Formulované na úrovni tried, sémantika na úrovni objektov.

**Syntax:**

```ocl
-- Invariant
context Flight inv: self.duration < 4
context Flight inv flightDuration: duration < 4   -- pomenovaný

-- Pre/post
context Flight::shiftDeparture(t:Integer) pre: t > 0
context Flight::shiftDeparture(t:Integer):Time
   post: result = departTime@pre + t
```

- `self` – objekt, z ktorého sa obmedzenie vyhodnocuje.
- `result` – výsledok operácie (v post-podmienke).
- `@pre` – hodnota **pred** vykonaním operácie (len v post-podmienkach).

**Základné typy a operácie:** Boolean (`and, or, xor, not, implies, if-then-else-endif`), Integer (`*,+,-,/,abs`), Real (`floor`), String (`toUpper, concat`). Plus klasifikátory z modelu (atribúty, query operácie) a asociácie (role names).

**Navigácia cez asociácie:** `context Flight inv: origin <> destination`. Ak chýba role name, použi meno triedy na druhom konci malým písmenom. (Asociačné triedy nemajú role names → použi meno triedy.)

**Kolekcie** (navigácia často vracia kolekcie):

- **Set** (neusporiadaná, bez duplicít), **Bag** (neusporiadaná, s duplicitami), **Sequence** (usporiadaná, s duplicitami).
- Operácie cez `->`:
    - `collect(expr)` – vracia **bag** hodnôt výrazu (≈ **projekcia** v relačnej algebre). Skratka: `self.flights.airline`.
    - `select(expr)` / `reject(expr)` – podmnožina spĺňajúca/nespĺňajúca podmienku (≈ **selekcia**).
    - `forAll(expr)` – true, ak platí pre všetky.
    - `exists(expr)` – true, ak platí aspoň pre jeden.
    - `iterate(elem; acc = init | …)` – všeobecná iterácia (zovšeobecnenie predchádzajúcich).
    - `isEmpty, notEmpty, size, sum, count(e), includes/excludes, includesAll, asSet, union, intersection, including/excluding, first`.

```ocl
context Airport inv:
   self.departingFlights->select(duration < 4)->notEmpty
context Airline inv:
   flights->select(maxNrPassengers > 150)->notEmpty
```

**Referencia na stav:** `oclInState(s)`. **Type checking:** `oclIsTypeOf(t)`, `oclIsKindOf(t)`, `oclType`. **Lokálne premenné:** `let var : Type = expr in …`.

---

## 8. Quality Assurance (častá podotázka – Bühnová/Batko)

### 8.1 Prečo QA

Cieľ: garantovať kvalitu SW/služieb. Dôvody:

- **SLA (Service-Level Agreement)** – zákazníci platia a chcú záruky (dostupnosť, výkon, …); SLA býva spojené s pokutami za porušenie.
- **SaaS / cloud** – dlhodobý kontinuálny vývoj; kľúčové škálovateľnosť a udržiavateľnosť.

### 8.2 Ako merať a garantovať kvalitu

|Metóda|Opis|
|---|---|
|**Monitoring a testovanie**|verifikácia kvality existujúceho systému; lacné, populárne, nepresné výsledky|
|**Predikcia z modelu**|odhad kvality systému vo vývoji; vyžaduje (zjednodušený) model; použiteľné počas celého návrhu|
|**Formálna verifikácia**|najpresnejšia, najdrahšia; overenie predpokladov na dobre vypracovanom modeli|

**Komponentové systémy** sa hodia na predikciu (jasné kontrakty, modely rôznych úrovní, vysokoúrovňová dekompozícia podľa architektúry).

### 8.3 Atribúty kvality

Performance (priepustnosť, response time), Reliability (bezporuchovosť, dostupnosť, robustnosť, recovery), Security (confidentiality, integrity, availability), Scalability (záťaž, súbeh, škálovanie dát), Maintainability (modifiability, adaptability).

> [!warning] Kvalitatívne atribúty sú často protichodné
> Nemožno optimalizovať všetko naraz (security × usability, performance × maintainability/reliability…).

### 8.4 Roly vo vývoji komponentov (časté UML diagramy)

|Rola|Cieľ|Diagramy|
|---|---|---|
|**Component Developer**|implementácia a dokumentácia komponentov|class/object, component, interaction, activity, **state**|
|**Software Architect**|zostavenie systému podľa rozhraní, dokumentácia konektorov|component, sequence|
|**Deployer**|výber fyzických zdrojov, fyzická architektúra|**deployment**|
|**Domain Expert**|analýza požiadaviek, hranice systému|**use case** (+ dokumentácia), sequence|
|**QoS Analyst**|výber atribútov, analýza, interpretácia|QoS evaluation model (automaty, Markov chains, layered queuing networks – Palladio)|

### 8.5 Špecifikácia QoS

- **Naivná**: anotácia služby konkrétnymi číslami (response time max. 10 ms v 99,9 %). Problém: čísla nemožno garantovať bez znalosti kvality externých služieb a prostredia.
- **Assume-Guarantee**: „ak kontext (predpoklady) → garantujeme niečo“. Príklad: reliability CPU 94,33 % + Service2 93,77 % → reliability Service1 > 88,81 %.
- **Parametric**: neznámy kontext nahradený voľnými parametrami; sensitivity analysis odhalí závislosti výsledkov od predpokladov.

### 8.6 Tuning tactics (ladenie architektúry)

> Optimalizácia vybraného atribútu úpravou architektúry. Nie je zaručená; hrozí zhoršenie iných atribútov.

- **Performance**: zjednodušiť konektory (menej adapterov/wrapperov), ponúknuť viac rozhraní pre rôzne kontexty, oddeliť dáta od výpočtu, obmedziť broadcast, **synchrónna → asynchrónna** komunikácia, alokovať často komunikujúce časti blízko seba.
- **Reliability**: kontrolovať externé závislosti, vystaviť stav modulov + invarianty, error reporting (výnimky), kontrolovať spoľahlivosť v konektoroch, vyhnúť sa single point of failure (replikácia), auto-backup/recovery, health monitoring.
- **Scalability**: integrálne moduly s jasným účelom, distribuovať dátové zdroje, replikovať dáta, priame závislosti → nepriame (správy/broadcast), paralelné spracovanie, eliminovať bottlenecky.
- **Maintainability**: rozdeliť/zlúčiť zodpovednosti, malé kompaktné moduly, izolovať dáta od výpočtu, interakčnú logiku do konektorov (funkčnosť v moduloch), eliminovať zbytočné závislosti, hierarchická architektúra.

### 8.7 Clean Code, SOLID, refaktoring, testovanie (Batko)

- **Clean Code** – čitateľný, zrozumiteľný kód (zmysluplné názvy, malé funkcie, žiadna duplicita).
- **SOLID** – viď kap. 1.6.
- **Refaktoring** – zmena štruktúry kódu bez zmeny správania (zlepšenie udržiavateľnosti).
- **Testovanie**: **jednotkové** (unit), **integračné**, **používateľské/akceptačné** testy; ladenie a testovanie výkonu.

---

## 9. Príklady z praxe

### 9.1 GoF vzory v Java Core API

|Vzor|Príklad|
|---|---|
|Singleton|`Runtime.getRuntime()`, `Desktop.getDesktop()`|
|Builder|`StringBuilder`, `DocumentBuilder`|
|Abstract Factory|`DocumentBuilderFactory`|
|Adapter|`Arrays.asList()`|
|Bridge|`InputStreamReader(InputStream)`|
|Composite|`java.awt.Container#add(Component)`|
|Decorator|`BufferedWriter`, `PrintWriter`|
|Proxy|`Collections.unmodifiableList()`|
|Iterator|`Collection#iterator()` (umožňuje for-each)|
|Strategy|`Comparator` v `TreeSet`|
|Flyweight|`Integer.valueOf()` (cache −128..127)|
|Memento|`Serializable`, `Date#getTime/setTime`|
|Observer|`java.util.Observer/Observable`, `EventListener`|

### 9.2 Demo príklad: Public Transport Company

Priebežný príklad z PA103 – dopravný podnik (Driver, Dispatcher, Technician, Depot, Line, Stop, Vehicle: Tram/Bus/TrolleyBus). Ukazuje analytické vzory (Accountability na prideľovanie práce, Observation na záznam dát o vodičoch, Account/Transaction na počty vozidiel v depe, Enterprise Segment na analýzu meškaní) aj design vzory (Composite na mapu liniek, Strategy/State na plánovanie zmien, Iterator na prechod zastávkami).

### 9.3 Prípadová štúdia: Chemické štruktúry

ChemStructure → Molecule → Residue → Atom. Postupná aplikácia vzorov: **Singleton** (Model ako prístupový bod), **Composite** (strom ModelElement), **Iterator** (prechod), **Strategy/Decorator/Flyweight** (pozície „trasúcich sa“ atómov, zdieľanie atómov rovnakého typu). Ukazuje, že **vzory sa kombinujú** a že existuje veľa možných dekompozícií líšiacich sa vlastnosťami.

---

# Q&A – Otázky komisie a odpovede

> Nižšie sú reálne otázky z komisií (téma analýza a návrh systémov) prepísané + stručné modelové odpovede. Skúšajúci v zátvorke.

### UML všeobecne a diagramy

**Q (Batko): UML – základné delenie (structural vs. behavioral), statické vs. dynamické, väzby v class diagrame, nakresliť sekvenčný a use case.**
A: Structural (statické): class, object, component, deployment, package. Behavioral (dynamické): use case, sequence, communication, state machine, activity. Väzby v class diagrame: asociácia, agregácia (◇), kompozícia (◆), generalizácia (▷), závislosť (čiarkovaná šípka), realizácia. Sekvenčný = lifelines + správy v čase; use case = systém + aktéri + UC + include/extend/generalizácia.

**Q (Bühnová): UML všeobecne, nakresliť class diagram + popísať väzby, modely procesov, vyvažovanie modelov.**
A: Viď väzby vyššie. Modely procesov = activity/BPMN. Vyvažovanie (balancing) = priebežná synchronizácia a kontrola konzistencie vnútri aj medzi modelmi (use case ↔ class ↔ sequence).

**Q (Bühnová): BPM všeobecne + nakresliť jednoduchý proces, vymenovať UML diagramy.**
A: BPM modeluje biznis procesy; BPMN prvky: events, activities, gateways, sequence/message flow, swimlanes, data. UML diagramy viď delenie vyššie.

**Q (Ošlejšek): Use Case diagram – aktéri, typy väzieb, ako sa dokumentuje, druhy väzieb.**
A: Aktéri 3 typy (osoby, systémy, čas). Väzby: include (povinné), extend (podmienené, extension points), generalizácia (UC aj aktéri). Špecifikácia UC: štruktúrovaný text (scenár) alebo sekvenčný diagram. Pozor na extend – nepovedať len „rozširuje funkčnosť“.

**Q (Ošlejšek): Prečo sa pri detaile UC používa radšej slovný opis namiesto diagramu?**
A: Pretože je to **kratšie** a netreba byť formálny vzhľadom na účel UC.

**Q (Ošlejšek): Stavový diagram – kedy sa prechádza zo stavu do stavu, udalosti, akcie, determinizmus, dedičnosť (podstavy). Activity diagram.**
A: Prechody spúšťajú udalosti (s guardmi), vykonávajú akcie. Determinizmus = najviac jeden prechod pri danej udalosti. Podstavy: z ľubovoľného podstavu možno von mimo rodičovského stavu. Activity = tok akcií, vetvenie, fork/join, swimlanes.

**Q (Ošlejšek): Interakčné diagramy – sekvenčný, podmienka/cyklus, vznik/zánik objektu za behu, komunikačný diagram a v čom sa líšia.**
A: Sekvenčný: combined fragments alt/opt/loop na podmienky/cykly; `<<create>>`/`<<destroy>>` na vznik/zánik. Komunikačný: rovnaká informácia, dôraz na štruktúru väzieb (číslované správy); od sekvenčného sa veľmi nelíši.

**Q (Ošlejšek): Object diagram a rozdiel medzi object a ERD; dynamické a statické modely.**
A: Object diagram = snímka konkrétnych inštancií. ERD popisuje len dáta (identita = PK), class/object má aj metódy (identita = adresa). Statické = class/object, dynamické = sequence/state/activity (Ošlejšek tým myslí UML).

**Q (Ráček): Data model, porovnanie Class diagramu a E-R diagramu, normalizácia (až 4NF).**
A: Class má navyše **metódy** (nie funkcie/procedúry). ERD = entity, atribúty, vzťahy, kľúče. Normalizácia 1NF–4NF odstraňuje redundancie a anomálie.

**Q (Bartek): Modelovanie IS, konkrétne UML (v nadväznosti na diplomovku).**
A: Popísať, ktoré UML diagramy sú v tvojej práci a prečo (use case na požiadavky, class na doménu, sequence na interakcie, deployment na nasadenie).

**Q (Ráček): RSSS – UML, procesné diagramy: activity diagram, BPMN, use case.**
A: Activity = tok aktivít; BPMN = biznis proces (events/activities/gateways/lanes); use case = funkčné požiadavky.

### Návrhové a architektonické vzory

**Q (Jakubíček / Rambousek / Macák): Návrhové vzory – čo to je, prečo ich používať, rozdelenie, vyber dva a popíš s príkladmi z praxe. Analytické vs. návrhové.**
A: Vzor = osvedčené riešenie opakujúceho sa problému (meta-model na inštanciáciu). Prečo: udržiavateľnosť, spoločný slovník, rýchlejší návrh, design confidence. Rozdelenie: creational / structural / behavioral (+ class/object scope). Príklady: **Observer** (publish-subscribe, `EventListener`), **Strategy** (zameniteľné algoritmy, `Comparator`), **Singleton** (`Runtime`), **Decorator** (`BufferedWriter`). Analytické vzory (Fowler) – funkčné požiadavky na konceptuálnom modeli; návrhové (GoF) – dekompozícia tried.

**Q (Macák): Čo sú analytické a návrhové vzory, ku každému 2 príklady a čo robia.**
A: Analytické (Fowler): **Party** (zjednotenie osoba/organizácia), **Accountability** (vzťahy zodpovednosti), **Observation/Measurement** (záznam hodnôt). Návrhové (GoF): viď vyššie (Observer, Strategy, Adapter, Composite…).

**Q (Bühnová): Architektonické a návrhové vzory – vybrať MVC a nakresliť + vysvetliť, nakresliť SOA a vysvetliť rozhranie + príklad rozhrania, vymenovať návrhové vzory a ako ich delíme.**
A: MVC = Model/View/Controller (Model notifikuje View cez Observer, View↔Controller 1:1). SOA = distribuované služby s rozhraniami (SOAP/REST), príklad rozhrania = WSDL/REST endpoint. Delenie vzorov: creational/structural/behavioral.

**Q (Dohnal): MVC, SOA – popísať, prečo, praktická aplikácia. Softvérové architektúry a návrhové vzory, príklad na každý typ.**
A: MVC oddeľuje vstup/výstup, web frameworky (Spring MVC). SOA distribuované služby, top-down/bottom-up, ESB. Architektúry: monolit/layered/SOA/microservices/MVC/broker/pipes&filters. Vzory – viď klasifikáciu s príkladmi.

**Q (Ošlejšek): Architektúry – MVC, SOA, porovnanie MVC a layered, porovnanie MVC s vrstvami DAL/Business/Presentation.**
A: MVC = vzor interakcie (v presentation vrstve), layered = delenie celého systému na vrstvy abstrakcie. MVC ≠ DAL/Business/Presentation, ale dajú sa kombinovať (MVC klient + vrstvený server).

**Q (Pitner): Layered architectures (rozdiel vs. tier), MVC.**
A: **Layered** = logické vrstvy (jednosmerná komunikácia N→N−1), **tiered** = fyzické rozdelenie (deployment). MVC viď vyššie.

**Q (Batko): SW architektúry – od monolitu cez layered po SOA. Vrstvená architektúra, výhody (špecializácia tímov), ako komunikujú vrstvy (jednosmerne), rozdiel layered vs. SOA (distribuovaná).**
A: Monolit (jeden celok) → layered (vrstvy abstrakcie, špecializácia tímov, jednosmerná komunikácia) → SOA (distribuované služby). Rozdiel: SOA je distribuovaná.

**Q (Bühnová): Cloud, SOA a MVC všeobecne.**
A: Cloud/SaaS = dlhodobý vývoj, škálovateľnosť. SOA = služby. MVC = oddelenie prezentácie.

**Q (Macák): MVC architektúra – čo s čím komunikuje, rola controllera (autorizácia, routing); porovnanie s MVVM (data binding); 4-vrstvová architektúra (DAL, Infrastructure, Business, Presentation); perzistencia a ORM, mapovanie M:N a 1:1, lazy loading.**
A: V MVC controller prijíma vstup (routing, autorizácia), mení model, model notifikuje view. MVVM: view nepristupuje k modelu priamo, ViewModel + **data binding**. 4 vrstvy: Presentation → Business → Infrastructure → DAL. ORM mapuje objekty na tabuľky (M:N cez spojovaciu tabuľku, 1:1 cez zdieľaný/cudzí kľúč); **lazy loading** = dáta sa načítajú až pri prvom prístupe.

### Komponenty, rozhrania, kontrakty

**Q (Batko): Komponentové systémy – ako komponent komunikuje s okolím, ako ho používam, dependency injection, čo zaistiť (existencia a dostupnosť), signatúra komponentu (čo obsahuje, na čo je, ako ju generujeme, kde sa ukladá).**
A: Komunikácia cez provided/required rozhrania a konektory (realizuje framework). Použitie cez **dependency injection** (framework dodá inštanciu). Zaistiť, že komponent existuje a je dostupný. Signatúra = opis rozhrania (operácie + parametre + návratové typy), generuje sa z IDL/špecifikácie, poskytuje ju framework/registry.

**Q (Ošlejšek): Komponenty, kontrakty, rozhrania – vysvetliť a ako sa to používa.**
A: Komponent = zameniteľná black-box jednotka v middleware. Rozhranie = provided/required sada operácií (lollipop notácia). Kontrakt = operácie + parametre + obmedzenia (invariant/pre/post), najlepšie v OCL; usage (klient↔rozhranie) a realization (špecifikácia↔implementácia).

### Požiadavky a vývoj

**Q (Spurný): Špecifikácia a riadenie požiadaviek – typy požiadaviek, príklady FP a NFP. Use case (aktéri, include/extends, dedičnosť). Ako definujeme jeden use case. User stories.**
A: FP (čo systém robí) vs. NFP (obmedzenia technológií) + extra-funkčné (kvalitatívne). UC viď vyššie. Definícia UC = štruktúrovaný text/sekvenčný diagram. User story = „Ako rola chcem cieľ, aby som prínos“ + akceptačné kritériá.

**Q (Ošlejšek): Modelovanie a riadenie SW vývoja. Funkčné a nefunkčné požiadavky. Class diagram s väzbami, use case.**
A: FP/NFP viď vyššie. Class diagram s väzbami (asociácia/agregácia/kompozícia/generalizácia). Use case s aktérmi a väzbami.

**Q (Ráček): Unified Process + agilný vývoj – fázy UP a príslušné UML diagramy, inkrementálny a iteratívny prístup, agilný vývoj všeobecne, SCRUM podrobnejšie.**
A: UP fázy: Inception, Elaboration, Construction, Transition; iteratívny + inkrementálny. Diagramy: use case (požiadavky), class/sequence (analýza/design), deployment (nasadenie). Agilný = iterácie + reakcia na zmenu; SCRUM: roly (PO, SM, Team), artefakty (backlogy, increment), udalosti (sprint, daily, review, retrospektíva).

**Q (Plhák): Jednotlivé fázy vývoja (Požiadavky, Návrh…) podrobne, agilné vs. prediktívne metodiky.**
A: Fázy: požiadavky → návrh → implementácia → testovanie → nasadenie → údržba. Prediktívny (vodopád) = plán dopredu; agilný = iteratívny, adaptívny.

**Q (Spurný): Životný cyklus SW a fázy, mapovanie na diplomovku, typy požiadaviek, UML (Use Case, Class), testovanie (rozdelenie testov).**
A: Životný cyklus viď vyššie. Testy: unit / integračné / akceptačné (+ výkonové).

### Kvalita

**Q (Batko): Kvalita kódu – princípy Clean Code a SOLID, refaktoring. Testovanie (unit, integračné, používateľské/akceptačné), ladenie a testovanie výkonu.**
A: Clean Code = čitateľnosť, zmysluplné názvy, malé funkcie, DRY. SOLID viď kap. 1.6. Refaktoring = zmena štruktúry bez zmeny správania. Testy: unit (jednotka) → integračné (spolupráca) → akceptačné (používateľ). Výkon = stress/peak testing.

### Používateľské rozhrania

**Q (Spurný): Používateľské rozhrania – rozdiel medzi prototypom a wireframom, prínos robiť prototyp, User research.**
A: Wireframe = statické rozloženie (štruktúra); prototyp = interaktívny (low/hi-fi). Prototyp skôr než kód = lacné overenie + spätná väzba. User research = testovanie s používateľmi (napr. sledovanie pohybu očí).

**Q (Bártek): Používateľské rozhrania.**
A: Naladiť sa na očakávania – typy UI, prototypovanie, použiteľnosť, user research.

### Distribuované / middleware (presahové témy)

**Q (Pastva): Distribuované systémy – SOAP vs. REST, HTTP metódy v REST, RPC, MapReduce, GRID vs. Cloud, SOA.**
A: SOAP = protokol s XML obálkou (WSDL); REST = architektonický štýl nad HTTP (GET/POST/PUT/DELETE, stateless, zdroje cez URI). RPC = vzdialené volanie procedúry. MapReduce = map + reduce nad rozdelenými dátami (zlyhanie HW → prepočíta sa úloha). GRID vs. Cloud (zdieľanie výpočtov vs. on-demand zdroje). SOA = distribuované služby.

**Q (Lexa): Middleware, SOA/microservices, rozdiel REST vs. SOAP.**
A: Middleware = vrstva medzi aplikáciami/komponentmi (komunikácia, integrácia). SOA = hrubozrnné služby; microservices = jemné, nezávisle nasaditeľné. REST (štýl, HTTP, JSON) vs. SOAP (protokol, XML, WSDL).

> [!success] Hotovo
> Tieto poznámky pokrývajú všetky podotázky okruhu „Analýza a návrh systémov“ vrátane toho, na čo sa reálne pýtajú členovia komisie. Veľa šťastia na štátniciach!

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **Nefunkčné vs. extra-funkčné požiadavky:** poznámky ich rozlišujú (technologické vs. kvalitatívne). Vo väčšine literatúry sú výkon a dostupnosť tiež „nefunkčné“. Pred komisiou povedz, ktoré členenie používaš.
> - **Farby pri Event Stormingu:** ružová sa zvyčajne používa pre externé systémy, nie pre bounded context. Over v PV293.
> - **Assume-Guarantee príklad:** súčin 94,33 % × 93,77 % je 88,45 %, nie 88,81 %. Zrejme preklep alebo iný výpočet v prednáške.
> - **OCL a UML „od 1.2“:** OCL sa stalo súčasťou UML už vo verzii 1.1.
> - **Observer v Jave:** `java.util.Observer/Observable` je od Java 9 označené ako deprecated. Princíp ostáva rovnaký, ako príklad sú lepšie `EventListener` alebo Reactive Streams.
> - **SOAP ako „protokol“:** v okruhu 5 poznámky zdôrazňujú, že SOAP je formát správ, nie transportný protokol. Oficiálne ide o protokol na výmenu správ, ktorý prenáša napr. HTTP.
