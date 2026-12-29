# DEV 4 Spracovanie dát

> [!abstract] Zadanie otázky
> **Základné pojmy a princípy dátových skladov, dátovej analytiky a business intelligence. Životný cyklus dátového skladu. Analytika veľkých dát, jazyky na realizáciu analytických úloh, analytika na úrovni databáz. Pokročilé techniky spracovania dát, výkonnostné aspekty spracovania veľkých dát. Príklady z praxe pre všetko vyššie uvedené.** (PA036, PA220 || PA212)

> [!tip] Ako sa to reálne skúša (z reakcií komisie)
> Komisia (najmä **Zezula, Nováček, Rebok, Batko, Dohnal**) typicky začne otvorene: _„Databázy – popíšte, čo to je, na čo to slúži, všetko okolo“_ alebo _„Spracovanie dát“_ a nechá ťa hovoriť. Potom sa „chytí“ pojmu, ktorý spomenieš, a ide hlbšie. **Odporúčanie skúšaných: kresli** (schému hviezdy, B+ strom, kocku) – zaberie to čas a ukáže pochopenie. Časté pasce: relačná algebra (Rebok do nej rád „vykúpe“), vyhodnotenie dopytu + štatistiky, zložitosť vyhľadávania v B+ strome/hashovaní, rozdiel OLTP/OLAP, prečo DW namiesto file systému.

---

## 1. Základné pojmy: dáta, informácie, znalosti, BI

### Business Intelligence (BI)

**BI = proces analýzy dát a prezentácie výsledkov manažérom na informované rozhodnutia.** Zahŕňa nástroje a aplikácie na: zber dát → prípravu na uloženie a analýzu → tvorbu a beh dopytov → reporty a dashboardy → vizualizáciu.

- Vyvinulo sa z **decision support systems (DSS)**; dnes prechádza do _business analytics / (advanced) data analytics_ a _prescriptive analytics_.
- **BI vs. AI:** BI je „opak“ AI. AI systémy **rozhodujú za používateľa**; BI **pomáha používateľovi rozhodnúť sa správne** na základe dostupných dát. (Veľa BI techník má však korene v AI.)

### BI pyramída (od dát k znalostiam)

Hierarchia hodnoty a abstrakcie – odspodu nahor:

|Vrstva|Čo sa deje|Príklad technológie|
|---|---|---|
|**Operational applications** (data)|zdroje dát, transakcie|OLTP systémy|
|**OLAP analysis** (information)|analýza nad dátovým skladom|data warehouse|
|**Information exploration**|štatistické techniky|reporting, dashboardy|
|**Data mining** (knowledge)|učenie modelov|predikcia, ML|

> Data → Information → Knowledge. Čím vyššie, tým väčšia pridaná hodnota pre rozhodovanie.

### Kľúčové problémy, ktoré BI/DW rieši

1. **Zložité a nepoužiteľné modely** – DB modely sú ťažko zrozumiteľné, neslúžia jednému jasnému biznis účelu.
2. **Rovnaké dáta v mnohých systémoch** – ten istý pojem (zákazník) je definovaný rôzne.
3. **Dáta prispôsobené operatíve** (účtovníctvo, fakturácia) – nepodporujú analýzy naprieč funkciami.
4. **Zlá kvalita dát** – chýbajúce, nepresné, rôzne použitie systémov.
5. **Dáta sú „volatilné“** – mažú sa / zastarávajú, menia sa v čase → bez histórie.

---

## 2. Dátový sklad (Data Warehouse) – definície a princípy

### Tri klasické definície

- **Inmon** (Building the DW): _„Subject-oriented, integrated, time-varying, non-volatile collection of data used primarily in organizational decision making.“_ → **najdôležitejšia definícia, 4 vlastnosti.**
- **Kimball** (The DW Toolkit): _„Kópia transakčných dát špecificky štruktúrovaná na dopytovanie a analýzu.“_
- **Devlin (IBM):** jediné, kompletné a konzistentné úložisko dát z rôznych zdrojov, dostupné koncovým používateľom zrozumiteľne v biznis kontexte.

### Štyri vlastnosti DW (Inmon) – vedieť vymenovať a vysvetliť

1. **Subject-oriented (predmetovo orientovaný)** – dáta organizované okolo biznis subjektov (Customer, Product, Order, Account…), nie okolo aplikácií. Všetko o jednom reálnom objekte/udalosti je prepojené.
2. **Integrated (integrovaný)** – dáta z väčšiny/všetkých operatívnych systémov, urobené **konzistentnými** (kódovanie pohlavia M/F, jednotky cm vs. inch, riešenie konfliktných kľúčov).
3. **Non-volatile (nemenný)** – dáta sa po commite **neprepisujú ani nemažú**; sú _read-only_. Nahrávajú sa, ale neaktualizujú; zmena = nová verzia/snapshot.
4. **Time-varying / time-variant (premenlivý v čase)** – sledujú sa a zaznamenávajú zmeny, aby reporty ukázali vývoj v čase. Operatíva má horizont 60–90 dní, **DW typicky 5–10 rokov**.

### Všeobecné požiadavky na DW

Informácie **ľahko dostupné**, **konzistentné**, **včasné**, **chránené**, **adaptabilné na zmeny** a **akceptované používateľmi**.

> [!example] Príklad z praxe – prečo vznikol DW (Walmart vs. Teradata)
> Walmart chcel súčasne **zapisovať predaje** a **dopytovať sa** nad nimi (6-way JOIN cez sklady, mestá, výrobcov…). Na OLTP systéme dopyt trval 20 min a kvôli **pesimistickému zamykaniu** zamrzli pokladne. Riešenie Teradaty: **kopírovať dáta z OLTP do samostatného DW** (loader ~100 GB/h) a analytiku spúšťať tam. → Toto je dôvod existencie DW: oddeliť analytickú záťaž od operatívnej.

---

## 3. OLTP vs. OLAP – must-know porovnanie

> [!important] Najčastejšia čiastková otázka komisie: „Aký je rozdiel medzi OLTP a OLAP?“

### OLTP (Online Transaction Processing)

- Každodenná operatíva: mix insert/update/delete/read (zadávanie objednávok, údržba zákazníkov).
- Systém = **operational data store (ODS)**, drží **aktuálny stav** dát.
- Z pohľadu DB: **krátke operácie**, väčšina dopytov **známa vopred**, často **bodový prístup cez indexy**, **write access → ACID**.

### OLAP (Online Analytical Processing)

- Dáta na **reporting a rozhodovanie**, **väčšinou read-only** (plánovanie zdrojov, marketing).
- Potrebuje archívne dáta; mierne zastarané dáta sú OK; reportuje **zmeny v čase**.
- Z pohľadu DB: **dlhé operácie, väčšinou len čítanie**, dopyty **nie sú známe vopred** a sú **zložité**, často **skeny veľkých objemov**, dáta sú (takmer) **append-only**.

### Tabuľka rozdielov

|Kritérium|OLTP|OLAP / DW|
|---|---|---|
|Zameranie|operatívne|taktické/strategické|
|Operácie|insert/update/delete/read|prevažne read|
|Dĺžka dopytu|krátka|dlhá|
|Dopyty|vopred známe|ad-hoc, neznáme|
|Prístup k dátam|bodový, cez indexy|full scany|
|Dátové modelovanie|tradičné **ERD**, normalizácia **3–5 NF**|**dimenzionálne**, **0 NF** (denormalizované)|
|Kľúčový princíp|ACID, zamykanie|redundancia, materializácia|
|Veľkosť transakcie|malá|veľká|
|Veľkosť DB|10–400 GB|800 GB – 80 TB|

> **„Cubic“ technológia** je pri čistom OLAP (MOLAP), zatiaľ čo DW/Data Mart býva relačný.

---

## 4. Architektúra DW a životný cyklus

### BI architektúra (dátový tok)

```
Transaction data ──▶ Data Staging ──▶ Data Warehouse ──▶ Data Marts ──▶ Reporting
```

