# 1 Kvalita kódu

> [!abstract] Zadanie otázky
> **Kvalita vo vývoji softvérových systémov, atribúty kvality a softvérové metriky. Taktiky na zaistenie kvality na úrovni jednotlivých atribútov kvality. Princípy Clean Code a SOLID, refaktoring kódu. Testovanie kódu, jednotkové testy, integračné testy, používateľské a akceptačné testy. Ladenie a testovanie výkonu. Proces riadenia kvality vo vývoji softvérových systémov. Príklady z praxe.**

---

## 1 Kvalita vo vývoji SW, atribúty kvality a softvérové metriky

### Čo je kvalita softvéru

- **IEEE Std. 610.12-1990:** stupeň, do akej miery systém/komponent/proces spĺňa (a) špecifikované požiadavky a (b) potreby alebo očakávania zákazníka/používateľa.
- **ISO/IEC 9001 (pohľad PV260):** schopnosť SW produktu vyhovieť požiadavkám / potrebám zákazníka.
- **Klasický pohľad:** každý program _niečo_ robí správne, ale nemusí robiť to, čo chceme. Kvalita = dodržanie explicitných funkčných požiadaviek + dokumentovaných štandardov + implicitných charakteristík očakávaných od profesionálneho SW.
- **Aspekty (nedostatky) kvality:** odchýlky od požiadaviek, nedodržanie štandardov, odchýlky od bežných (implicitných) zvyklostí.

### Iceberg kvality (PV260) – externá vs. interná

- **Externá kvalita (viditeľná, „symptómy“, pohľad používateľa):** usability, accuracy, performance, reliability, security, cost.
- **Interná kvalita (neviditeľná, „koreň“, pohľad vývojára/manažéra):** coding practices, program structure, complexity, testability, flexibility, maintainability, understandability, reusability.
- Kľúč: interné vlastnosti (ľahko merateľné, ovplyvniteľné vývojárom) určujú externé vlastnosti, ale **mapovanie nie je priamočiare** (napr. reliabilita).
- **Tri pohľady stakeholderov (PA103):**
    - _User Experience (zákazník)_ → Feature: usability, accuracy, reliability, performance, security.
    - _Code Quality (vývojár)_ → Engineering: modularity, complexity, resilience, understandability, testability.
    - _Long-term View (manažér)_ → Adjustability: adaptability, portability, reusability, maintainability, scalability.

### Faktory kvality – McCall et al. (1977)

|Faktor|Význam|
|---|---|
|**Korektnosť**|ako program spĺňa špecifikáciu a zámery používateľa|
|**Spoľahlivosť**|ako presne plní zamýšľané funkcie|
|**Efektivita**|množstvo potrebných výpočtových prostriedkov|
|**Integrita**|ochrana pred neoprávneným prístupom|
|**Použiteľnosť**|úsilie na naučenie, ovládanie, vstup/výstup|
|**Udržiavateľnosť**|úsilie na nájdenie a opravu chyby|
|**Flexibilita**|úsilie na modifikáciu|
|**Testovateľnosť**|úsilie na overenie funkcie|
|**Prenositeľnosť**|úsilie na premiestnenie na iný HW/SW|
|**Znovupoužiteľnosť**|rozsah opätovného použitia častí inde|
|**Schopnosť spolupráce**|úsilie na prepojenie s iným systémom|

Kategórie faktorov: **operačné charakteristiky** / **schopnosť akceptovať zmeny** / **adaptabilita na nové prostredie**.

### Modely kvality

