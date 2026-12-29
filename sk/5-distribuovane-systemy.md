# 5 Distribuované systémy

> [!abstract] Zadanie otázky
> **Základné pojmy, princípy. Rozdiel medzi centralizovanou a distribuovanou architektúrou systému, nevýhody oboch a ich prekonávanie. Replikácia, zdieľanie dát. Architektúra orientovaná na služby (SOA), webové služby. Príklady existujúcich technológií a ich využitia. Príklady z praxe pre všetko vyššie uvedené.**

> [!tip] Na čo sa komisia reálne pýta (súhrn z protokolov)
>
> - **Dohnal / Bühnová / Čeleda / Lexa / Oujezský / Pastva / Walletzký** = hlavní skúšajúci tejto otázky.
> - Skoro vždy: **porovnať centralizovaný vs distribuovaný systém**, **škálovateľnosť (horizontálna × vertikálna)**, **replikácia / zdieľanie (sharding) dát**, **SOA + ESB**, **SOAP vs REST**, **cloud (IaaS/PaaS/SaaS)**, **virtualizácia**.
> - Obľúbené „chytáky“: že **horizontálne škálovanie je všeobecne ťažšie** (nie jednoduchšie); že nevýhoda SOA je **multiple points-of-failure**; vždy spomenúť **loosely coupled**; **eventuálna konzistencia** a **master–slave** replikácia pri výpadku; pri **MapReduce** čo sa stane pri výpadku HW uzla.
> - Kľúčové: **všetko vedieť vysvetliť na príklade z praxe** a ideálne napojiť na vlastnú diplomovku.

---

## 1. Základné pojmy a princípy

### Čo je distribuovaný systém

- Skladá sa z **účastníkov (computers / nodes)** a **prepojenia (network)**.
- Komunikácia medzi účastníkmi slúži na:
    - **paralelné riešenie problémov**,
    - **využitie zdrojov** dostupných na konkrétnych miestach,
    - **využitie služieb** poskytovaných účastníkmi.
- Vyžaduje **špecifické programovacie nástroje** = middleware.

### Čo je middleware

- **Softvérová „abstrakčná vrstva“** medzi distribuovanou aplikáciou a sieťou/OS.
- Implementuje **spoločnú funkcionalitu**, ktorú by inak musel každý vývojár riešiť znova.
- Vznik v **60. rokoch** (skrýval HW/OS), presnejšie formulovaný v **80.–90. rokoch** v kontexte distribuovaných aplikácií.
- Definícia (na zapamätanie jedna „hláška“): _middleware je „lepidlo“ medzi dvoma samostatnými programami_; je to **„lomka v Client/Server“**.
- **Schéma:** Aplikácia ⟷ API ⟷ Middleware ⟷ (sieť) ⟷ Middleware ⟷ API ⟷ Aplikácia.

### Čo middleware rieši (služby middleware)

Distribuovaná aplikácia musí riešiť opakujúce sa problémy, na ktoré middleware poskytuje nástroje:

- **Lokalizácia služieb** – discovery, description (opis).
- **Komunikácia a synchronizácia.**
- **Spoľahlivosť, transakčné spracovanie.**
- **Škálovateľnosť, rozšíriteľnosť.**

Rôzne abstrakcie middleware (rôzne pre/proti – aplikovateľnosť, škálovateľnosť, znovupoužiteľnosť):

- **RPC** (vzdialené volanie procedúr),
- **objektové metódy** (OO middleware – CORBA),
- **správy** (message-oriented),
- **komponenty**,
- **webové služby / SOA**.

### Kedy a prečo middleware nasadiť (applicability)

Dôvody pre distribuovaný systém:

- **Vyššia dostupnosť** (fault tolerance),
- **vyššia výpočtová / úložná kapacita**,
- **rýchly vývoj** (využitie hotových služieb),
- **interoperabilita** (ponúknuť funkcionalitu externým aplikáciám).

Voľba middleware – pozor na:

- funkcionalitu a vlastnosti, cieľové platformy (OS, HW – aj mobily),
- prepojenie s ostatnými systémami,
- **proprietárne implementácie → vendor lock-in**.

### [!] Fallacies of Distributed Computing (klasické „omyly“)

Komisia aj prednáška to rada pripomína – čo **NEPLATÍ**, ale ľudia to mlčky predpokladajú:

1. Sieť je spoľahlivá.
2. Latencia je nulová.
3. Šírka pásma je nekonečná.
4. Sieť je bezpečná.
5. Topológia sa nemení.
6. Existuje jeden administrátor.
7. Náklady na prenos sú nulové.
8. Sieť je homogénna.

> [!example] Príklad z praxe
> Rovnaký kód ako lokálne **nemožno** jednoducho „rozsekať“ na sieť – treba rátať s výpadkami, latenciou, rôznym kódovaním dát (endianita, kódovanie stringov), bezpečnosťou a tým, že volanie „zlyhá“ spôsobom, ktorý v monolite nikdy nenastane.

---

## 2. Architektúry: centralizovaná vs distribuovaná

> [!question] Otázka komisie (Dohnal, Bühnová, Oujezský, Lexa, Čeleda…)
> _„Porovnajte centralizovanú a distribuovanú architektúru, výhody/nevýhody, ako sa nevýhody prekonávajú.“_ Vždy chcú príklady.

**Software architecture** = základná organizácia systému (high-level abstrakcia). Ovplyvňuje výkon, škálovateľnosť, modifikovateľnosť, spoľahlivosť, bezpečnosť, udržiavateľnosť. Skladá sa z **komponentov a ich vzťahov** (dekompozícia zložitého problému, paralelný vývoj). **Návrhové vzory** riešia opakujúce sa problémy.

Postupný vývoj architektúr (Batko sa rád pýta „od monolitu po SOA“):

### 2.1 Monolitická architektúra

- Sebestačná, nezávislá; **spája UI, logiku aj dáta** v jednom celku.
- ❌ Žiadna modularita, žiadne znovupoužitie, **žiadna škálovateľnosť**, ťažké testovanie, sporná spoľahlivosť.

### 2.2 Vrstvená / „tiered“ architektúra

- Aplikácia rozdelená do viacerých **tierov (vrstiev)**, ktoré možno **distribuovať** a paralelizovať na úrovni vrstvy, nezávisle implementovať.
- Vrstvy ľahko vymeniteľné cez **API**.
- **Client/Server** paradigma: tenký/tučný klient, aplikačná logika na serveri, viacpoužívateľský prístup.