- **ODS (Operational Data Store):** aktuálne integrované dáta, blízko zdrojom.
- **Data Warehouse:** centrálny „single source of truth“; integruje viac zdrojov, drží aktuálne aj historické dáta, odpovedá na multidimenzionálne dopyty, tvorí agregované reporty.
- **Data Mart:** výrez DW pre jedno oddelenie/skupinu (Marketing, Sales).
- V praxi sa používajú **database appliances** (Teradata, Oracle Exadata, IBM Netezza).

### Varianty architektúry

1. **Independent data marts** (bez centrálneho DW) – plnené priamo zo zdrojov; redundancia, **žiadny single source of truth**.
2. **Logical data marts** – data mart je len **logický pohľad** na celý DW; ľahší integrovaný konzistentný pohľad.

### Ako stavať DW: Top-down vs. Bottom-up

> [!important] Komisia sa pýta na top-down vs. bottom-up prístup.

- **Top-down (Inmon):** analyzovať globálne potreby, navrhnúť a implementovať DW ako celok.
    - **+** globálny obraz, konzistentný dobre integrovaný DW.
    - **−** vysoké náklady, dlhá implementácia, ťažká analýza všetkých zdrojov naraz, ťažko predvídať potreby všetkých oddelení, dlho nie je funkčný systém → používatelia strácajú dôveru.
- **Bottom-up (Kimball):** DW sa stavia **inkrementálne**, iteratívne vznikajú jednotlivé **data marty** (každý okolo množiny faktov jedného oddelenia).
    - **+** konkrétne výsledky rýchlo, bez obrovských investícií, možno skúmať jednu oblasť po druhej, rýchla spätná väzba, udržiava záujem.
    - **−** môže viesť k čiastočnému/roztrieštenému pohľadu na biznis.
- **Prvý data mart** by mal hrať najstrategickejšiu rolu, byť chrbticou celého DW a stáť na dostupných konzistentných zdrojoch.

### Query-driven vs. Warehouse-driven integrácia

- **Query-driven (lazy):** dáta integrované na vyžiadanie. + najaktuálnejšie dáta, bez duplikácie; − pomalé, drahé pri častých dopytoch, konkuruje lokálnemu spracovaniu. _V praxi sa neujalo._
- **Warehouse-driven (eager):** dáta integrované dopredu a uložené v DW. + vysoký výkon dopytov, neruší zdroje; − duplikácia dát, nie najaktuálnejšie dáta. **Ujalo sa v priemysle.**

### Životný cyklus dátového skladu (Kimball Lifecycle)

> [!important] Priama čiastková otázka: „Životný cyklus dátového skladu.“

Chrbtica (jedna vetva) + paralelné vetvy:

```
Project Planning
   │
Business Requirements Definition
   ├──▶ Technical Architecture Design ──▶ Product Selection & Installation ─┐
   ├──▶ Dimensional Modeling ──▶ Physical Design ──▶ ETL Design & Development┤──▶ Deployment ──▶ Maintenance ──▶ Growth
   └──▶ BI Application Design ──▶ BI Application Development ───────────────┘
        (celé to zastrešuje Program/Project Management)
```

Fázy v skratke (3 hlavné iteratívne bloky):

1. **Goal setting & planning** – ciele, hranice, veľkosť & priority; odhad nákladov/prínosov; analýza rizík a očakávaní; zhodnotenie zručností tímu.
2. **Infrastructure design** – porovnať architektonické riešenia, posúdiť technológie/nástroje, vybrať prístup k návrhu a implementácii, vytvoriť predbežný plán.
3. **Design & development of data marts** – každá iterácia vytvorí nový data mart a nové aplikácie, postupne sa pridávajú do DW.

Po nasadení: **Deployment → Maintenance → Growth** (rast spúšťa novú iteráciu).

---

## 5. Dimenzionálne modelovanie

> [!important] Jadro PA220
> Komisia: „popíšte kocku, dimenzie, fakty“, „nakreslite schému hviezdy“, „roll-up agregácie / detailný pohľad cez dimenzie“.

### Návrh OLTP vs. reporting (DW)

- **OLTP design:** výkon = rýchle insert/update, minimalizácia zamykania, malé výbery, kritická konzistencia, zákony normalizácie.
- **Reporting/DW design:** výkon = rýchle čítanie veľkých množín, zamykanie nie je problém, rýchlosť insert/update nepodstatná → **denormalizácia**.

### Dimenzie, fakty, miery

- **Dimenzia (dimension):** popisuje biznis udalosť (predaj produktu). To, podľa čoho používateľ **triedi, zoskupuje, filtruje** (dátum, zákazník, predajňa). Často obsahuje **hierarchie** (city → region → state → country; date → day → month → quarter → year, weekday). Spodná úroveň hierarchie = najjemnejšia granularita → určuje **atomic grain** faktovej tabuľky. Horná úroveň = typicky **„ALL“**.
- **Fakt (fact):** merateľná metrika popísaná dimenziami (sale amount, order quantity). Fakt = neprázdna bunka (v kontingenčnej tabuľke); identifikovaný hodnotami dimenzií. Obvykle je **oveľa viac dimenzií než faktov**. Fakt má byť naviazaný práve na jednu hodnotu v každej dimenzii a na **spodné úrovne** dimenzií.
- **Miera (measure, čes. měřítko):** hodnota faktu, ktorú chceme analyzovať. Má dve zložky: **numerickú hodnotu** + **agregačnú formulu** (typicky SUM).

### Typy faktov

- **Transaction (event) fact** – fakt pre každú biznis udalosť (predaj, objednávka).
- **Snapshot fact** – fakt pre každú kombináciu dimenzií v danom časovom intervale; zachytáva aktuálny stav (inventár). _Periodic snapshot._
- **Cumulative snapshot fact** – kumulatívny stav až doteraz (napr. spracovanie poistnej udalosti); riadok faktu sa **aktualizuje**.
- **Fact-less fact** – fakt bez numerických mier (kontakt so zákazníkom); len „udalosť nastala“.
- **Aggregated fact** – predagregované súčty na zrýchlenie dopytov.
- **Consolidated fact** – fakty z viacerých procesov na rovnakej granularite (skutočné predaje + forecast).

### Typy mier (aditivita) – častá pasca

- **Plne aditívne:** možno SUM cez **všetky** dimenzie (sales price, gross profit). Časté pri transaction faktoch.
- **Semi-aditívne:** nemožno agregovať cez **niektoré** dimenzie (typicky čas) – napr. **zostatok na účte** je aditívny cez všetko okrem času. Časté pri snapshotoch.
- **Neaditívne:** nemožno SUM cez žiadnu dimenziu (jednotkové ceny, pomery/ratia). Namiesto SUM napríklad AVG.
- **Aggregated / Derived measure** – predpočítané, resp. odvodené z iných mier (gross profit z revenue − cost), nemusí byť fyzicky uložené.

### Grain (granularita)

**Grain = úroveň detailu jedného riadka faktu** (čo znamená jeden fakt). Daný kombináciou spodných úrovní dimenzií („total sales per store per day per product“). Dôležitý pre škálovateľnosť počtu faktov. **Atomic grain** = najjemnejšia možná úroveň.

### Schéma hviezdy (Star schema)

- Centrálna **faktová tabuľka** (miery + cudzie kľúče do dimenzií) obklopená **dimenzionálnymi tabuľkami**.
- Dimenzie sa viažu **priamo** na fakt, sú **denormalizované** (žiadne lookup tabuľky ako v OLTP).
- **Primárny kľúč faktu** = kombinácia FK do dimenzií; kľúče dimenzií sú **surrogate keys** generované pri ETL.

![star_schema](../claude/img/star_schema.jpg)

### Schéma vločky (Snowflake schema)

- Dimenzia normalizovaná do ďalších tabuliek (dimenzia odkazuje na ďalšiu dimenziu).
- **+** hierarchie explicitne viditeľné, flexibilné, dimenzie zaberú menej miesta (ale úspora je minimálna – dimenzie < 5 % miesta DW).
- **−** ťažšie použitie (veľa JOINov), horší výkon (nemožno efektívne použiť bitmapové indexy).
- **Pravidlo:** OLTP vývojári majú potlačiť nutkanie normalizovať na vločky – málokedy sa to oplatí.

