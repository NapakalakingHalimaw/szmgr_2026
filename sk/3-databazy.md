# 3 Databázy

> [!abstract] Zadanie otázky
> **Princípy ukladania dát, databázy. Architektúra relačných databáz, dopytovací jazyk SQL a jeho časti (definícia, manipulácia, transakcie). Jazyk definície dátovej schémy, DDL. Jazyk manipulácie s dátami, DML. Relačná algebra, integritné obmedzenia, riadenie transakcií. Indexovanie, hašovanie. Príklady z praxe.**

---

## 0. Základné pojmy (rýchly prehľad)

- **Databáza** – kolekcia dát, ktoré sa spracúvajú a sú zaujímavé pre nejakú činnosť/business. Skladá sa z relácií (tabuliek), integritných obmedzení, indexov atď.
- **DBMS (Database Management System)** – kolekcia nástrojov na ukladanie a spracovanie dát (systém riadenia bázy dát, SRBD; čes. SŘBD).
- **Relačný model** – štruktúra: dáta v reláciách (tabuľkách); operácie: dopytovanie a aktualizácia.
- **Databázová schéma vs. databázová inštancia** – schéma je opis štruktúry (návrh tabuliek, typov, obmedzení); inštancia je konkrétny obsah dát v danom okamihu.
- **Neprocedurálny (deklaratívny) prístup** – používateľ hovorí, _„čo“_ chce, nie _„ako“_ to získať. Ako sa k dátam dostať, rieši optimalizátor DBMS.

---

## 1. Princípy ukladania dát

### 1.1 Súborovo vs. databázovo orientované systémy

**Súborovo orientované systémy** (každá aplikácia má vlastné súbory):

- _Výhody:_ optimalizácia dátových štruktúr presne pre daný problém, menšie systémové nároky.
- _Nevýhody:_ aplikačná závislosť (aplikácia musí poznať internú štruktúru súborov), ťažké zaistenie konzistencie, ťažké konkurentné operácie (zamykanie súborov), zlá dokumentovateľnosť, ťažké transakcie, ťažké riadenie prístupových práv.

**Databázovo orientované systémy** (aplikácia → RDBMS → file system):

- _Výhody:_ aplikačná „nezávislosť“, ľahké zaistenie konzistencie, konkurentné operácie, ľahká čitateľnosť a dokumentovateľnosť modelu, štandardizovaný vývoj IS (CASE nástroje, prechod konceptuálny → fyzický model), neprocedurálny prístup k dátam.
- _Nevýhody:_ ťažká implementácia neštandardných prístupových techník a zložitejších dátových štruktúr (nutná normalizácia), neprocedurálny prístup – niekedy je človek múdrejší než strojová optimalizácia.

### 1.2 Hierarchia pamäte (storage hierarchy)

Zhora nadol rastie kapacita a atomická jednotka, klesá rýchlosť a cena:

1. **Primárna pamäť** – cache (CPU), hlavná pamäť (RAM). Rýchla, drahá, volatilná.
2. **Sekundárna pamäť** – disk, flash/SSD. Perzistentná.
3. **Terciárna pamäť** – pásky, optické disky; na zálohy.

DBMS pracuje s dátami po **blokoch/stránkach** (typicky 4–8 KiB). Dáta sa medzi diskom a RAM prenášajú cez **buffer (cache)** spravovaný _Buffer Managerom_.

### 1.3 Optimalizácia diskových I/O

Tri hlavné páky:

- **Prístupové techniky** – minimalizovať náhodné prístupy (random access je drahý kvôli seek time), preferovať sekvenčné čítanie.
- **Objem dát** – vhodná veľkosť bloku.
- **Organizácia úložiska** – diskové polia (IOPS).

### 1.4 RAID (Redundant Array of Independent Disks)

Spojenie viacerých diskov pre lepší výkon a/alebo dostupnosť. Dáta sa delia na **chunky (strides / stripe units)**.

|Úroveň|Princíp|Vlastnosti|
|---|---|---|
|**RAID0**|Block striping, bez redundancie|Vysoký výkon, **žiadna** zvýšená dostupnosť, plná kapacita|
|**RAID1**|Zrkadlenie (mirroring)|Kapacita 1/n, rýchle čítanie, zápis ako 1 disk; vhodné pre DB logy (sekvenčný zápis)|
|**RAID2**|Bit-striping + Hammingov kód|Obnova 1 disku; chybu nedeteguje disk|
|**RAID3**|Byte-striping + 1 paritný disk|Obnova cez XOR ostatných diskov|
|**RAID5**|Block-striping + **distribuovaná** parita|Každý zápis ≈ 2 čítania + 2 zápisy; nahradil RAID2/3/4|
|**RAID6**|Dvojitá parita|Spoľahlivejší než RAID5, vhodný pre veľkokapacitné disky|
|**RAID1+0 (10)**|RAID0 nad RAID1 poľami|Oveľa rýchlejší zápis než RAID5, drahší (nižšia kapacita), pre veľa zápisov|

**Praktická voľba:** RAID1+0 vs. RAID5. Pre aplikácie s množstvom zápisov (web servery) → RAID1+0. Logy ideálne na samostatnom disku.

### 1.5 Komponenty DBMS

- **Storage Manager** – spravuje bloky na disku a buffery/cache.
    - _Buffer Manager_ – prenos stránok RAM ↔ disk.
    - _Index/Record Manager_ – práca so záznamami a indexmi.
- **Query Processor** – preklad dopytu, optimalizácia, vykonanie.
    - _DDL Compiler_, _Query Compiler_, _Execution Engine_.
- **Transaction Manager** – atomicita, konzistencia, izolácia, trvanlivosť.
    - _Concurrency Control + Lock Table_, _Logging & Recovery_.

---

## 2. Architektúra relačných databáz

### 2.1 Relačný model (E. F. Codd, 1970)

- Dátové štruktúry sú **n-árne relácie** nad doménami $M_1, \dots, M_n$: relácia $R \subseteq M_1 \times \dots \times M_n$.
- Relácie sa reprezentujú **tabuľkami** – výpočtom (vymenovaním) „pravdivých n-tíc“.
- Nad reláciami sú definované operácie **relačnej algebry**.

### 2.2 Trojstupňová (ANSI/SPARC) architektúra

Cieľ: **dátová nezávislosť** – oddelenie toho, ako dáta vidí používateľ, od toho, ako sú fyzicky uložené.

1. **View level (pohľady)** – jednotlivé pohľady `view 1 … view n`; čo vidí konkrétny používateľ/aplikácia.
2. **Logical level (logická úroveň)** – celá schéma databázy (aké dáta a vzťahy existujú).
3. **Physical level (fyzická úroveň)** – ako sú dáta skutočne uložené (súbory, indexy, bloky).

### 2.3 Dátové modelovanie (konceptuálna úroveň)