> [!note] Layered × Tier (Pitner sa na rozdiel rád pýta)
>
> - **Layer (vrstva)** = logické rozdelenie zodpovednosti (Presentation / Business / Data Access). Môžu bežať aj na jednom stroji.
> - **Tier** = fyzické rozdelenie / nasadenie na samostatné stroje.
> - **Vrstvy komunikujú jednosmerne** (zhora nadol – prezentačná → biznis → dátová). To Batko 2026 vyslovene chce počuť.

**One-tier (tenký klient):**

- ✅ Málo vývoja/údržby na klientovi, ľahké updaty.
- ❌ Drahá serverová strana, **single point-of-failure** (dá sa vylepšiť – viď škálovanie/replikácia).

**Two-tier (tučný klient):**

- ✅ Lepšie rozloženie záťaže (časť práce na klientovi), prezentácia prispôsobiteľná klientovi.
- ❌ Tesná väzba (tight coupling), klienta treba vyvíjať/nasadzovať.

**Three (a viac)-tier:**

- ✅ Serverové vrstvy možno rozdeliť → lepšia škálovateľnosť a spoľahlivosť; prezentácia môže byť na klientovi.
- ❌ Zložitosť, problematické prepojenie vrstiev.
- Typické vrstvy: **Presentation → (Application/Business) logic → Data access**.

### 2.3 Komponentová architektúra

- **Komponent** = softvérový balík; môže vyžadovať iné komponenty, poskytuje funkcionalitu.
- **Zapuzdrený**, interakcia len cez **API**; interná implementácia skrytá (dáta aj algoritmy).
- **Vymeniteľný, znovupoužiteľný, robustný** (testovanie, dokumentácia).
- (Detail viď kap. 6 – komponentové middleware.)

### 2.4 Service-oriented Architecture (SOA)

> [!question] Otázka komisie (Batko, Bühnová, Dohnal, Oujezský, Lexa, Walletzký…)
> _„Čo je SOA, princípy, výhody/nevýhody, čo je ESB, príklad použitia.“_

- Aplikácia **zložená z viacerých nezávislých služieb**; služby prepojené cez **rozhrania**, potreba **integrácie a orchestrácie**.
- Diagram z prednášky: služby (card billing, order processing, stock management, logging) komunikujú cez **service bus (ESB)** pomocou **SOAP**; orchestrácia cez **BPEL** (composed service).
- ✅ **Pros:** plne distribuovaná, ľahká údržba.
- ❌ **Cons:** zmeny rozhrania rozbijú konzumentov; **nedostupnosť služby** = **multiple points-of-failure** (to Batko vyslovene chce počuť).

**Kľúčové princípy SOA (vždy spomenúť „loosely coupled“):**

- **Loose coupling** – minimálne závislosti, ľahká údržba; konzument len dodáva dáta podľa rozhrania.
- **Discovery** – registrácia služieb, dostupné metadáta.
- **Composition & reusability** – rýchla integrácia, **otvorené štandardy**.
- **Stub generátory** v rôznych jazykoch → rýchly vývoj.
- **Service movability** – cloudové infraštruktúry.
- **Statelessness** (bezstavovosť).

> [!info] ESB (Enterprise Service Bus)
> Komunikačná chrbtica SOA. Služby sa nevolajú priamo „bod–bod“, ale posielajú správy na **zbernicu**, ktorá rieši smerovanie, transformáciu formátov, konverziu protokolov a orchestráciu. Umožňuje **loose coupling** medzi službami. (Príbuzné: **iPaaS** = cloudový ESB.)

### 2.5 Microservices

- Moderný „podtyp“ SOA: aplikácia zložená z **malých nezávislých microservices** (UNIX filozofia _„do one thing and do it well“_).
- Nie je štandardizované, len konsenzuálne; **vysoká kohézia, nízka previazanosť**.
- **Ľahká komunikácia** – typicky **REST + JSON**.
- **Continuous delivery** – automatizované a nezávislé nasadenie; zmena ovplyvní len relevantnú službu.

### 2.6 Peer-to-peer (P2P)

- Peer je zároveň klient aj server.
- **Distribuované úložisko** (dáta u peerov), **replikácia**, **smerovacie (routing) protokoly** bez centrálneho bodu, **self-organizing**.
- **Fault-tolerant, vysoko škálovateľné.**

### 2.7 Shared-Nothing architektúra

> [!question] Súvisí s otázkou „zdieľanie / sharding dát“ (Dohnal 2018).

- **Nezávislé a sebestačné uzly (shards)** – nič sa nezdieľa → žiadne súperenie o zdroje (contention).
- **„Nekonečne“ škálovateľné.**
- **Partitioning** – dáta rozdelené medzi shardy podľa nejakej vlastnosti dát.
- Replikáciu možno použiť **len pre read-only dáta**.

### Zhrnutie: nevýhody a ich prekonávanie

|Architektúra|Hlavná nevýhoda|Ako sa prekonáva|
|---|---|---|
|Monolit|Nedá sa škálovať, zlá údržba|Rozpad do vrstiev / služieb|
|Centralizovaný (1-tier)|Single point-of-failure, drahý server|**Replikácia, load balancing, vysoká dostupnosť**|
|2-tier (tučný klient)|Tesná väzba, deploy klienta|3-tier, tenký klient cez web/API|
|SOA|Multiple points-of-failure, závislosť od rozhraní|Redundancia/replikácia služieb, verziovanie rozhraní, ESB|
|Distribuovaný všeobecne|Latencia, výpadky, nekonzistencia (viď _fallacies_)|Replikácia, eventuálna konzistencia, ACK/retransmisia, transakcie|

---

## 3. Škálovateľnosť a vysoká dostupnosť (prekonávanie nevýhod)

> [!question] Otázka komisie (Bühnová, Dohnal – veľmi časté!)
> _„Škálovateľnosť – horizontálna vs vertikálna. Vysoká dostupnosť. Virtualizácia.“_

### Vertikálne vs horizontálne škálovanie

- **Vertikálne (scale up):** výkonnejší stroj (viac CPU/RAM). Jednoduché, ale **má strop** a stroj je SPOF.
- **Horizontálne (scale out):** pridanie viacerých strojov / virtuálnych strojov.

> [!warning] Chyták (Bühnová 2020)
> Intuitívne sa horizontálne škálovanie zdá „jednoduchšie“ (pridám node do racku), ale **všeobecne je horizontálne škálovanie NÁROČNEJŠIE** – musí sa upraviť architektúra (rozdelenie práce, konzistencia dát). Pri centralizovaných systémoch to stojí veľa úsilia, ak to vôbec ide efektívne (zlým rozdelením možno výkon aj zhoršiť).

### Nástroje vysokej dostupnosti (HA) v middleware