![Snowflake-schema](../claude/img/Snowflake-schema.webp)

### Kľúčové pojmy

- **Surrogate keys (náhradné kľúče):** umelé celočíselné kľúče (1,2,3…), PK dimenzií, generované DW. Originálny (prirodzený) kľúč sa pridá ako bežný atribút.
    - **+** nezávislosť DW od zmien operatívnych kľúčov, rieši prekryv kľúčov pri konsolidácii, kľúče bez „inteligencie“, rieši NULL (chýbajúci dátum → nesmie byť NULL vo FK faktu), lepší výkon (malý integer 2–4 B vs. dlhý alfanumerický kód) → menšie faktové tabuľky (1 B v 1 mld. riadkov = 1 GB), **nutné pre históriu SCD**.
    - **−** nutné implementovať, viac miesta v dimenziách.
- **Conformed dimension (konformná dimenzia):** konsolidovaný zoznam hodnôt dimenzie podporujúci všetky zdrojové systémy; **kritická pre úspešný DW**, zdieľaná naprieč biznis procesmi.

### 4 kroky dimenzionálneho modelovania (Kimball)

1. **Choose the business process** (zvoľ biznis proces) – čo má DW pokrývať (popísať textom / BPMN / UML).
2. **Declare the grain** (deklaruj granularitu) – presný opis jednou vetou („jednotlivá položka na účtenke“).
3. **Identify the dimensions** (identifikuj dimenzie) – podstatné mená (date, store, inventory).
4. **Identify the facts** (identifikuj fakty) – numerické aditívne čísla (quantity, cost per unit).

> Pomôcka **„7 W“**: How, What, When, Where, Who, How many/much (= fakt), Why. Intuitívne pre biznis používateľov.

### DW Bus Matrix (Enterprise Bus Matrix)

Matica **biznis procesy (riadky) × spoločné dimenzie (stĺpce)**. Jeden stĺpec = jedna dimenzia, jeden riadok = jedna faktová tabuľka. Hľadá **konformné dimenzie** referencovateľné z viacerých procesov → dobrý DW design používa len konformné dimenzie.

---

## 6. Slowly Changing Dimensions (SCD)

> [!important] Veľmi obľúbená čiastková otázka
> Vedieť typy 1/2/3 a princíp surrogate key + timestamp.

**Problém:** doteraz sme predpokladali, že dimenzie sú stabilné (len sa pridávajú riadky). V praxi sa hodnoty dimenzií menia (predajňa sa presunie z regiónu, produkt zmení opis). Ako zmenu zachytiť, závisí od toho, akú hodnotu má pre biznis poznať históriu.

|Typ|Princíp|+|−|
|---|---|---|---|
|**Type 1: Overwrite**|prepíš starú hodnotu|ľahké; ideálne pri oprave chýb|**strata histórie** – staré fakty sa počítajú pod novú hodnotu (today-for-yesterday)|
|**Type 2: Add new row**|nový riadok (nový surrogate key) pre novú verziu; fakty ukazujú na verziu platnú v čase udalosti|**presná história** (historical truth)|najzložitejšie; väčšia dimenzia; bez časovania nezachytí, _kedy_ sa zmenilo|
|**Type 3: Timestamping**|Type 2 + stĺpce `From`/`To` (validity interval) + `Master` (odkaz na pôvodný riadok)|podporuje všetky scenáre (rollback „yesterday-for-today“)|väčšie dimenzie|
|**Type 3b: Special facts**|Type 2 + špeciálny fakt s NULL mierou ukazujúci na nový riadok dimenzie, časovaný cez Time dimenziu|zachytí vývoj subjektov v čase|zložitejšia práca|

**Tri pohľady na čas:**

- **Today-for-yesterday** (Type 1) – všetko interpretované z pohľadu _aktuálnych_ hodnôt dimenzie.
- **Today-or-yesterday / historical truth** (Type 2) – udalosť sa analyzuje podľa hodnôt platných _v čase_ udalosti.
- **Yesterday-for-today / rollback** (Type 3) – po zadaní dátumu nájdeme riadky platné vtedy.

### Rapidly Changing Dimensions + Type 4 (Mini-dimension)

- Rozdiel slowly/rapidly je subjektívny; problém je **veľkosť** dimenzie (Employee 100k, Customer 10M = „monster dimensions“).
- **Type 4 – Mini-dimension:** často sa meniace atribúty (demografia) sa vyčlenia do malej **mini-dimenzie**; spojité atribúty sa prevedú na pásma (banding). Pri 6 atribútoch × 10 hodnôt = 1 000 000 riadkov kombinácií. Faktová tabuľka má potom FK aj do mini-dimenzie (**outrigger**).

---

## 7. ETL proces (Extract – Transform – Load)

> [!important] Komisia (2025): „BI, OLTP/OLAP, prečo DW, ETL“ – pri ETL stačí popísať princípy.

**ETL = najzložitejšia a najviac podceňovaná časť DW – často ~80 % vývojového času.**

```
Sources ──Extract──▶ Staging area ──Transform/Clean──▶ Load ──▶ DW
```

### Data Staging Area

Tranzitné úložisko počas ETL; vykonáva sa tu transformácia/čistenie; **žiadne používateľské dopyty**; sekvenčné operácie nad veľkými objemami; centrálna ETL logika; ľahko reštartovateľné; bez zamykania/logovania. Hotové dimenzie sa kopírujú do data martov.

### Typy ETL procesu (kedy spúšťať)

- **Initial Load** (prvotné naplnenie)
- **Propagate Changes:** _Periodic Refresh_ (periodické prehratie), _Periodic Delta_ (len zmeny), _Online Propagation_ (stream, real-time).
- Trade-off: online propagácia = stála záťaž oboch strán, bez bulk loadu; častejší update = menej zastarané dáta, ale väčšia réžia.

### Extract – zachytávanie zmien (Change Data Capture)

- **Audit columns** – `last modified` timestamp / „new“ flag.
- **Full Diff** – diff starý snapshot vs. aktuálny; dôkladné, ale náročné (hashe/checksumy na zrýchlenie).
- **Database Log Scraping** – čítanie write-ahead logu (obsahuje všetky zmeny).
- **Message Queue Monitoring** – zdroj používa messaging framework → nízka réžia.

### Transform – čistenie (Data Cleansing)

Reálne dáta sú „messy“. Úlohy: oprava preklepov, konverzia typov, riešenie NULL, **deduplikácia** (record matching), riešenie konfliktov, **konformácia** dát.

**Primitíva čistenia:** Parsing (rozdelenie adresy na street/zip/city), **Similarity Join** (spojenie podobných dát), **Clustering** (predspracovanie na deduplikáciu), **Outlier detection**.

**Miery podobnosti pre Similarity Join:**

- **Edit distance** – min. počet operácií (insert, delete, replace, transpose) na transformáciu s₁→s₂. **Levenshtein** = ins/del/replace; **LCS** (longest common subsequence) = len ins/del.
- **Jaccard koeficient** – |prienik|/|zjednotenie| množín (q-gramy: `2grams("Sweet")={Sw,we,ee,et}`).
- **SoundEx** – fonetický algoritmus (indexuje slová podľa zvuku): `soundex("Robert")=soundex("Rupert")=R163`.

**Algoritmy párovania:**

- **Naive** O(n²) – porovnaj každého s každým.
- **Blocking** – rozdeľ do blokov (napr. podľa ZIP / prvé písmeno priezviska), porovnávaj len vnútri bloku.
- **Sorted neighborhood** – priraď sort key, zoraď, kĺzavé okno veľkosti _w_.

### Data Quality (požiadavky)

Dáta v DW musia byť: **Precise** (presné), **Complete** (úplné), **Consistent** (konzistentné – agregáty sedia s detailmi), **Unique** (to isté má rovnaký kľúč), **Timely** (dostatočne aktuálne). _Dáta takmer nikdy nemajú dobrú kvalitu._

### Error handling