- **Entita (entitný typ)** – typ objektu záujmu IS, jednoznačne identifikovateľný atribútmi (napr. osoba, dom, predaj auta).
- **Vzťah (relationship)** – entity môžu byť zviazané vzťahmi (auto „bolo predané“ osobe).
- Entity aj vzťahy môžu mať **atribúty**.
- Zachytáva sa **ER diagramom** – entity = obdĺžniky, vzťahy = spojnice; vzťahy majú **kardinalitu** (1:1, 1:n, m:n).
- Prechod konceptuálny → logický (relačný) model je z veľkej časti automatizovateľný.

### 2.4 Normalizácia (stručne)

Cieľom je odstrániť redundanciu a anomálie aktualizácie.

- **0NF** – bez obmedzení.
- **1NF** – všetky atribúty atomické (nedeliteľné). Bez 1NF nemožno efektívne indexovať, viazať referenčnou integritou ani písať efektívne SQL.
- **2NF** – žiadny nekľúčový atribút nezávisí len od časti zloženého kľúča.
- **3NF** – nekľúčové atribúty nezávisia od iných nekľúčových atribútov (zákaz tranzitívnej závislosti).
- Pri rozsiahlych systémoch nemožno 3NF vždy dodržať; **riadená redundancia** je niekedy užitočná (napr. rodné číslo nesie aj dátum narodenia a pohlavie), ale konzistenciu je potom nutné strážiť (triggery, CHECK obmedzenia).

---

## 3. Jazyk SQL a jeho časti

### 3.1 História a štandardy

- IBM vyvinula **SEQUEL** (Structured English Query Language), z neho vznikol **SQL** (Structured Query Language).
- Štandardizácia: **ANSI, ISO/IEC** (SQL92 a ďalšie).
- Univerzálny štandard reálne neexistuje – implementácie sa líšia (Oracle, MS-SQL, Informix, DB2, MySQL, PostgreSQL, Sybase).

### 3.2 Požiadavky na jazyk relačnej databázy

Vytváranie/modifikácia/rušenie relácií, dopyty nad tabuľkami (implementácia RA), vkladanie/zmena/mazanie riadkov, garancia konzistencie dát, riadenie prístupových práv, riadenie transakcií.

### 3.3 Tri časti SQL

|Časť|Skratka|Účel|
|---|---|---|
|Definičná|**DDL** (Data Definition Language)|definícia schémy – CREATE, ALTER, DROP|
|Manipulačná|**DML** (Data Manipulation Language)|práca s dátami – SELECT, INSERT, UPDATE, DELETE|
|Riadenie transakcií|**TCC** (Transaction Control)|COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION|

**Procedurálne nadstavby:** Transact-SQL (MS-SQL, Sybase), PL/SQL (Oracle).

---

## 4. DDL – Data Definition Language

### 4.1 CREATE TABLE

```sql
CREATE TABLE Zam (
    id       NUMBER,
    Jmeno    VARCHAR2(64),
    Prijmeni VARCHAR2(64),
    Odd      VARCHAR2(16) DEFAULT 'Prov'
);
```

- Dátové typy sa mierne líšia podľa výrobcu názvom (`int` vs `integer`) aj implementáciou (`numeric`, `float`, `double`).
- Klauzula `DEFAULT` – dosadí hodnotu, ak nie je pri INSERTe dodaná.

### 4.2 ALTER TABLE

```sql
ALTER TABLE Zam ADD rc VARCHAR2(32);          -- pridanie stĺpca
ALTER TABLE emp MODIFY date_of_birth (26);    -- zmena typu
ALTER TABLE emp DROP COLUMN date_of_birth;    -- odobratie stĺpca
```

### 4.3 Sekvencie (SEQUENCE)

Na generovanie jednoznačných celých čísel (umelý primárny kľúč) nezávisle od transakcií.

```sql
CREATE SEQUENCE SEQ1 START WITH 32 INCREMENT BY 100;
-- pseudostĺpce: SEQ1.CURRVAL (aktuálna), SEQ1.NEXTVAL (nasledujúca)
```

V PostgreSQL ekvivalent: dátový typ `bigserial` (automaticky posledná + 1).

### 4.4 Pohľady (VIEW)

`CREATE VIEW meno AS SELECT …` – uložený príkaz SELECT.

- **SELECT** nad view – funguje ako nad tabuľkou.
- **UPDATE/DELETE/INSERT** – možné len vtedy, keď riadky view odkazujú na práve jednu **key-preserved** tabuľku (tabuľka, ktorej primárny kľúč je zároveň kľúčom vo view).

---

## 5. DML – Data Manipulation Language

### 5.1 INSERT

```sql
INSERT INTO tabulka (stlpec1, stlpec2) VALUES (h1, h2);  -- odporúčané (stĺpce uvedené)
INSERT INTO tabulka VALUES (h1, h2, h3);                 -- poradie podľa definície, krehké
```

Pri INSERTe sa **kontrolujú všetky integritné obmedzenia**. PK/UNIQUE stĺpce sú indexované → kontrola rýchla.

### 5.2 UPDATE

```sql
UPDATE tabulka SET stlpec1 = h1 WHERE (VEK > 40) AND (VZDELANI = 'MUNI');
```

Bez `WHERE` mení **všetky** riadky. Kontrolujú sa dotknuté integritné obmedzenia.

### 5.3 DELETE

```sql
DELETE FROM tabulka;                  -- POZOR: zmaže VŠETKO
DELETE FROM tabulka WHERE podmienka;
```

Mazanie z tabuľky, na ktorú odkazuje cudzí kľúč, vynúti kontrolu „detailovej“ tabuľky → **preto sa vždy odporúča index na každý cudzí kľúč**.

### 5.4 SELECT

**Stratégia (logického) vyhodnotenia:**

1. `WHERE` – vyberú sa riadky spĺňajúce podmienku (selekcia).
2. `GROUP BY` – vytvoria sa skupiny.
3. `HAVING` – vyradí skupiny nespĺňajúce podmienku.
4. (`SELECT` projekcia, `ORDER BY` zoradenie).

**Klauzula WHERE** (realizuje selekciu z RA). Ľubovoľný výraz možno nahradiť jednoriadkovým-jednostĺpcovým poddopytom.

```sql
WHERE ADRESA_OBEC = (SELECT ID FROM P01_OBEC WHERE nazev='Praha');   -- poddopyt
WHERE ADRESA_OBEC IN (SELECT ID FROM P01_OBEC WHERE pocet_obyv>2000); -- IN
WHERE RC BETWEEN 5800000000 AND 5899999999;                          -- rozsah
WHERE PRIJMENI LIKE 'Nov%';                                          -- reťazce
WHERE EXISTS (SELECT NULL FROM …);                                   -- existencia
WHERE ADRESA_OBEC = SOME(3701,3801);  /  <> ALL(3701,3801);          -- kvantifikácia
WHERE TITUL_PRED IS NOT NULL;                                        -- NULL test
```

