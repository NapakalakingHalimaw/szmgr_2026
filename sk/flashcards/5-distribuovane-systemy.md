#flashcards/5-distribuovane-systemy

# Kartičky: 5 Distribuované systémy

Poznámky: [5 Distribuované systémy](../5-distribuovane-systemy.md)

## Základy

Čo je distribuovaný systém?::Uzly prepojené sieťou, ktoré spolupracujú na výpočte alebo zdieľajú zdroje a služby

Čo je middleware?::Abstrakčná vrstva („lepidlo“) medzi distribuovanou aplikáciou a sieťou/OS so spoločnou funkcionalitou

Aké dôvody vedú k distribuovanému systému?::Dostupnosť, kapacita, rýchly vývoj z hotových služieb, interoperabilita

Vymenuj Fallacies of Distributed Computing (čo v skutočnosti neplatí).
?
- sieť je spoľahlivá
- latencia je nulová
- šírka pásma je nekonečná
- sieť je bezpečná
- topológia sa nemení
- existuje jeden administrátor
- prenos nič nestojí
- sieť je homogénna

## Architektúry

Aké sú nevýhody centralizovanej architektúry a ako ich prekonať?::Single point of failure a drahý server. Pomáha replikácia, load balancing a failover.

Aké sú nevýhody distribuovanej architektúry a ako ich prekonať?::Latencia, výpadky, nekonzistencia. Pomáha replikácia, retransmisia, transakcie, eventuálna konzistencia.

Layer vs. tier?::Layer je logická vrstva, môže bežať na jednom stroji. Tier je fyzické nasadenie na samostatný stroj.

Ktorým smerom komunikujú vrstvy vo vrstvenej architektúre?::Jednosmerne zhora nadol, z prezentačnej cez biznis do dátovej

Porovnaj 1-tier, 2-tier a 3-tier.
?
**1-tier (tenký klient):** ľahká údržba, drahý server a SPOF
**2-tier (tučný klient):** lepšie rozloženie záťaže, tesná väzba a nasadzovanie klienta
**3-tier:** lepšia škálovateľnosť a spoľahlivosť, vyššia zložitosť

Čo je SOA a jej hlavné princípy?
?
Aplikácia zložená z nezávislých služieb prepojených cez rozhrania.
Princípy: **loose coupling**, discovery, composition a reusability, statelessness, otvorené štandardy.

Aká je hlavná nevýhoda SOA?::Multiple points of failure. Zmena rozhrania navyše rozbije konzumentov.

Čo je ESB?::Komunikačná zbernica SOA. Rieši smerovanie, transformáciu formátov, konverziu protokolov a orchestráciu.

Čím sa líšia microservices od klasickej SOA?::Malé, samostatne nasaditeľné služby s jednou úlohou, ľahká komunikácia (REST + JSON), continuous delivery

Čo je shared-nothing?::Nezávislé uzly bez zdieľaných zdrojov, dáta rozdelené medzi shardy, preto veľmi dobre škáluje

## Škálovanie a dáta

Vertikálne vs. horizontálne škálovanie?::Vertikálne pridá výkon jednému stroju, má strop. Horizontálne pridá stroje.

Ktoré škálovanie je všeobecne náročnejšie a prečo?::Horizontálne, treba upraviť architektúru, rozdeliť prácu a riešiť konzistenciu

Čo je virtualizácia a načo je?::Oddeľuje OS a aplikácie od hardvéru. Viac VM na jednom stroji, dajú sa presúvať. Základ IaaS.

RAID 0 vs. RAID 1?::RAID 0 je striping, dáva výkon bez redundancie. RAID 1 je mirroring, dáva dostupnosť.

Replikácia vs. sharding?::Replikácia drží rovnaké dáta na viacerých uzloch (dostupnosť, čítanie). Sharding dáta rozdelí (zápis, objem).

Ako funguje master–slave replikácia?::Zapisuje sa na master, čítať možno z replík. Pri výpadku sa replika povýši na master.

Čo je eventuálna konzistencia?::Repliky sa môžu dočasne líšiť, ale nakoniec sa zjednotia

Čo hovorí CAP?::Pri výpadku siete treba voliť medzi konzistenciou a dostupnosťou

Lamport clock vs. vector clock?::Lamport: a→b znamená T(a) < T(b), opačne to neplatí. Vector: a→b práve vtedy, keď VC(a) < VC(b).

## Technológie middleware

Ako prebieha volanie RPC?
?
1. Klient zavolá stub
2. Marshalling argumentov do správy
3. Server urobí unmarshalling a zavolá funkciu
4. Výsledok sa vráti rovnakou cestou späť

Načo je IDL?::Jazyk na opis rozhrania, z ktorého sa generujú stuby pre rôzne jazyky

RPC vs. messaging?::RPC má tesnú väzbu a vyzerá ako lokálne volanie. Messaging je voľne viazaný a typicky asynchrónny.

Queue vs. topic v JMS?::Queue: správu spotrebuje práve jeden príjemca. Topic: publish/subscribe pre viacerých.

Čo je CORBA a ORB?::CORBA je štandard OMG pre distribuované objekty. ORB sprostredkuje volania cez IIOP.

Ako komponent komunikuje s okolím?::Len cez rozhrania provides a requires, závislosti dodá kontajner cez dependency injection

Čo je signatúra komponentu?::Špecifikácia rozhrania: operácie, typy parametrov in/out, výnimky

## Webové služby

Aké časti má WSDL?::Types, Interfaces, Bindings, Services (endpointy)

Z čoho sa skladá správa SOAP?::Envelope, voliteľný Header, povinný Body

Je SOAP transportný protokol?::Nie, je to XML formát správ. Prenáša ho napr. HTTP.

SOAP vs. REST?
?
**SOAP:** formát správ v XML, vlastné operácie, WSDL, WS-Security, necachuje sa
**REST:** architektonický štýl nad HTTP, zdroje ako URL, GET/POST/PUT/DELETE, stateless, cachovateľné, typicky JSON

## Cloud a BigData

IaaS vs. PaaS vs. SaaS?
?
**IaaS:** infraštruktúra (EC2)
**PaaS:** platforma a runtime (App Engine)
**SaaS:** hotová aplikácia (Gmail)
Líšia sa tým, čo spravuje poskytovateľ a čo zákazník.

Aké sú deployment modely cloudu?::Private, community, public, hybrid

GRID vs. cloud?::GRID: dávkové vedecké výpočty a zdieľanie medzi inštitúciami. Cloud: elastické zdroje na požiadanie, platba za využitie.

Čo sú 3 V v BigData?::Volume, Variety, Velocity

Ako funguje MapReduce?::Map vyrobí páry s kľúčom, Shuffle ich zoskupí, Reduce agreguje skupinu s rovnakým kľúčom

Čo sa stane pri výpadku uzla počas MapReduce?::Úloha sa preplánuje na iný uzol, ktorý má repliku dát v HDFS. Výpočet pokračuje.

Batch vs. stream processing?::Batch: ohraničené veľké dáta (Hadoop, Spark). Stream: neohraničené dáta v reálnom čase (Storm, Flink).