- **Halting** – zastav a oprav ručne.
- **Suspense file (logging)** – loguj chyby bokom.
- **Tag the data and continue** – najlepšie: chybné fakty → **audit dimension**; chybná dimenzia → unikátne error hodnoty. Možno vytvoriť **error event schema** (grain = výskyt chyby).
- **Data stewards** – ľudia zodpovední za kvalitu dát konkrétnych tabuliek.

---

## 8. OLAP dopyty a operácie

> [!important] Komisia (2025): roll-up (hierarchický aj dimenzionálny), drill-down, kocka, agregácia vs. detail cez dimenzie.

### Dátová kocka (Data Cube)

- Symbolická reprezentácia agregovaných dát; môže mať **veľa dimenzií** (>3 = „hyper-cube“), typicky **4–12 dimenzií**.
- Kocka sa skladá z **buniek (cells)**. **Sparse cube** = málo neprázdnych buniek (kocka redne s počtom/veľkosťou dimenzií), **dense cube** = veľa neprázdnych.
- Dimenzionalita sa znižuje dopytmi cez projekciu/agregáciu.

### Operácie OLAP

- **Roll-up (drill-up):** vezme aktuálnu úroveň agregácie a agreguje ďalej → väčšie zovšeobecnenie.
    - **Hierarchický roll-up** – výstup po hierarchii (Time.Week → Time.Year).
    - **Dimenzionálny roll-up** – vypustenie jednej/viacerých dimenzií (drop Client).
    - Roll-up nad vrchol hierarchie (atribút „ALL“) = konverzia na dimenzionálny roll-up.
- **Drill-down (roll-down):** opak roll-upu, **de-agregácia** na jemnejší detail; vyžaduje existenciu materializovaných jemnejších dát („nemožno drillovať, keď dáta nie sú“).
- **Slice:** výber podmnožiny pre **jednu hodnotu** jednej dimenzie + projekcia na ostatné (`WHERE article_id = laptop`). = equality select na jednej dimenzii.
- **Dice:** **rozsahová** podmienka na jednej dimenzii ALEBO equality na **viacerých** dimenziách (`WHERE article_id=laptop OR cellphone`).
- **Pivot (rotate / crosstab):** preskupenie na zobrazenie; vyberie 2 dimenzie na agregáciu miery do mriežky (cross tabulation). Priestorovo efektívny len pri hustých dátach.
- **Drill across:** prechod z jednej faktovej tabuľky do inej cez **zdieľanú (konformnú) dimenziu**.
- **Drill through:** zobrazenie relačných transakcií tvoriacich bod v kocke.

![olap_cube](../claude/img/olap_cube.png)

### MOLAP / ROLAP / HOLAP

- **MOLAP (Multidimensional OLAP):** agregácie v multidimenzionálnych štruktúrach; inteligentná pre-agregácia; dopytovací jazyk **MDX (MultiDimensional eXpressions)**; rýchle, ale menej flexibilné (kocku treba prepočítať pri zmene designu).
- **ROLAP (Relational OLAP):** kocka nad relačnou DB; redundancia je nutnosť – **materializované pohľady, špeciálne indexy, denormalizované schémy**.
- **HOLAP:** hybridné (detail relačne, agregácie multidimenzionálne).

### SQL & OLAP – jazyky pre analytiku

> [!note] Čiastková otázka: „jazyky na realizáciu analytických úloh.“

- **Žiadny štandardný OLAP jazyk** – SQL99 pre ROLAP, **SQL:2003 OLAP rozšírenia**.
- Nedostatky SQL/92: ťažko vyjadriteľné multiple aggregations (vyžadujú UNION viacerých GROUP BY), porovnania (self-join), reporting (RANK, NTILE, median, moving average), výkonové penalizácie.
- **SQL99 grouping operátory:**
    - `GROUP BY ROLLUP(cols)` – hierarchické subtotály (n+1 úrovní).
    - `GROUP BY CUBE(cols)` – všetky možné kombinácie agregácií.
    - `GROUP BY cols1, CUBE(cols2)` – čiastočný roll-up.
    - `GROUP BY GROUPING SETS(...)` – explicitný výpis roll-upov.
    - `GROUPING_ID(cols)` – identifikácia úrovne roll-upu.
- Typický OLAP dopyt: `SELECT d1.x, d2.y, SUM(f.t1), AVG(f.t2) FROM Fact f, Dim1 d1, Dim2 d2 WHERE ... GROUP BY d1.x, d2.y;` (select+group podľa atribútov dimenzií, agreguj miery).
- **`ALL` = NULL v SQL** v crosstab reportoch (dummy hodnota pre „všetko/viac hodnôt“).

---

## 9. Indexovanie a optimalizácia (výkonnostné aspekty)

> [!important] Komisia miluje indexy: B+ stromy (zložitosť, arita = veľkosť bloku), hashovanie, bitmapy, JOINy (nested loop/merge/hash).

### Bitmapový index (Bitmap index)

- Pre atribút = kolekcia **bit-vektorov**; počet vektorov = počet **distinct hodnôt** atribútu; dĺžka vektora = **kardinalita relácie** (počet riadkov). Bit signalizuje prítomnosť hodnoty v riadku. Kompresia **run-length encoding**.
- **Dopyty:** OR/AND hodnôt = bitové operácie na vektoroch; možno kombinovať rôzne indexy tej istej tabuľky.
- **Vhodný pre málo distinct hodnôt** (gender, veľkosti oblečenia) → nízka selektivita; kombinácia indexov → vysoko selektívne predikáty. Výkon ako B+ strom pri statických dátach.
- **Nevhodný:** veľa distinct hodnôt (veľa bitových polí) → riešenie **Multi-component** (kódovanie v inej číselnej sústave, napr. ⟨div,mod⟩, 100 hodnôt → 20 vektorov namiesto 100) a **Range-encoded** (pre rozsahové dopyty – nastav bit vo všetkých nasledujúcich vektoroch; rozsah = NOT previous AND current).

![bitmap_index|368](../claude/img/bitmap_index.webp)

### Ďalšie indexy

- **B-stromy** – nevhodné pre multidimenzionálne dáta.
- **UB-tree** – kombinuje B-strom s priestorovou krivkou (Z-order), vhodný pre viacrozmerné dáta a rozsahové dopyty; susediace dáta clusterované.
- **R-tree** – nemusí škálovať do veľa dimenzií.
- **Zhrnutie:** bitmapy = zlomok veľkosti dát, znižujú odozvu pre veľké triedy ad-hoc dopytov.
- **B+ strom (z DB otázok komisie):** arita uzla sa volí **podľa veľkosti bloku na disku**; zložitosť vyhľadávania **O(log n)**; dáta v listoch.

### Data Partitioning (rozdelenie dát)

Rozbitie dát na **neprekrývajúce sa** časti. Zlepšuje: výkon dopytov (menej dát na sken), dostupnosť (backup/restore po partíciách), administráciu (archivácia, reindexácia, loading).

- **Logické delenie** podľa Date / Line of business / Geography / Org. unit / kombinácie.
- **Fyzické delenie** – dáta na rôzne uzly → paralelizácia na viacerých diskoch/strojoch.
- **Horizontálny partitioning** – rozdelenie **riadkov** do viacerých tabuliek; partition function: **range / list / hash**. V DW: faktová tabuľka delená podľa Time (týždne/mesiace) alebo stabilnej dimenzie (región).
- **Vertikálny partitioning** (row splitting) – rozdelenie **stĺpcov**; 1:1 vzťah medzi partíciami; málo používané/široké stĺpce na iné zariadenie (súvisí s mini-dimenziou/outrigger).
- Odporúčanie: partíciovať tabuľky > 2 GB / > 100 mil. riadkov.

### Optimalizácia JOINov v DW