- **Name service / dynamic binding** – viac serverov registruje rovnakú funkcionalitu → **load balancing** a **failover** (RPC kap. 6).
- **Replikácia stavu** na viacerých serveroch (OO middleware, CORBA fault tolerance, redundancia na úrovni objektov).
- **Container** komponentového middleware rieši balancing, high-availability, perzistenciu, transakcie.
- Pri cloude: automatické provisioning, redundancia, **SLA**.

### Virtualizácia (kľúčová technológia cloudu aj HA)

- **Oddeľuje OS a aplikácie od hardvéru.**
- Viac **OS inštancií na jednom HW**; virtuálne hosty možno **presúvať** medzi fyzickými strojmi.
- Základ **IaaS** a horizontálneho škálovania (alokácia ďalších VM).

> [!example] Príklad z praxe (Dohnal rád napojí na databázy a RAID)
> Vysoká dostupnosť „nad databázami“: read repliky (master–slave), failover na zálohu, **RAID** na úrovni diskov:
>
> - **RAID 1 (mirroring)** = zrkadlenie dát → redundancia/dostupnosť (prežije výpadok disku).
> - **RAID 0 (striping)** = rozprestretie dát cez disky → výkon, ale žiadna redundancia.
> - **Mirroring použijem**, keď chcem dostupnosť/odolnosť; **striping**, keď chcem priepustnosť.

---

## 4. Replikácia a zdieľanie dát

> [!question] Otázka komisie
> (Dohnal 2018 „data sharding“, Walletzký 2025 „replikácia, zdieľanie dát“, Lexa 2025 „replikácia, eventuálna konzistencia, master-slave“)

### Replikácia

- **Rovnaké dáta uložené na viacerých uzloch.**
- Účel: **dostupnosť** (prežitie výpadku uzla), **výkon čítania** (viac replík = viac čitateľov), **odolnosť proti chybám**.
- **Master–Slave (primary–replica):** zápisy idú na master, čítať možno aj z replík. Pri výpadku mastera sa povýši replika.
- ❗ Replikácia prináša problém **konzistencie**: po zápise nemusia mať všetky repliky okamžite rovnaké dáta.

> [!note] Eventuálna konzistencia (eventual consistency)
> V distribuovanom systéme často nemožno udržať silnú konzistenciu a zároveň dostupnosť (CAP – pri výpadku siete volíme medzi konzistenciou a dostupnosťou). **Eventuálna konzistencia** = repliky sa _nakoniec_ zjednotia, dočasne sa však môžu líšiť. Lexa 2025 chce počuť presne toto pri riešení nedostupnosti dát pri výpadku jednej inštancie (riešenie = replikácia, napr. master–slave).

### Zdieľanie / rozdelenie dát (sharding, partitioning)

- **Sharding / partitioning** = rozdelenie dát medzi uzly podľa vlastnosti dát (napr. ID, región).
- **Shared-Nothing** (kap. 2.7): uzly nič nezdieľajú → bez súperenia → „nekonečná“ škálovateľnosť; replikácia potom len pre read-only.
- Kompromis: **sharding** zvyšuje škálovateľnosť zápisu, **replikácia** zvyšuje dostupnosť a škálovateľnosť čítania; často sa kombinujú.

### Replikácia v praxi – HDFS (Hadoop File System)

- Distribuovaný, vysoko škálovateľný, **fault-tolerant vďaka replikácii** – každý blok dát na **viacerých data nodoch**.
- Optimalizovaný na čítanie; zápis **nie je konkurentný** (predpokladá sa jeden zapisujúci na súbor).

### Ordering & synchronizácia (Dohnal/komunikačné detaily)

> Pri zdieľaní dát naprieč uzlami treba riešiť **poradie udalostí** – nemožno sa spoliehať na čas.

- **Logické hodiny – „happened before“**.
- **Lamport clock** – každý proces má čítač; pri odoslaní ++ a pošle sa čas; pri prijatí `max(time, msg)+1`. Dáva **čiastočné (kauzálne) usporiadanie**: ak a→b, potom Time(a)<Time(b) (opačne neplatí).
- **Vector clock** – vektor čítačov → **plné kauzálne usporiadanie** (a→b ⟺ VC(a)<VC(b)).
- **Centrálna autorita (sequencer)** – **úplné usporiadanie**, ale je to **single point of failure** (typické pri databázach – sekvencie).
- **Source / Causal / Total ordering** – druhy garantovaného doručenia.

---

## 5. Komunikácia v distribuovaných systémoch (kontext pre Dohnala)

> Dohnal otázku rád rozšíri na siete a komunikáciu.

- **Charakteristiky komunikácie:** prenos dát medzi uzlami, adresácia, ošetrenie chýb a spoľahlivosť, riadenie toku, QoS, usporiadané doručenie, bezpečnosť, **unicast / multicast / broadcast / anycast**.
- **Nespoľahlivý unicast** (best effort, HW, typicky lokálny segment; potreba adresácie, smerovania, fragmentácie – MTU).
- **IP:** adresácia IPv4 (4 B) / IPv6 (16 B), ARP/NDP, smerovanie (statické/dynamické), fragmentácia (MTU/PMTU).
- **Spoľahlivý unicast** – rieši: poškodenie (checksum, parity, CRC, Hamming), stratu (ACK/NACK + retransmisia podľa timeoutu), duplicitu (unikátne ID), **flow control** (okno).
- **TCP spoľahlivosť:** kontrolné súčty, sekvenčné čísla, ACK (aj bulk), dynamicky riadené okno (rýchlosť príjemcu + congestion control).
- **Multicast** (jeden→viac): šetrí pásmo; spoľahlivý multicast rieši ACK/NACK implóziu (stromová/kruhová topológia, **RMP** s tokenom). Módy: nespoľahlivý → spoľahlivý neusporiadaný → source ordered → total ordered → K-resilient → safe delivery.
- **Bezpečnosť komunikácie:** dôvernosť, integrita, autenticita → kryptografia ako ďalšia vrstva.

---

## 6. Abstrakcie middleware (technológie)

### 6.1 RPC – Remote Procedure Call

> [!question] Pastva 2025: _„Čo je RPC, na čo sa používa.“_

