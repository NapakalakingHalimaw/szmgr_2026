#flashcards/3-databazy

# Kartičky: 3 Databázy

Poznámky: [3 Databázy](../3-databazy.md)

## Základy a ukladanie

Prečo databáza namiesto súborového systému?::Nezávislosť aplikácie od uloženia, konzistencia, súbežný prístup a transakcie, prístupové práva, deklaratívne dopyty

Schéma vs. inštancia?::Schéma je opis štruktúry, inštancia je obsah dát v danom okamihu

Aké sú 3 úrovne architektúry ANSI/SPARC a na čo slúžia?::View, logical, physical. Cieľom je dátová nezávislosť.

Aké sú 3 hlavné komponenty DBMS?::Storage manager, query processor, transaction manager

Porovnaj RAID 0, 1, 5 a 1+0.
?
**RAID 0:** striping, výkon bez ochrany
**RAID 1:** zrkadlenie, rýchle čítanie, vhodné pre logy
**RAID 5:** striping s distribuovanou paritou, zápis = 2 čítania + 2 zápisy
**RAID 1+0:** rýchly zápis, ale drahší

Aká je jednotka prenosu medzi diskom a RAM?::Blok (stránka), typicky 4–8 KiB

## Relačný model

Čo je relácia matematicky?::Podmnožina kartézskeho súčinu domén, teda množina n-tíc

Superkľúč vs. kandidátny vs. primárny vs. cudzí kľúč?
?
**Superkľúč:** jednoznačne identifikuje riadok
**Kandidátny:** minimálny superkľúč
**Primárny:** vybraný kandidátny kľúč
**Cudzí:** odkaz na PK/UNIQUE inej alebo tej istej tabuľky

Vysvetli 1NF, 2NF a 3NF.
?
**1NF:** atribúty sú atomické
**2NF:** nekľúčové atribúty nezávisia len od časti zloženého kľúča
**3NF:** žiadna tranzitívna závislosť medzi nekľúčovými atribútmi

Vymenuj primitívne operácie relačnej algebry.::Selekcia σ, projekcia π, kartézsky súčin ×, zjednotenie ∪, rozdiel −

Zapíš v RA: mená zamestnancov s platom nad 1000.::π_meno(σ_plat>1000(Zamestnanec))

Na čo slúži relačná algebra v DBMS?::Je medzijazykom logického plánu, na ktorý sa aplikujú optimalizačné pravidlá

Čo hovorí Coddova veta a čo RA nevyjadrí?::RA má rovnakú vyjadrovaciu silu ako predikátová logika 1. rádu. Nevyjadrí tranzitívny uzáver.

## SQL

Aké sú 3 časti SQL s príkladmi?::DDL (CREATE, ALTER, DROP), DML (SELECT, INSERT, UPDATE, DELETE), riadenie transakcií (COMMIT, ROLLBACK, SAVEPOINT)

V akom logickom poradí sa vyhodnocuje SELECT?::FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT, ORDER BY

WHERE vs. HAVING?::WHERE filtruje riadky pred agregáciou, HAVING skupiny po nej

Aké integritné obmedzenia poznáš?::NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK a navyše ľubovoľná procedúra alebo trigger

ON DELETE CASCADE vs. SET NULL?::CASCADE zmaže podriadené riadky, SET NULL im nastaví cudzí kľúč na NULL

Prečo indexovať cudzie kľúče?::Inak DELETE/UPDATE v nadradenej tabuľke prechádza celú detailovú tabuľku

Porovnaj nested loops, sort-merge a hash join.
?
**Nested loops:** pre každý riadok vonkajšej hľadá vo vnútornej
**Sort-merge:** obe zoradí a prechádza súčasne
**Hash join:** z menšej postaví hash tabuľku, väčšiu proti nej hľadá

Čo je true AND null a true OR null?::NULL a true

## Transakcie

Vysvetli ACID.
?
**Atomicity:** všetko, alebo nič
**Consistency:** neporušia sa obmedzenia
**Isolation:** transakcie sa neovplyvňujú
**Durability:** po commite sú dáta trvalé

Aké úrovne izolácie poznáš a čo ktorá dovoľuje?
?
**Read uncommitted:** dirty read, non-repeatable read, phantom
**Read committed:** non-repeatable read, phantom
**Repeatable read:** phantom
**Serializable:** nič

Dirty vs. non-repeatable vs. phantom read?::Dirty: čítam nepotvrdené dáta. Non-repeatable: hodnota sa medzi čítaniami zmení. Phantom: pribudnú riadky.

Čo je deadlock a ako ho DBMS rieši?::Transakcie na seba čakajú navzájom. DBMS cyklus zistí a jednu transakciu obetuje.

Čo je WAL?::Write-Ahead Logging: záznam v logu musí byť na disku skôr než zmenená dátová stránka

Undo vs. redo log?::Undo má staré hodnoty a vracia nepotvrdené transakcie. Redo má nové hodnoty a prehráva potvrdené.

Čo je MVCC?::Udržiava viac verzií riadkov, takže čitatelia nečakajú na zapisovateľov

## Indexy a hašovanie

Dense vs. sparse index?::Dense má položku pre každý záznam. Sparse len pre niektoré (typicky blok) a vyžaduje zoradený súbor.

Primary vs. secondary index?::Primary je nad kľúčom, podľa ktorého je súbor usporiadaný. Secondary nad iným, preto je hustý.

Aké vlastnosti má B+-strom arity m?
?
- max. m synov, vnútorný uzol min. ⌈m/2⌉
- koreň min. 2 synov, ak nie je list
- všetky listy na rovnakej úrovni
- uzol s k synmi má k − 1 kľúčov
- ukazovatele na dáta len v listoch

Od čoho závisí arita B+-stromu?::Od veľkosti diskového bloku. Väčší blok znamená nižší strom a menej I/O.

B-strom vs. B+-strom?::B-strom má ukazovatele na záznamy aj vo vnútorných uzloch. B+-strom len v listoch, ktoré bývajú spojené.

Použije sa index na A pri WHERE A + 5 > 3?::Nie, predikát musí byť nad samotným stĺpcom (sargable)

Kedy hash a kedy B+-strom?::Hash na rovnosť (priemerne O(1)), B+-strom na rozsahy a ORDER BY

Extendible vs. linear hashing?::Extendible používa horné bity a adresár, ktorý sa zdvojnásobuje. Linear používa dolné bity, je bez adresára a rastie po jednom buckete.

Prečo nepoužiť kryptografickú hash funkciu na index?::Je zbytočne pomalá, stačí rovnomerné rozloženie

Čo garantuje Bloom filter?::Žiadne false negatives. False positives sú možné.

## Spracovanie dopytu

Ako sa vyhodnotí SQL dopyt?::Syntaktická a sémantická kontrola, logický plán (RA), fyzické plány s odhadom nákladov, výber najlacnejšieho, vykonanie

Podľa čoho optimalizátor vyberá plán?::Podľa odhadu nákladov zo štatistík. Pri diskovej DB počet I/O, pri in-memory čas CPU.