- Dopyty cez viac dimenzií → veľa JOINov (drahé). JOINy sú **komutatívne a asociatívne** → ľubovoľné poradie → **join trees** (počet rastie ako n!).
- Optimalizátor: štatistiky na minimalizáciu výsledku, heuristiky (>6 relácií → napr. genetické algoritmy).
- **Heuristiky výberu JOIN:** spájaj relácie s podmienkou (vyhni sa cross joinom), minimalizuj veľkosť medzivýsledku `T(R)·T(S)/max(V(R,A),V(S,A))`, využi indexy a selektivitu.
- **V DW sa OLTP heuristiky nehodia** – ak je selektivita predikátu vysoká (veľký podiel riadkov), index nepomôže.
- **Odporúčanie DW:** **cross-join dimenzií** (10 obchodov × 20 dní × 50 produktov = 10 000 riadkov) → jeden prechod faktom; ak je cross-join príliš veľký, **pretni čiastočné (semi-)joiny** (keď sú všetky dimenzionálne FK indexované).

### Materializované pohľady (Materialized views)

- Pohľady, ktorých n-tice sú **fyzicky uložené** → rýchly prístup ako (vysokoúrovňová) cache.
- Treba **udržiavať obsah** pri zmene podkladových tabuliek → ideálne **inkrementálna view maintenance**.
- Kľúčové pre ROLAP pre-agregácie.

---

## 10. Analytika veľkých dát (Big Data)

> [!important] Komisia (2025, SWE-DEV): „big data charakteristika, MapReduce, Hadoop, čo je data warehouse.“
> NoSQL typy a kedy ich použiť.

### Charakteristiky Big Data – „V“

- **Volume** – objem dát rastie 10× každých 5 rokov.
- **Variety** – rôzna štruktúra: text, multimédiá, semi/neštruktúrované.
- **Velocity** – kontinuálny tok zo senzorov, sociálnych sietí; real-time.
- **Veracity** – pri rôznych zdrojoch je ťažšie udržať istotu/kvalitu dát.
- (**Value** – schopnosť premeniť dáta na biznis hodnotu.)

### Škálovanie

**Horizontálne škálovanie** (pridávanie uzlov) namiesto **vertikálneho** (silnejší HW). Horizontálne je všeobecne náročnejšie navrhnúť, ale pre big data nevyhnutné.

### Hadoop platforma

SW knižnica na distribuované spracovanie veľkých dát naprieč clustermi; **vysoká dostupnosť na aplikačnej vrstve replikáciou** (beží na nespoľahlivom HW).

- **HDFS** – distribuovaný file system s vysokou priepustnosťou:
    - Súbory delené na **bloky/chunky** (typicky **64 MB**), replikované na **3 rôzne stroje** (šikovne – nie všetky na rovnakom racku). Blok a replikačný faktor laditeľné na súbor.
    - **Name node (master)** drží metadáta (mapping súbor→chunky, umiestnenie); **data nodes (chunk servers)** držia dáta. Klient sa pýta mastera, potom kontaktuje data nody. Metadáta mastera replikované.
    - Súbory sú **write-once** (okrem append/truncate), práve jeden writer.

### MapReduce

Programovací model na distribuované spracovanie; používateľ definuje **len map & reduce** funkcie; tri fázy:

1. **Map** – transformácia: vstup = 1 dátová položka → výstup 0+ párov `(key, value)`. Kľúče nemusia byť unikátne. `Map(k1,v1) → list(k2,v2)`.
2. **Grouping / Shuffle** (automaticky framework) – páry zoskupené podľa kľúča; hodnoty rovnakého kľúča → rovnaký reducer ako `(key, list)`.
3. **Reduce** – kombinácia hodnôt pre každý kľúč → finálny výsledok. `Reduce(k2, list(v2)) → list(k3,v3)`.

> [!example] Word Count (klasický príklad)
>
> ```
> map(name, content):  for word w in content: emit(w, 1)
> reduce(word, counts): emit(word, sum(counts))
> ```

- **Combiner** – pre-agregácia v mapperi (`combine(k, list(v1)) → v2`), obvykle rovnaký ako reduce; funguje len ak je reduce **komutatívny a asociatívny**; **šetrí sieťový prenos** (menej dát sa shuffluje).
- **Partition function** – riadi, na ktorý reducer kľúč ide; default `hash(key) mod R`; možno prepísať (`hash(hostname(URL)) mod R`).
- **Stragglers (pomalí workeri)** – riešenie: ku koncu fázy spustiť **backup kópie** úloh, vyhrá rýchlejšia → dramaticky kratšie dokončenie.
- **Fault tolerance** – zlyhanie úlohy → re-execute; master padne → abort.

### Cost model MapReduce (výkonnostné aspekty – PA212)

- **Communication cost** = celkové I/O všetkých procesov = vstupný súbor + 2× (veľkosť súborov Map→Reduce) + výstup reducerov.
- **Elapsed communication cost** = max I/O pozdĺž ľubovoľnej cesty (wall-clock pri paralelizácii).
- Buď dominuje I/O (komunikácia), alebo computation; _big-O_ tu nie je najužitočnejšie (vždy možno pridať stroje). Total cost = čo platíš cloudu; elapsed = reálny čas.
- **Reducer size / replication rate** – limit _s_ na vstup/výstup jedného procesu (čo sa zmestí do RAM/disku).

> [!example] Natural Join R(A,B) ⋈ S(B,C) v MapReduce
> Map: `R(a,b)→(b,(a,R))`, `S(b,c)→(b,(c,S))`. Reduce h(b) páruje všetky (a,R) s (c,S) → `(a,b,c)`.

### Apache Spark

Unified analytics engine pre veľké dáta; vysoký výkon batch aj streaming; **DAG scheduler**, query optimizer, fyzický execution engine; **~100× rýchlejší než Hadoop** (in-memory).

### Stream processing

- **Storm** – real-time, škálovateľný, fault-tolerant; algoritmus ako **DAG**: _spouts_ (zdroj), _bolts_ (spracovanie), hrany = streamy tuplov.
- **Spark Streaming**.

### NoSQL a distribuované úložiská (typy + kedy použiť)

> [!note] Komisia: „NoSQL typy, kde sú vhodné – príklady z praxe.“

- **Key-value / wide-column stores (HBase):** štruktúrovaný/tabuľkový model, **flexibilná schéma**, horizontálne škálovanie, **bez ACID, bez JOINov**; key = riadok (s timestampom), value = multidimenzionálna štruktúra. _Vhodné pre:_ obrovské objemy, vysoká priepustnosť, jednoduché prístupové vzory.
- **Column stores (C-store, Vertica):** relačný model, hodnoty stĺpca uložené súvisle, **read-optimized**, vysoká dopytovacia priepustnosť, **relaxovaná konzistencia** čítania. _Vhodné pre:_ analytiku/agregácie (čítanie mála stĺpcov cez veľa riadkov).
- **Document stores:** JSON/dokumenty, flexibilná schéma. _Vhodné pre:_ obsah s premenlivou štruktúrou.
- **Graph DB:** vzťahy/grafy. _Vhodné pre:_ sociálne siete, odporúčanie.
- **Real-time / NewSQL (VoltDB / H-Store):** škálovateľnosť NoSQL + relačný model + **ACID**, row-oriented na shared-nothing clusteri, in-memory, fault-tolerance replikáciou.

**ACID vs. BASE / CAP:** klasické DB ACID; veľa NoSQL volí **BASE** (Basically Available, Soft state, Eventual consistency). **CAP teoréma:** z {Consistency, Availability, Partition tolerance} možno pri výpadku siete garantovať len 2 → eventual consistency (master-slave replikácia).

### Distribuovaný DW / analytika nad big data

- **Hive** – DW pre veľké datasety: neštruktúrované dáta v HDFS, **schema-on-read**, dopyty **HiveQL** → prevod na MapReduce joby, podpora indexácie, UPDATE/DELETE na úrovni riadka.
- **Pig** – dataflow jazyk nad MapReduce.
- **Kylin** – OLAP pre big data: predpočítané agregácie (kocky) na Hadoop/Spark, sub-second dopyty, integrácia s Tableau/Power BI.
- **Apache Mahout** – škálovateľná ML knižnica (odporúčanie, collaborative filtering, clustering, klasifikácia).
- **R** – štatistické výpočty a vizualizácia.

### Power BI (nástroj, PA220 l.10)

