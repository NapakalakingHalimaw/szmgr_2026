#flashcards/4-pocitacove-siete

# Kartičky: 4 Počítačové siete

Poznámky: [4 Počítačové siete](../4-pocitacove-siete.md)

## Modely a vrstvy

Vymenuj 7 vrstiev ISO/OSI s PDU a príkladom protokolu.
?
**L7 Aplikačná:** dáta (HTTP, SMTP, DNS)
**L6 Prezentačná:** dáta (TLS, JPEG)
**L5 Relačná:** dáta (RPC)
**L4 Transportná:** segment/datagram (TCP, UDP)
**L3 Sieťová:** paket (IP, ICMP)
**L2 Linková:** rámec (Ethernet, Wi-Fi)
**L1 Fyzická:** bit

Ako sa mapuje TCP/IP na ISO/OSI?::Application = 5–7, Transport = 4, Internet = 3, Link = 1–2

Ako putuje e-mail po vrstvách?::SMTP správa, TCP segment (port 25), IP paket, rámec s MAC adresami, bity. U príjemcu opačne (dekapsulácia).

Circuit switching vs. packet switching?::Circuit: vyhradený okruh, stav v sieti, ľahké QoS. Packet: samostatné pakety, best-effort.

Čo definuje protokol?::Syntax, sémantiku a časovanie správ

## L1 a L2

Porovnaj Aloha, CSMA/CD, CSMA/CA a Token Ring.
?
**Aloha:** vysielaj hneď, pri kolízii počkaj náhodný čas
**CSMA/CD:** počúvaj a deteguj kolíziu (drôtový Ethernet)
**CSMA/CA:** kolíziám predchádzaj (Wi-Fi)
**Token Ring:** vysiela len držiteľ tokenu, bez kolízií

Prečo Wi-Fi nepoužíva CSMA/CD?::Kolíziu v bezdrôte nemožno spoľahlivo detegovať, napr. kvôli skrytému uzlu

ARQ vs. FEC?::ARQ chybu zistí a požiada o opakovanie. FEC ju opraví z redundantných dát.

Ako sa switch učí adresy a načo je STP?::Učí sa zo zdrojových MAC adries rámcov. STP vypne porty tak, aby v sieti neboli slučky.

## IP

Ako sa delí IPv4 adresa?::Na sieťovú a hostiteľskú časť, hranicu určuje maska (prefix)

Vymenuj privátne rozsahy IPv4.::10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16

Čo robí pole TTL?::Každý router ho zníži o 1, pri 0 paket zahodí a pošle ICMP. Bráni nekonečnému krúženiu.

ARP, ICMP, IGMP?::ARP mapuje IP na MAC, ICMP hlási chyby a stav (ping), IGMP spravuje multicast skupiny

Ako funguje NAT?::Router prepisuje privátnu IP:port na verejnú a naspäť podľa prekladovej tabuľky

Ako sa rieši nedostatok IPv4 adries?::NAT a privátne adresy, CIDR/subnetting, DHCP, definitívne IPv6

Čo nastaviť na PC bez DHCP a prečo?
?
**IP adresa:** identifikácia zariadenia
**Maska:** určí, či je cieľ v rovnakej podsieti
**Predvolená brána:** kam posielať prevádzku mimo podsiete
**DNS server:** preklad mien

Aké sú hlavné rozdiely IPv6 oproti IPv4?
?
- 128-bitové adresy
- jednoduchšia pevná hlavička 40 B, bez checksumu
- extension headers
- fragmentuje len koncový uzol
- bez broadcastu, pribudol anycast
- bezstavová autokonfigurácia

Čo nahradilo ARP v IPv6?::Neighbor Discovery Protocol (súčasť ICMPv6)

AH vs. ESP?::AH zaisťuje len integritu a autentizáciu. ESP šifruje a voliteľne autentizuje.

Transport vs. tunnel mode v IPsec?::Transport chráni len payload. Tunnel chráni celý pôvodný datagram a pridá novú IP hlavičku.

IntServ vs. DiffServ?::IntServ rezervuje prostriedky pre každý tok (RSVP), zle škáluje. DiffServ značkuje triedy (DSCP), dobre škáluje.

Ako prejsť z IPv4 na IPv6?::Dual stack, tunneling, preklad

## Smerovanie

Distance Vector vs. Link State?
?
**DV:** Bellman-Ford, celú tabuľku posiela susedom, hop count, count-to-infinity, RIP
**LS:** Dijkstra, stav svojich spojov posiela všetkým, kompletná mapa, cena podľa bandwidth, OSPF

Na ktorej vrstve prebieha smerovanie a čo je hop-by-hop?::Na L3. Router rozhoduje len o ďalšom kroku, nie o celej ceste.

Čo urobí router s paketom?::Overí hlavičku, zníži TTL, prepočíta checksum, nájde cestu (longest prefix match) a odošle ho ďalej

Čo je BGP?::Path vector protokol medzi autonómnymi systémami, beží nad TCP (179) a umožňuje politiky

## Transport a aplikácie

TCP vs. UDP?
?
**TCP:** spojované, spoľahlivé, zachováva poradie, flow aj **congestion control**, byte-stream, len point-to-point
**UDP:** nespojované, best-effort, hlavička 8 B, aj multicast (DNS, VoIP)

Flow control vs. congestion control?::Flow control chráni príjemcu (rwnd). Congestion control chráni sieť (cwnd). Posiela sa min(rwnd, cwnd).

Ako vyzerá three-way handshake?::SYN, SYN/ACK, ACK

TCP Tahoe vs. Reno po strate (3 duplicitné ACK)?::Oba znížia ssthresh na polovicu. Tahoe začne od cwnd = 1, Reno pokračuje od polovice (fast recovery).

Prečo je klasické TCP pomalé na dlhých rýchlych linkách?::Veľký bandwidth-delay product potrebuje obrovské okno. AIMD rastie pomaly a strata ho zníži na polovicu.

Aké vylepšenia TCP pre rýchle siete poznáš?::CUBIC, BIC, HSTCP, Scalable TCP, FAST TCP. Mimo TCP: SCTP, XCP, RBUDP.

Čo je DORA a čo pridelí DHCP?::Discover, Offer, Request, Ack. Pridelí IP, masku, bránu a DNS.

Aké porty majú FTP, SSH, SMTP, DNS, HTTP, POP3, IMAP, HTTPS?::20/21, 22, 25, 53, 80, 110, 143, 443

## P2P, ad-hoc, multimédiá

Structured vs. unstructured P2P?::Structured umiestňuje dáta podľa DHT, nájdenie v O(log N). Unstructured hľadá floodingom bez záruky.

Ako funguje Chord?::Uzly aj kľúče sa hašujú do kruhu, kľúč patrí najbližšiemu nasledovníkovi, finger table dáva O(log N)

Hidden vs. exposed terminal?::Hidden: dva uzly sa nepočujú a kolidujú u príjemcu. Exposed: uzol zbytočne mlčí, hoci by nerušil.

Čo je hlavné obmedzenie senzorových sietí?::Energia (batéria), preto listen/sleep cykly a úsporné smerovanie

Proaktívne vs. reaktívne smerovanie v ad-hoc sieťach?::Proaktívne má trasy vopred (DSDV, OLSR). Reaktívne ich hľadá pri potrebe (DSR, AODV).

Aké sú sieťové požiadavky multimédií?::Delay, jitter, bandwidth, reliability. Prenos cez RTP/RTCP nad UDP.