- Umožňuje **volať funkcie v inom procese** (typicky cez sieť), **Client/Server**; sémantika volania je skrytá frameworkom (vyzerá to ako normálne volanie).
- Vznik v **80. rokoch**; pre OO → **remote method invocation**.
- **Princíp:** klient volá `f(y)` v **stube** → **marshalling** argumentov do správy (network data representation) → odoslanie serveru → server **unmarshalling**, zavolá funkciu, výsledok marshalluje späť → klient unmarshalluje a vráti z volania.
- **Stub generation** cez **IDL** (interface definition language), compile/run time; rôzne jazyky a platformy.
- **Marshalling:** rieši rozdielne formáty (little/big endian, kódovanie stringov). „In“ parametre hodnotou, „out/inout“ sa kopírujú tam/späť (callback).
- **Paralelizmus:** threading modely – single-thread, thread per connection/request, thread pool (leader-follower).
- **Naming service:** server registruje funkcie; klient získa handle (**dynamic binding**) → migrácia servera, **load balancing, vysoká dostupnosť**.
- **Zlyhania:** stub musí klienta upozorniť (výnimky/signály) – stratená požiadavka (resubmit, ak nezmenila stav), stratená odpoveď (retransmisia – server si musí pamätať), stavy → transakcie.
- **Implementácie:** Sun RPC (NFS, XDR), **Java RMI**, CORBA, DCOM, .NET Remoting, XML-RPC, **SOAP**, **gRPC**.

### 6.2 Objektovo orientované middleware – CORBA, gRPC

- Preberá OO techniky: zapuzdrenie, dedičnosť, polymorfizmus; dáta + operácie.
- **Servant** = implementácia objektu na serveri; **Proxy** = lokálny zástupca na klientovi (žiadne dáta, len preposiela volania).
- ✅ Abstrahuje sieť, znovupoužiteľné komponenty, stav v servantoch.
- ❌ Správa životného cyklu a stavu objektov, fault tolerance (replikácia stavu na viacerých serveroch), zložité nasadenie (definície tried sa musia zdieľať s klientmi).

**CORBA (Common Object Request Broker Architecture):**

- Štandard **OMG**, otvorený, vendor-independent; prvá verzia **1991**, dnes v3.
- **IDL** – bindingy do mnohých jazykov (Ada, C, C++, Java, Python, Ruby…).
- **ORB (Object Request Broker)** – middleware na komunikáciu; štandardný protokol **IIOP** (špecializácia GIOP nad TCP/IP).
- **Location transparency**, load balancing, fault tolerance, jazyková/platformová nezávislosť, QoS, real-time.
- **POA (Portable Object Adapter)** – správa servantov na serveri (lifespan, retention, id assignment policy).

**Serializácia dát:** XML (verbose), JSON (menej overhead, čitateľné), binárna (efektívna, externá štruktúra). **Protocol Buffers** – binárne, jazykovo/platformovo neutrálne, kompaktné, **silne typová schéma**, od Googlu (interne 2001, open-source 2008). **gRPC** – RPC framework nad Protobuf, nízka latencia, request/response aj **streaming**.

### 6.3 Message-oriented middleware (MOM)

> [!note] RPC × Messaging
> RPC = **tesná väzba**, horšie udržiavateľné. Messaging = **loose coupling** (pošli požiadavku / prijmi odpoveď), payload štruktúrovaný aj neštruktúrovaný.

- **Adresácia:** cieľový proces alebo **front**; point-to-point, nepriama (fronty), content addressing.
- **Doručenie:** strata (ACK), duplicita (číslovanie), poškodenie (checksum).
- **Blokujúce × asynchrónne** (callback / polling).
- **Enterprise messaging:** totálna spoľahlivosť (nikdy sa nestratí správa), multiplatformovosť, bundling správ, load balancing, batch.

**JMS (Java Messaging Services):**

- **Broker** (middleware na doručenie), **Connection** (z factory), **Session** (ordering, listenery, transakcie – viazané na jedno vlákno).
- **Destination = Queue alebo Topic:**
    - **Queue** – point-to-point, správu spotrebuje **práve jeden** príjemca.
    - **Topic** – one-to-many, **publish/subscribe** (aj durable subscriber).
- **Message:** header (ID, timestamp, destination, type, delivery mode) + properties (+ message selectors) + body (text/map/bytes/stream/object).
- Príklad implementácie: **ActiveMQ** (Apache, OpenWire/Stomp). Ďalšie: **IBM MQ Series**, **OpenSplice DDS**.

**MPI (Message Passing Interface) – HPC:**

- Rovnaký kód beží na viacerých strojoch, každý proces má **rank** (proces 0 = master), adresácia podľa ranku.
- Send varianty: send/ssend/bsend/rsend/isend; recv/mrecv/irecv.
- **Skupinová komunikácia:** Bcast, Scatter, Gather, **Reduce**, Barrier. (Pozn.: MapReduce je podobný princípu scatter & gather.)
- **Remote memory access** (put/get), implementácia **OpenMPI** (mpicc, mpirun).

### 6.4 Komponentové middleware (CBSE)

> [!question] Batko 2022: _„Ako komponent komunikuje s okolím (→ dependency injection), čo treba zaistiť (že existuje a je dostupný), signatúra komponentu.“_

- **Component-based SW Engineering** – vyvíjať štandardizované komponenty a skladať ich do aplikácií (reakcia na zlyhanie OO v znovupoužiteľnosti – triedy bývajú príliš špecifické).
- **Definícia (Szyperski):** _jednotka kompozície so zmluvne špecifikovanými rozhraniami a explicitnými kontextovými závislosťami; nasaditeľná nezávisle, skladaná tretími stranami._
- **Charakteristiky:** standardized, independent, **composable** (len cez verejné rozhrania), deployable (typicky binárny, bez kompilácie), documented.
- **Rozhrania:**
    - **Provides interface** – funkcionalita, ktorú komponent poskytuje ostatným.
    - **Requires interface** – funkcionalita, ktorú komponent potrebuje od ostatných.
- **Component models:** EJB (Enterprise Java Beans), COM+ (.NET), CORBA Component Model.
- **Middleware/Container:** spúšťa komponenty, poskytuje platform & horizontal services, rieši lifecycle, perzistenciu, **bezpečnosť, balancing, high-availability, transakcie**.
- **Kompozícia:** sekvenčná, hierarchická, aditívna; **glue code** pri nekompatibilite rozhraní (parameter/operation incompatibility, incompleteness).
- **Vývoj pre znovupoužitie:** generalizácia algoritmov, extension points; trade-off **reusability × usability** (všeobecnejšie rozhranie = väčšia znovupoužiteľnosť, ale zložitejšie/menej použiteľné).
- **Príklady:** **OSGi** (Apache Felix; komponenty ako _bundles_, dynamické nasadenie, automatické riešenie „requires“ závislostí), **EJB 3.0** (anotácie, **dependency injection**, convention over configuration; Glassfish, Oracle WebLogic).

