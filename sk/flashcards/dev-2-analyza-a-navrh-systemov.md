#flashcards/dev-2

# Kartičky: DEV 2 Analýza a návrh systémov

Poznámky: [DEV 2 Analýza a návrh systémov](../dev-2-analyza-a-navrh-systemov.md)

## Objektový návrh

Prečo systém dekomponujeme?::Kvôli zložitosti a zmenám požiadaviek. Menšie časti sa lepšie udržiavajú a meria sa ich kvalita.

Aký je rozdiel medzi štruktúrovaným a objektovým prístupom?::Štruktúrovaný oddeľuje funkcie a dáta, objektový ich zapuzdruje do objektov, ktoré si posielajú správy

Kedy nepoužiť dedičnosť?::Keď sa rola objektu môže meniť v čase. Vtedy použiť asociáciu.

Aké pravidlá signatúr vyžaduje Liskov princíp?::Argumenty kontravariantné, návratový typ kovariantný, žiadne nové výnimky

Čo znamená identita v ERD a v class diagrame?::V ERD primárny kľúč, v objektovom svete adresa objektu

## UML

Ako sa delia UML diagramy?
?
**Štrukturálne (statické):** class, object, component, deployment, package
**Behaviorálne (dynamické):** use case, sequence, communication, state machine, activity

Vymenuj vzťahy v class diagrame a ich značenie.
?
- asociácia: čiara
- agregácia: prázdny kosoštvorec
- kompozícia: plný kosoštvorec
- generalizácia: prázdna trojuholníková šípka
- realizácia: čiarkovaná trojuholníková šípka
- závislosť: čiarkovaná šípka

Agregácia vs. kompozícia?::Agregácia: časť existuje aj bez celku a dá sa zdieľať. Kompozícia: časť celok neprežije.

Class diagram vs. ERD?::Class má navyše metódy a priame M:N. ERD opisuje len dáta, M:N rieši väzobnou entitou.

Čo je object diagram?::Snímka konkrétnych inštancií, ich hodnôt a väzieb v jednom okamihu

Aké tri typy aktérov má use case diagram?::Osoby (roly), externé systémy, čas

Include vs. extend?::Include je povinné zahrnutie iného UC. Extend je podmienené rozšírenie v definovanom extension point.

Ako sa špecifikuje jeden use case a prečo skôr textom?::Štruktúrovaným textom alebo sekvenčným diagramom. Text je kratší a UC nemusí byť úplne formálny.

Ako sa v sekvenčnom diagrame značí podmienka, cyklus, vznik a zánik objektu?::Fragmenty alt/opt a loop, správy create a destroy (krížik na lifeline)

Sekvenčný vs. komunikačný diagram?::Rovnaká informácia. Sekvenčný zdôrazňuje čas, komunikačný štruktúru väzieb.

Kedy je stavový diagram deterministický?::Keď z daného stavu pri danej udalosti vedie najviac jeden prechod

Aké sú kategórie prvkov BPMN?::Flow objects (events, activities, gateways), connecting objects, swimlanes, artifacts

Čo je UML alternatíva k BPMN?::Activity diagram

Čo je vyvažovanie modelov?::Priebežné udržiavanie konzistencie v rámci modelu a medzi modelmi

## Požiadavky

Funkčné, nefunkčné a extra-funkčné požiadavky (členenie z poznámok)?::Čo systém robí, technologické obmedzenia, kvalitatívne obmedzenia (výkon, dostupnosť)

Aký formát má user story?::Ako rola chcem cieľ, aby som získal prínos. K tomu akceptačné kritériá (Given–When–Then).

Use case vs. user story?::Use case je detailný scenár s alternatívnymi tokmi. User story je krátka, zameraná na hodnotu a diskusiu.

## Vzory

Čo je návrhový vzor a prečo ho používať?::Osvedčené riešenie opakujúceho sa problému. Dáva udržiavateľnosť, spoločný slovník a rýchlejší návrh.

Vymenuj behavioral vzory GoF.::Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor

Prečo sa Singleton kritizuje?::Globálny stav, porušuje SRP, zle sa testuje. Náhradou je dependency injection.

Adapter vs. Bridge?::Adapter dodatočne mení rozhranie existujúcej triedy. Bridge vopred oddelí abstrakciu od implementácie.

Decorator vs. Proxy vs. Adapter?::Decorator pridáva správanie, Proxy riadi prístup k objektu, Adapter mení rozhranie

State vs. Strategy?::State pozná context a môže sa sám vymeniť. Strategy je algoritmus dodaný zvonku ako parameter.

Ako funguje Observer?::Subjekt drží zoznam pozorovateľov a pri zmene im zavolá update

Analytické vs. návrhové vzory?::Analytické (Fowler) modelujú doménu a požiadavky, napr. Party. Návrhové (GoF) riešia dekompozíciu tried.

## Architektúry

Aké pravidlo platí pre vrstvenú architektúru?::Vrstva N slúži len vrstve N+1 a deleguje na N−1, komunikácia ide jedným smerom

Čím sa líši MVC od vrstvenej architektúry?::MVC je vzor interakcie v prezentačnej vrstve, vrstvená architektúra delí celý systém

Čo je broker, microkernel a pipes & filters?
?
**Broker:** sprostredkuje volania medzi distribuovanými komponentmi (CORBA, ESB)
**Microkernel:** minimálne jadro a plug-iny (VS Code, Eclipse)
**Pipes & filters:** prúd dát cez nezávislé kroky (UNIX rúry)

Aké sú tri typy subdomén v DDD?::Core, supporting, generic

Čo je bounded context?::Hranica, v ktorej platí jeden doménový model a jeho jazyk

Entity vs. Value Object?::Entity má identitu a mení sa. Value Object je nemenný a porovnáva sa hodnotami.

Aké sú pravidlá agregátov?::Chrániť invarianty, malé agregáty, odkazy len cez ID, iné agregáty aktualizovať eventuálne konzistentne

## Komponenty, kontrakty, OCL

Komponent vs. trieda?::Komponent je nasaditeľná black-box jednotka s kontraktmi v runtime prostredí. Trieda je jednotka návrhu v kóde.

Provided vs. required rozhranie a ich notácia?::Provided komponent ponúka (krúžok), required potrebuje (polkrúžok)

Invariant, precondition, postcondition?::Platí vždy, platí pred volaním (povinnosť klienta), platí po vykonaní (záväzok poskytovateľa)

Ako sa menia kontrakty pri dedení?::Invariant a postcondition možno len zosilniť, precondition len zoslabiť

Čo znamenajú self, result a @pre v OCL?::Kontextový objekt, výsledok operácie, hodnota pred vykonaním operácie

Set vs. Bag vs. Sequence v OCL?::Set bez duplicít, Bag s duplicitami, Sequence usporiadaná s duplicitami

Čo robia collect, select, forAll a exists v OCL?::Projekcia hodnôt, výber podľa podmienky, platí pre všetky, platí aspoň pre jeden

Ako zapíšeš v OCL, že let trvá menej než 4 hodiny?::context Flight inv: self.duration < 4