**Agregačné (skupinové) funkcie** – vracajú jednu hodnotu z viacerých riadkov (implementácia operátora Γ): `AVG`, `SUM`, `MIN`, `MAX`, `COUNT`.

```sql
SELECT AVG(salary), dept
FROM   employee
GROUP BY dept
HAVING avg(salary) > 10000;   -- HAVING filtruje až výsledky agregácie
```

> Pravidlo: nepoužívaj `HAVING` tam, kde stačí `WHERE` (WHERE filtruje riadky pred agregáciou – efektívnejšie).

### 5.5 Spájanie tabuliek (JOIN)

Pravdepodobne najčastejšia konštrukcia. JOIN = **súčin + selekcia** v RA.

```sql
SELECT … FROM t1, t2 WHERE t1.i = t2.i;   -- inner join
```

- **Outer join** – vráti povinne všetky riadky jednej tabuľky; chýbajúce náprotivky sú `NULL`. Zápis cez `LEFT/RIGHT OUTER JOIN` (Oracle historicky `(+)`).

**Techniky spájania (fyzická realizácia):**

- **Nested loops** – pre každý riadok vonkajšej tabuľky sa hľadá zhoda vo vnútornej (cez index alebo plným prechodom).
- **Sort-merge join** – obe tabuľky sa zoradia podľa spájacieho kľúča, potom sa prechádzajú súčasne.
- **Hash join** – z menšej tabuľky sa postaví hašovacia tabuľka, väčšia sa proti nej hľadá.

### 5.6 Hodnota NULL

Zavádza **trojhodnotovú logiku** (true / false / NULL). Akákoľvek operácia s NULL vracia NULL (`1 + NULL = NULL`). Logika:

|p|q|p AND q|p OR q|
|---|---|---|---|
|true|null|null|true|
|false|null|false|null|
|null|null|null|null|

---

## 6. Relačná algebra (RA)

### 6.1 Primitívne operátory

- **Projekcia** $\pi(R, (M_x, …, M_y))$ – ponechá len vymenované domény (stĺpce).
- **Selekcia** $\sigma(R, \varphi)$ – podmnožina relácie $R$ spĺňajúca formulu $\varphi$.
- **Kartézsky súčin** $A \times B$ – všetky $(m+n)$-tice $(a_1,…,a_m,b_1,…,b_n)$, kde $(a_1,…,a_m)\in A$, $(b_1,…,b_n)\in B$.
- **Zjednotenie** $A \cup B$ (relácie rovnakého typu) – množinové zjednotenie.
- **Rozdiel** $A - B$ (relácie rovnakého typu) – množinový rozdiel.

### 6.2 Rozširujúce operátory

- **Premenovanie** – dôležité pri viacnásobnom výskyte tej istej relácie v súčine (napr. `name1`, `name2`).
- **Agregácia a zoskupovanie** $\Gamma(R, \gamma, \alpha(x))$ – $\gamma$ je zoskupovací atribút, $x$ agregovaný atribút, $\alpha$ agregačná funkcia (sum, avg, count…). Pre každú skupinu s rovnakou hodnotou $\gamma$ spočíta $\alpha(x)$ a vráti ako jeden prvok.
- **Spojenie (JOIN)** = súčin + selekcia (dá sa odvodiť).

### 6.3 Coddova veta a limity

- **Coddova veta (zjednodušene):** vyjadrovacia sila relačnej algebry je **ekvivalentná** vyjadrovacej sile predikátovej logiky 1. rádu (FOL).
- **Limity:** existujú dopyty, ktoré RA (ani FOL) nevyjadrí – klasický príklad je **tranzitívny uzáver** binárnej relácie (nedá sa vyjadriť prostriedkami FOL). Preto SQL pridáva rekurzívne dopyty (`WITH RECURSIVE`).

---

## 7. Integritné obmedzenia (pravidlá pre konzistenciu dát)

|Obmedzenie|Význam|
|---|---|
|**NOT NULL**|stĺpec musí byť vyplnený|
|**UNIQUE**|stĺpec (stĺpce) má unikátne hodnoty v celej tabuľke|
|**PRIMARY KEY**|jednoznačná identifikácia riadka (= NOT NULL + UNIQUE, automaticky indexované)|
|**REFERENCES / FOREIGN KEY**|referenčná integrita – hodnota je hodnotou PK/UNIQUE inej (alebo tej istej) tabuľky|
|**CHECK**|kontrola vkladanej/menenej hodnoty|

```sql
ALTER TABLE ZAM ADD CONSTRAINT pk_emp PRIMARY KEY (id);
ALTER TABLE ZAM ADD CONSTRAINT fk_dept FOREIGN KEY (Odd) REFERENCES Odd(id);
ALTER TABLE ZAM ADD CONSTRAINT chk_id  CHECK (id > 0);
```

**Referenčná integrita v praxi:**

- Pri INSERT/UPDATE/DELETE sa kontroluje korektnosť väzieb. Kontrola na PK/UNIQUE strane je rýchla (indexované), ale prehľadávanie **detailovej** tabuľky býva pomalé → **vytváraj index na každý cudzí kľúč** (inak sa DELETE/UPDATE dramaticky spomalí).

**Klauzula ON DELETE:**

- `CASCADE` – zmazanie riadka z nadradenej tabuľky zmaže aj podriadené riadky.
- `SET NULL` – cudzie kľúče podriadenej tabuľky sa nastavia na NULL.

**INITIALLY DEFERRED** – obmedzenie sa kontroluje až pri `COMMIT` (nie hneď po príkaze). Umožní napr. povinnú väzbu 1:1, kde dve tabuľky odkazujú na seba navzájom.

**Triggery** – procedurálna reakcia na INSERT/UPDATE/DELETE (napr. auditný log). Slúžia aj na zaistenie riadenej redundancie. Nemali by „šifrovať“/ticho meniť dáta nečakaným spôsobom.

---

## 8. Riadenie transakcií

### 8.1 Definícia a ACID

**Transakcia** = postupnosť DML príkazov, ktoré prevedú schému z jedného **konzistentného stavu** do druhého.

- **A – Atomicity** (atomicita): vykoná sa celá, alebo vôbec.
- **C – Consistency** (konzistencia): na konci nie je porušené žiadne obmedzenie.
- **I – Isolation** (izolovanosť): operácie sú izolované od iných transakcií.
- **D – Durability** (trvanlivosť): po dokončení sú dáta trvalo uložené.

### 8.2 TCC príkazy

```sql
COMMIT;                 -- potvrdí zmeny od začiatku transakcie
ROLLBACK [TO savepoint];-- odvolá zmeny
SAVEPOINT s1;           -- bod, ku ktorému možno urobiť rollback
SET TRANSACTION READ ONLY;   -- zakáže INSERT/UPDATE/DELETE
```

> Aj `SELECT` je v istom zmysle transakčný – musí vrátiť stav dát platný v okamihu zadania.

### 8.3 Úrovne izolácie (a javy, ktorým bránia)