> [!tip] Odpoveď na Batkovu otázku
> Komponent komunikuje s okolím **výhradne cez rozhrania** (provides/requires). Závislosti sa dodávajú cez **dependency injection** (kontajner „vstrekne“ požadované služby). Pred použitím treba zaistiť, že komponent **existuje a je dostupný** (kontajner / OSGi resolver vyrieši requires). **Signatúra** = špecifikácia rozhrania (mená operácií, typy parametrov in/out, výnimky), generuje ju framework a poskytuje cez metadáta/registry.

---

## 7. SOA a webové služby

> [!question] Otázka komisie (Batko 2023 detailne, Lexa, Pastva, Oujezský)
> _„Definícia webových služieb, SOAP vs REST, WSDL, rozdiely. SOAP nie je prvý pokus o štandardizáciu (→ predchodca CORBA/RPC).“_

### Čo sú webové služby

- **XML-based distribuovaný systém služieb**: **SOAP, WSDL, UDDI**, WS-Interoperability.
- **Machine-to-machine** interakcia cez sieť pomocou správ.
- **Platformovo a jazykovo nezávislé**, veľmi voľne definované; možno generovať stuby, ale metódy možno volať aj priamo.
- ✅ Škálovateľné, jednoduché, distribuované. ❌ Menej efektívne (overhead), nutné tolerovať výpadky.

### WSDL (Web Service Description Language)

- W3C špecifikácia, opisuje **ako službu používať** (obdoba CORBA IDL), jazykovo nezávisle, obvykle generované.
- **Časti WSDL:**
    - **Types** – vlastné typy správ (z XML Schema).
    - **Interfaces** (predtým _PortType_) – sada **operácií** (in/out správy).
    - **Bindings** – naviazanie rozhrania na konkrétny protokol (napr. SOAP over HTTP); jedno rozhranie možno naviazať na viac protokolov.
    - **Services** – jedna či viac **URL (Endpoints/Ports)** služby.
- **Message patterns:** One-way, Request-Response, Solicit-Response, Notification.

### SOAP

- Pôvodne „Simple Object Access Protocol“; **XML formát na výmenu správ** (prenos cez HTTP, TCP…), štruktúru môže definovať WSDL.
- **SOAP NIE JE transportný protokol** – je to formát správ; transport zaistí napr. HTTP.
- Možno použiť pre **RPC** (klient-server) aj na **zasielanie XML dokumentov** aj na **messaging (pub/sub)**.
- **Štruktúra správy:** `Envelope` (koreň) → `Header` (0–1, voliteľný) + `Body` (povinný, payload).
- **Headers:** rozšírenie správy (iné namespace), atribút **`mustUnderstand`**, **`role`**; spracovateľné nezávisle od body (intermediaries).
- **Použitie headerov:** **WS-Security / SAML** (digitálne podpisy, kľúče), **QoS** (spoľahlivé doručenie, transakcie), **session state** (obdoba cookies).

### REST (Representational State Transfer)

- **Sieťový architektonický štýl** (Roy Fielding, PhD 2000). **Nie je štandard** (žiadna W3C spec).
- Stojí na: **HTTP** (prenos), **URL** (adresa zdroja), **XML/HTML/JSON/JPEG** (reprezentácia), **MIME typy**.
- **Zdroje (resources)** sú pomenované URL; klient získa **reprezentáciu**, tá ho uvedie do stavu; prechod na inú URL = iný stav.
- **Charakteristiky:**
    - pull-based client-server, odkazy prechádzané voľbou klienta,
    - **stateless** (každá požiadavka sebestačná),
    - cacheable / non-cacheable,
    - **uniform interface** – GET, POST, PUT, DELETE,
    - pomenované zdroje (URL), prepojené reprezentácie (odkazy vnútri objektov),
    - **vrstvená infraštruktúra** (proxy, gateway, firewall).

### SOAP vs REST (obľúbené porovnanie)

| |**REST**|**SOAP**|
|---|---|---|
|Štruktúra|Prepojenie (hypertext, uniform interface)|OO paradigma, zapuzdrenie dát|
|Prístup|GET/PUT/POST/DELETE|Špecifické, veľa metód|
|Rozšíriteľnosť|Áno, cez odkazy|Nemožno referencovať objekty mimo systému|
|Výkon|GET URI **cachovateľné**|Necachuje žiadna existujúca technológia|
|Bezpečnosť|Práva na úrovni dátového objektu (GET/PUT/…)|Nutné implementovať vhodnú stratégiu (WS-Security)|
|Dáta|typicky **JSON**|**XML**|

> [!note] „SOAP nie je prvý pokus o štandardizáciu“ (Batko)
> Vzdialené volanie sa štandardizovalo už skôr: **Sun RPC, CORBA (IIOP), DCOM** – webové služby (SOAP) sú neskorší, jazykovo/platformovo neutrálny XML prístup; REST je ešte neskorší, odľahčený štýl nad HTTP.

### Príklady technológií WS

- **Apache CXF** (WS + WSDL autogenerátor, REST + WADL), **Jersey** (ľahký REST), **Glassfish** (robustný Java kontajner).

---

## 8. Cloud computing

> [!question] Otázka komisie (Bühnová, Čeleda, Pastva, Oujezský)
> _„Cloud, výhody/nevýhody, IaaS/PaaS/SaaS, virtualizácia, príklady z praxe.“_

### Definícia a charakteristiky

- **Výpočtový výkon „on-demand“** – prístup k zdieľaným zdrojom (servery, úložiská, aplikácie, služby) → zdieľané aj náklady na údržbu.
- **Charakteristiky (NIST-like):**
    - **Elasticity** – self-service, automatické provisioning, alokácia/uvoľnenie podľa potreby (škálovateľnosť).
    - **Accessibility** – široký sieťový prístup, rôzne platformy.
    - **Pooling** – zdieľanie zdrojov medzi nájomcami (tenants), location transparency (úroveň „regiónov“, pozor na právne obmedzenia).
    - **Measured** – monitorované využitie, **SLA**.

### Service modely (vždy vedieť porovnať!)

- **IaaS (Infrastructure as a Service)** – IT infraštruktúra (servery, úložiská); **kľúčová je virtualizácia**. Napr. **Amazon EC2/S3, Azure**.
- **PaaS (Platform as a Service)** – platformy a behové prostredia, rýchly vývoj. Napr. **Google App Engine, Azure App Service**.
- **SaaS (Software as a Service)** – aplikačné služby pre koncových používateľov (typicky web). Napr. **Office 365, Gmail**.
- Rozdiel = **čo spravuje provider vs zákazník** (od IaaS, kde zákazník spravuje najviac, po SaaS, kde takmer všetko spravuje provider).
- **Ďalšie modely:** iPaaS (cloudový ESB/SOA), BaaS/MBaaS, DaaS (desktop), DBaaS (DB), STaaS (storage).

