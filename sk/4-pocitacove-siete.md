# 4 Počítačové siete

> [!abstract] Zadanie otázky
> **Koncepty, princípy, architektúry. ISO/OSI a TCP/IP model, IP protokol, transportné protokoly (TCP, UDP). Protokoly na sieťových vrstvách, funkcia IPv4, pokročilé funkcie IPv6. Peer-to-peer (P2P) siete, ad-hoc/senzorové siete, vysokorýchlostné siete, počítačové siete a multimédiá. Príklady z praxe.** (PA159 Net-Centric Computing I., PA191 Advanced Computer Networking)

> [!tip] Ako komisia reálne skúša (zhrnutie z dotazníka komisie)
> Skúšajúci: **Novák, Dohnal, Ošlejšek, Zlatuška, Čeleda, Krhovják, Švenda, Batko**. Z praxe sa najčastejšie žiada:
>
> - **Nakresliť a popísať ISO/OSI model** + čo robí každá vrstva, dátové jednotky a protokoly na nich (PDU).
> - **Putovanie správy po vrstvách** (napr. SMTP/e-mail) – enkapsulácia.
> - **IP protokol** – účel, IPv4 vs IPv6 adresa, rozdelenie IPv4 adresy na sieťovú a hostiteľskú časť.
> - **TCP vs UDP** – rozdiely; kľúčové slovo, ktoré chcú počuť, je **congestion control** (riadenie zahltenia) a spoľahlivosť.
> - **Smerovanie** – na akej vrstve beží (L3), **Distance Vector vs Link State** + príklad + metriky.
> - **Praktická otázka (obľúbená u Ošlejška!):** „Čo všetko musím nastaviť na PC okrem IP adresy, aby som sa pripojil k sieti (keď nemám DHCP)?“ → **IP adresa, maska podsiete, predvolená brána (gateway)**, prípadne DNS. Vysvetliť, na čo každá vec je.
> - **Čo dostanem, keď sa pripojím k sieti / „plug and play“** → **DHCP** (IP, maska, brána, DNS).
> - **Ako sa rieši nedostatok IPv4 adries** → **NAT, CIDR/subnetting, privátne adresy, IPv6**.
> - **NAT** – na čo a ako funguje.
> - **L1/L2 detailne** – protokoly prístupu k médiu: **CSMA/CD, CSMA/CA, Aloha, Token Ring**.
> - **DNS, DHCP, vymenovať well-known porty.**
> - **Ako funguje router.** Štýl: väčšinou príjemná diskusia, navádzajú. Stačí poznať to z materiálov + logicky odvodiť. Kreslenie (OSI, adresy, diagramy) si pochvaľujú.

---

## 1. Základné koncepty, princípy a architektúry

### Čo je počítačová sieť

Skupina počítačov a zariadení prepojených komunikačnými kanálmi, ktoré umožňujú komunikáciu medzi používateľmi a zdieľanie prostriedkov (HW, súbory/dáta, SW).

**Tri základné charakteristiky doručovania:**

- **Delivery** – dáta musia doraziť k správnemu príjemcovi.
- **Accuracy** – dáta musia doraziť nepoškodené.
- **Timeliness** – dáta musia doraziť včas.

**Ideálna vs reálna sieť:** ideálna = transparentná, neobmedzená priepustnosť, žiadne straty/oneskorenie/jitter, zachované poradie, nepoškodené dáta. Reálna sieť má vnútornú štruktúru → obmedzenú priepustnosť, občasné straty, premenlivé oneskorenie/jitter, môže meniť poradie, dáta sa môžu poškodiť.

**Požadované vlastnosti siete:** efektivita (max. využitie priepustnosti), férovosť (fairness), decentralizovaná správa, rýchla konvergencia, multiplexing/demultiplexing, spoľahlivosť, riadenie toku (flow control, ochrana pred zahltením).

### Dva základné prístupy k prepájaniu

| |**Spojované (circuit switching)**|**Nespojované (packet switching)**|
|---|---|---|
|Princíp|zostaví sa okruh (circuit) na celú dobu komunikácie|dáta sa sekajú na **pakety**, posielané samostatne|
|Stav|sieť udržiava stav okruhu|bezstavové (no state)|
|Cesta|pevná na celú dobu|pakety možno smerovať, zlučovať, fragmentovať|
|QoS|ľahká (skoro automatická)|veľmi ťažká (**best-effort**)|
|Príklad|telefónna sieť|**Internet**|

### Sieťové (komunikačné) protokoly

**Protokol** = sada pravidiel definujúcich formát a poradie správ vymieňaných medzi komunikujúcimi entitami a akcie pri ich odosielaní/prijímaní. Definuje:

- **Syntax** – štruktúra/formát dát (poradie).
- **Sémantiku** – význam jednotlivých bitov/polí.
- **Časovanie (timing)** – kedy a ako rýchlo sa dáta posielajú.

Príklady: UDP, TCP, IP, IPv6, SSL/TLS, SNMP, HTTP, FTP, SSH, Aloha, CSMA/CD.

### Štandardizácia

Ciele: kvalita, bezpečnosť, kompatibilita, interoperabilita, prenositeľnosť.

- **de facto** – štandardy prijaté širokým používaním (často od výrobcov).
- **de jure** – legislatívne schválené oficiálnym orgánom. Organizácie: **ISO, ITU-T, ANSI, IEEE, IETF (RFC), IEC**.

---

## 2. Sieťové modely: ISO/OSI a TCP/IP

> [!example] Toto sa pýtajú skoro vždy – vedieť nakresliť a popísať vrstvy.

### ISO/OSI model (7 vrstiev)

Vrstvený model od organizácie ISO na zaistenie kompatibility a interoperability. **Princípy vrstvenia:**

- Každá vrstva má vlastnú funkcionalitu a pridáva riadiace informácie k dátam.
- Vrstva komunikuje len so susedmi: **využíva služby nižšej vrstvy a poskytuje služby vyššej vrstve**.
- Logicky komunikácia prebieha medzi rovnakými vrstvami (peer), fyzicky prechádza všetkými nižšími.
- Zmena v jednej vrstve → adaptujú sa len susedné vrstvy.

|#|Vrstva (SK / EN)|Funkcia|PDU (dátová jednotka)|Príklady|
|---|---|---|---|---|
|7|Aplikačná / Application|služby používateľovi/aplikáciám|dáta / správa|HTTP, SMTP, DNS, FTP|
|6|Prezentačná / Presentation|formát, kódovanie, šifrovanie, kompresia|dáta|TLS, ASCII, JPEG|
|5|Relačná / Session|správa relácií (sessions)|dáta|RPC, NetBIOS|
|4|Transportná / Transport|proces-proces, spoľahlivosť, **porty**|**segment** (TCP) / datagram (UDP)|TCP, UDP|
|3|Sieťová / Network|adresácia (IP), **smerovanie**, fragmentácia|**paket / datagram**|IP, ICMP, ARP|
|2|Linková / Data Link|rámce, MAC adresy, riadenie prístupu k médiu|**rámec (frame)**|Ethernet, Wi-Fi (802.11), PPP|
|1|Fyzická / Physical|prenos bitov ako signálu po médiu|**bit**|RS-232, 802.3 fyzická časť|

> [!tip] Mnemotechnika (zhora nadol): „**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing“.

### TCP/IP model a porovnanie s ISO/OSI

TCP/IP má **4–5 vrstiev**; 7-vrstvový OSI nebol široko prijatý. Mapovanie:

|TCP/IP|≈ ISO/OSI|
|---|---|
|**Application**|7 + 6 + 5 (Aplikačná, Prezentačná, Relačná)|
|**Transport**|4 (Transportná)|
|**Internet/Network**|3 (Sieťová)|
|**Link / Network Access**|2 + 1 (Linková + Fyzická)|

**TCP/IP „hourglass“ (presýpacie hodiny):** úzke hrdlo je vrstva **IP** – nad ňou aj pod ňou je veľká rozmanitosť protokolov, ale všetko prechádza cez jediný spoločný IP. „IP over everything, everything over IP.“

![iso_osi_tcp_ip|444](../claude/img/iso_osi_tcp_ip.png)

**Zapuzdrenie**

![encapsulation](../claude/img/encapsulation.jpeg)

---

## 3. Fyzická vrstva (L1)

**Hlavný cieľ:** preniesť bity (obsah rámcov) medzi odosielateľom a príjemcom – prevedie prúdy bitov na signály šírené médiom.

**Služby:** transformácia bit→signál, riadenie bitovej rýchlosti, bitová synchronizácia (clocking), multiplexing, prepájanie okruhov (circuit switching je funkcia L1; packet switching rieši L2).

**Signály:** dáta (0/1) sú digitálne; signál v médiu môže byť analógový (vyžaduje **moduláciu**) alebo digitálny (vyžaduje **kódovanie**, kvôli synchronizácii).

**Prenosové médiá:**

- **Guided (drôtové):** krútená dvojlinka (twisted pair, LAN do 10 Gbps), koaxiál, **optické vlákno** (chrbticové siete, stovky Gbps).
- **Unguided (bezdrôtové):** rádio, mikrovlny, infračervené – signál sa šíri éterom.

**Multiplexing** (zdieľanie pásma súbežnými kanálmi): pre analóg **FDM/WDM** (frekvenčné/vlnové delenie), pre digitál **TDM** (časové delenie).

---

## 4. Linková vrstva (L2)

Prijíma pakety od L3, zabalí ich do **rámcov (frames)**; v spolupráci s L1 zaisťuje **lokálne doručenie v rámci segmentu (LAN)**. Zaisťuje spoľahlivosť spoja, riadenie toku a **riadenie prístupu k médiu (MAC)**.

**Služby:**

- **Framing** – zapuzdrenie paketov do rámcov.
- **Adresácia** – fyzické **MAC adresy** (zdroj + cieľ).
- **Error Control** – detekcia/oprava chýb pomocou redundancie:
    - **ARQ** (Automatic Repeat reQuest) – detekcia + žiadosť o opakovanie (parita, **CRC**); vhodné pre málo stratové médiá.
    - **FEC** (Forward Error Correction) – detekcia + oprava z redundantných dát (napr. **Hammingov kód**); pre stratové médiá s veľkým oneskorením.
- **Flow Control** – ochrana príjemcu pred zahltením (stop-and-wait, sliding window).
- **MAC** – koordinácia prístupu viacerých zariadení k zdieľanému médiu.

> [!example] Ošlejšek sa pýta detailne na L1/L2 protokoly: CSMA/CD, CSMA/CA, Aloha, Token Ring – vedieť ich rozlíšiť!

### Protokoly prístupu k médiu (MAC)

- **Random-access (náhodný prístup):**
    - **Aloha** – vysielaj kedykoľvek; pri kolízii čakaj náhodnú dobu a opakuj. **Slotted Aloha** – vysielanie len na začiatku časových slotov (vyššia priepustnosť).
    - **CSMA/CD** (Collision Detection) – „počúvaj pred vysielaním“, pri vysielaní **deteguj kolíziu**, preruš a opakuj po náhodnej dobe (backoff). Použitie: **klasický drôtový Ethernet** (half-duplex). V drôte sa dá kolízia detegovať.
    - **CSMA/CA** (Collision Avoidance) – kolíziám sa **predchádza** (napr. RTS/CTS rezervácia, náhodný backoff pred vysielaním). Použitie: **Wi-Fi (802.11)** – v bezdrôte nemožno kolíziu spoľahlivo detegovať (skrytý uzol).
- **Controlled-access (riadený prístup):** rezervácia, **polling**, **token** → **Token Ring / Token Bus** (vysielať smie len držiteľ tokenu; bezkolízne, deterministické oneskorenie).
- **Channelization (multiplexné):** FDMA, TDMA, CDMA.

### L2 siete a zariadenia

- **LAN topológie:** zbernica (bus), kruh, hviezda, strom, mesh.
- **Bridge** – transparentné prepojenie, **oddeľuje kolízne domény** (kolízie ním neprejdú).
- **Switch** ≈ multiportový bridge; prepína rámce podľa **cieľovej MAC adresy**.
- **Backward Learning Algorithm** – switch/bridge sa „učí“ polohu staníc z **odosielacích MAC adries** prichádzajúcich rámcov.
- **Spanning Tree (STP)** – distribuovaný algoritmus; zakáže niektoré porty, aby vznikol strom **bez slučiek (loops)**. Fázy: výber root bridge (najnižšia adresa) → výber root portov (najnižšia cena cesty) → aktivácia/deaktivácia portov.

---

## 5. Sieťová vrstva (L3) – IP

Prijíma segmenty od L4, transformuje ich na **pakety/datagramy**; logicky spája nezávislé LAN do ilúzie jednej WAN; zaisťuje jednoznačnú **adresáciu** a **smerovanie**; v spolupráci s L2 mapuje L3-adresy ↔ MAC adresy.

**Služby L3:** internetworking, packetizing, **fragmentácia** (rieši rôzne MTU – datagram väčší než MTU siete sa rozdelí na fragmenty), adresácia, **address resolution (ARP/RARP)**, **routing**, riadiace správy (**ICMP**), multicast.

### IPv4 adresy