Od najsilnejšej po najslabšiu:

- **SERIALIZABLE** – plná izolácia. (Oracle: ak konkurentná transakcia mení ten istý objekt a je potvrdená, naša transakcia skončí chybou.)
- **REPEATABLE READ** – povoľuje _phantom reads_ (novo vložené záznamy).
- **READ COMMITTED** (default v Oracle) – povoľuje _non-repeatable reads_; čaká na uvoľnenie zámku, potom vykoná DML.
- **READ UNCOMMITTED** – povoľuje _dirty reads_ (čítanie nepotvrdených dát); zápisy sú stále atomické.

|Úroveň|Dirty read|Non-repeatable read|Phantom|
|---|:-:|:-:|:-:|
|READ UNCOMMITTED|✓|✓|✓|
|READ COMMITTED|✗|✓|✓|
|REPEATABLE READ|✗|✗|✓|
|SERIALIZABLE|✗|✗|✗|

(✓ = jav môže nastať, ✗ = úroveň mu bráni)

### 8.4 Zamykanie a deadlock

```sql
SELECT … FOR UPDATE [NOWAIT];  -- uzamkne riadky do COMMIT/ROLLBACK
LOCK TABLE … IN EXCLUSIVE MODE; -- ROW SHARE / SHARE / EXCLUSIVE
```

- **Deadlock** (uviaznutie) – dve transakcie na seba čakajú vzájomne (T1 drží A a chce B, T2 drží B a chce A). DBMS deadlock deteguje a jednu transakciu „obetuje“ (vráti chybu).
- **Optimistický vs. pesimistický** prístup k zamykaniu.

### 8.5 Recovery – žurnálovanie (logging)

Atomicita a trvanlivosť sa zaisťujú **žurnálom (log)** = súbor záznamov o zmenách (start, write, commit/abort, checkpoint…).

**Stabilné vs. nestabilné úložisko:** v pamäti sú DATABASE BUFFER a LOG BUFFER, na disku LOG + DATA.

- **Undo logging** – log obsahuje **starú** hodnotu. Pravidlá:

    1. Pre každý `write(X,t)` vznikne log so starou hodnotou X.
    2. **Write-Ahead Logging (WAL):** skôr než sa X zapíše na disk, musí byť log na disku.
    3. `COMMIT` sa do logu zapíše až po zápise všetkých zmien na disk.

    - _Recovery:_ transakcie bez `commit` sa vracajú späť (od najnovšej k najstaršej) na staré hodnoty.
- **Redo logging** – log obsahuje **novú** hodnotu.

    1. Log s novou hodnotou X.
    2. Skôr než sa X zapíše do DB, musia byť všetky log záznamy (vrátane commit) na disku.

    - _Recovery:_ potvrdené transakcie sa znovu prehrajú.
- **Undo/Redo logging** – log obsahuje starú aj novú hodnotu (`<T,X,new,old>`); najflexibilnejšie.

- **Checkpoint** – bod, od ktorého stačí pri obnove začať. Skracuje čas obnovy a veľkosť logu, ale dočasne znižuje priepustnosť. Pri obnove: nájdi posledný checkpoint a odtiaľ prehrávaj.

- **2-phase commit** – protokol pre atomicitu v distribuovaných DB (commit-request fáza + commit fáza); zaťažuje výkon veľkých systémov.

---

## 9. Indexovanie

### 9.1 Princíp

**Index** = kolekcia položiek `<hodnota kľúča, ukazovateľ na záznam/blok>`, ktorá urýchľuje vyhľadávanie.

**Terminológia:**

- **Dense index** (hustý) – položka pre **každý** záznam.
- **Sparse index** (riedky; čes. řídký) – položka len pre niektoré záznamy (typicky prvý v každom bloku); funguje len pri súbore **zoradenom** podľa kľúča.
- **Primary index** – nad kľúčom, podľa ktorého je súbor fyzicky usporiadaný.
- **Secondary index** (sekundárny) – nad iným kľúčom; súbor nie je podľa neho usporiadaný → **musí používať ukazovatele na záznamy** a je **hustý**.
- **Clustered index** – dáta v súbore sú fyzicky usporiadané podľa indexu (jeden na tabuľku).
- **Non-clustered index** – poradie dát nesúvisí s indexom.
- **Covering index** – index obsahuje všetky stĺpce dopytu → nie je nutné siahať do tabuľky.
- **Multilevel index** – viacúrovňový (index nad indexom).
- **Index-sequential file** – zoradený súbor + riedky index.

**Dense vs. sparse index**

![dense_vs_sparse_index|619](../claude/img/dense_vs_sparse_index.webp)

### 9.2 B-strom / B+-strom

Základná vyhľadávacia metóda vo všetkých DB strojoch. Vyvážený stromový index.

![b_tree](../claude/img/b_tree.png)

**Vlastnosti B+-stromu (arita m):**

- každý uzol max. $m$ synov;
- každý uzol (okrem koreňa a listov) min. $\lceil m/2 \rceil$ synov;
- koreň min. 2 synov (ak nie je list);
- **všetky listy na rovnakej úrovni** (vyváženosť);
- nelistový uzol s $k$ synmi obsahuje $k-1$ kľúčov, kľúče vzostupne usporiadané;
- ukazovateľ $p_i$ vedie na podstrom s kľúčmi v intervale $[key_i, key_{i+1})$.

**B-strom (bez +)** – ukazovatele na záznamy sú aj v nelistových uzloch (žiadna replikácia kľúčov). **B+-strom** – kľúče (a ukazovatele na dáta) sú len v listoch, vnútorné uzly slúžia na navigáciu; listy bývajú spojené do zoznamu (efektívne rozsahové dopyty).

**B+-strom ako súbor** – listy môžu uchovávať priamo záznamy. Duplicitné kľúče → ukazovatele do _bucketov_ (bloky so zoznamom ukazovateľov). Kľúče premenlivej dĺžky (reťazce) → prefixová kompresia.

**Operácie:** vyhľadanie, vloženie (pri preplnení _split_ uzla), mazanie (pri podtečení _coalesce/merge_ so susedom).

### 9.3 R-strom

Analógia B-stromu pre **priestorové dáta** – kľúče sú 2D (všeobecne nD) **obdĺžniky** (minimálne opísané obálky, MBR). Synovský obdĺžnik je vnútri otcovského; listy na rovnakej úrovni. Používa sa na geometrické/geografické dopyty.

### 9.4 Kombinovanie indexov

Dopyt `WHERE dept='Toys' AND salary<10000` – každý index vráti zoznam kandidátov, výsledok = **prienik** zoznamov.

> Index zrýchľuje čítanie, ale spomaľuje zápis (INSERT/UPDATE/DELETE musí aktualizovať aj indexy) a zaberá miesto → indexovať uvážene.

---

## 10. Hašovanie (hashing)

### 10.1 Princíp a terminológia