### Deployment modely

- **Private** (jedna organizácia), **Community** (zdieľa komunita – napr. **MetaCentrum/CESNET**), **Public** (platené, ktokoľvek, veľký rozsah), **Hybrid** (kombinácia – privátny + špičky do verejného).

### Technológie umožňujúce cloud

- **Virtualizácia** (decoupling OS/aplikácie od HW, viac OS na 1 HW, presun VM),
- **broadband sieť**, **webové služby** (interoperabilita), **prehliadače/HTML5** (bohaté UI na tenkom klientovi), **kryptografia** (auth, privacy).

### Škálovateľnosť v cloude

- **Vertikálna** – výkonnejšie stroje; **horizontálna** – alokácia ďalších VM (viď kap. 3).

### Pre a proti

- ✅ Lineárne škálujúce náklady, žiadna počiatočná investícia, zdieľaná údržba a bezpečnostný tím, lepšia izolácia medzi tenantmi, redundancia, SLA.
- ❌ Dôvera a vlastníctvo dát, strata fyzickej kontroly, off-shore/legal issues, bezpečnosť systémov (patchovanie), dostupnosť (výpadky, konektivita).
- **Štandardy:** OVF (prenositeľnosť VM), SAML/XACML (prístup), OCCI (API pre IaaS), CDMI (dáta), CIM (management).
- **Príklady toolkitov:** **jclouds** (ComputeService = VM abstrakcia, BlobStore = storage), **OpenNebula/OpenStack**.

---

## 9. Distribuované spracovanie dát / BigData

> [!question] Pastva 2024/2025: _„MapReduce, Hadoop, GRID vs Cloud, čo sa stane pri výpadku HW uzla pri MapReduce, OLTP vs OLAP, data warehouse.“_

### BigData – motivácia (3 V)

- **Volume** (objem), **Variety** (rôznorodosť typov), **Velocity** (rýchlosť generovania).

### Batch vs Stream processing

| |**Batch**|**Stream**|
|---|---|---|
|Dáta|obrovské, statické, **bounded**|jednotlivé položky, **unbounded**|
|Operácie|procedurálne|funkcionálne|
|Stav|udržiavaný|bezstavové (min. stav)|
|Čas|časovo náročné|real-time|
|Tech.|Hadoop, **GRID**|Apache Storm, Samza|

- **Hybridné:** **Kappa** (batch ako stream – **Apache Flink**), **micro-batch** (**Apache Spark**).

### MapReduce

- Dve používateľské operácie:
    - **Map** – aplikuje sa na každý kus dát, produkuje **kľúč** (data-centric, distribuované v clusteri).
    - **Reduce** – sumarizácia skupiny dát s rovnakým kľúčom.
- Medzi tým **Shuffle**. Podobné MPI scatter & gather.
- **Middleware poskytuje:** správu dát (vrátane redundancie), messaging na distribuované spustenie, **fault-tolerance**.

> [!tip] „Čo sa stane pri výpadku HW uzla“ (Pastva)
> Vďaka **fault-tolerance a replikácii** (dáta v HDFS na viacerých uzloch) framework **úlohu/task preplánuje na iný uzol** – Job tracker monitoruje a rieši zlyhania, task sa spustí znova inde. Výpočet teda pokračuje bez straty dát.

### Hadoop

- Open-source MapReduce framework (inšpirácia Google, v Jave, Apache).
- **Štruktúra:** **HDFS** (data node = dáta, **name node** = adresárová služba) + M-R vrstva (**Job tracker** rozdeľuje tasky, monitoruje, rieši zlyhania; **Task tracker** spúšťa task v samostatnej JVM).
- **HDFS:** distribuovaný, škálovateľný, **fault-tolerant (replikácia blokov ~64 MB na viac data nodov)**, optimalizovaný na čítanie, zápis nekonkurentný.
- **Rozšírenia:** Hive (SQL/HQL), Pig (analýza), Mahout (ML), **Cassandra** (NoSQL key-value), **HBase** (column-oriented).

### GRID computing

- Model využívajúci výkon **mnohých sieťových zdrojov** (nielen CPU – aj úložiská, špeciálne zariadenia), pre výpočtovo náročné problémy, **zdieľanie drahých zdrojov medzi inštitúciami**.
- **Batch (jobs), job queues**, rovnaký príkaz na viacerých strojoch (rozdelenie dát ručne).
- **GRAM** (alokácia/management), **scheduler** (fronty, matching, priority, meta-schedulery), **GSI** (certificate-based PKI, single sign-on, delegácia).

> [!note] GRID vs Cloud (Pastva)
> **GRID** = primárne batch výpočty, zdieľanie zdrojov medzi inštitúciami, používateľ ručne rieši rozdelenie/joby. **Cloud** = on-demand elastické zdroje, virtualizácia, samoobslužné provisioning, platené podľa využitia (IaaS/PaaS/SaaS). Cloud cieli na všeobecné služby a elasticitu, GRID na náročné vedecké výpočty.

### Stream frameworky

- **Apache Storm** – real-time, topológia (DAG): **Spouts** (zdroje streamu) → **Bolts** (spracovanie po jednej n-tici); at-least-once (Trident → exactly-once cez micro-batche).
- **Apache Samza** – nad **Kafkou** (topic = stream), brokery, partitions (poradie v partition garantované), používa YARN + HDFS.
- **Apache Flink** – kappa, batch = ohraničený stream; sources/operators/sinks, sessions, snapshoty na recovery.
- **Apache Spark** – batch s podporou streamu, **in-memory** (zrýchlenie vs MapReduce), **RDD** (immutable kolekcia, transformácie tvoria nové RDD), automatická optimalizácia.

---

## 10. Senzorové siete (doplnok – občas ako podotázka, Oujezský)