- **32 bitov**, zapisuje sa dekadicky po bajtoch (napr. `192.168.1.10`).
- Adresa sa delí na **sieťovú časť (network)** a **hostiteľskú časť (host/device)** – hranicu určuje **maska podsiete (subnet mask)** / prefix (CIDR, napr. `/24`).
- Typy: **Unicast** (1 rozhranie), **Broadcast** (všetkým na LAN, „all-hosts“), **Multicast** (skupina príjemcov – trieda D `224.0.0.0–239.255.255.255`).
- **Privátne rozsahy** (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

> [!example] „Ako sa rozdelí IPv4 adresa?“ → na **network** časť (ktorá sieť) a **host** časť (ktoré zariadenie v sieti). Maska určuje, koľko bitov je sieťových.

![ipv4_structure](../claude/img/ipv4_structure.png)

### IPv4 datagram – hlavička (dôležité polia)

- **Version, HLEN** (dĺžka hlavičky v 4B slovách kvôli voliteľnému poľu Options).
- **DS/TOS** – trieda pre **QoS** (odlíšenie dôležitých/RT datagramov).
- **Total length** – max. 65535 B.
- **Identification, Flags, Offset** – **fragmentácia**.
- **TTL (Time To Live)** – max. počet hopov; každý router ho **dekrementuje o 1**; pri 0 sa datagram **zahodí** (ochrana proti zacykleniu) + odošle sa ICMP.
- **Protocol** – vyšší protokol (multiplexing): **1 = ICMP, 2 = IGMP, 6 = TCP, 17 = UDP**.
- **Header checksum** – kontrolný súčet **len hlavičky** (prepočítava sa na každom routeri kvôli TTL; dáta kontroluje L4).
- **Source/Destination IP**, **Options**, **Data**.

### Sprievodné protokoly L3

- **ICMP** (RFC 792) – IP je nespoľahlivé (best-effort) bez spätnej väzby; ICMP hlási chyby a stav siete: _Destination unreachable, Time exceeded_ (vypršanie TTL), _Echo request/reply_ (= **ping**).
- **ARP** – mapuje IP → MAC (v rámci LAN). **RARP** opačne.
- **IGMP** – správa členstva v multicast skupinách.

### NAT (Network Address Translation)

> [!example] Ošlejšek: „Na čo je NAT a ako funguje? Ako sa rieši nedostatok IPv4 adries?“

**Účel:** umožní viacerým zariadeniam v privátnej sieti zdieľať jednu (alebo málo) verejnú IPv4 adresu → **šetrí verejné adresy** (jedno z hlavných riešení nedostatku IPv4).

**Princíp:** router prepisuje zdrojovú privátnu IP (a port – PAT/„NAT overload“) na verejnú IP pri odchádzajúcej prevádzke a späť pri prichádzajúcej; udržiava **NAT prekladovú tabuľku** (mapovanie privátna IP:port ↔ verejná IP:port).

**Vedľajší efekt:** poskytuje základnú izoláciu/„firewall“ efekt, ale komplikuje prichádzajúce spojenia (potreba port-forwardingu).

**Riešenia nedostatku IPv4 adries celkovo:** **CIDR + subnetting** (efektívnejšie prideľovanie), **privátne adresy + NAT/PAT**, **DHCP** (dočasné prideľovanie), a definitívne riešenie = **IPv6** (128 bitov).

---

## 6. Smerovanie (Routing)

> [!example] Časté: „Na akej vrstve prebieha smerovanie?“ → **L3 (sieťová)**. „Distance Vector vs Link State + príklad + metrika.“

**Smerovanie** (čes. směrování) = nájdenie cesty v sieti medzi dvoma uzlami, ktorá spĺňa isté obmedzenia (metriku). Faktory: **statické** (topológia) aj **dynamické** (zaťaženie).

**Hop-by-hop princíp:** router nerieši celú cestu, len **jeden krok** – komu paket odovzdať ďalej (niekomu „bližšie“ k cieľu). Ďalší router rozhodne ďalej.

**Matematicky:** graf, kde uzly = routery (IP adresy), hrany = spoje, hodnota hrany = cena. Cieľ = najlacnejšie cesty. Algoritmy: **Bellman-Ford** (do jedného cieľa, O(LN)) a **Dijkstra** (do všetkých cieľov, O(N²)).

**Globálny problém:** globálna znalosť topológie je ťažko dosiahnuteľná a rýchlo zastaráva → lokálny pohľad = **smerovacia tabuľka**. Rozdiel lokálnej/globálnej znalosti vedie k slučkám (black holes) a osciláciám.

**Statické vs dynamické smerovanie:** statické = ručné záznamy (malé/stabilné siete); dynamické (adaptívne) = reaguje na zmeny (centralizované / izolované / **distribuované**).

### Distance Vector vs Link State

| |**Distance Vector (DV)**|**Link State (LS)**|
|---|---|---|
|Algoritmus|**Bellman-Ford**|**Dijkstra**|
|Čo sa vymieňa|celé **smerovacie tabuľky** len **susedom**, periodicky|stav **vlastných spojov** **všetkým** v sieti|
|Heslo|„všetko o sieti len susedom“|„o susedoch všetkým“|
|Znalosť topológie|len vzdialenosti (hop count)|**kompletná mapa siete**|
|Konvergencia|pomalšia, **count-to-infinity**, slučky|rýchlejšia, odolné voči osciláciám|
|Robustnosť|chyba sa šíri sieťou (zmätie ostatných)|chybný router šíri chybu len o svojich spojoch|
|Zložitosť|zmena sa šíri len k susedom|O(nE) správ pri zmene|
|Použitie|**menšie siete**|**veľké siete**|
|Protokol|**RIP**, IGRP, EIGRP|**OSPF**, IS-IS|

**Metriky:** DV zvyčajne **počet hopov (hop count)**; LS **cena** odvodená z **priepustnosti** (prípadne latencia, jitter, bandwidth). → „hop-by-hop metrika vs link-state metrika“.

### Konkrétne protokoly

- **RIP** (Routing Information Protocol) – DV, metrika **hop count**, **∞ = 16** (max. 15 hopov), aktualizácia každých **30 s** cez **UDP**, timeout 180 s, triggered updates. RIPv2 pridáva masku podsiete (VLSM) a autentizáciu, multicast 224.0.0.9. Vhodné pre malé siete.
- **IGRP/EIGRP** (Cisco) – DV, **kompozitná metrika** (bandwidth, delay, reliability, load). EIGRP pridáva loop-free routing (DUAL), VLSM, spoľahlivé doručenie.
- **OSPF** (Open Shortest Path First) – najpoužívanejší LS, metrika **cost = 10⁸/bandwidth**, **bez hop-count**, podpora oblastí (areas), autentizácia, load-balancing po cestách s rovnakou cenou, **Hello pakety** na tvorbu susedstva.
- **BGP-4** (Border Gateway Protocol) – **Path Vector** (posielajú sa celé cesty, nie len ceny) → detekcia slučiek a definícia **politík (policies)**. Medzi autonómnymi systémami, beží **nad TCP (port 179)**, používa CIDR. Správy: OPEN, UPDATE, KEEPALIVE, NOTIFICATION.

### Autonómne systémy (AS)

Rozdelenie Internetu na **autonómne systémy (domény)** kvôli škálovateľnosti (menšie tabuľky, menej výmen). Každý AS má **16bit ASN** (prideľuje ICANN). Typy: Stub, Multihomed, Transit.

- **Interior routing** (vnútri AS) – **IGP**: RIP, OSPF, (E)IGRP, IS-IS.
- **Exterior routing** (medzi AS) – **EGP**: **BGP-4**.

### Ako funguje router (časté!)

Router plní dve úlohy: **(1) routing** – buduje pohľad na topológiu a počíta najlepšie cesty (uloží ich do **forwarding table**), **(2) packet forwarding** – presun paketu z prichádzajúceho (ingress) na odchádzajúce (egress) rozhranie. Pri forwardingu: validácia IP hlavičky, **dekrement TTL** (a zahodenie pri 0 + ICMP), **prepočet checksum**, **route lookup** (longest prefix matching s CIDR), prípadne fragmentácia.

### MPLS (Multiprotocol Label Switching)

Forwarding podľa **návestia (labelu)** pridaného pred paket pri vstupe do MPLS siete; vnútorné routery neskúmajú IP adresu – rýchlejšie fixné vyhľadávanie návestia namiesto longest-prefix. Návestia zodpovedajú cieľovým sieťam; umožňuje traffic engineering.

---

## 7. IPv6 – pokročilé funkcie

> [!example] Často: „IPv4 vs IPv6 adresy, ako vyzerajú, prečo nový protokol.“

### Prečo nový protokol

Hlavný impulz: **vyčerpanie adresného priestoru IPv4**. Ďalej: slabá podpora real-time, žiadna bezpečnosť, autokonfigurácia, mobilita.

### Hlavné vlastnosti

- **Väčší adresný priestor** – **128 bitov** (≈ 3×10³⁸ adries).
- **Jednoduchšia hlavička** – pevných **40 B**, len najnutnejšie informácie; checksum, options a fragmentácia **odstránené** zo základnej hlavičky.
- **Rozšíriteľnosť** – cez **extension headers** (Hop-By-Hop, Routing, Fragment, ESP, AH).
- **Podpora real-time** – Flow Label, priority (Traffic Class).
- **Bezpečnosť** – integrovaný **IPsec** (autentizácia, šifrovanie, integrita).
- **Mobilita** – cez **home agents**.
- **Autokonfigurácia** – stavová aj bezstavová.

### Zápis IPv6 adries

Hexadecimálne, po dvojiciach bajtov oddelených `:`. **Skracovanie:** úvodné nuly v skupine možno vynechať (`0074`→`74`); súvislé skupiny núl možno nahradiť `::` (**ale len raz** v adrese). Beztriedne (CIDR), napr. `FDEC::BBFF:0:FFFF/60`.

![ipv6_structure|452](../claude/img/ipv6_structure.png)

### Typy IPv6 adries

- **Unicast** – jedno rozhranie.
- **Multicast** – skupina (všetkým členom), prefix `ff00::/8`.
- **Anycast** – novinka; skupina príjemcov, ale dáta idú len **najbližšiemu** členovi.
- **Broadcast neexistuje** – nahradený špeciálnymi multicast skupinami (`FF02::1` = všetky uzly na LAN).
- **Link-local** – prefix `FE80::/10`, len pre lokálny spoj.

### Hlavička IPv6 (40 B)

Version, **Traffic Class** (priorita, DS/DSCP), **Flow Label** (20bit, identifikácia toku), Payload length, **Next header** (typ nasledujúcej hlavičky), **Hop limit** (≈ TTL), Source/Destination (128 bit).

### Neighbor Discovery Protocol (NDP)

Náhrada za ARP (z IPv4), súčasť **ICMPv6**. Správy: **RS** (Router Solicitation), **RA** (Router Advertisement), **NS** (Neighbor Solicitation), **NA** (Neighbor Advertisement), **Redirect**. Funkcie: rozlíšenie L2 adries, **DAD** (Duplicate Address Detection), **NUD** (Neighbor Unreachability Detection), autokonfigurácia.

### Autokonfigurácia

- **Stavová (stateful)** – ako DHCP (**DHCPv6**).
- **Bezstavová (stateless)** – uzol si sám vytvorí **link-local adresu** (prefix FE80 + 64bit interface ID z MAC alebo náhodný), overí unikátnosť (DAD), potom z **RA** od routera získa sieťový prefix a zostaví globálnu adresu. Dá sa kombinovať.

### IPv6 – Path MTU Discovery

**Routery v IPv6 nesmú fragmentovať** – len koncové uzly. Príliš veľký datagram router zahodí a pošle ICMPv6 **Packet Too Big**; zdroj postupne zmenšuje veľkosť.

### IPv6 mobilita

**Home Address** (trvalá), **Care-of Address** (v cudzej sieti), **Home Agent (HA)** (router v domácej sieti tuneluje pakety mobilnému uzlu), **Correspondent Node**. Optimalizácia cesty cez **Return Routability Procedure** (uzol preukáže, že vlastní obe adresy).

### IPv6 bezpečnosť – IPsec

**CIA** (Confidentiality, Integrity, Availability) + **AAA** (Authentication, Authorization, Accounting) + nonrepudiation.

- **AH** (Authentication Header) – len **autentizácia + integrita** (ICV), nešifruje, autentizuje celý datagram.
- **ESP** (Encapsulating Security Payload) – **šifrovanie (dôvernosť)** + voliteľne autentizácia; neautentizuje vonkajšiu IP hlavičku.
- **Security Association (SA)** – jednosmerná dohoda (kľúč + mechanizmus); pre plne duplexnú šifrovanú + autentizovanú komunikáciu = **4 SA**. Identifikované **SPI**.
- Režimy: **Transport** (chráni len payload od L4) a **Tunnel** (chráni celý pôvodný IP datagram, pridá novú IP hlavičku).
- Správa kľúčov: **IKEv2**.

> [!warning] IPv6 NIE JE samo osebe bezpečnejšie než IPv4 – v IPv6 je IPsec povinnou súčasťou stacku, v IPv4 sa inštaluje zvlášť, ale mechanizmy sú rovnaké.

### IPv6 QoS – IntServ vs DiffServ

- **IntServ (Integrated Services)** – rezervácia prostriedkov **per-flow** end-to-end (protokol **RSVP**), Admission Control. Nevýhoda: stav vo vnútorných uzloch → zlá škálovateľnosť.
- **DiffServ (Differentiated Services)** – pakety sa **označia triedou (DSCP)** na vstupe do siete, vnútorné uzly len čítajú značku. Bez rezervácií, bez stavu → **dobre škáluje**. Značka v poli **TOS (IPv4) / Traffic Class (IPv6)**.

### Prechod IPv4 → IPv6

- **Dual Stack** – bežia oba zásobníky súčasne (najflexibilnejšie, ale dvojitá spotreba).
- **Tunneling** – IPv6 zapuzdrený do IPv4 (6to4, Teredo, ISATAP).
- **Translators (NAT-PT)** – preklad IPv6 ↔ IPv4 (IPv6-only ↔ IPv4-only uzly).

---

## 8. Transportná vrstva (L4) – TCP a UDP

> [!example] „TCP vs UDP, rozdiely“ – kľúčové slovo, ktoré komisia chce počuť, je **congestion control**! Plus spoľahlivosť a spojovanosť.

Poskytuje **proces-proces** (end-to-end) doručenie; **porty** (16bit, 0–65535) identifikujú aplikáciu. Aplikácia je v sieti jednoznačne daná dvojicou **IP:port**. Služby: packetizing, connection control, adresácia (porty), spoľahlivosť, flow control, error control, **congestion control + QoS**.

**Spojované vs nespojované:**

- Spojované (connection-oriented): najprv sa nadviaže spojenie, pakety sú číslované a potvrdzované.
- Nespojované: pakety bez nadviazania spojenia, nečíslované, môžu sa stratiť/poprehadzovať.

### UDP (User Datagram Protocol)

- **Nespojovaný, nespoľahlivý, best-effort**, minimálny overhead.
- Pridáva k IP len **proces-proces komunikáciu (porty)** a jednoduchú kontrolu chýb (checksum).
- Spoľahlivosť si musí zaistiť aplikácia.
- **Hlavička (8 B):** source port, destination port, length, checksum.
- **Použitie:** DNS, DHCP, TFTP, **real-time prenosy (VoIP, video)**, **multicast**, jednoduché request-reply.

### TCP (Transmission Control Protocol)

- **Spojovaný, plne spoľahlivý**, **byte-stream** orientovaný (UDP pracuje s blokmi).
- Pred komunikáciou **three-way handshake** (SYN → SYN/ACK → ACK).
- Spojenie je rozpoznateľné len na koncových uzloch (routery o ňom nevedia); **plne duplexný**; **piggybacking** (riadiace dáta v opačnom smere); len **point-to-point** (žiadny multicast).
- **Hlavička:** source/destination port, **sequence number** (číslo prvého bajtu dát v segmente), **acknowledgement number** (očakávaný ďalší bajt), header length, **6 control bitov** (SYN, ACK, FIN, RST, PSH, URG), **window size** (flow control), checksum, urgent pointer.
- Spoľahlivosť zaistená opakovaným vysielaním (**ARQ**).

> [!important] **Flow Control vs Congestion Control** (komisia chce počuť rozdiel!)
>
> - **Flow Control** – chráni **príjemcu** pred zahltením; riadené **receiver window (rwnd)** – explicitná spätná väzba od príjemcu.
> - **Congestion Control** – chráni **sieť** pred zahltením; riadené **congestion window (cwnd)** na strane odosielateľa (odhad dostupnej priepustnosti, **AIMD**).
> - Skutočne odoslané množstvo = **min(rwnd, cwnd)**.

### Porovnanie TCP vs UDP

> [!info] Opravené pri preklade
> V českom origináli sú v tejto tabuľke **prehodené hlavičky stĺpcov** (vlastnosti TCP sú pod UDP a naopak). Tu sú správne.

| |**TCP**|**UDP**|
|---|---|---|
|Spojenie|spojované (handshake)|nespojované|
|Spoľahlivosť|plne spoľahlivé (ACK, retransmisia)|nespoľahlivé (best-effort)|
|Poradie|zachované|nezaručené|
|Riadenie toku|áno (rwnd)|nie|
|**Riadenie zahltenia**|**áno (cwnd, AIMD)**|**nie**|
|Orientácia|byte-stream|správy/bloky|
|Overhead/hlavička|veľký (≥20 B)|malý (8 B)|
|Vysielanie|len point-to-point|aj multicast/broadcast|
|Použitie|web (HTTP), e-mail, FTP, SSH|DNS, DHCP, VoIP, video, hry|

---

## 9. Aplikačná vrstva (L7) a praktické protokoly

Poskytuje služby používateľovi; aplikačné protokoly (HTTP, SMTP) sú **súčasťou** aplikácií (web, e-mail), nie samostatné aplikácie. Definujú typy/syntax/sémantiku správ a pravidlá výmeny.

**Modely:** Client-Server (tenký/tučný klient) vs **Peer-to-peer**; **pull** (iniciuje klient) vs **push** (iniciuje server).

### DNS (Domain Name System)

Preklad **doménových mien ↔ IP adresy**. Hierarchický, distribuovaný. Beží prevažne cez **UDP port 53** (väčšie odpovede/zónové prenosy cez TCP). Typy záznamov: A (IPv4), AAAA (IPv6), MX (mail), CNAME, NS, PTR (reverzný).

### DHCP (Dynamic Host Configuration Protocol)

> [!example] „Čo dostanem, keď sa pripojím k sieti / plug and play?“ → **DHCP**.

Automaticky prideľuje stanici: **IP adresu, masku podsiete, predvolenú bránu (gateway), adresy DNS serverov** (prípadne NTP, doménu). Proces **DORA**: Discover → Offer → Request → Ack (cez UDP, porty 67 server / 68 klient).

### Well-known porty (komisia: „vymenuj“)

|Port|Protokol| |Port|Protokol|
|---|---|---|---|---|
|20/21|FTP (dáta/riadenie)| |80|HTTP|
|22|SSH| |110|POP3|
|23|Telnet| |143|IMAP|
|25|SMTP| |179|BGP|
|53|DNS| |443|HTTPS|
|67/68|DHCP (server/klient)| |993/995|IMAPS/POP3S|

### Putovanie správy po vrstvách (enkapsulácia) – príklad e-mailu (SMTP)

1. **L7:** aplikácia (e-mailový klient) vytvorí správu pomocou **SMTP**.
2. **L4:** TCP pridá hlavičku (port 25) → **segment**, nadviaže spojenie, zaistí spoľahlivosť.
3. **L3:** IP pridá hlavičku (zdroj/cieľ IP) → **paket/datagram**, určí smerovanie.
4. **L2:** pridá rámec s MAC adresami → **frame**, rieši lokálne doručenie.
5. **L1:** odošle ako **bity/signál** po médiu.

Na každom routeri: rozbalí sa po L3, rozhodne sa o ďalšom hope (TTL−1, prepočet checksum), znovu sa zabalí. U príjemcu: opačná **dekapsulácia** odspodu nahor. → „peer vrstvy spolu logicky komunikujú, fyzicky to ide cez všetky nižšie“.

---

## 10. Praktické scenáre z praxe (časté otázky komisie)

> [!example] **OŠLEJŠKOVA OBĽÚBENÁ:** „Čo všetko musíš nastaviť na PC okrem IP adresy, aby si sa pripojil k sieti (bez DHCP)?“

**Odpoveď: IP adresa + maska podsiete + predvolená brána (default gateway)** (+ **DNS server** na preklad mien).

- **IP adresa** – jednoznačná identifikácia zariadenia v sieti.
- **Maska podsiete** – určí, ktorá časť IP je sieťová a ktorá hostiteľská → zariadenie spozná, či je cieľ v rovnakej podsieti (priame doručenie), alebo mimo nej (poslať na bránu).
- **Predvolená brána (gateway)** – IP routera, kam sa posiela prevádzka mimo lokálnej podsiete.
- **DNS server** – preklad doménových mien na IP (inak fungujú len číselné adresy).
- **S DHCP** sa toto všetko získa automaticky („plug and play“).

**Ako pripojiť zariadenie k sieti a zabezpečiť ho (Švenda):** fyzické/bezdrôtové pripojenie k L2 → získanie IP konfigurácie (DHCP / ručne IP + maska + brána + DNS) → adresovanie (L3) a smerovanie von cez bránu → **zabezpečenie:** šifrovanie spoja (**TLS/SSL** pre TCP aplikácie, **IPsec** pre sieťovú vrstvu), autentizácia, firewall/NAT, pri Wi-Fi WPA2/WPA3.

**Ako funguje router:** viď sekciu 6 – buduje smerovaciu/forwarding tabuľku (cez routing protokoly), potom forwarduje pakety podľa cieľovej IP (longest prefix match), dekrementuje TTL, prepočítava checksum, prípadne fragmentuje, medzi sieťami prekladá adresy (NAT).

---

## 11. Peer-to-peer (P2P) siete

**Definícia:** distribuované systémy z prepojených uzlov, schopné **samoorganizovať sa** do topológií s cieľom zdieľať prostriedky (obsah, CPU, úložisko, pásmo), odolné voči výpadkom, **bez centrálneho servera/autority**.

### Client-Server vs P2P

| |**Client-Server**|**P2P**|
|---|---|---|
|Rola|klient žiada, server poskytuje|každý peer je **klient aj server**|
|Komunikácia|klienti nekomunikujú priamo|peery komunikujú priamo|
|Škálovateľnosť|obmedzená serverom|**rastie s počtom peerov**|
|Bezpečnosť|centralizovaná (ľahšia)|distribuovaná (ťažšia)|
|Spoľahlivosť|redundantné servery (drahé)|„zadarmo“ – iný peer zastúpi|
|Single point of failure|áno (server)|typicky nie|

**Vlastnosti P2P:** symetrické roly, škálovateľnosť (žiadna all-to-all koordinácia), heterogenita, decentralizácia, dynamickosť, zdieľanie prostriedkov, samoorganizácia.

### Overlay sieť

P2P je **virtuálna (overlay) sieť** položená nad fyzickou (TCP/IP). „Vzdialenosť“ sa meria v **overlay hopoch**; susedia v overlay môžu byť fyzicky ďaleko. Metriky topológie: **Diameter** (najdlhšia vzdialenosť – minimalizovať) a **Average Degree** (počet spojení na peer). Topológie: Random Mesh, Tiered (super-peers), Ordered Lattice.

**Objavenie peerov (peer discovery):** statická konfigurácia, **centralizovaný adresár** (single point of failure), **member propagation** (od jedného známeho peera sa dozviem o ďalších).

### Taxonómia P2P

- **Centralizované P2P** – centrálny server pomáha lokalizovať zdroje, potom komunikácia priamo. Príklad: **Napster, SETI@home, BOINC**. Nevýhody: SPOF, bottleneck, horšia škálovateľnosť.
- **Decentralizované (pure) P2P** – rovné roly, len čiastočný pohľad. Príklad: **Gnutella, FreeNet**. Imúnne voči SPOF, dobre škáluje.
    - **Unstructured** – peer si drží svoje dáta + susedov; vyhľadávanie **floodingom** (žiadna záruka úplnosti/času).
    - **Structured** – dáta umiestnené podľa pravidiel (**DHT**), mapovanie dáta↔peer → záruka nájdenia v **O(log N)**.
- **Hybridné P2P** – bez centrálneho servera, ale silnejšie uzly = **super-peers** plnia serverové roly (Kazaa, Gnutella ultrapeers).

### Routing/lookup v P2P

- **Centralized lookup (Napster)** – jednoduché, O(n) stavu na serveri, SPOF.
- **Flooded queries (Gnutella)** – robustné, ale O(n) správ; obmedzené **TTL**; varianty BFS, Directed BFS, random walk.
- **Routed DHT queries (Chord, CAN, Pastry, Tapestry)** – O(log N).

**Chord (DHT):** konzistentná hašovacia funkcia mapuje uzly (z IP) aj dáta (z kľúča) na **m-bitový identifikátor** v kruhu `0…2ᵐ−1`. Kľúč `k` patrí prvému uzlu v smere hodinových ručičiek (successor). **Finger table** zrýchľuje vyhľadávanie na O(log N). **CAN** = viacrozmerný grid, **Pastry/Tapestry** = mesh.

**Príklady z praxe:** zdieľanie súborov (BitTorrent, eMule), VoIP (Skype historicky), distribuované výpočty (SETI@home, Folding@home), blockchain/kryptomeny, distribuované úložiská.

---

## 12. Ad-hoc a senzorové siete (MANETs, WSN)

### Motivácia

Klasické bezdrôtové siete = **infraštruktúrne** (bunky, base stations, chrbticová sieť – GSM, Wi-Fi AP). Čo keď infraštruktúra nie je / je drahá / nie je čas? (katastrofy, vojenské operácie, odľahlé miesta) → **bezdrôtové ad-hoc siete** (ad-hoc = „na tento účel“).

### Wireless Ad-hoc Network

Kolekcia **autonómnych uzlov** komunikujúcich cez **multihop rádiovú sieť**, decentralizovane. **Každý uzol je host aj router.** Topológia je dynamická, riadenie distribuované.

- **Výhody:** rýchla konštrukcia, žiadne drôty, odolnosť (no SPOF ako base station), spektrálne efektívnejšie.
- **Problémy:** chýba centrálna entita (nutná **samoorganizácia**), obmedzený dosah (multihop), **mobilita** uzlov → **MANET (Mobile Ad-hoc Network)**. Kľúčové výzvy: **MAC** (bez base station) a **smerovanie**.
- **VANETs** – vozidlá ako uzly; pohyb organizovanejší než pri MANET → špecializované protokoly.

### Wireless Sensor Networks (WSN)

Namiesto interakcie s človekom **interakcia s prostredím** – sieť zapustená do prostredia; uzly so senzormi/aktuátormi merajú/ovplyvňujú prostredie a bezdrôtovo komunikujú. (WSAN = + aktuátory.)

- **Aplikácie:** detekcia požiarov, monitoring zvierat (habitat monitoring), precízne poľnohospodárstvo, inteligentné budovy/mosty (monitoring napätia po zemetrasení).
- **HW:** mikrokontrolér (napr. ATmega128), rádiový transceiver, **batéria**, senzory. **SW:** event-driven OS (**TinyOS**).
- **Kľúčové obmedzenie: ENERGIA** (batéria) → protokoly musia byť **energeticky efektívne** (cesty s nízkou spotrebou energie/bit, energy harvesting). Uzly často nemajú globálne unikátnu adresu.

### MANET vs WSN vs P2P

- **MANET vs WSN:** oboje rieši obmedzenú energiu; WSN orientované na dáta/prostredie (data-centric, komunikácia k zbernému uzlu **sink**), často bezadresové; MANET orientované na klasickú komunikáciu medzi uzlami.
- **MANET vs P2P:** oboje samoorganizujúce, decentralizované, dynamické. MANET je skôr **platforma** (L2/L3) pre P2P aplikácie; logické susedstvo v P2P ≠ fyzické v MANET → P2P protokoly nutno prispôsobiť špecifikám MANET.

### MAC v ad-hoc/senzorových sieťach

Cieľ: minimalizovať kolízie + **energetická efektívnosť**. Zdroje plytvania energiou: **kolízie, overhearing** (zachytenie cudzej prevádzky), **idle listening** (zbytočné počúvanie), protocol overhead.

> [!example] Dva zásadné problémy bezdrôtového zdieľaného média:
>
> - **Hidden terminal (skrytý uzol)** – kolízia, pretože dva uzly mimo vzájomného dosahu, ale v dosahu príjemcu, vysielajú súčasne.
> - **Exposed terminal (odhalený uzol)** – uzol zbytočne nevysiela, pretože počuje blízke vysielanie, hoci by jeho prenos inému cieľu neprekážal.

**Triedy MAC protokolov:**

- **Contention-based** – žiadna rezervácia, súperenie o kanál (kolízie nutno riešiť). Bez QoS záruk.
    - **BTMA (Busy Tone)** – oddelený riadiaci kanál s „busy tone“ (zlé využitie pásma).
    - **MACA** (Multiple Access Collision Avoidance) – signalizačné pakety **RTS** (Request to Send) / **CTS** (Clear to Send); RTS/CTS nesú dobu prenosu → okolité uzly si uložia **NAV** (Network Allocation Vector) a mlčia. (Princíp CSMA/CA.)
    - **PCM** – riadenie vysielacieho výkonu kvôli úspore energie.
- **Contention-based s rezerváciou** (MACA/PR) a **so scheduling** (LEACH, TRAMA) – QoS/priority, ohľad na batériu.
- **S-MAC (Sensor-MAC)** – zavádza **listen/sleep cykly** (duty cycle) → šetrí energiu pri nízkej dátovej rýchlosti; uzly synchronizujú rozvrhy cez SYNC pakety.

### Smerovanie v ad-hoc sieťach

- **Proaktívne (table-driven)** – periodická výmena topológie, trasy pripravené vopred.
    - **DSDV** (Destination-Sequenced Distance Vector) – periodická výmena celých tabuliek, sekvenčné čísla proti slučkám.
    - **OLSR** (Optimized Link State Routing) – LS, ale flooding optimalizovaný cez **MPR (MultiPoint Relays)** namiesto plného floodingu.
    - (+) dáta možno poslať kedykoľvek; (−) overhead aj bez prevádzky.
- **Reaktívne (on-demand)** – trasa sa hľadá až pri potrebe.
    - **DSR** (Dynamic Source Routing) – zdroj flooduje **RREQ**, uzly pripisujú svoju identitu, cieľ pošle **RREP** späť; source routing (celá cesta v pakete); route caching.
    - **AODV** (Ad-hoc On-Demand Distance Vector) – ako DSR, ale uzly si pamätajú predchádzajúci hop (next-hop, nie celá cesta) → menší per-packet overhead.
    - (+) malý overhead bez prevádzky; (−) oneskorenie pri hľadaní trasy.

---

## 13. Vysokorýchlostné siete (TCP na sieťach s vysokou kapacitou a latenciou)

> [!info] Téma PA159/PA191 lekcia „Behind Traditional TCP“ – protokoly pre **high-throughput, high-latency** siete (long fat networks, LFN).

### Problém klasického TCP na LFN

Spoje s vysokou kapacitou **a** vysokou latenciou (napr. 10 Gb/s, RTT 100 ms). Veľký **BDP (Bandwidth-Delay Product)** → potreba obrovského okna. Klasické TCP (AIMD) rastie pomaly a jediná strata drasticky zníži cwnd → **terribly slow**, nedosiahne max. priepustnosť. Hodnotenie protokolov: **aggressiveness** (využitie pásma), **responsiveness** (zotavenie zo straty), **fairness** (férový podiel).

### Klasické TCP – congestion control

- **AIMD** (Additive Increase Multiplicative Decrease) – základ.
- **Tahoe** – cwnd+1/RTT bez straty; pri strate cwnd=1, slow start.
- **Reno** – + **fast retransmit** (3 duplicitné ACK → okamžitá retransmisia bez čakania na timeout) + **fast recovery** (ssthresh=cwnd=0,5·cwnd).
- **NewReno** – viac segmentov vo fast retransmit.
- **SACK** (Selective ACK) – retransmisia len stratených paketov.
- **Vegas** – sleduje **RTT**; pri raste RTT (= blížiace sa zahltenie) lineárne znižuje okno (delay-based).

bw = (8 · MSS · ownd)/RTT, kde ownd = min(rwnd, cwnd).

![Priebeh cwnd pri TCP Tahoe a Reno](img/tcp_tahoe_reno.svg)

> [!info] Doplnené pri preklade
> V origináli je tu poznámka „TBD – pridať obrázky s grafmi“. Graf je zjednodušený model podľa pravidiel vyššie: začiatočný ssthresh 16, strata (3 duplicitné ACK) vždy pri cwnd = 20.
>
> - **Slow start:** cwnd sa každé RTT zdvojnásobí, kým nedosiahne ssthresh.
> - **Congestion avoidance:** potom rastie o 1 za RTT.
> - **Po strate** oba nastavia ssthresh na polovicu (10). Tahoe padne na cwnd = 1 a začína znova slow startom, Reno pokračuje od 10. Z toho vzniká „pílovitý“ priebeh AIMD.

### Riešenia (prehľad)

1. **Multi-stream TCP** – jeden tok cez viac TCP spojení (GridFTP, bbftp); pomáha len pri izolovaných stratách, štartuje lineárne.
2. **Ladenie implementácie** – TCP checksum offloading, **zero-copy** (sendfile), **Web100** (inštrumentácia Linux TCP/IP stacku, auto-tuning).
3. **Konzervatívne rozšírenia TCP** (menia len congestion control, väčšinou len odosielateľ):
    - **GridDT** – upravený AIMD.
    - **Scalable TCP** – **MIMD** (Multiplicative Increase Multiplicative Decrease); pri malom okne/vyššej strate prepne na AIMD.
    - **HighSpeed TCP (HSTCP)** – AIMD/MIMD, pre malé okná sa správa ako klasické TCP.
    - **H-TCP, BIC-TCP** (binárne vyhľadávanie cwnd), **CUBIC-TCP** (predvolené v Linuxe, kubická funkcia času od poslednej straty).
4. **TCP s podporou IP vrstvy** (potreba zmeny v sieti):
    - **QuickStart** – IP voľba na rýchly štart (routery schvaľujú počiatočnú rýchlosť).
    - **E-TCP / ECN** (Explicit Congestion Notification) – router nastaví bit pri blížiacom sa zahltení namiesto zahodenia paketu.
    - **FAST TCP** – kombinuje delay (RTT) + ECN + straty; väčšie kroky ďaleko od rovnováhy, menšie blízko (na rozdiel od Vegas s fixnými krokmi).
5. **Prístupy mimo TCP:**
    - **Tsunami, RBUDP** (Reliable Blast UDP) – **out-of-band TCP riadiaci kanál** + **UDP dátový kanál**, NACK namiesto ACK, vysielanie pevnou rýchlosťou; na disk-to-disk prenosy.
    - **XCP** (eXplicit Control Protocol) – **per-paket spätná väzba od routerov** (koľko pridať/ubrať do okna).
    - **SCTP** – multi-stream, **multi-homing** (viac IP na uzol), message-oriented ako UDP, ale spoľahlivé + congestion control ako TCP.
    - **DCCP** – nespoľahlivé (ako UDP) + congestion control.

**Z praxe:** agresívne protokoly sa používajú na **privátnych/dedikovaných okruhoch** (Grid, CESNET, vedecké prenosy dát – iGrid, SC).

---

## 14. Počítačové siete a multimédiá

**Multimédiá** = informácia zložená z viacerých typov médií (text, obraz, audio, video, interakcia) integrovaných dohromady. Po digitalizácii možno aplikovať **kompresiu**: **lossy** (stratová – odstráni redundanciu, napr. JPEG, MPEG) vs **lossless** (bezstratová).

### Charakteristiky médií

- **Text** – inherentne digitálny, malé nároky na pásmo, **bez real-time obmedzení**; pre bezstratovosť TCP, inak UDP.
- **Audio** – vzorkovanie (sampling); toleruje **1–2 % strát** bez veľkej degradácie; interaktívne (telefónia) = **RTI (Real-Time Intolerant)**, vyžaduje prísne medze oneskorenia/jitteru; streaming = **RTT (Real-Time Tolerant)**.
- **Obraz (image)** – statický; veľký → kompresia (často progresívna); **bez real-time obmedzení**.
- **Video** – veľmi vysoké nároky na pásmo; kompresia zmenší veľkosť, ale **zvyšuje latenciu** → komprimované video nevhodné pre prísne real-time; chybové/real-time nároky podobné audiu.

### Klasifikácia médií (sieťový pohľad)

- **Real-time (RT)** vs **Non-real-time (NRT)** (text, obrázky – bez striktných medzí oneskorenia).
- RT ďalej: **Discrete Media (DM)** vs **Continuous Media (CM)** (prúd správ).
- RT-CM ďalej: **delay tolerant** vs **delay intolerant**.

### Požiadavky multimédií na sieť

- **Traffic requirements** (medze real-time parametrov): **delay, jitter, bandwidth, reliability**.
    - **Delay** = doba cesty paketu zdroj→cieľ; **Jitter** = premenlivosť medzipaketového oneskorenia u príjemcu.
    - Zložky oneskorenia: **processing, transmission (vrátane MAC access delay), propagation** (200 m ≈ 1 ms, 20 000 km ≈ 100 ms), **routing/queuing**.
    - Pozn.: **CSMA/CD Ethernet nedáva záruky** na MAC access delay (nedeterminizmus) → Isochronous Ethernet (802.9), QoS.
- **Functional requirements:** **multicast** (jedna kópia dát per spoj – native; alebo virtuálny/aplikačný multicast), **bezpečnosť** (AH/ESP), **mobilita** (≈ IPv6), **session management**:
    - **Session Description** – opis relácie (typy médií, kódovanie, čas) – **SDP**, **SIP**.
    - **Session Announcement** – **SAP**.
    - **Session Identification/Control** – relácia z viacerých prúdov (audio+video), nutno udržať vzťahy.
- **Prenosové protokoly:** **RTP/RTCP** (real-time prenos a kontrola) nad UDP.

**Z praxe (CESNET/FI MU):** SW aj HW riešenia na prenos videa s vysokým rozlíšením, vzdialená spolupráca, **CineGRID** (prenos digitálneho filmu/4K cez vysokorýchlostné siete).

---

## 15. Q&A – reálne otázky komisie a odpovede

> [!note] Zostavené z dotazníka komisie (hárok „Summary“). Číslovanie otázok nemusí sedieť – vybrané sú otázky z oblasti počítačových sietí (skúšajúci Novák, Dohnal, Ošlejšek, Zlatuška, Čeleda, Krhovják, Švenda, Batko).

**Q1 (Novák): Popíš ISO/OSI model, jednotlivé vrstvy, IP protokol, TCP, UDP a ako funguje router.**
A: Viď sekciu 2 (7 vrstiev + funkcie + PDU), sekciu 5 (IP – účel, adresácia, datagram), sekciu 8 (TCP spoľahlivé/spojované vs UDP nespoľahlivé/nespojované) a sekciu 6 (router = routing + forwarding, TTL, longest prefix match). Nakresli OSI tabuľku, ukáž enkapsuláciu.

**Q2 (Novák): Nakresli ISO/OSI, popíš putovanie správy po vrstvách (napr. SMTP). IP účel, IPv4/IPv6 adresy, rozdelenie IPv4 adresy. TCP ciele, rozdiel TCP/UDP.**
A: Enkapsulácia zhora nadol (sekcia 9). IPv4 = 32 bitov, delí sa na **sieťovú a hostiteľskú časť** (maskou); IPv6 = 128 bitov hex. **Pozor – komisia (Matyska) chce pri rozdiele TCP/UDP počuť „congestion control“** (riadenie zahltenia), ktoré má len TCP! (sekcia 8.) Nepleť si šifrovanie: TCP samo nešifruje – to robí TLS/SSL nad ním.

**Q3 (Dohnal / Bühnová): Siete všeobecne – čo to je, popíš vrstvy OSI, smerovanie.**
A: Sieť = zdieľanie prostriedkov + komunikácia (sekcia 1). OSI vrstvy (sekcia 2). Smerovanie na L3, hop-by-hop, DV vs LS (sekcia 6).

**Q4 (Dohnal 2018): ISO OSI, všetky vrstvy. Čo všetko dostanem, keď sa pripojím k sieti?**
A: OSI (sekcia 2). Po pripojení (cez **DHCP**) dostanem **IP adresu, masku podsiete, predvolenú bránu a DNS server** (sekcie 9, 10).

**Q5 (Dohnal 2018): OSI vrstvy, smerovanie, IPv4, UDP, TCP.**
A: Kombinácia sekcií 2, 5, 6, 8. IPv4 datagram (TTL, fragmentácia, protokol), smerovacie protokoly.

**Q6 (Ošlejšek): Ako prebieha smerovanie v sieťach a na akej vrstve? Vysvetli Distance Vector a Link State + príklad. Potom IP: čo je potrebné zadať na PC okrem IP adresy, aby sa správne načítala sieť? Na čo je NAT a ako funguje? Ako sa rieši nedostatok IPv4 adries?**
A: Smerovanie = **L3** (sekcia 6). **DV** (Bellman-Ford, RIP, hop count, count-to-infinity) vs **LS** (Dijkstra, OSPF, kompletná mapa, cena). Okrem IP zadať **masku podsiete + predvolenú bránu** (+ DNS) (sekcia 10). **NAT** prekladá privátnu IP:port ↔ verejnú (sekcia 5). Nedostatok IPv4 rieši **NAT, CIDR/subnetting, privátne adresy, DHCP a IPv6**.

**Q7 (Ošlejšek): OSI model, detailne L1 a L2 vrstva. Protokoly oboch vrstiev. Ako funguje CSMA/CA, CSMA/CD, Aloha, Token Ring?**
A: L1 (prenos bitov, médiá, multiplexing – sekcia 3), L2 (rámce, MAC, error/flow control – sekcia 4). **Aloha** (vysielaj kedykoľvek, kolízia→náhodné čakanie), **CSMA/CD** (počúvaj + deteguj kolíziu, drôtový Ethernet), **CSMA/CA** (predchádzanie kolíziám, Wi-Fi), **Token Ring** (vysiela držiteľ tokenu, bezkolízny) (sekcia 4).

**Q8 (Ošlejšek 2021): Smerovacie algoritmy (Link state vs Distance vector), akou metrikou hodnotia cestu (hop-by-hop vs bandwidth/jitter/latency). Nakresli celý ISO-OSI model. Čo potrebujem nastaviť na pripojenie PC k internetu bez DHCP?**
A: DV vs LS + metriky (sekcia 6: DV=hop count, OSPF cost=10⁸/bandwidth, možno aj jitter/latencia). OSI (sekcia 2). Bez DHCP: **IP, Gateway, Mask** (+ DNS) a vysvetliť funkciu každého (sekcia 10).

**Q9 (Zlatuška 2020): Sieťové zariadenia, OSI, protokoly, médium, UDP/TCP, smerovanie, paket, IP, IP protokoly.**
A: Zariadenia (hub L1, switch/bridge L2, router L3 – sekcie 4, 6), OSI (2), médiá (3), TCP/UDP (8), smerovanie (6), IP datagram a sprievodné protokoly ICMP/ARP/IGMP (5).

**Q10 (Čeleda 2021): DNS, DHCP, TCP, IP, vymenuj well-known porty. Komunikácia cez vrstvy ISO/OSI.**
A: DNS (preklad mien, UDP/53), DHCP (DORA, IP+maska+brána+DNS), TCP/IP (sekcie 8, 5), well-known porty (tabuľka v sekcii 9), enkapsulácia cez vrstvy (sekcia 9).

**Q11 (Krhovják 2021): Doplňujúca otázka k sieťam – „plug and play“.**
A: **DHCP** – automatická konfigurácia (IP, maska, brána, DNS) pri pripojení, bez ručného nastavenia (sekcie 9, 10). V IPv6 navyše **stateless autokonfigurácia** cez NDP/RA (sekcia 7).

**Q12 (Švenda 2021): Ako pripojiť zariadenie k internetu a ako ho zabezpečiť? (tcp, udp, ipsec, smerovanie, adresovanie)**
A: Pripojenie a konfigurácia (sekcia 10), adresovanie (L3) a smerovanie cez bránu (6), zabezpečenie: **TLS/SSL** nad TCP, **IPsec** (AH/ESP) na L3, WPA2/3 pri Wi-Fi, firewall/NAT (sekcie 7, 10).

**Q13 (Batko 2021): Čo je počítačová sieť? Popíš ISO/OSI model, jednotlivé vrstvy, ich funkcionalitu, dátové jednotky a protokoly.**
A: Definícia siete (sekcia 1), OSI tabuľka s **PDU** (bit→rámec→paket→segment→dáta) a protokoly na vrstvách (sekcia 2).

> [!tip] Záverečné tipy ku skúške
>
> - **Kresli** – OSI model, IPv4 adresu s maskou, enkapsuláciu, DV/LS príklad, Chord kruh, RTS/CTS. Komisia to oceňuje a získaš čas.
> - Pri **TCP vs UDP** vždy spomeň **congestion control** a spoľahlivosť.
> - Pri smerovaní povedz **„L3, hop-by-hop“** a rozlíš **DV (Bellman-Ford, RIP) vs LS (Dijkstra, OSPF)**.
> - Maj pripravenú **praktickú odpoveď „IP + maska + brána + DNS“** a **NAT/IPv6** na nedostatok adries.
> - Keď nevieš, hovor všeobecne a nechaj sa naviesť – skúšajúci väčšinou napovedajú.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **Propagation delay „200 m ≈ 1 ms“:** nesedí s druhým údajom v tom istom riadku (20 000 km ≈ 100 ms). Pri rýchlosti signálu asi 200 000 km/s vychádza 1 ms na **200 km**, zrejme preklep.
> - **ASN:** pôvodne 16-bitové čísla, dnes sa prideľujú aj 32-bitové.
> - **IPsec v IPv6:** pôvodne bola podpora povinná, novšie RFC ju iba odporúčajú.
> - **NAT-PT:** tento mechanizmus bol označený za zastaraný, nahradil ho NAT64/DNS64.
> - **Packet switching na L2:** v sekcii 3 to poznámky priraďujú k L2. Prepájanie paketov podľa IP robí L3, na L2 sa prepínajú rámce.