- **Hash funkcia** – mapuje hodnotu kľúča na adresu (číslo bucketu).
- **Kolízia (collision)** – na vrátenej adrese už je iný záznam (nie je problém, ak sa na adresu zmestí viac kľúčov).
- **Overflow (pretečenie)** – kapacita bucketu je vyčerpaná → overflow bloky.
- **Statické vs. dynamické** hašovanie – podľa toho, či sa mení veľkosť adresného priestoru.

### 10.2 Statické hašovanie – riešenie kolízií

- **Closed addressing (= open hashing)** – vrátená adresa je pevná; pri pretečení sa alokuje nový blok (**overflow area**), bloky sa zreťazujú (_chaining_). Používa sa v sekundárnej pamäti.
- **Open addressing (= closed hashing)** – zavedie sa kolízna funkcia (lineárne, kvadratické skúšanie, double hashing). Používa sa pre in-memory hash tabuľky.

Nevýhoda statického: pri pretečení nutná **reorganizácia** (návrh novej hash funkcie).

### 10.3 Dynamické hašovanie

**Extendible hashing (rozšíriteľné):**

- Používa **horných $i$ bitov** výstupu hash funkcie.
- Pridáva **adresár (directory)** – úroveň nepriamosti, veľkosť je mocnina 2.
- Vloženie: ak je v buckete miesto → vlož; inak **split bucketu** a redistribúcia; ak je adresár plný → **zdvojnásob** ho (o jeden bit viac).
- Mazanie: prázdne buckety možno **zlučovať** (susedia s rovnakým prefixom), adresár sa môže zmenšiť.
- _Výhody:_ zvláda rastúci súbor, menej plytvania miestom, lokálna reorganizácia.
- _Nevýhody:_ nepriamosť (adresár); zdvojnásobenie adresára sa nemusí zmestiť do pamäte.

**Linear hashing (lineárne):**

- Používa **dolných $i$ bitov** adresy, **bez adresára**, súbor rastie **lineárne**.
- Sleduje sa naplnenie; pri prekročení prahu (napr. >80 %) sa **rozdelí bucket** (s poradím $n - 2^{i-1}$), pridá sa nový bucket, kľúče sa prerozdelia.
- _Výhody:_ rastie plynule, menej plytvania, lokálna reorganizácia, **žiadna nepriamosť**.
- _Nevýhody:_ overflow reťazce.

### 10.4 Hašovanie viacerých atribútov

**Partitioned hash function** – kľúče sa zlúčia (konkatenácia reťazcov, násobenie čísel) a hašuje sa výsledok.

### 10.5 Index vs. hash – kedy čo

- **Hash** – výborný na **bodové dopyty** (rovnosť =), priemerne O(1).
- **B+-strom** – nutný na **rozsahové dopyty** (`<`, `>`, `BETWEEN`, `ORDER BY`), pretože udržiava usporiadanie; hash usporiadanie nevie.

---

## 11. Spracovanie a optimalizácia dopytov (nadväzuje)

### 11.1 Postup spracovania dopytu

1. SQL dopyt → kontrola syntaxe a sémantiky.
2. **Parse tree** → **logický dopytový plán** (v relačnej algebre).
3. Úpravy plánu (transformačné pravidlá), odhad veľkostí relácií.
4. **Fyzický plán** – konkrétne algoritmy operácií (nested loops / sort-merge / hash join…), odhad nákladov.
5. Výber „najlepšieho“ plánu → vykonanie.

### 11.2 Optimalizácia v relačnej algebre

Transformačné pravidlá musia zachovať ekvivalenciu. Príklady:

- komutativita a asociativita kartézskeho súčinu / zjednotenia;
- pretlačenie selekcie a projekcie čo najbližšie k dátam (zmenšiť objem dát skoro);
- kombinácia projekcie a prirodzeného spojenia.

### 11.3 Odhad nákladov (cost-based optimization)

- Náklady sú v **abstraktných jednotkách**, nie v milisekundách.
- Postup: odhadni veľkosť výsledku (CPU náklady) + počet I/O operácií (rýchlosť). Pre každú operáciu v pláne.
- Vychádza zo **štatistík** (metadáta o tabuľkách: počet riadkov, počet rôznych hodnôt $V(R,A)$ atď.).
- Nástroj `EXPLAIN` (PostgreSQL) / `EXPLAIN PLAN` (Oracle) ukáže zvolený plán, prístupovú metódu (FULL TABLE SCAN, INDEX), odhad nákladov a kardinalít.

---

## 12. Príklady z praxe (zhrnutie)

- **Index na cudzie kľúče** – bez neho sa DELETE/UPDATE v nadradenej tabuľke dramaticky spomalí, pretože DBMS prechádza detailovú tabuľku plným scanom. _(praktický príklad PostgreSQL: tabuľky hotel/room.)_
- **WHERE namiesto HAVING** – filtruj riadky pred agregáciou, nie až výsledky agregácie → menej spracúvaných dát.
- **Voľba RAID** – logy na samostatný (mirror) disk so sekvenčným zápisom; pre veľa zápisov RAID1+0, inak RAID5.
- **NULL a trojhodnotová logika** – pozor na `= NULL` (vždy NULL); používaj `IS NULL` / `IS NOT NULL`.
- **Riadená redundancia** – povolená, ale istená `CHECK`/triggerom (napr. rodné číslo vs. pohlavie/dátum narodenia).
- **Hash join** pre veľké rovnostné spojenia; **B+-strom** index pre rozsahové dopyty a zoraďovanie.
- **OLTP úzke hrdlá** – merania ukazujú, že v klasickom DBMS ide čas hlavne do buffer poolu, zamykania a recovery (len ~12 % je „skutočná práca“). Odtiaľ motivácia **NewSQL** / in-memory DBMS (H-Store): odstránenie buffer managera, zámkov a logovania → rádové zrýchlenie priepustnosti.

---

## 13. Rýchle opakovanie – čo vedieť povedať k tabuli

1. **Čo je DBMS a jeho komponenty** (storage manager, query processor, transaction manager).
2. **Trojstupňová architektúra** a dátová nezávislosť.
3. **Relačný model + 6 operátorov RA** + Coddova veta + limity (tranzitívny uzáver).
4. **Tri časti SQL** (DDL / DML / TCC) a vedieť napísať CREATE TABLE, SELECT s JOIN/GROUP BY/HAVING, INSERT/UPDATE/DELETE.
5. **5 typov integritných obmedzení** + referenčná integrita + ON DELETE CASCADE/SET NULL + DEFERRED.
6. **ACID** + úrovne izolácie + dirty/non-repeatable/phantom read + deadlock + undo/redo log + WAL + checkpoint.
7. **Indexy:** dense/sparse, primary/secondary, clustered, B+-strom (vlastnosti, vyváženie), kedy index pomáha.
8. **Hašovanie:** kolízia/overflow, statické (closed/open addressing), dynamické (extendible vs. linear), index vs. hash.
9. **Hierarchia pamäte + RAID + optimalizácia I/O.**
10. **Optimalizácia dopytov** (logický → fyzický plán, cost-based, EXPLAIN).