- **ISO/IEC 9126 → ISO/IEC 25010** – štandardné modely kvality produktu.
- **Quality Model (PA017):** product → {operation: reliability, efficiency, usability; revision: maintainability, testability; transition: portability, reusability} → merané **metrikami**.
- **Merateľnosť faktorov:** priamo merateľné (napr. #chýb/KLOC/čas) vs. nepriamo merateľné (použiteľnosť, udržiavateľnosť).

### Klasifikácia atribútov kvality (PA103)

- **Performance:** throughput, response time, efektivita využitia zdrojov.
- **Reliability:** bezchybný beh, availability, robustness, schopnosť zotavenia.
- **Security:** confidentiality, integrity, availability (CIA).
- **Scalability:** load, súbežná komunikácia, škálovanie dát.
- **Maintainability:** modifiability, adaptability.

### Funkčné vs. nefunkčné / extrafunkčné požiadavky (PA103)

- **Nefunkčné:** obmedzenia na technológie (HW/SW kompatibilita, middleware).
- **Extrafunkčné:** kvalitatívne obmedzenia na implementáciu (response time v X % volaní, availability X % mesačne) → plán ich naplnenia je v **architektúre**.
- **QoS (Quality of Service):** anotované rozhranie s informáciou o kvalite jednotlivých služieb; problém = ťažko garantovať konkrétne čísla, ak nie sú jasné čísla externých služieb / HW.

### Trojuholník kvality a odhad úsilia (komisia často spomína)

- **Trojuholník kvality / „železný trojuholník“ projektu:** **cena (cost) – čas (time) – rozsah (scope)**; kvalita je uprostred a je výsledkom ich vyváženia – ak pritiahnem jeden vrchol, ovplyvním ostatné (napr. v agilnom vývoji je **pevný čas a peniaze**, **premenlivá funkcionalita**).
- **Odhad úsilia (PA017, spomína sa spolu s kvalitou):**
    - **COCOMO** (Boehm, 1981) – `#SLOC` ako hlavný indikátor; empiricky `E = a·KSLOC^b` (E = úsilie v človekomesiacoch), doba `T = c·E^d`; postup: nominálne úsilie Eₙ → korekčný faktor F_c → aktuálne úsilie E → doba T. **COCOMO II** = novší variant s viacerými modelmi.
    - **Funkčné body (FP):** predbežný odhad z obmedzených informácií; meria **vstupy (EI), výstupy (EO), dopyty (EQ), vnútorné (ILF) a vonkajšie (EIF) pamäte**; princíp: `veľkosť × zložitosť × rizikové faktory`.
    - **Pozn.:** **MD (človekodeň)** je jednotka **úsilia, nie času**.

### Softvérové metriky

**Meranie (Fenton & Pfleeger):** priradenie čísel/symbolov atribútom entít reálneho sveta podľa jasných pravidiel.

- _„You cannot manage what you cannot measure“_ (DeMarco). Ale: musíte vedieť, **čo a ako** merať. Meranie musí byť **goal-driven**.

**Metriky veľkosti**

- **LOC / KLOC** – lineárne, ale závislé od jazyka a programátora; **nikdy** nie ako miera produktivity. Vhodné skôr na **normalizáciu** (napr. _comment density_ = CLOC/LOC).

**Metriky zložitosti**

- **McCabe Cyclomatic Complexity (CC):** `v(G) = |E| − |N| + 2P` (E = hrany, N = uzly, P = počet nesúvislých častí grafu). Prakticky = počet vetvení v kóde + 1 na úrovni metódy.
    - Typické rozsahy: **1–4 nízka, 5–7 stredná, 8–10 vysoká, 11+ veľmi vysoká** (>50 = „untestable“).
    - Pozor: meria **syntaktickú**, nie sémantickú zložitosť (dva fragmenty s rovnakou CC môžu byť rôzne zrozumiteľné).
    - **Väzba na V-model / testovanie:** CC udáva počet **nezávislých ciest** → minimálny počet testov na **pokrytie ciest**; uplatní sa na úrovni **detailného návrhu a unit (white-box) testovania** a je mierou **testovateľnosti**.
- **Halstead Software Science:** operátory n1/N1, operandy n2/N2 → objem `V = N · log2 n`.
- **McClure:** `Complexity = C + V` (C = počet porovnaní, V = počet riadiacich premenných).
- **Card & Glass – štrukturálna zložitosť modulu:** `S(i) = fan_out²(i)`.

**OO metriky – Chidamber & Kemerer (C&K)**

- **WMC** Weighted Methods per Class, **DIT** Depth of Inheritance Tree, **NOC** Number of Children, **CBO** Coupling Between Objects (vysoké = zlé), **RFC** Response For a Class, **LCOM** Lack of Cohesion of Methods (negatívna miera súdržnosti).
- **Fan-in / Fan-out** – toky do modulu / z modulu.

**Maintainability Index (MI)**

- `MI = 171 − 5.2·ln(V) − 0.23·CC − 16.2·ln(LOC)` (V = Halstead volume, CC = cyklomatická zložitosť, LOC).

**Meracie modely (ISO/IEC 15939):** Attribute → Base Measure → (Measurement Function) → Derived Measure → (Model) → Indicator → interpretácia → informácie na rozhodovanie.

**Pasce merania:** zber bez významu, neanalyzovanie čísel, nereálne ciele, _paralysis by analysis_.

> _„Count what is countable. Measure what is measurable. And what is not measurable, make measurable.“_ – Galileo

---

## 2 Taktiky na zaistenie kvality na úrovni atribútov

> **Roadmap k QE metódam (PV260) – veľký obraz:**
>
> - **Define** quality issues – requirements engineering, atribúty kvality, metriky.
> - **Prevent** – clean code, SOLID, design patterns, pair programming, code conventions, QA procesy, štandardy (CMMI, ISO 9000, ISO/IEC 25010).
> - **Detect** – (ne)funkčné testovanie, design inspections, code reviews, statická analýza kódu.
> - **Repair** – reliability/performance/security/maintainability **taktiky**.
> - **Keep track** – issue tracking, technical debt management, configuration management.

**Tuning architektúry (PA103):** optimalizácia zvoleného atribútu úpravou architektúry.

- Výhody: preverené techniky na zvýšenie kvality.
- Pozor: optimalizácia **nie je zaručená** (často len drobná) a hrozí **zhoršenie iných atribútov** → taktiky aplikovať s rozumom a poznať vzájomné väzby.

> **Bad code smells** existujú aj pre atribúty kvality (len sa horšie „vygooglia“). **Taktiky** sú definované na **vyššej úrovni abstrakcie** než smells. **Každá taktika pre jeden atribút môže byť anti-pattern pre iný** → odtiaľ konflikty.

### Performance

**Smells:** ① Redundant Work (časovo náročná metóda sa počíta opakovane → volaj raz, výsledok cachuj) · ② One by One Processing (lineárne vyhľadávanie → múdrejšie algoritmy/dátové štruktúry) · ③ Long Critical Section (zbytočný kód v kritickej sekcii → vytiahnuť von, prípadne partial locking) · ④ Busy Waiting (opakované dopytovanie → Hollywood principle „Don't call us, we'll call you“, **Observer**).

**Taktiky:** ① Vezmi **profiler** – nehádaj, kde je problém · ② Skúmaj **complexity a frequency** výpočtov (efektívnejšie / menej často) · ③ **Concurrency** (len keď rozumieš všetkým dôsledkom) · ④ **Riaď zdroje** – load balancing, riadenie prístupu, cache, replikácia.

### Scalability

**Definícia (PA103):** schopnosť SW prispôsobiť sa novým požiadavkám na veľkosť a rozsah.

**Smells (mylné presvedčenia):** ① „Distribúcia zlepší výkon“ (nie nutne – sieťové I/O, koherencia) · ② „Len výkon“ (pribúda problémov s reliabilitou, security…) · ③ „Framework to vyrieši“.

> **Fowlerov prvý zákon distribúcie objektov: „Don't distribute your objects.“** Keď sa to dá, zostaň lokálny.

**Taktiky (PA103):** moduly s jasným účelom a zrozumiteľným rozhraním (pridanie/replikácia má min. dopad) · **distribuuj dátové zdroje** (vyhýbaj sa bottlenecku) · **identifikuj dáta vhodné na replikáciu**.

- **Horizontal scaling (scale-out)** – pridávať uzly/„servery“; **Vertical scaling (scale-up)** – pridávať výkon existujúcemu HW.

### Reliability

**Smells:** ① Input Kludge (kontroluj všetky vstupy) · ② Blind Faith (nedôveruj cudziemu kódu ani sebe) · ③ Poorly Handled Exceptions · ④ Unguarded Sequential Coupling (predpoklady o poradí volaní bez kontroly) · ⑤ Fashionable Coding (technológie, ktorým nerozumieš).

**Taktiky (PV260):** ① **Monitoruj** dianie (acceptance checking, logging) · ② **Dôsledné spracovanie výnimiek** · ③ **Fault tolerant** systém (redundancia, self-healing, rebinding) · ④ **Restart/recovery** schopnosti.

> Riešime len **SW** spoľahlivosť; nepredpokladáme ultraspoľahlivý systém (inak n-version programming).

**Taktiky (PA103):** moduly nech **sprístupňujú svoj stav** + state invariants · vhodné **error reporting** (napr. výnimky pre post-mortem) · **kontroluj spoľahlivosť v konektoroch** (obmedzenie šírenia zlyhania) · **vyhni sa single points of failure** (replikácia, dekompozícia) · **auto-backup a recovery** kritickej funkcionality · **„health state“ monitoring**.

### Testability

**Smells:** ① **Global State** (objekty nesmú komunikovať tajne) · ② Lack of **Dependency Injection** · ③ **Law of Demeter** violation (hovor len s najbližšími priateľmi) · ④ Misplaced & Hard Coded **new** operator (nemiešaj factory a service kód).

> V **>90 %** prípadov je problémom **Global State**. Prejavy: flaky testy, záleží na poradí testov, nedajú sa paralelizovať, skryté stavy (`System.currentTime()`, DB). _Keď je kód ťažké testovať, nepýtaj sa, ako ho „obísť“, ale čo je s ním zle._

**Taktiky:** ① Píš **CLEAN** kód · ② Vyhni sa **global state** (aj skrytému) · ③ **Oddeľ rozhranie od implementácie** (zámena pri teste) · ④ Urob **závislosti explicitné** (pomôže aj kompilátor) · ⑤ **Oddeľ factories od business logiky**.

### Maintainability

**Smells:** ① **Early Tuning** (nikdy neobetuj čitateľnosť predčasnej optimalizácii) · ② **Super-Flexibility** („flexibility breeds complexity“ – začni jednoducho, flexibilitu pridávaj) · ③ **Simple = Stupid, Complex = Smart** (aj múdre systémy stoja na jednoduchých štruktúrach).

**Taktiky (PV260):** ① Píš **CLEAN** kód („premature optimization is the root of all evil“) · ② **Priprav sa na zmenu** (interfaces, dedičnosť, polymorfizmus, design patterns) · ③ Navrhni **architektúru** starostlivo (modularizácia) · ④ Stráž **závislosti** (Law of Demeter, High Cohesion, Low Coupling).

**Taktiky (PA103):** oddeľ interakciu od funkcionality (interakcia do konektorov – Broker, iDesign) · eliminuj zbytočné závislosti (MVC + DI) · hierarchická architektúra (viac pohľadov na rôznych úrovniach abstrakcie).

### Security

- Atribúty: **confidentiality, integrity, availability**.
- Repair: identifikuj a odstráň zraniteľnosti / single points of failure. **Security by Design** – bezpečnosť zabudovaná od začiatku.

### Konflikty medzi atribútmi (PV260 / PA103)

> **Bad news: nedá sa optimalizovať všetko naraz.** Požiadavky bývajú _contradictory_ aj _coincident_. Príklady väzieb: Usability × Security, Performance × Reliability, Performance × Maintainability, Understandability × Maintainability × Portability. → Nutné **trade-offy**.

---

## 3 Clean Code a SOLID, refaktoring

### Clean Code

> _„Clean code is simple and direct. Clean code reads like well-written prose… full of crisp abstractions and straightforward lines of control.“_ – Grady Booch
>
> _„Clean code always looks like it was written by someone who cares.“_ – Michael Feathers
>
> (Zdroj: Robert C. Martin, _Clean Code_; _Clean Architecture_.)

- **Naming:** používaj doménový jazyk, buď konzistentný (Trial vs. Evaluation), viac business slovníka, menej tech žargónu.
- **Funkcie:** zvyčajne začínajú slovesom, odhaľujú zámer, robia **len jednu vec**.
- **DRY (Don't Repeat Yourself):** duplicita = nočná mora údržby; odstráň ju (ale nie za každú cenu).
    - **True duplication:** zmena v jednej inštancii vyžaduje zmenu vo všetkých → odstrániť.
    - **False duplication:** kód vyzerá rovnako, ale vyvíja sa nezávisle z iného dôvodu → nechať.
- Súvisiace: **GRASP** (High Cohesion, Low Coupling, Polymorphism), úrovne abstrakcie, naming conventions; _„neži s rozbitými oknami“ (broken windows)_.

### SOLID

| |Princíp|Význam|
|---|---|---|
|**S**|Single Responsibility|každý modul/trieda/funkcia má **jedinú zodpovednosť** a tú zapuzdruje → viac menších tried s úzko zameranými metódami|
|**O**|Open/Closed|artefakt **otvorený rozšíreniu, uzavretý modifikácii**; rieši sa abstrakciami (interfaces, abstraktné triedy); pozor na predčasné abstrakcie|
|**L**|Liskov Substitution|namiesto inštancie triedy možno dosadiť inštanciu podtriedy bez narušenia vlastností programu; podtriedy nesmú porušiť invarianty/obmedzenia bázy (Square ≠ podtyp Rectangle)|
|**I**|Interface Segregation|klienti nemajú byť nútení závisieť od metód, ktoré nepoužívajú → malé, súdržné rozhrania namiesto „tučných“|
|**D**|Dependency Inversion|**závis od abstrakcií, nie od konkrétností**; high-level moduly nemajú závisieť od low-level, obe od abstrakcií; detaily závisia od abstrakcií, nie naopak|

> SOLID dáva **flexibilný dizajn**, dá sa aplikovať na ľubovoľnej úrovni (trieda, modul, služba). Voľ správne riešenie, nie to ľahké.

### Refaktoring (PV260, Lect 3 – Fowler)

- **Definícia:** disciplinovaná zmena **tvaru** kódu pomocou **malých krokov zachovávajúcich správanie**; veľká zmena = reťazec malých.

    > _„Refactoring changes programs in small steps, so if you make a mistake, it is easy to find the bug.“_ – Fowler

- **Čo NIE JE refaktoring:** nie každé upratanie kódu je refaktoring. Fowler: všeobecne „restructuring“; prepisovanie = „rewriting“.
- **Kedy začať:** keď aj tak musíš meniť kód (feature/bugfix), ale kód s tebou „bojuje“.

    > _„When you have to add a feature but the code is not structured conveniently, first refactor … then add the feature.“_ – Fowler
    >
    > _„For each desired change, make the change easy (this may be hard), then make the easy change.“_ – Kent Beck

- **Kedy prestať:** keď kód ľahko prijme požadovanú zmenu. _„The true test of good code is how easy it is to change it.“_
- **Medicínska metafora:** code smells = choroby, automatizované testy = monitory životných funkcií; programátor diagnostikuje, refaktoruje a sleduje testy.
- **Prominentné refaktoringy:** Extract / Inline / Move Function, Change Function Declaration, Rename Variable/Field, Replace Conditional with Polymorphism, Introduce Parameter Object.

### Code smells (Fowler)

- **Rozpoznanie:** niektoré vidno v jednom súbore/metóde, iné len v kontexte viacerých tried, niektoré až pri pokuse o zmenu.
- **Prominentné smells:** Large Class, Long Function, Long Parameter List, Primitive Obsession, Mysterious Name, Repeated Switches, Shotgun Surgery, Comments.
- (Z výskumu, príklady detekcie prahom: God Class, Data Class, Brain Method, Shotgun Surgery, Dispersed Coupling, Message Chains.)

---

## 4 Testovanie kódu (jednotkové, integračné, používateľské, akceptačné)

### Základné pojmy

- _„Program testing can show the presence of bugs, but never their absence.“_ – Dijkstra.
- **Testovanie:** proces overenia, že systém spĺňa špecifikované požiadavky (IEEE). Ukazuje chyby, funkcie, výkon a je **indikátorom kvality**.
- **Verifikácia vs. validácia (PA017):**
    - **Verifikácia** = test proti vnútornej činnosti = _„robiť veci správne“_ (building the product right).
    - **Validácia** = test proti špecifikovaným funkciám = _„robiť správne veci“_ (building the right product).
- **Pojmy (IEEE 1044-2009):**
    - **Error** = ľudská akcia produkujúca nesprávny výsledok.
    - **Fault / Defect / Bug** = nedokonalosť v artefakte, ktorá nespĺňa požiadavky.
    - **Failure** = ukončenie schopnosti produktu plniť funkciu / vybočenie z medzí.
- **Test Oracle Problem:** ako mechanicky určiť, či je výstup pre daný vstup správny.

### V-model (PA017)

Ľavá vetva (vývoj) ↔ pravá vetva (testovanie), spojené horizontálne:

- Project Requirements ↔ Production/Operations & Maintenance
- Product Requirements & Spec Analysis ↔ System & Acceptance Testing
- (Non-functional Requirements ↔ Load & Performance Test)
- High-Level Design ↔ Integration & Testing
- (User Interface Design ↔ Usability Test)
- Detailed Design ↔ Unit Testing
- ↓ Coding ↑

![v-model](../claude/img/v-model.webp)

### Úrovne testovania (Roadmap PV260 + PA017)

- **Unit / Component** → funkčný test
- **System & Integration** → funkčný, nefunkčný, regresný
- **Release test** → použiteľnosť, learnability
- **Acceptance (User) test** → akceptačné kritériá, požiadavky
- Prierezovo: **performance** (response time, stress), **security** (penetration, red team).

> **Kto robí ktoré testy (časté na komisii):** **unit + integračné** testy píšu **vývojári**; **systémové / výkonnostné / security** testy robia **testeri / QA**; **akceptačné (používateľské)** testy vykonáva / schvaľuje **zákazník / používateľ**.

#### Unit testing

- Trieda/jednotka testovaná **izolovane**. Testy majú byť: **Fast, Simple, Readable, Deterministic, bez duplicity logiky, súčasť buildu, konzistentné pomenovanie, používať test doubles**.
- **AAA pattern:** **Arrange** (nastav podmienky) → **Act** (spusti testovaný kód) → **Assert** (over správanie).
- **Kto a kedy (PA017):** testujú **vývojári**, testy sa programujú v **rovnakom jazyku** ako moduly (alt. názov „testovacie drivery“), zoskupujú sa do **kolekcií testov (test suites)**, prebiehajú **postupne počas vývoja** po dokončení modulov.
- Typicky **white box** („biela skrinka“), niekedy ale aj black box.

#### Test Doubles (Meszaros, _xUnit Test Patterns_)

|Typ|Popis|
|---|---|
|**Dummy**|odovzdávané, ale nepoužité (výplň parametrov)|
|**Fake**|funkčná implementácia nevhodná do produkcie (in-memory DB)|
|**Stub**|dáva predpripravené odpovede na volania v teste|
|**Spy**|stub, ktorý navyše zaznamenáva, ako bol volaný|
|**Mock**|predprogramovaný očakávaniami = špecifikácia očakávaných volaní|

#### Integration testing

- Cieľ: overiť, že **samostatne vyvinuté moduly fungujú spolu**.
- Na rozdiel od unit testov používa **externé závislosti**, overuje viac modulov naraz → **pomalšie a zložitejšie**.
- **Integračné postupy (PA017):**
    - **Zhora nadol (top-down):** najprv sa implementuje **jadro/kostra** systému (minimálna „škrupina“), neúplné časti sa nahradia **stubmi (čes. pahýly/protézy)** – náhradné objekty so zhodným rozhraním, postupne nahrádzané skutočnými modulmi. Odhaľuje **chyby analýzy a návrhu**, je zlučiteľné s prototypovaním.
    - **Zdola nahor (bottom-up):** začína **jednotlivými modulmi** (po unit testoch), kombinuje ich do **subsystémov** a tie do celku; používa **drivery** – nadradené riadiace objekty volajúce testovaný modul.

#### System testing (validácia celého integrovaného systému)

- **Usability**, **Load/Stress**, **Performance**, **Functional**, **Security**. Ďalej: installation/deployment, documentation, migration testing.

#### Acceptance (User) testing

- Validácia proti **akceptačným kritériám** a požiadavkám používateľa; rozhoduje o prijatí systému. Na pravom vrchole V-modelu spolu so system testom.

#### Regression / Smoke / Sanity / Exploratory

- **Regression** – žiadna zmena nespôsobila nové (ani znovuobjavené) defekty; **prierezový** koncept naprieč úrovňami.
- **Smoke** – kontrola kritických funkcií nového **nestabilného** buildu; zlyhá → build zamietnutý.
- **Sanity** – overenie nového **stabilného** buildu pre pokračovanie ďalším testovaním; cieľ zachytiť problémy čo najskôr.
- **Exploratory** – semimanuálne učenie + návrh + vykonávanie; freestyle / strategy-based / scenario-based. _„Discovering the unexpected is more important than confirming the known.“_

### Techniky návrhu testov

- **Black box** (proti špecifikácii): equivalence partitioning, **boundary value analysis**.
- **White box / „biela skrinka“** (zohľadňuje štruktúru programu): pokrytie príkazov, ciest prechodu kódom.

### Code coverage

- **Druhy:** statement, function, branch, condition coverage.
- 100 % vyžaduje TDD, ale **nie je feasible** kvôli nákladom (vývoj s testami 2–4× drahší). **100 % ≠ bezchybný SW** (pokrytá len malá časť stavov).
- **Pareto:** ~80 % defektov v ~20 % kódu; práve tých 20 % sa pokrýva ťažšie.

    > Fowler: pokrytie je užitočné na nájdenie **nepokrytých** častí, ale je zlé ako **číselné** vyjadrenie kvality testov.

- Lepšia miera kvality testov: **Mutation testing** – vkladajú sa umelé defekty (mutanty); koľko ich testy „zabijú“.

### Pokročilé techniky (PV260)

- **Fuzzing** – injektovanie nevalidných/malformovaných vstupov na odhalenie pádov a zraniteľností (buffer overflow).
- **Metamorphic testing** – testy z **relácií medzi vstupmi a výstupmi** (rieši oracle problem). Príklad: najkratšia cesta `|P(G,a,b)| = |P(G,b,a)|`.

### Test Driven Development (TDD)

- Cyklus: **① napíš zlyhávajúci test → ② napíš kód, aby prešiel → ③ refaktoruj** (red-green-refactor).
- Vlastnosti testov (FIRST): **Fast, Independent, Repeatable, Self-checking, Timely** (test skôr než implementácia).

---

## 5 Ladenie a testovanie výkonu

### Profiling vs. benchmarking vs. microbenchmarking (PV260, Lect 7)

- **Profiling:** _čo_ je pomalé/rýchle (dotTrace, dotMemory, ANTS, PerfView, VS Profiling Tools).
- **Benchmarking:** _ako dlho_ to trvá – metriky; porovnanie rovnaký SW / rôzny HW, rôzne verzie SW.
- **Microbenchmarking:** meranie malého konkrétneho kusa kódu.
- **Nástroje:** radšej existujúce – BenchmarkDotNet, NBench, MeasureIt, MS Xunit Performance, Etimo.Benchmarks.

### Prečo je (micro)benchmarking ťažký

- Presnosť a latencia merania; **warmup/cleanup**; (ne)optimalizovaný build; (ne)pripojený debugger.
- Optimalizácie meraného kódu (inlining, hoisting, lowering, unrolling), **JIT**, **GC**, tiered compilation, PGO.
- **Izolácia prostredia** (power plan), zber a vyhodnotenie dát (multimodálne rozdelenie, outliers).
- _PerfLab (MS):_ 35 TB dát, reporty/dashboardy, auto-filing, triage, validácia výkonu v PR.

### Kľúčové výkonnostné metriky (PV260, cloud – Lect 8)

- **Response Time** = latencia pri spracovaní business transakcie = komunikačná latencia + doba spracovania požiadavky (sčítava sa cez vrstvy: web server → DB → blob storage).
- **Throughput** = množstvo práce za jednotku času (transakcie/operácie/requesty za s).
    - Silno závisí od priepustnosti zapojených komponentov → **včas identifikuj bottleneck**.
    - Rozlišuj **priemerný vs. peak** throughput.
    - Pozor na **násobenie požiadaviek** (1 request → N dopytov do DB) a limity (Azure SQL ~1000 req/s).

### Výkonnostné testy (System testing)

- **Load testing** – správanie pri očakávanej záťaži.
- **Stress testing** – správanie pri ťažkej/extrémnej záťaži (hľadanie medzí).

### Vzťah k taktikám/smells pre výkon

- Viď Performance v sekcii 2 – profiler prvý, complexity/frequency, concurrency, riadenie zdrojov; smells Redundant Work / One-by-One / Long Critical Section / Busy Waiting.

---

## 6 Proces riadenia kvality vo vývoji SW

### SQA (Software Quality Assurance) – princípy (PA017)

- Definovaná a dokumentovaná **politika kvality**.
- Definícia **zodpovedností, autorít a vzťahov** všetkých, ktorí ovplyvňujú kvalitu.
- Dokumentované **postupy a inštrukcie** pre kvalitu.
- **Efektívna implementácia** systému na všetkých úrovniach organizácie.
- **Záznam všetkých SQA aktivít**.

### CMM – Capability Maturity Model (SEI, Carnegie-Mellon) (PA017)

|Úroveň|Názov|Charakteristika|
|---|---|---|
|1|Počiatočný (čes. Výchozí)|chaotický proces, nepredvídateľná cena/plán/kvalita|
|2|Opakovateľný|intuitívny; riadené požiadavky, plánovanie projektu, riadené subkontrakty, SQA, konfigurácie|
|3|Definovaný|orientácia na kvalitu; def. org. procesu, školenia, inžinierske metódy, previerky/oponentúry|
|4|Riadený|kvantitatívny, štatisticky riadená kvalita; meranie a kvantitatívne riadenie procesu|
|5|Optimalizujúci|prevencia chýb, inovácia technológií, riadené zmeny výrobných procesov|

- Globálne hodnotenie výroby: vyspelosť = **CMM**, systémy kvality = **ISO 9001**, ocenenie kvality = **MBNQA**.

### Štandardy

- **ISO 9001 / 9000-3 / 9004** – systémy kvality (vývoj/dodávka SW).
- **ISO/IEC 25010 (resp. 9126)** – model kvality produktu.
- **IEEE:** 730 (SQA Plans), 983 (SQA), 1028 (reviews & audits), 1012 (verifikácia a validácia), 1074 (life cycle processes).
- **CMMI a ITIL** – referenčné modely na zlepšovanie procesu (PV260).

### Detekcia: inšpekcie, recenzie, prehliadky (PA017)

- **Review techniky** podľa formálnosti/náročnosti:
    - **Inšpekcia** – vysoko formálna, cieľom je účinné zistenie a odstránenie **všetkých** defektov.
    - **Recenzia (odborná)** – formálna, predstavenie/zistenie požiadaviek, rozlíšenie nejednoznačností, školenie.
    - **Prehliadka (walkthrough)** – neformálna, žiadne meranie, minimálna náročnosť, krátka doba, školenie vývojárov.
- **Ciele formálneho preskúmania:** odhaliť chyby vo funkcii/logike/implementácii; overiť splnenie požiadaviek; dodržanie štandardov; jednotný vývoj; zvýšiť riaditeľnosť projektov.
- **Tím:** vedúci tímu (**moderátor**), **zapisovateľ**, **autor**, **recenzenti/inšpektori**.
- **Príprava inšpektora:** rozumieť kontextu, prejsť materiály, robiť poznámky, formulovať **otázky**, vyhnúť sa hodnoteniu štýlu.
- **Vykonanie:** skúmaj **produkt, nie tvorcu**; pokojný tón; uvádzaj problémy, **nerieš ich**; nediskutuj o štýle, len o tech. správnosti; plánuj ako úlohy projektu; zaznamenaj výsledky.
- **Formulár:** filtruje nepodstatné problémy vopred, šetrí čas na schôdzke, umožňuje štatistiky a merateľnosť efektivity.

### Závažnosť defektov (PA017)

- **Kritické** – pád systému / narušenie dát, nie je známa cesta, ako sa vyhnúť.
- **Vážne** – chybné výstupy, je známa cesta, ako sa vyhnúť, zasiahnutá významná časť.
- **Stredne závažné** – obmedzená funkcionalita, dá sa vyhnúť/ignorovať.
- **Málo závažné** – dá sa opomenúť bez narušenia funkčnosti.

### Klasifikácia defektov – IBM ODC (Orthogonal Defect Classification) (PA017)

Typy: **Funkcia, Rozhranie, Overovanie, Priradenie, Časovanie/serializácia, Zostavenie/balenie/spájanie, Dokumentácia, Algoritmus.** (Programátor volí typ podľa toho, ako defekt nakoniec opravil; vždy sa rozlišuje „niečo chýba“ vs. „niečo je zle“.)

### Vývojový proces revisited (PV260 / Mews, Lect 5)

- **Analyze:** žiadne automatizované testy, kvalita cez review dokumentov.
- **Develop:** všetky druhy automatizovaných testov, code review, statická analýza, CI/CD.
- **Test:** integračné/akceptačné, nefunkčné, výkonnostné.
- **Deploy:** overenie obmedzení (legal approval), overenie úspechu nasadenia.
- História testovania: žiadne testy → switche pre testovateľnosť → automatizované unit/integračné → TDD → continuous testing.

### Continuous Integration / Delivery (PV260, Lect 5)

- Kompletná vývojová a verifikačná **pipeline jedným nástrojom** (usporiadaný zoznam akcií), meranie zdravia projektu, **„always green“** (niečo je zle → stop), integrácia externých nástrojov (jazyky, source control, build engines, package repos, issue trackery, notifikácie).
- **Kroky pipeline:** Build/Compile → Static analysis (coverage, coding rules, issues, duplicity) → Test → Package (download/create/publish) → Deploy.
- **CI metriky:** **Success rate** (% failed builds), **Time to fix test**, **Average time to market**; trendy zdravia: coverage ↑, duplicity ↓, issues ↓, rule violations ↓.

---

## 7 Zhrnutie a príklady z praxe

### Previazanie predmetov

- **PV260** – code-level kvalita: clean code, smells, refaktoring, testovanie a metriky, automatizácia/CI, performance engineering, taktiky a konflikty atribútov.
- **PA017** – procesná/manažérska kvalita: definície kvality, McCall, CMM, ISO/IEEE, inšpekcie a recenzie, klasifikácia chýb, metriky, V-model.
- **PA103** – OO dizajn pre kvalitu: SOLID, atribúty kvality, QoS, tuning architektúry, taktiky (reliability, scalability, maintainability), komponenty (black/grey/white-box).

### Príklady z praxe (z prednášok)

- **Apple SSL „goto fail“ (2012–2014):** chýbajúci/zdvojený riadok v kontrole certifikátu – defekt typu **kontrola toku** nájditeľný pri **code review**; nedetegovaný ~1,5 roka.
- **Apache memory leak (v2.0.48):** chýbajúci `SSL_free` → pomalý leak (v bežnej prevádzke) / rýchly pri DoS; bez zjavnej chyby.
- **Toyota Camry (unintended acceleration):** „control-flow spaghetti“, **CC > 50** = untestable, throttle funkcia **CC > 100** = unmaintainable – ukážka **metrík zložitosti** v praxi.
- **Cloud (Mews/Azure):** násobenie požiadaviek (1 request → 10 DB volaní) naráža na limit Azure SQL (~1000 req/s) → nutné merať throughput a hľadať bottleneck.
- **Global State / Singletons (Hevery):** príčina flaky a neparalelizovateľných testov – praktický dôvod pre **DI** a testovateľný dizajn.
- **Square vs. Rectangle:** klasický príklad porušenia **LSP**.
- **Observer pattern** ako riešenie smellu **Busy Waiting** („Hollywood principle“).

### Skratky (rýchly ťahák)

|Skratka|Význam|
|---|---|
|CC / MCC|McCabe Cyclomatic Complexity|
|LOC / KLOC|Lines / kilo-lines of code|
|WMC, DIT, NOC, CBO, RFC, LCOM|C&K OO metriky|
|AAA|Arrange-Act-Assert|
|TDD|Test Driven Development|
|CI/CD|Continuous Integration / Delivery|
|SQA|Software Quality Assurance|
|CMM(I)|Capability Maturity Model (Integration)|
|ODC|Orthogonal Defect Classification|
|QoS|Quality of Service|
|CIA|Confidentiality, Integrity, Availability|
|MI|Maintainability Index|

### Kľúčové myšlienky na ústnu skúšku

1. Kvalita = interné vlastnosti (merateľné, ovplyvniteľné) → externé vlastnosti (viditeľné používateľovi); atribúty sa **navzájom ovplyvňujú a sú v konflikte**.
2. **Smell × taktika:** smell = lokálny zápach kódu; taktika = vyššia úroveň abstrakcie; taktika pre jeden atribút môže byť anti-pattern pre iný.
3. **Clean Code + SOLID + refaktoring** = prevencia problémov s udržiavateľnosťou a testovateľnosťou.
4. **Pyramída/úrovne testov** (unit → integration → system → acceptance) + verifikácia vs. validácia + V-model.
5. **Coverage ≠ kvalita testov**; mutation testing je lepšia miera.
6. **Profiluj, nehádaj**; meranie výkonu je štatisticky náročné (warmup, JIT, GC, outliers).
7. **Proces:** Define → Prevent → Detect (review/inšpekcia/statická analýza/testy) → Repair (taktiky) → Keep track; podporené CMM/ISO a CI/CD.

---

## 8 Q&A – otázky reálnej komisie s odpoveďami

> Zostavené z databázy otázok, ktoré pri okruhu **Kvalita kódu** (SWE/DEV) reálne padali (Lexa, Batko, Ráček, Bühnová, Vojnar, Švenda, Plhák, Macák…). Čísla otázok nesedia naprieč rokmi, témy áno.

### Q1. Čo je kvalita SW a ako by si ju meral? (Ráček, Bühnová)

Kvalita = miera, do akej systém spĺňa **špecifikované požiadavky** a **potreby/očakávania používateľa** (IEEE 610.12). Rozlišujeme **internú** kvalitu (štruktúra, zložitosť, testovateľnosť – merateľná, ovplyvniteľná vývojárom) a **externú** (usability, reliability, performance – viditeľná používateľovi); interná určuje externú. Merať možno priamo (#chýb/KLOC) aj nepriamo (udržiavateľnosť). Meranie musí byť **goal-driven** („You cannot manage what you cannot measure“). → viď sekciu 1.

### Q2. Trojuholník kvality (Ráček)

Projektový „**železný trojuholník**“: **cena – čas – rozsah**, kvalita je výsledkom ich vyváženia; zmena jedného vrcholu ovplyvní ostatné. V agilnom vývoji býva **pevný čas a rozpočet**, **premenlivá funkcionalita**.

### Q3. Faktory kvality + príklad metriky udržiavateľnosti (Ráček)

Faktory McCall (korektnosť, spoľahlivosť, efektivita, integrita, použiteľnosť, udržiavateľnosť, flexibilita, testovateľnosť, prenositeľnosť, znovupoužiteľnosť, spolupráca). Príklad metriky udržiavateľnosti: **Maintainability Index** `MI = 171 − 5.2·ln(V) − 0.23·CC − 16.2·ln(LOC)` (V = Halstead volume, CC = cyklomatická zložitosť). Súvisí aj LCOM, CBO (nízka súdržnosť / vysoká previazanosť = horšia údržba).

### Q4. Cyklomatická zložitosť – čo to je, vzorec, na čo, kedy/kde? (Ráček, Batko – veľmi časté)

**McCabe CC:** `v(G) = |E| − |N| + 2P` = počet vetvení + 1 na úrovni metódy. Udáva počet **nezávislých ciest** → **minimálny počet testov na pokrytie ciest**; je mierou **testovateľnosti** a uplatní sa pri **detailnom návrhu a unit (white-box) testovaní**. Rozsahy: 1–4 nízka … 11+ veľmi vysoká, >50 prakticky netestovateľná. Pozor: meria **syntaktickú**, nie sémantickú zložitosť. (Komisia často nadiktuje kus kódu a chce CC spočítať.)

### Q5. Iná metrika založená na zložitosti (Ráček, Batko)

**Halstead** (objem `V = N·log2 n` z operátorov/operandov), **McClure** (`C + V` = porovnania + riadiace premenné), **Card & Glass** štrukturálna zložitosť `S(i) = fan_out²`. OO: WMC, DIT, NOC, CBO, RFC, LCOM.

### Q6. V-model a validácia vs. verifikácia (Ráček, Batko, Spurný)

**V-model:** ľavá vetva (požiadavky → high-level → detailný návrh → kód) zrkadlí pravú (unit → integračný → systémový → akceptačný test). **Verifikácia** = „robíme veci správne“ (test proti vnútornej činnosti/návrhu). **Validácia** = „robíme správne veci“ (test proti špecifikácii/potrebám používateľa). CC sa aplikuje na úrovni **unit testov** (white-box). → viď V-model v sekcii 4.

### Q7. Aké poznáš typy testov a kto ich robí? (Vojnar, Švenda)

**Unit** (jednotka izolovane, white-box, píšu **vývojári**) → **integračné** (spolupráca modulov s externými závislosťami, **vývojári**) → **systémové** (validácia celku – usability, load/stress, performance, security; **testeri/QA**) → **akceptačné/používateľské** (proti akceptačným kritériám, schvaľuje **zákazník/používateľ**). Plus **regresné, smoke, sanity, exploratory, fuzzing**. → viď Úrovne testovania v sekcii 4.

### Q8. White box vs. black box (Vojnar, Švenda)

**White box** („biela skrinka“) zohľadňuje **štruktúru** programu (pokrytie príkazov/ciest) – typicky unit testy. **Black box** testuje proti **špecifikácii** bez znalosti vnútra (equivalence partitioning, boundary value analysis).

### Q9. Popíš unit test (Švenda, Batko)

Testuje jednotku **izolovane**; vlastnosti FIRST (Fast, Independent, Repeatable, Self-checking, Timely). Vzor **AAA** (Arrange–Act–Assert). Píšu ho vývojári v rovnakom jazyku, zoskupujú sa do test suites. Závislosti sa nahrádzajú **test doubles** (dummy, fake, **stub**, spy, **mock**).

### Q10. Integračný test – cieľ a ako by si ho implementoval? (Ráček, Švenda)

Cieľ: overiť, že **samostatne vyvinuté moduly fungujú spolu**; používa **reálne externé závislosti** alebo **mock objekty**, je pomalší než unit. **Postupy:** **top-down** (najprv jadro, neúplné časti = **stuby**; odhaľuje chyby návrhu, ide s prototypovaním) a **bottom-up** (od modulov cez subsystémy k celku, riadené **drivermi**).

### Q11. Čo obnáša systémový test? (Ráček)

Validácia **kompletného integrovaného systému** proti požiadavkám: usability, **load/stress**, performance, functional, security testing (+ inštalačné, dokumentačné, migračné). Robia testeri/QA.

### Q12. Akceptačný (používateľský) test (Vojnar)

Validácia proti **akceptačným kritériám** a požiadavkám používateľa; rozhoduje o **prijatí** systému. Vykonáva/schvaľuje **zákazník**. Na pravom vrchole V-modelu.

### Q13. Iné spôsoby testovania (Vojnar)

**Regresné** (nové zmeny nespôsobili nové/staré defekty – prierezové), **smoke** (kritické funkcie nestabilného buildu, zlyhá → zamietnuté), **sanity** (overenie stabilného buildu), **exploratory** (semimanuálne učenie + návrh + beh), **fuzzing** (nevalidné/náhodné vstupy → pády, zraniteľnosti), **mutation testing** (vkladanie umelých defektov – miera kvality testov).

### Q14. Code coverage – čo to je, je to miera kvality testov? (Lexa)

Percento kódu „pokrytého“ testami; druhy: **statement, branch, condition, function**. 100 % vyžaduje TDD, ale nie je feasible (2–4× drahšie) a **100 % ≠ bezchybný SW**. Podľa Fowlera je dobré na hľadanie **nepokrytých** miest, ale **zlé ako číselná miera kvality testov** (Pareto: 80 % chýb v 20 % kódu). Lepšia miera = **mutation testing**.

### Q15. Clean Code a SOLID (Batko)

Clean code = jednoduchý, číta sa ako próza, odhaľuje zámer; naming v doménovom jazyku, funkcie robia jednu vec, **DRY**. **SOLID** = Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion (závis od abstrakcií). → viď sekciu 3.

### Q16. Refaktoring – čo to je a kedy ho robíš? (Batko)

**Disciplinovaná zmena tvaru kódu malými krokmi zachovávajúcimi správanie.** Začínaš, keď aj tak musíš meniť kód (feature/bugfix) a štruktúra ti bráni („first refactor, then add the feature“ – Fowler), prestávaš, keď kód zmenu ľahko prijme. Strážia to **automatizované testy**. Príklady: Extract Function, Rename, Replace Conditional with Polymorphism.

### Q17. Ako klasifikujeme chyby? (Ráček)

**Pojmy:** error (ľudský omyl) → fault/defect/bug (vada v kóde) → failure (zlyhanie behu). **Podľa závažnosti:** kritické / vážne / stredne závažné / málo závažné. **IBM ODC (orthogonal defect classification):** Funkcia, Rozhranie, Overovanie, Priradenie, Časovanie/serializácia, Zostavenie/balenie, Dokumentácia, Algoritmus. → viď sekciu 6.

### Q18. Ako prebieha komisionálna kontrola počas vývoja, kto sa zúčastňuje a na čo sa zameriava? (Ráček)

**Inšpekcie/recenzie/prehliadky.** Tím: **moderátor (vedúci), zapisovateľ, autor, recenzenti/inšpektori**. Zameriavajú sa na **odhalenie defektov** vo funkcii/logike/implementácii, dodržanie požiadaviek a štandardov; skúma sa **produkt, nie autor**, problémy sa **uvádzajú, neriešia**, využíva sa **formulár**. Inšpekcia = najformálnejšia, prehliadka = neformálna. → viď sekciu 6.

### Q19. Ladenie a testovanie výkonu – ako monitorovať, testovať a riešiť perf issues? (Bühnová, Batko)

**Profiling** (čo je pomalé – dotTrace, PerfView) vs. **benchmarking** (ako dlho – BenchmarkDotNet) vs. **microbenchmarking**. Metriky: **response time** (latencia), **throughput** (práca/čas), hľadanie **bottlenecku**. Výkonnostné testy: **load** a **stress**. Meranie je štatisticky náročné (warmup, JIT, GC, outliers). **Riešenie issues:** najprv **profiluj, nehádaj**; potom zníž **complexity/frequency** výpočtov, použi **concurrency**, **riaď zdroje** (cache, load balancing, replikácia); pozor na perf smells (Redundant Work, One-by-One, Long Critical Section, Busy Waiting). → viď sekciu 5.

### Q20. Odhad úsilia (občas ku „kvalite SW“) (Bühnová, Ráček)

**COCOMO** (Boehm): `E = a·KSLOC^b`, doba `T = c·E^d`, postup Eₙ → F_c → E → T; **COCOMO II** novší. **Funkčné body (FP):** merajú EI/EO/EQ/ILF/EIF, `veľkosť × zložitosť × rizikové faktory`. **MD = jednotka úsilia, nie času.** **LOC** sa na produktivitu **nepoužíva**.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **CC a „pokrytie ciest“:** CC udáva počet _lineárne nezávislých_ ciest, teda testov pre základnú množinu ciest (basis path testing). Všetkých možných ciest môže byť oveľa viac.
> - **„ISO/IEC 9001“:** norma pre systémy riadenia kvality sa volá ISO 9001.
> - **Success rate (% failed builds):** podiel zlyhaných buildov je presnejšie failure rate; success rate je jeho doplnok.