- **Aplikácie:** vojenské, environmentálne (požiare, povodne), zdravotné (monitoring fyziológie).
- **Architektúra:** **sensor nodes** (snímajú, spracujú, pošlú cez rádio) → **base station/sink** → **operator/user** (task manager, dopyty).
- **HW obmedzenia:** batéria (deň–10 rokov), slabé CPU (MHz), krátky dosah (metre), nízke dátové toky; prenos: WiFi, GSM, Sigfox, LoRaWAN, Bluetooth, RF, **ZigBee** (priamo pre sensor networks).
- **Smerovanie:** **reaktívne** (route sa hľadá až keď sú dáta) – **AODV** (každý uzol si pamätá next hop, znalosť route distribuovaná), **DSR** (kompletná route v hlavičke), **Rumor Routing** (agenti, náhodná cesta, TTL).
- **Prečo middleware pre SN:** „lepidlo“ medzi HW/OS/sieťou a aplikáciou; štandardizované služby, runtime, efektívne využitie zdrojov.
- **Výzvy:** obmedzený výkon/energia (sleep mód, minimalizácia prenosov), škálovateľnosť/mobilita/dynamická topológia (fault tolerance, self-config), heterogenita, **data aggregation** (prenos 1 bitu ~ 1000 inštrukcií → agregovať a minimalizovať prenosy), real-time, bezpečnosť.
- **Tradičné middleware (RMI, EJB, CORBA) je pre SN príliš „heavyweight“.** Existujúce SN middleware: Impala (ZebraNet), Maté (VM nad TinyOS), TinyDB (dopyty), Agilla (mobilní agenti).

---

## 11. Príklady technológií a využitia (rýchla tabuľka na zapamätanie)

|Oblasť|Technológie|Využitie v praxi|
|---|---|---|
|RPC|Sun RPC (NFS), Java RMI, **gRPC** + Protobuf|Vzdialené volanie, komunikácia mikroslužieb|
|OO middleware|**CORBA** (ORB/IIOP/IDL), DCOM, .NET Remoting|Heterogénne podnikové systémy|
|Messaging|**JMS/ActiveMQ**, IBM MQ, Kafka, DDS|Asynchrónna integrácia, fronty/topiky|
|HPC|**MPI / OpenMPI**|Vedecké paralelné výpočty|
|Komponenty|**EJB**, OSGi (Felix), COM+|Business logika, modulárne aplikácie|
|Web services|**SOAP + WSDL**, **REST/JSON**, Apache CXF, Jersey|M2M integrácia, verejné API|
|SOA / integrácia|**ESB**, BPEL (orchestrácia), iPaaS|Podniková integrácia služieb|
|Cloud|**AWS (EC2/S3), Azure, GCP**, OpenStack, MetaCentrum|IaaS/PaaS/SaaS, elastické škálovanie|
|BigData batch|**Hadoop/HDFS** (MapReduce), GRID, Spark|Offline analytika, data mining|
|BigData stream|**Storm, Samza/Kafka, Flink**|Real-time analytika, detekcia udalostí|
|NoSQL|Cassandra, HBase|Škálovateľné úložisko (sharding/replikácia)|
|Sensor net|ZigBee, TinyDB, AODV/DSR|IoT, monitoring prostredia|

---

# Q&A – otázky komisie a odpovede

> [!note] Pozn.
> Otázky vybrané z protokolov komisie k téme **Distribuované systémy / SOA / WS / cloud / architektúry / komponenty / BigData**. Číslovanie otázok v Exceli nesedí (mení sa v čase), preto sú zoradené tematicky. Odpovede zhŕňajú, čo skúšajúci chce počuť.

### Distribuované vs centralizované, škálovateľnosť

**Q (Dohnal 2016): Distribuované systémy vs centralizované – ako sa rieši rozdelenie práce?**
A: Centralizovaný = všetko na jednom mieste (SPOF, strop výkonu, jednoduchá konzistencia). Distribuovaný = viac uzlov + sieť, rieši paralelizmus, využitie vzdialených zdrojov/služieb. **Rozdelenie práce** = dekompozícia úlohy (tiers/služby), **partitioning/sharding dát**, pri výpočtoch **scatter–gather / MapReduce**, load balancing cez name service. (Podotázka boli Petriho siete – modelovanie súbežnosti.)

**Q (Dohnal 2017): Distribuované systémy → škálovateľnosť na vysokú dostupnosť nad databázami + RAID.**
A: Škálovateľnosť horiz./vert.; HA nad DB = repliky (master–slave), failover. **RAID 1 = mirroring** (redundancia/dostupnosť), **RAID 0 = striping** (výkon). Mirroring pre dostupnosť, striping pre priepustnosť.

**Q (Bühnová 2018): Distribuované systémy – základy, výhody/nevýhody (spoľahlivosť, kvalita, bezpečnosť), škálovateľnosť (horiz./vert.).**
A: Viď kap. 1–3. Výhody: dostupnosť, kapacita, rýchly vývoj, interoperabilita. Nevýhody: latencia/výpadky (fallacies), nekonzistencia, bezpečnosť. Škálovanie: vertikálne (silnejší stroj, strop) × horizontálne (viac strojov, ale náročnejšie).

**Q (Dohnal 2018): Distribuované systémy – charakteristiky, porovnať centralizovaný a distribuovaný, data sharding, architektúry, škálovateľnosť.**
A: Charakteristiky účastníci+sieť; sharding = rozdelenie dát podľa vlastnosti (shared-nothing → škálovateľnosť); architektúry monolit→tiered→komponenty→SOA→microservices→P2P.

**Q (Bühnová 2020): Distribuované systémy, porovnanie s centralizovanými, škálovateľnosť, virtualizácia.**
A: ⚠️ Pozor: **horizontálne škálovanie je všeobecne NÁROČNEJŠIE** než vertikálne (nutná úprava architektúry, konzistencia). Virtualizácia = viac OS na HW, presun VM – základ cloudu/IaaS.

**Q (Čeleda 2022 / Bühnová 2022 / Dohnal 2023): Distribuované systémy + cloud, škálovateľnosť, virtualizácia, IaaS-PaaS-SaaS.**
A: Viď kap. 2, 3, 8.

**Q (Lexa 2025): Distribuované systémy – základné pojmy, princípy, middleware, centralizovaná vs distribuovaná, škálovanie, replikácia, eventuálna konzistencia, nedostupnosť dát pri výpadku.**
A: Middleware = abstrakčná vrstva. Riešenie výpadku jednej inštancie = **replikácia (master–slave)**; dočasná nekonzistencia → **eventuálna konzistencia** (repliky sa nakoniec zjednotia).

### SOA, ESB, webové služby

**Q (Batko 2018): SOA – základné princípy, príklad použitia, čo je ESB a na čo je dobré.**
A: SOA = aplikácia z nezávislých služieb, **loose coupling, discovery, composition, stateless**. **ESB** = komunikačná zbernica (smerovanie, transformácia, orchestrácia cez BPEL), umožňuje voľné prepojenie služieb.

**Q (Dohnal 2018): MVC, SOA – popísať, prečo, praktická aplikácia.**
A: MVC = Model/View/Controller (oddelenie dát, prezentácie, riadenia); SOA = distribuovaná architektúra služieb. MVC oddelenie zodpovedností a testovateľnosť; SOA znovupoužitie a integrácia.