---

## 14. Čo sa komisia reálne pýta (z reportov študentov 2016–2026)

> Čísla otázky sa medzi rokmi a programami menia (objavuje sa ako 7S, 4C, SWE4, DEV2, „nově 4.“ a pod.), ale obsah je konzistentný: **„Databázy / Relačné databázy.“** Veľmi často to začína **porovnaním s file systémom** a potom sa skúšajúci chytí jednej podtémy a ide do hĺbky.

### 14.1 Najčastejší scenár skúšania

Typický priebeh, ktorý sa opakuje naprieč rokmi:

1. **Začni od základov** – prečo databázy existujú, **porovnanie s file systémom** (výhody/nevýhody). Skoro každý skúšajúci chce toto počuť ako úvod.
2. **Relačný model** – čo je relácia (matematicky: podmnožina kartézskeho súčinu / n-tice, množiny), ako to súvisí s tabuľkami (atribúty, záznamy), schéma databázy.
3. **Kľúče** – vedieť vymenovať a rozlíšiť: **kandidátny (candidate), superkľúč (super key), primárny (primary), cudzí (foreign)**. ← objavuje sa opakovane (Batko, Rebok).
4. **Relačná algebra** – vymenovať operácie, vedieť **notáciu** (zápis selekcie, projekcie, kartézskeho súčinu) a vzťah k SQL. Skúšajúci často chce príklad zápisu + ekvivalentný `SELECT`.
5. **SQL** – DDL vs. DML, poradie klauzúl v `SELECT`, príklad `SELECT` dopytu, `CREATE TABLE` + dátové typy + integritné obmedzenia.
6. Potom sa zvyčajne „zapichnú“ do **indexov / hašovania / transakcií / vyhodnotenia dopytu**.

> **Tip z reportov:** _Kreslenie sa vypláca_ – zaberie čas a komisia potom nemusí stihnúť dopytovať sa na záludnosti. Týka sa hlavne indexov (dense/sparse, B+-strom) a ERD.

### 14.2 Detaily, ktoré skúšajúci konkrétne chcú počuť

Tieto „chytáky“ sa v reportoch opakujú – oplatí sa vedieť ich presne:

- **Arita B+-stromu závisí od veľkosti bloku na disku** (Ošlejšek to chce explicitne počuť). Čím väčší blok, tým vyššia arita, tým nižší a širší strom → menej I/O.
- **Index a SQL dopyt – „čistý výraz“:** index možno použiť len pre **sargable** predikát nad holým stĺpcom. Pre `WHERE A > 5` sa index použiť dá, pre `WHERE A + 5 > 3` (funkcia/výraz nad stĺpcom) **nie** (Ošlejšek/Dohnal).
- **Vyhodnotenie dopytu – celý reťazec:** syntaktická kontrola → sémantická kontrola → **logický plán** (prevod do relačnej algebry) → **fyzický plán** (konkrétne algoritmy) → výber najlacnejšieho plánu. Optimalizácia je **založená na štatistikách** (metadáta o tabuľkách) – k tomu skúšajúci navádzajú (Batko, Pitner).
- **Výber fyzického plánu závisí od typu DB:** pri **klasickej (disk) DB** sa optimalizuje počet **diskových prístupov**, pri **in-memory DB** sa optimalizuje **čas procesora** (Batko 2025).
- **Typy JOIN vedieť vymenovať a porovnať:** Nested Loop vs. Sort-Merge vs. Hash join (Nováček).
- **Prečo kryptografická hash funkcia nie je vhodná na hash index:** je zbytočne drahá – na indexovanie **nepotrebujeme odolnosť voči (druhému) vzoru** (first/second preimage resistance). Stačí rovnomerné rozloženie (Švenda).
- **Integritné obmedzenia = aj ľubovoľné procedúry/triggery:** keď po tebe chcú „ďalšie integritné obmedzenia“ po vymenovaní NOT NULL/UNIQUE/PK/FK/CHECK, chcú počuť, že možno použiť **ľubovoľnú procedúru / trigger** (Rebok).
- **Relačná algebra slúži na optimalizáciu** – skúšajúci sa pýtajú, „prečo sa RA používa“, a chcú počuť, že je to medzijazyk pre logický plán a aplikáciu transformačných pravidiel (Sedmidubský).

### 14.3 Čo od koho čakať (skúšajúci z reportov)

- **Batko** – základy (tabuľky, atribúty, záznamy), **kľúče** (kandidátny/super/primárny/cudzí), **relačná algebra** (kartézsky súčin, selekcia, projekcia + notácia), **vyhodnotenie dopytu + štatistiky**, DML/DDL, zložitosť vyhľadávania B-strom vs. hash, „ako presne funguje hašovanie“. Nechá hovoriť, nepáčia sa mu nepresné definície z materiálov.
- **Ošlejšek** – **indexovanie do hĺbky** (dense/sparse, B-stromy, B+-stromy, podmienky definujúce B+-strom), arita podľa veľkosti bloku, ukladanie dát cez B+-stromy (výhody/nevýhody), použiteľnosť indexu v SQL.
- **Dohnal** – prepojí DB so **škálovateľnosťou, vysokou dostupnosťou a RAID** (kedy mirroring, kedy striping).
- **Plhák** – ide presne podľa otázky: integritné obmedzenia, ACID, transakcie, indexy, hašovanie, B+-stromy. Veľa pomáha, pokojný.
- **Krhovjak** – porovnanie s file systémom, relačný model, schéma, výhody/nevýhody, **indexy do hĺbky**, transakcie (ACID + izolácia povrchne), kompresia; bonusy: **Bloom filtre** pri indexoch, šifrovanie DB (**homomorfné šifrovanie**).
- **Nováček** – prečo DB vs. file system (File Control Block), indexácia, haše a hašovacie funkcie, relačná algebra a vzťah k SQL, **B+-stromy** (zložitosť, správanie vnútri), bitmapy, typy JOIN.
- **Sedmidubský** – DDL/DML, **poradie klauzúl v SELECT**, JOINy, **architektúra DB**, relačná algebra (prečo = optimalizácia), **transakčné spracovanie**. Pozor – vie sa zaseknúť na relačnej algebre a ísť „hlbšie a hlbšie“.
- **Rebok** – základy + porovnanie s file systémom, relácia/n-tice/operácie, definícia schémy (`CREATE TABLE`, typy, integritné obmedzenia – aj procedúry), **kľúče** (primárny/kandidátny/super/cudzí), transakcie (ACID).
- **Ročkai** – ukladanie dát do **blokov**, indexy, joiny, **B+-strom detailne**, databázové transakcie, štatistiky.
- **Švenda** – **data storage, indexy a haše**: typy indexov, B+-strom (nakresliť), hash index, open/closed hashing, statické/dynamické hašovanie, prečo nie kryptografická hash funkcia; **transaction recovery** (ACID, serializácia + graf závislostí, **WAL, úrovne izolácie, MVCC, zámky, deadlocky, obmedzenia/triggery**); SQL injection a obrana.
- **Pitner** – ako DB funguje, optimalizácia dopytov, **table partitioning**, indexing.
- **Matyska / Zlatuška** – skôr všeobecne „relačné databázy“, nechajú hovoriť.

