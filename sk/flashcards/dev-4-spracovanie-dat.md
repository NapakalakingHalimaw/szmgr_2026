#flashcards/dev-4

# Kartičky: DEV 4 Spracovanie dát

Poznámky: [DEV 4 Spracovanie dát](../dev-4-spracovanie-dat.md)

## Dátové sklady

Čo je Business Intelligence?::Proces analýzy dát a prezentácie výsledkov, aby sa manažéri vedeli informovane rozhodnúť

Vymenuj a vysvetli 4 vlastnosti DW podľa Inmona.
?
**Subject-oriented:** podľa biznis subjektov, nie aplikácií
**Integrated:** konzistentné dáta z viacerých systémov
**Non-volatile:** dáta sa neprepisujú ani nemažú
**Time-varying:** uchováva históriu, typicky 5–10 rokov

Prečo oddeliť DW od prevádzkovej databázy?::Dlhé analytické dopyty by brzdili a zamykali OLTP. DW navyše integruje viac zdrojov a drží históriu.

OLTP vs. OLAP?
?
**OLTP:** krátke zápisy a bodové čítania, vopred známe dopyty, ACID, normalizácia
**OLAP:** dlhé ad-hoc čítania veľkých objemov, denormalizácia, história

Čo je data mart?::Výrez dátového skladu pre jedno oddelenie alebo oblasť

Inmon (top-down) vs. Kimball (bottom-up)?::Inmon postaví celý DW naraz: konzistentný, ale drahý a pomalý. Kimball ide po data martoch: rýchle výsledky, riziko roztrieštenia.

Query-driven vs. warehouse-driven integrácia?::Query-driven integruje až pri dopyte (aktuálne, pomalé). Warehouse-driven vopred (rýchle, duplikované dáta).

Aké sú fázy životného cyklu DW podľa Kimballa?
?
1. Plánovanie projektu a biznis požiadavky
2. Tri paralelné vetvy: architektúra a produkty, dimenzionálny model a ETL, BI aplikácie
3. Deployment
4. Maintenance
5. Growth, ktorý spúšťa ďalšiu iteráciu

## Dimenzionálne modelovanie

Fakt vs. dimenzia vs. miera?::Fakt je meraná udalosť, dimenzia ju opisuje (filtrovanie, zoskupovanie), miera je jej číselná hodnota s agregáciou

Čo je grain?::Význam a úroveň detailu jedného riadka faktovej tabuľky

Plne aditívna, semi-aditívna a neaditívna miera?::Sčítava sa cez všetky dimenzie (tržba), okrem niektorých, typicky času (zostatok), cez žiadnu (pomer)

Aké sú 4 kroky dimenzionálneho modelovania?
?
1. Zvoliť biznis proces
2. Určiť grain
3. Určiť dimenzie
4. Určiť fakty

Star vs. snowflake schéma?::Star má denormalizované dimenzie a menej JOINov. Snowflake ich normalizuje, šetrí trochu miesta, je pomalšia.

Prečo surrogate keys?::Nezávislosť od zdrojových kľúčov, menšie fakty, riešenie NULL, možnosť histórie v SCD

Čo je conformed dimension?::Dimenzia zdieľaná viacerými faktovými tabuľkami a procesmi v rovnakom význame

SCD Type 1 vs. Type 2?::Type 1 hodnotu prepíše a stratí históriu. Type 2 pridá nový riadok s novým surrogate key.

SCD Type 3 podľa poznámok a podľa Kimballa?::Poznámky: Type 2 s platnosťou From/To. Kimball: nový stĺpec s predchádzajúcou hodnotou. Over v slajdoch.

Načo je mini-dimenzia (Type 4)?::Oddelí často sa meniace atribúty veľkej dimenzie, napr. demografiu

## ETL a OLAP

Čo sa deje v jednotlivých krokoch ETL?::Extract vyberie dáta zo zdrojov, Transform ich vyčistí a zjednotí, Load ich nahrá do DW

Ako zachytiť zmeny v zdroji (CDC)?::Audit stĺpce, úplný diff, čítanie logu databázy, sledovanie message queue

Aké algoritmy hľadajú duplicity?::Naivné porovnanie O(n²), blocking, sorted neighborhood

Roll-up vs. drill-down?::Roll-up agreguje na vyššiu úroveň alebo vypustí dimenziu. Drill-down ide do detailu.

Slice vs. dice vs. pivot?::Slice zafixuje jednu hodnotu dimenzie, dice vyberie rozsah alebo viac dimenzií, pivot otočí zobrazenie

MOLAP vs. ROLAP vs. HOLAP?::Multidimenzionálne štruktúry s MDX, relačná DB s materializovanými pohľadmi, kombinácia

ROLLUP vs. CUBE v SQL?::ROLLUP dá hierarchické medzisúčty (n+1 úrovní). CUBE všetky kombinácie (2ⁿ).

## Výkon

Kedy sa hodí bitmapový index?::Pri málo rôznych hodnotách a kombinovaní podmienok AND/OR, pri prevažne čítaných dátach

Horizontálny vs. vertikálny partitioning?::Horizontálny delí riadky (range, list, hash). Vertikálny delí stĺpce.

Nested loop vs. merge vs. hash join?::Nested loop pre malé alebo indexované vstupy, merge pre zoradené, hash pre veľké nezoradené pri rovnosti

Čo je materializovaný pohľad?::Fyzicky uložený výsledok dopytu, treba ho udržiavať pri zmene dát

## Big data

Čo sú V v Big Data?::Volume, Variety, Velocity, Veracity a prípadne Value

Ako funguje HDFS?::Súbor sa delí na bloky replikované typicky 3×. Name node drží metadáta, data nodes bloky.

Popíš MapReduce na word count.
?
**Map:** pre každé slovo pošle (slovo, 1)
**Shuffle:** zoskupí podľa slova
**Reduce:** sčíta jednotky

Načo je combiner a kedy ho možno použiť?::Predagreguje v mapperi a šetrí sieť. Reduce musí byť komutatívny a asociatívny.

Čo spraví MapReduce so stragglermi a výpadkom uzla?::Pomalé úlohy spustí duplicitne, zlyhané úlohy spustí znova inde

Aké sú typy NoSQL a ich použitie?
?
**Key-value / wide-column:** obrovské objemy, jednoduchý prístup
**Column store:** analytika nad málo stĺpcami
**Document:** premenlivá štruktúra
**Graph:** vzťahy, odporúčanie

ACID vs. BASE?::ACID garantuje transakcie. BASE uprednostní dostupnosť a eventuálnu konzistenciu.

## Pokročilé techniky

Support vs. confidence?::Support je počet košov s itemsetom. Confidence je support(I∪j) / support(I).

Na čom stojí A-Priori?::Podmnožiny častej množiny sú tiež časté, preto možno skoro vyradiť kandidátov

Aký je postup hľadania podobných dokumentov?::Shingling, minhashing (zachová Jaccard), LSH na výber kandidátskych párov

k-means vs. BFR vs. CURE?::k-means priraďuje k centroidom, BFR zvláda dáta väčšie než pamäť, CURE zvláda netypické tvary

Aké chyby robí Bloom filter?::Môže dať false positive, nikdy false negative

Ako PageRank rieši dead ends a spider traps?::Teleportom, s pravdepodobnosťou 1−β sa skočí na náhodnú stránku

Precision vs. recall vs. F1?::Podiel relevantných medzi vrátenými, podiel vrátených medzi relevantnými, ich harmonický priemer

Content-based vs. collaborative filtering?::Podľa vlastností položiek vs. podľa správania podobných používateľov či položiek