Self-service BI nástroj: **Power Query (jazyk M)** na ETL/import, **DAX (Data Analysis Expressions)** na miery a kalkulované stĺpce, dátový model typu hviezda, reporty a dashboardy, režimy **Import** vs. **DirectQuery**.

---

## 11. Pokročilé techniky spracovania dát (PA212)

> [!info] PA212 = „Advanced Search Techniques for Large Scale Data Analytics“ (Zezula, Sedmidubský)
> Pokrýva výkonnostné a algoritmické aspekty big data.

### Bonferroniho princíp (data mining caveat)

Pri hľadaní vzorov v dostatočne veľkých dátach nájdeme „zaujímavé“ vzory aj čisto **náhodou**. Bonferroni: počet hľadaných javov musí byť malý voči pravdepodobnosti náhodného výskytu, inak sú nálezy artefakty.

### Frequent itemsets & Association rules (Market-basket model)

- **Support** itemsetu I = počet košov obsahujúcich I; **frequent** = support ≥ prah _s_.
- **Asociačné pravidlo** I→j: **Confidence** = `support(I∪{j}) / support(I)`. **Interest** = `conf(I→j) − Pr[j]` (zaujímavé pravidlá majú |interest| vysoký, typicky > 0,5). Nie každé high-confidence pravidlo je zaujímavé (pravá strana môže byť jednoducho častá).
- **A-Priori algoritmus** – kľúč je **monotónnosť (downward closure):** ak je množina frequent, sú frequent aj všetky jej podmnožiny; kontrapozícia: ak item nie je frequent, žiadna dvojica s ním nie je frequent.
    - **Pass 1:** spočítaj výskyty jednotlivých itemov → frequent items (pamäť ∝ #items).
    - **Pass 2:** počítaj len páry, kde sú **oba** itemy frequent (pamäť ∝ štvorec frequent items). Triangular matrix metóda.
    - Všeobecne: `C_k` (kandidáti) → `L_k` (frequent k-tice) iteratívne.
- Varianty: **PCY** (hashovanie párov v pass 1), **SON**, **Toivonen** (random sampling).

### Finding Similar Items (LSH pipeline)

> [!important] Často: shingling → minhashing → LSH. Jaccard.

- **Jaccard similarity** sim(C₁,C₂) = |C₁∩C₂|/|C₁∪C₂|; **Jaccard distance** = 1 − sim.
- **1) Shingling** – prevod dokumentu na množinu **k-shinglov** (k-gramov); pre 2-shingly `S("abca")={ab,bc,ca}`. Dlhé shingly sa hashujú.
- **2) Min-Hashing** – prevod veľkých množín na krátke **signatúry** zachovávajúce podobnosť. Permutácia riadkov charakteristickej matice; minhash = index prvej 1 v permutácii. **Pr[minhash(C₁)=minhash(C₂)] = Jaccard(C₁,C₂)**. Použi ~100 permutácií (resp. hash funkcií – permutácie sú drahé).
- **3) LSH (Locality-Sensitive Hashing)** – sústreď sa len na **kandidátske páry**, pravdepodobne podobné. Signatúrovú maticu rozdeľ na **b pásiem (bands) po r riadkoch**; každé pásmo zahashuj do bucketov; **kandidát = rovnaký bucket v ≥1 pásme**. Ladenie **b a r** → S-krivka, prah ≈ `(1/b)^(1/r)`. Produkuje **false positives aj false negatives**.

### Clustering

- **Cieľ:** prvky v clusteri blízke/podobné, medzi clustermi nepodobné. Podobnosť cez vzdialenosť (Euclidean, Cosine, Jaccard, edit distance). Clustering vo viacerých dimenziách je ťažký (curse of dimensionality).
- **Hierarchický (agglomerative, bottom-up):** každý bod = cluster, opakovane spájaj 2 najbližšie. Otázky: ako reprezentovať cluster (centroid/clustroid), ako merať blízkosť, kedy prestať. (Divisive = top-down.)
- **Point assignment – k-means:** zvoľ _k_, inicializuj centroidy (po jednom bode na cluster), priraď body k najbližšiemu centroidu, prepočítaj centroidy, opakuj. Voľba _k_ = **elbow method**.
- **BFR (Bradley-Fayyad-Reina)** – variant k-means pre **obrie dáta v hlavnej pamäti**; tri množiny: **Discard Set (DS)** (blízko centroidu, zhrnuté štatistikami N, SUM, SUMSQ), **Compressed Set (CS)** (zhluky bodov ďaleko od centroidov), **Retained Set (RS)** (izolované body). Predpokladá normálne rozdelené clustery pozdĺž osí.
- **CURE (Clustering Using REpresentatives)** – rieši problém BFR/k-means s neklasickými tvarmi clusterov; cluster reprezentovaný **viacerými reprezentatívnymi bodmi** posunutými k centroidu.

### Mining Data Streams

> [!note] Stream = nekonečný tok tuplov; nemožno uložiť celý, len _summary_ v obmedzenej pamäti.

- **Sampling fixed proportion** – vzorkuj 1/10 streamu; pozor: vzorkovať **podľa kľúča** (používateľa), nie náhodne podľa tuplu, inak skreslenie.
- **Reservoir Sampling** – udržuj reprezentatívnu vzorku pevnej veľkosti _s_ z prúdu (i-ty prvok prijatý s pravdepodobnosťou s/i).
- **Bloom filter** – pravdepodobnostný filter príslušnosti k množine; **bez false negatives**, ale s **false positives**; niekoľko hash funkcií + bitové pole. Filtrovanie streamu.
- **Count-distinct – Flajolet-Martin** – odhad počtu rôznych prvkov podľa max. počtu koncových núl v hashoch (R → ~2^R distinct).
- **DGIM** – počet jednotiek v posledných N bitoch v kĺzavom okne bez uloženia celého okna (exponenciálne rastúce buckets).
- **Moments (AMS algoritmus)** – odhad momentov (surprise number).

### Link Analysis – PageRank

> [!important] PageRank = miera dôležitosti stránky podľa grafu odkazov.

- **Myšlienka:** stránka je dôležitá, ak na ňu odkazujú dôležité stránky; „hlas“ stránky sa delí medzi jej odchádzajúce odkazy.
- **Stochastická matica M** (column-stochastic): `M[i][j] = 1/deg(j)` ak j→i. Rank vektor **r** je **vlastný vektor**: `r = M·r` (hlavný eigenvektor s vlastným číslom 1).
- **Power iteration:** `r⁽⁰⁾ = [1/N,…]`, iteruj `r⁽ᵗ⁺¹⁾ = M·r⁽ᵗ⁾` do konvergencie.
- **Problémy:**
    - **Dead ends** (stránka bez odchádzajúcich odkazov) – matica nie je column-stochastic, importance „leaks out“. Riešenie: vždy teleportuj, keď nie je kam ísť.
    - **Spider traps** (skupina stránok odkazujúcich len na seba) – absorbuje všetku importance. Riešenie: teleport.
- **Teleporty (Google riešenie):** s pravdepodobnosťou **β** (typicky 0,8–0,9) nasleduj odkaz, s pravdepodobnosťou **(1−β)** skoč na náhodnú stránku.
- **Google matrix:** `A = β·M + (1−β)·(1/N)·[1]ₙₓₙ`; iteruj `r = A·r`. Vzorec pre uzol: `r_j = Σ_{i→j} β·r_i/deg(i) + (1−β)/N`.
- **Topic-Specific (Personalized) PageRank** – teleport len do množiny topic-relevantných stránok.
- **HITS (Hubs & Authorities)** – iná miera: _authority_ (kvalitný obsah) a _hub_ (odkazuje na dobré authority); vzájomne sa posilňujú.
- **Link spam & TrustRank** – umelé link farmy boostujú PageRank; TrustRank teleportuje len do dôveryhodných seed stránok.

### Retrieval Evaluation (vyhodnotenie vyhľadávania)

> [!note] „Jazyky/úlohy analytiky“ + efektivita vs. efektívnosť vyhľadávania.