### 14.4 Doplnky, ktoré sa oplatí doučiť (objavili sa ako podotázky)

- **Kandidátny kľúč** – minimálny superkľúč (žiadna jeho vlastná podmnožina už nie je superkľúč). **Superkľúč** – ľubovoľná množina atribútov jednoznačne identifikujúca riadok. Z kandidátnych kľúčov sa vyberá **primárny**.
- **ER vs. Class diagram** – Class diagram má navyše **metódy** (nie funkcie/procedúry); ER má entity, vzťahy, kardinalitu (Ráček chce porovnanie + až **4NF**).
- **Bitmapový index** – pre atribúty s málo rôznymi hodnotami (nízka kardinalita, napr. pohlavie); bitová mapa na hodnotu, rýchle `AND`/`OR` cez dopyty.
- **Bloom filter** – pravdepodobnostná štruktúra na rýchly test „prvok možno je / určite nie je v množine“; používa sa ako filter pred drahým prístupom (žiadne false negatives, možné false positives).
- **MVCC (Multi-Version Concurrency Control)** – čitatelia nečakajú na zapisovateľov; udržiavajú sa verzie riadkov (čítanie vidí konzistentný snapshot). Alternatíva/doplnok k zamykaniu.
- **Table partitioning** – rozdelenie veľkej tabuľky na časti (range/hash/list) kvôli výkonu a správe.
- **OLTP vs. OLAP / dátové sklady** – OLTP = množstvo krátkych transakcií; OLAP = analytické dopyty nad agregovanými dátami (roll-up, drill-down, dátová kocka, dimenzie); ETL plní data warehouse, aby sa nezaťažovali OLTP systémy. _(Býva to samostatná otázka „Spracovanie dát / dátové sklady“, ale môže prísť ako presah.)_

---

## 15. Modelové odpovede na typické otázky (Q&A)

> Stručné „čo povedať nahlas“ k otázkam, ktoré komisia reálne kladie. Jedna až pár viet na otázku – kostra, na ktorej sa dá stavať.

### A. Základy a ukladanie dát

**Prečo potrebujeme databázy? V čom sú lepšie než file systém?**
DB poskytuje aplikačnú nezávislosť (aplikácia nemusí poznať fyzickú štruktúru), ľahké zaistenie konzistencie, konkurentný prístup (zamykanie, transakcie), riadenie prístupových práv a neprocedurálny (deklaratívny) prístup – hovorím, _čo_ chcem, nie _ako_. File systém je rýchly a jednoduchý pre jednu aplikáciu, ale konzistenciu, konkurenciu a transakcie rieši ťažko a vedie k aplikačnej závislosti.

**Ako sa ukladajú dáta (fyzicky)?**
Dáta sú na disku v **blokoch/stránkach** (typicky 4–8 KiB), ktoré sú atomickou jednotkou prenosu medzi diskom a RAM. DBMS si ich drží v **bufferi (cache)**, ktorý spravuje Buffer Manager. Cieľom je minimalizovať náhodné diskové prístupy (drahý seek). Hierarchia pamäte: cache → RAM → disk/SSD → pásky.

**Čo je RAID a kedy čo použiť?**
Spojenie viacerých diskov pre výkon a/alebo dostupnosť; dáta sa delia na chunky (striping). **RAID0** = striping bez redundancie (výkon, žiadna ochrana). **RAID1** = zrkadlenie (rýchle čítanie, vhodné pre logy). **RAID5** = striping + distribuovaná parita (zápis = 2 čítania + 2 zápisy). **RAID1+0** = rýchlejší zápis, pre veľa zápisov, ale drahší. Mirroring pre dostupnosť/čítanie, striping pre výkon.

### B. Relačný model a kľúče

**Čo je relácia (matematicky)?**
Relácia $R$ nad doménami $M_1,\dots,M_n$ je ľubovoľná **podmnožina kartézskeho súčinu** $R \subseteq M_1 \times \dots \times M_n$, teda množina n-tíc. V tabuľke: riadok = n-tica (záznam), stĺpec = atribút (doména).

**Vymenujte a rozlíšte typy kľúčov.**

- **Superkľúč** – ľubovoľná množina atribútov, ktorá **jednoznačne identifikuje** riadok.
- **Kandidátny kľúč** – **minimálny** superkľúč (žiadna vlastná podmnožina už nie je superkľúč).
- **Primárny kľúč** – jeden vybraný kandidátny kľúč; implicitne `NOT NULL` + `UNIQUE`, automaticky indexovaný.
- **Cudzí kľúč (foreign key)** – atribút(y) odkazujúce na PK/UNIQUE inej (alebo tej istej) tabuľky → referenčná integrita.

**Čo je databázová schéma vs. inštancia?**
Schéma = opis štruktúry (tabuľky, typy, obmedzenia), mení sa zriedka. Inštancia = konkrétny obsah dát v danom okamihu.

### C. Relačná algebra

**Čo je relačná algebra a na čo slúži?**
Formálny jazyk operácií nad reláciami. Slúži ako **medzijazyk pre logický plán dopytu** – SQL sa preloží do RA a na nej sa aplikujú **transformačné pravidlá na optimalizáciu** (napr. pretlačenie selekcie bližšie k dátam).

**Vymenujte operácie + notácie.**
Primitívne: **selekcia** $\sigma_\varphi(R)$ (riadky spĺňajúce podmienku), **projekcia** $\pi_{A,B}(R)$ (vybrané stĺpce), **kartézsky súčin** $R \times S$, **zjednotenie** $R \cup S$, **rozdiel** $R - S$. Rozširujúce: **premenovanie** $\rho$, **agregácia/zoskupovanie** $\Gamma$, **spojenie (join)** = súčin + selekcia.

**Coddova veta + limity?**
Vyjadrovacia sila RA je ekvivalentná predikátovej logike 1. rádu (FOL). Limit: niektoré dopyty nemožno vyjadriť – klasicky **tranzitívny uzáver** (preto SQL pridáva `WITH RECURSIVE`).

### D. SQL – DDL, DML, transakcie

**Aké sú časti SQL?**
**DDL** (definícia schémy: CREATE/ALTER/DROP), **DML** (práca s dátami: SELECT/INSERT/UPDATE/DELETE), **TCC** (riadenie transakcií: COMMIT/ROLLBACK/SAVEPOINT/SET TRANSACTION).