**Q (Batko 2022/2024): SW architektúry všeobecne, SOA.**
A: Od monolitu po vrstvenú a SOA. ⚠️ Nevýhoda SOA = **multiple points-of-failure**; vždy spomenúť **loosely coupled**. SOA sa od vrstvenej líši tým, že je **distribuovaná**.

**Q (Batko 2023): SOAP, REST, definícia webových služieb (do detailu), rozdiely služieb.**
A: WS = XML-based M2M služby (SOAP/WSDL/UDDI). **SOAP** = XML formát správ (Envelope/Header/Body), nie je transport. **REST** = štýl nad HTTP (GET/POST/PUT/DELETE), stateless, cacheable, zdroje = URL. SOAP nie je prvá štandardizácia (predchodcovia CORBA/RPC).

**Q (Lexa 2024/2025): Middleware, SOA/microservices, REST vs SOAP; klient-server, viacvrstvová, mikroslužby.**
A: Viď kap. 2 (architektúry) a 7 (REST vs SOAP). Vrstvy komunikujú jednosmerne; mikroslužby = malé nezávislé služby, REST+JSON.

**Q (Oujezský 2024): SOA, distribuované vs centralizované, web services, výhody/nevýhody, príklady z praxe.**
A: Všetko povrchovo, ale **na príkladoch z praxe** (napr. e-shop: katalóg, platby, sklad ako oddelené služby cez ESB).

**Q (Pastva 2024/2025): Distribuované systémy – SOAP vs REST, HTTP metódy v REST, RPC, MapReduce (+ výpadok HW), GRID vs Cloud, cloud systémy, SOA, replikácia/zdieľanie dát.**
A: Viď kap. 6 (RPC), 7 (SOAP/REST), 8 (cloud, GRID vs cloud), 9 (MapReduce + preplánovanie tasku pri výpadku). HTTP metódy REST = GET/POST/PUT/DELETE.

**Q (Walletzký 2025): Distributed systems – SOA, replikácia/zdieľanie dát.**
A: SOA = služby cez rozhrania; replikácia = rovnaké dáta na viacerých uzloch (dostupnosť/výkon čítania), zdieľanie dát = sharding/partitioning.

### Komponenty, MVC, vrstvy

**Q (Pitner 2020 / Ošlejšek 2020): Layered vs tier architektúry, MVC, porovnanie MVC s vrstvami DAL/Business/Presentation.**
A: Layer = logická vrstva (môže byť na 1 stroji), tier = fyzické nasadenie. MVC oddeľuje Model/View/Controller; vrstvená architektúra = Presentation→Business→Data Access (jednosmerná komunikácia).

**Q (Batko 2022): Komponentové systémy – komunikácia komponentu s okolím, dependency injection, signatúra komponentu.**
A: Komunikácia len cez **provides/requires rozhrania**; závislosti cez **dependency injection**; pred použitím zaistiť, že komponent existuje a je dostupný (resolver/container); **signatúra** = špecifikácia rozhrania (operácie, typy in/out, výnimky) v metadátach.

**Q (Bühnová 2024 / Dohnal 2024 / Ošlejšek 2024): Architektonické a návrhové vzory, MVC, SOA, rozhrania, komponenty, kontrakty.**
A: Nakresliť MVC a SOA, vysvetliť rozhrania; komponent = kontrakt (provides/requires); príklad na každý typ architektúry.

### Cloud, BigData

**Q (Bühnová 2021/2022): Cloudové architektúry, SOA, výhody SOA, porovnať IaaS/PaaS/SaaS.**
A: IaaS (infraštruktúra, virtualizácia – EC2/S3) → PaaS (platforma – App Engine) → SaaS (aplikácia – Gmail/Office365). Rozdiel = čo spravuje provider vs zákazník.

**Q (Pastva 2025 – Spracovanie dát): OLTP vs OLAP, data warehouse, BigData (3V), MapReduce, Hadoop.**
A: OLTP = transakčné (prevádzka), OLAP = analytické (agregácie, multidimenzionálna kocka, roll-up/drill-down); **data warehouse** oddeľuje analytiku, aby nezaťažovala OLTP; ETL plní DWH; BigData = Volume/Variety/Velocity; MapReduce = Map (kľúče) + Reduce (agregácia) + Shuffle; Hadoop/HDFS s replikáciou blokov.

### Senzorové siete (podotázka)

**Q (Oujezský 2025): Senzorové siete – HW obmedzenia, protokoly, sieťovanie.**
A: HW obmedzenia (batéria, slabé CPU, krátky dosah); smerovanie reaktívne (AODV/DSR/Rumor); ZigBee; middleware musí byť lightweight, riešiť agregáciu dát a úsporu energie.

---

> [!success] Checklist pred skúškou
>
> - [ ] Viem nakresliť a porovnať **1/2/3-tier, komponentovú, SOA, microservices** architektúru.
> - [ ] Vysvetlím **centralizovaný vs distribuovaný** + nevýhody a ich prekonanie (replikácia, HA, load balancing).
> - [ ] **Horizontálne × vertikálne** škálovanie (a že horizontálne je všeobecne ťažšie).
> - [ ] **Replikácia** (master–slave, eventuálna konzistencia) a **sharding/shared-nothing**.
> - [ ] **SOA princípy** + **ESB** + **loosely coupled** + nevýhoda **multiple points-of-failure**.
> - [ ] **SOAP vs REST**, **WSDL** časti, message patterns.
> - [ ] **Cloud**: charakteristiky, **IaaS/PaaS/SaaS**, deployment modely, **virtualizácia**.
> - [ ] **RPC** princíp (marshalling, stuby, naming service, failure handling).
> - [ ] **MapReduce/Hadoop/HDFS** + správanie pri výpadku uzla; **GRID vs Cloud**.
> - [ ] Ku všetkému **príklad z praxe** (ideálne z vlastnej diplomovky).

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **Shared-nothing a „replikácia len pre read-only dáta“:** v praxi sa shardy bežne replikujú aj pri zápisoch (napr. primary–replica). Tvrdenie zrejme vychádza z definície v prednáške, over si jeho kontext.
> - **HDFS bloky ~64 MB, Job tracker a Task tracker:** platí pre Hadoop 1. Od Hadoop 2 je predvolený blok 128 MB a plánovanie prevzal YARN (ResourceManager, NodeManager).
> - **Cassandra ako „key-value“:** častejšie sa zaraďuje medzi wide-column databázy, podobne ako HBase.
> - **SOA, ESB a SOAP:** ESB aj SOAP sú typické, ale nie povinné súčasti SOA.