- **Precision** = |relevantné ∩ vrátené| / |vrátené| (koľko z vrátených je relevantných).
- **Recall** = |relevantné ∩ vrátené| / |relevantné| (koľko relevantných sa vrátilo).
- **Precision-Recall krivka** – interpolovaná na 11 úrovniach recallu.
- **F-measure (F1)** = harmonický priemer precision a recall: `F = 2PR/(P+R)`. (E-measure pre b=1 → F-measure.) Harmonický priemer je vysoký, len keď sú **obe** miery vysoké.
- **MAP (Mean Average Precision)** – priemer priemerných precision cez dopyty.
- **R-Precision** – precision na pozícii R (= počet relevantných).
- **(n)DCG (Discounted Cumulated Gain)** – berie do úvahy **pozíciu** a **stupeň relevancie** (gain delený logaritmom pozície); nDCG = normalizovaný na ideálne poradie.
- **Reference collection** = dokumenty + dopyty + relevance judgments (uniformné → rýchle vyhodnotenie; najpoužívanejšia metóda v IR).

### Recommender systems (odporúčacie systémy)

- **Utility matrix** U (používateľ × položka) je riedka; problém **cold start** (nový používateľ/položka bez dát).
- **Content-based** – odporuč položky podobné tým, ktoré mal používateľ rád (rovnaký herec/žáner); profil položky + profil používateľa.
- **Collaborative filtering** – odporuč podľa podobných používateľov (user-user) alebo podobných položiek (item-item); meria podobnosť (cosine, Jaccard).
- **Hybridné** – kombinácia.

---

## 12. Rýchly súhrn pojmov (cheat sheet)

|Pojem|Jedna veta|
|---|---|
|**DW (Inmon)**|subject-oriented, integrated, time-varying, non-volatile zbierka dát na rozhodovanie|
|**OLTP vs OLAP**|OLTP = krátke zápisy/ACID/3NF; OLAP = dlhé čítania/full scan/0NF/dimenzionálne|
|**Star schema**|denormalizovaný fakt + dimenzie, surrogate PK|
|**Snowflake**|normalizované dimenzie, viac JOINov, horší výkon|
|**Grain**|úroveň detailu jedného riadka faktu|
|**Aditivita**|full / semi (nie cez čas) / non-additive|
|**SCD**|Type1 prepis (bez histórie), Type2 nový riadok (história), Type3 timestamp, Type4 mini-dim|
|**ETL**|extract → transform/clean → load; ~80 % vývoja|
|**Roll-up/Drill-down**|agregácia (nahor) / de-agregácia (nadol, jemnejší detail)|
|**Slice/Dice**|1 hodnota 1 dim / rozsah alebo viac dim|
|**Bitmap index**|bit-vektory, málo distinct hodnôt, OR/AND|
|**Materializovaný pohľad**|fyzicky uložený pohľad = cache pre agregácie|
|**Big Data 4V**|Volume, Variety, Velocity, Veracity (+Value)|
|**HDFS**|bloky 64 MB, replikácia 3×, name node + data nodes, write-once|
|**MapReduce**|map → shuffle(group) → reduce; combiner šetrí sieť|
|**Spark**|in-memory DAG engine, ~100× rýchlejší než Hadoop|
|**NoSQL**|key-value/column/document/graph; bez ACID, horizontálne škálovanie|
|**LSH**|shingling → minhash → banding → kandidátske páry|
|**PageRank**|r = βM·r + (1−β)/N; teleport rieši dead-ends/spider traps|
|**Precision/Recall/F1**|presnosť / úplnosť / harmonický priemer|

---

## 13. Q&A – reálne otázky komisie + modelové odpovede

### A) Dátové sklady, BI, OLAP/OLTP

**Q (Nováček 2025): „Spracovanie dát – základné pojmy a princípy dátových skladov.“**
A: Začni od **BI** (analýza dát → rozhodovanie) a **prečo DW**: oddeliť analytickú záťaž od OLTP, aby dlhé analytické dopyty „nezamrazili“ operatívne systémy (príklad Walmart). DW je podľa **Inmona** _subject-oriented, integrated, time-varying, non-volatile_ zbierka na rozhodovanie. Potom spomeň **OLTP vs OLAP** (krátke zápisy/ACID/3NF vs. dlhé čítania/full scan/0NF/dimenzionálne), **ETL** (extract–transform–load, ~80 % vývoja), a **analytiku na úrovni DB** (agregované dáta namiesto jednotlivých záznamov – roll-up hierarchický/dimenzionálny, drill-down, kocka).

**Q (Nováček 2025): „Pokročilé techniky spracovania dát.“**
A: BI, OLTP vs OLAP, prezentácia vyššiemu manažmentu, **multidimenzionálna kocka** – popíš bunky/dimenzie/miery. _Pozn. skúšaného:_ na otázku „ako kocku využiješ na interpretáciu dát“ odpovedz, že možno **agregovať** (roll-up) alebo sa pozerať **detailnejšie cez dimenzie** (drill-down); praktický príklad: vykresliť predaj produktov v čase a ukázať manažérom **spike** = produkt sa výborne predával.

**Q (2024): „OLAP, OLTP – čím sa líšia? NoSQL – príklady, kde sú vhodné (z praxe).“**
A: Viď porovnávaciu tabuľku (kapitola 3). NoSQL typy + use-case: **key-value/wide-column (HBase)** pre obrie objemy a jednoduché prístupy; **column store (Vertica)** pre analytiku/agregácie; **document** pre premenlivú štruktúru; **graph** pre sociálne siete/odporúčanie. Vhodné tam, kde potrebuješ horizontálne škálovanie a znesie sa eventual consistency namiesto ACID.

**Q (2024): „Dátová analytika, BI, OLAP vs OLTP, ROLAP vs MOLAP, využitie BI, typy NoSQL DB.“**
A: BI = proces analýzy → rozhodovanie. **MOLAP** (dáta v multidim. štruktúrach, MDX, rýchle, menej flexibilné) vs **ROLAP** (kocka nad relačnou DB, redundancia cez materializované pohľady/indexy) vs **HOLAP** (hybrid). NoSQL typy viď vyššie.

### B) Big data, MapReduce, Hadoop, distribuované spracovanie

**Q (SWE-DEV 2025): „Spracovanie dát – OLTP vs OLAP, čo je data warehouse, big data charakteristika, MapReduce, Hadoop.“**
A: OLTP/OLAP/DW viď vyššie. **Big data 4V:** Volume, Variety, Velocity, Veracity (+Value). **Hadoop** = framework na distribuované spracovanie na clusteri; **HDFS** (bloky 64 MB, replikácia 3×, name node + data nodes, write-once) + **MapReduce** (map → shuffle/group → reduce; používateľ píše len map & reduce).

**Q (SWE-DEV 2024): „Distribuované systémy – SOAP vs REST, RPC, MapReduce, čo sa stane pri výpadku HW pri MapReduce, GRID vs Cloud.“**
A: MapReduce: map produkuje `(k,v)` páry, framework ich shuffluje podľa kľúča, reduce agreguje. **Pri výpadku HW** (zlyhanie úlohy) framework úlohu **znovu spustí** (re-execute) na inom uzle vďaka replikácii dát a evidencii mastera; ak padne master → job sa abortne. Pomalé workery (stragglers) sa riešia **backup kópiami** úloh.

**Q (2017–2025, Dohnal/rôzni): „Distribuované systémy, škálovateľnosť, sharding, RAID, cloud.“**
A: **Horizontálne** (pridávanie uzlov) vs **vertikálne** (silnejší HW) škálovanie; horizontálne je všeobecne náročnejšie, ale nutné pre big data. **Sharding** = horizontálne rozdelenie dát podľa kľúča (range/list/hash) na uzly. **Cloud:** IaaS/PaaS/SaaS. (RAID – mirroring pre dostupnosť, striping pre výkon.) Eventual consistency, replikácia master-slave rieši nedostupnosť pri výpadku inštancie.

### C) Relačné databázy – model, algebra, SQL, vyhodnotenie dopytu

**Q (Batko/Rebok/Nováček, opakovane): „Relačné databázy – relačný model, relačná algebra, SQL, vyhodnotenie dopytu, transakcie.“**
A:

- **Relačný model:** dáta v reláciách (tabuľkách); relácia = množina n-tíc; **kľúče** – kandidátny, super-kľúč, primárny, cudzí. Integritné obmedzenia (entitné, referenčné, doménové, + ľubovoľné procedúry).
- **Relačná algebra** (prečo: formálny základ + **optimalizácia** dopytu): selekcia σ, projekcia π, karteziánsky súčin ×, join ⋈, zjednotenie/prienik/rozdiel, premenovanie. Príklad notácie: `σ_{cena>100}(Produkt)`.
- **SQL:** DDL (CREATE/ALTER/DROP) vs DML (SELECT/INSERT/UPDATE/DELETE). Poradie klauzúl SELECTu pri vyhodnotení: `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`.
- **Vyhodnotenie dopytu:** syntaktická → sémantická kontrola → **logický plán** (prevod do relačnej algebry) → **fyzický plán** (výber podľa ceny). Plán sa vyberá podľa **štatistík** (pri klasickej DB minimalizácia **prístupov na disk**, pri in-memory DB **času procesora**). _Pozn.: Batko nemá rád „internú reprezentáciu“ a tvrdí, že plán je „jeden“._
- **Transakcie:** **ACID** (Atomicity, Consistency, Isolation, Durability) + úrovne izolácie.

> [!warning] Pasca (2026): relačná algebra
> Viacerí skúšaní sa v relačnej algebre „utopili“ (Rebok/komisia sa do nej radi zahryznú na 15 minút). Vedieť presne pomenovať a zapísať operácie a vzťah k SQL.

**Q (Batko 2024 / Nováček 2025): „Základy databázy – čo to je, tabuľky, záznamy, prečo relačná lepšia než file system.“**
A: DB vs **file system**: lepšie dopytovanie/**vyhľadávanie**, integrita, konkurentný prístup, transakcie, nezávislosť dát, menej redundancie – ale „závisí od situácie“. Schéma DB, operácie cez SQL.

### D) Indexovanie, hashovanie, JOINy, ukladanie dát

**Q (Ošlejšek 2017 / Batko / 2024–2026, veľmi časté): „Indexovanie – hustý/riedky index, B+ stromy, hashovanie, bitmapy.“**
A:

- **Hustý vs riedky index:** hustý má položku pre každý záznam; riedky len pre niektoré bloky (záznamy zoradené).
- **B+ strom:** vyvážený, dáta v listoch, vnútorné uzly len kľúče; **arita uzla = veľkosť bloku na disku**; zložitosť vyhľadávania **O(log n)**. Kresliť príklad sa odporúča.
- **Hashovanie:** hash funkcia → bucket; **open vs closed** (separate chaining vs open addressing); **statické vs dynamické** hashovanie na riešenie kolízií. Kryptografická hash funkcia by bola overkill.
- **Bitmapový index:** bit-vektory pre distinct hodnoty, vhodný pre **málo distinct hodnôt**, OR/AND = bitové operácie; multi-component / range-encoded varianty.
- **Bloom filter** pri indexoch (probabilistic membership).

> [!warning] Pasca: vlastnosti hashovacej funkcie
> Komisia (2023): NEhovoriť „ideálne chceme bezkolíznu hashovaciu funkciu“ – predseda to považuje za nezmysel. Pri DB hashovaní stačí dobrá distribúcia a determinizmus.

**Q (Nováček 2025 / 2026): „Typy JOINov: Nested Loop vs Merge vs Hash.“**
A:

- **Nested Loop Join** – pre každý riadok vonkajšej tabuľky prejdi vnútornú; dobré pre malé tabuľky / s indexom.
- **Sort-Merge Join** – obe tabuľky zoraď podľa join kľúča, potom zlievaj; dobré pre veľké zoradené vstupy.
- **Hash Join** – postav hash tabuľku z menšej relácie, prober väčšiu; dobré pre veľké nezoradené tabuľky bez indexu (equi-join).
- V DW navyše: preferuj **cross-join dimenzií** + jeden prechod faktom, alebo prienik **semi-joinov** cez indexované FK.

**Q (2022/2026): „Ako sú dáta v relácii uložené / na disku, ukladanie do blokov.“**
A: Záznamy v **blokoch/stránkach** na disku; tabuľka = množina blokov; index ukazuje na bloky. Optimalizácia: clusterovanie, partitioning (range/list/hash), kompresia (column store).

**Q (Pitner 2020): „Optimalizácia dopytov, table partitioning, indexing.“**
A: Optimalizátor vyberá fyzický plán podľa štatistík; **partitioning** (horizontálny/vertikálny) znižuje objem skenovaných dát a umožňuje paralelizáciu; **indexy** zrýchľujú bodové/rozsahové prístupy.

### E) Transakcie, integritné obmedzenia

**Q (2024/2026, opakovane): „Integritné obmedzenia, ACID, transakcie, indexy, hashovanie, B+ stromy.“**
A: **Integritné obmedzenia** – entitné (PK), referenčné (FK), doménové, + používateľské (procedúry). **Transakcie** = ACID; izolačné úrovne (read uncommitted → serializable) riešia dirty/non-repeatable read, phantom. Indexy/hash/B+ viď vyššie.

### F) Modelovanie dát, normalizácia (presah na analýzu/návrh)

**Q (Bühnová 2019 / 2019): „Dátové modelovanie a normalizácia, porovnanie Class Diagram a E-R diagram.“**
A: **Normalizácia** (1NF–4NF) odstraňuje redundanciu v OLTP; v **DW sa naopak denormalizuje** (star schema, 0NF). **E-R vs Class diagram:** Class má navyše metódy (nie funkcie/procedúry), inak entity≈triedy, vzťahy≈asociácie.

---

## 14. Stratégia pri skúške (z reakcií komisie)

> [!tip] Osvedčené taktiky
>
> - **Začni všeobecne, potom choď do hĺbky** – komisia nechá hovoriť a „chytí sa“ pojmu (mapReduce, Hadoop, kocka). Schválne spomínaj pojmy, ktoré vieš.
> - **Kresli** – schému hviezdy, B+ strom, kocku, bitmapu, MapReduce flow. Zaberie čas a ukáže pochopenie.
> - **Maj príklad z praxe** – eshop (ukladanie/zmena ceny), predaj v čase (spike), Walmart (prečo DW).
> - **Pozor na relačnú algebru** – najčastejšie miesto, kde komisia „vykúpe“. Vedieť zapísať operácie.
> - **Pozor na hash funkcie** – nehovoriť „bezkolízna“ ako vlastnosť; pri DB hash ≠ kryptografický hash.
> - Skúšajúci sú väčšinou **ústretoví** (Nováček, Batko, Rebok, Dohnal, Ošlejšek) – keď nevieš, navedú ťa; nechaj sa naviesť a stavaj na tom.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **SCD Type 3 (dôležité):** v Kimballovej literatúre Type 3 znamená **pridať stĺpec s predchádzajúcou hodnotou**. Časové stĺpce From/To tam patria k Type 2. Poznámky zrejme preberajú číslovanie z PA220, preto si ho over v slajdoch a pred komisiou povedz, z čoho vychádzaš.
> - **BFR „v hlavnej pamäti“:** algoritmus je určený pre dáta, ktoré sa do pamäte **nezmestia**. Číta ich po blokoch z disku a v pamäti drží len štatistiky zhlukov.
> - **Selektivita:** pri bitmapách „nízka selektivita“ znamená, že podmienka vyberie veľa riadkov, pri JOINoch „vysoká selektivita“ znamená to isté. Pri odpovedi radšej povedz priamo „vyberie veľký podiel riadkov“.
> - **HDFS bloky 64 MB:** od Hadoop 2 je predvolená veľkosť 128 MB.
> - **0 NF pri DW:** ide o skratku pre „denormalizované“. Faktová tabuľka býva normalizovaná, denormalizované sú dimenzie.
> - **Spark ~100× rýchlejší:** platí pre vybrané úlohy v pamäti, nie všeobecne.