**Ako definujete schému? Čo sú integritné obmedzenia?**
`CREATE TABLE` so stĺpcami, dátovými typmi a obmedzeniami. Obmedzenia: `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY/REFERENCES`, `CHECK` – a navyše možno konzistenciu vynútiť **ľubovoľnou procedúrou / triggerom**.

**V akom poradí sa vyhodnocujú klauzuly SELECTu?**
Logicky: `FROM/JOIN` → `WHERE` (selekcia riadkov) → `GROUP BY` (skupiny) → `HAVING` (filter skupín) → `SELECT` (projekcia) → `ORDER BY` (zoradenie). `WHERE` filtruje pred agregáciou, `HAVING` až výsledky agregácie.

**Aké sú techniky JOINu?**
**Nested loops** (pre každý riadok vonkajšej tabuľky hľadaj zhodu vo vnútornej), **Sort-merge** (zoraď obe, prechádzaj súčasne), **Hash join** (postav hash tabuľku z menšej relácie, väčšiu proti nej hľadaj).

### E. Transakcie a recovery

**Čo je transakcia? Vysvetlite ACID.**
Postupnosť DML príkazov prevádzajúcich DB z jedného konzistentného stavu do druhého. **A**tomicity (všetko, alebo nič), **C**onsistency (neporušenie obmedzení), **I**solation (izolácia od iných transakcií), **D**urability (trvalé uloženie po commite).

**Úrovne izolácie a javy?**
SERIALIZABLE (plná) → REPEATABLE READ (povolí phantom) → READ COMMITTED (povolí non-repeatable read) → READ UNCOMMITTED (povolí dirty read). Javy: dirty read (čítanie nepotvrdených), non-repeatable read (medzi čítaniami sa hodnota zmení), phantom (pribudnú riadky).

**Ako sa zaisťuje atomicita a trvanlivosť (recovery)?**
**Žurnálovaním (log)**. **WAL (Write-Ahead Logging)** – log sa zapíše na disk skôr než dátová stránka. **Undo log** (stará hodnota → vrátenie nepotvrdených), **redo log** (nová hodnota → prehranie potvrdených), **undo/redo** (oboje). **Checkpoint** skracuje obnovu. Konkurenciu rieši **zamykanie** (pozor na **deadlock** – DBMS jednu transakciu obetuje) alebo **MVCC** (verzovanie, čitatelia nečakajú na zapisovateľov).

### F. Indexovanie a hašovanie

**Čo je index a aké sú typy?**
Štruktúra `<kľúč, ukazovateľ na záznam/blok>` urýchľujúca vyhľadanie. **Dense** (položka na každý záznam) vs. **sparse** (len na bloky, nutné zoradenie). **Primary** (podľa usporiadania súboru) vs. **secondary** (iný kľúč, nutné ukazovatele, hustý). **Clustered** (dáta fyzicky usporiadané podľa indexu) vs. non-clustered. **Covering** (obsahuje všetko pre dopyt).

**Popíšte B+-strom. Od čoho závisí arita?**
Vyvážený stromový index, **všetky listy na rovnakej úrovni**; vnútorné uzly len navigujú, kľúče a ukazovatele na dáta sú v listoch (často spojených do zoznamu → rýchle rozsahové dopyty). Uzol s $k$ synmi má $k-1$ kľúčov; min. zaplnenie $\lceil m/2 \rceil$. **Arita závisí od veľkosti diskového bloku** – väčší blok = vyššia arita = nižší strom = menej I/O. Vyhľadanie ~ $O(\log n)$.

**Kedy index pomôže a kedy nie (SQL)?**
Index sa použije len pre **predikát nad holým stĺpcom**: `WHERE A > 5` áno, `WHERE A + 5 > 3` (funkcia nad stĺpcom) nie. Index zrýchľuje čítanie, ale spomaľuje zápisy a zaberá miesto.

**Index vs. hash?**
**Hash** = bodové dopyty, priemerne $O(1)$, ale **neudrží usporiadanie**. **B+-strom** nutný na **rozsahové dopyty a `ORDER BY`**.

**Ako funguje hašovanie? Kolízia, overflow?**
Hash funkcia mapuje kľúč na adresu (bucket). **Kolízia** = viac kľúčov na rovnakú adresu (nevadí, ak sa zmestia). **Overflow** = bucket plný. Riešenie: **closed addressing** (overflow bloky, zreťazenie – pre disk) vs. **open addressing** (kolízna funkcia – pre in-memory).

**Statické vs. dynamické hašovanie?**
Statické: pevný adresný priestor, pri pretečení nutná reorganizácia (nová hash funkcia). Dynamické: **extendible** (horné bity + adresár, zdvojnásobenie adresára) a **linear** (dolné bity, bez adresára, lineárny rast, overflow reťazce).

**Prečo nie kryptografická hash funkcia pre index?**
Je zbytočne drahá – na indexovanie **nepotrebujeme odolnosť voči vzoru (preimage resistance)**, stačí rovnomerné rozdelenie kľúčov.

### G. Spracovanie a optimalizácia dopytu

**Ako sa vyhodnotí SQL dopyt?**
Syntaktická kontrola → sémantická kontrola → **logický plán** (prevod do relačnej algebry, transformačné úpravy) → **fyzický plán** (konkrétne algoritmy, odhad nákladov) → výber najlacnejšieho plánu → vykonanie.

**Podľa čoho sa vyberá najlepší plán?**
Podľa **odhadu nákladov založeného na štatistikách** (metadáta o tabuľkách – počet riadkov, počet rôznych hodnôt atď.). Náklady sú v abstraktných jednotkách. Pri **klasickej (disk) DB** sa minimalizujú **diskové prístupy**, pri **in-memory DB** sa minimalizuje **čas procesora**. Plán ukáže `EXPLAIN`.

### H. Príklady z praxe (rýchle)

- **Vždy indexuj cudzie kľúče** – inak sa DELETE/UPDATE v nadradenej tabuľke dramaticky spomalí (plný scan detailovej tabuľky).
- **WHERE namiesto HAVING**, keď stačí – filtruje skôr, menej dát.
- **Riadená redundancia** je OK, ale isti ju `CHECK`/triggerom (napr. rodné číslo vs. pohlavie).
- **Pozor na `= NULL`** – vždy NULL; používaj `IS NULL`.
- **OLTP úzke hrdlá** (buffer, zámky, recovery) → motivácia pre in-memory / NewSQL.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **TCC:** pre riadenie transakcií sa bežne používa aj skratka TCL (Transaction Control Language).
> - **`ALTER TABLE emp MODIFY date_of_birth (26)`:** v príkaze chýba názov typu, napr. `VARCHAR2(26)`.
> - **„6 operátorov RA“:** sekcia 6.1 uvádza 5 primitívnych; šiesty je zrejme premenovanie $\rho$ zo sekcie 6.2.
> - **Akákoľvek operácia s NULL vracia NULL:** platí pre aritmetiku a porovnania. Pri AND/OR nie vždy, viď tabuľku v 5.6 (`true OR null = true`).
