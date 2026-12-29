#flashcards/dev-1

# Kartičky: DEV 1 Programovanie a softvérový vývoj

Poznámky: [DEV 1 Programovanie a softvérový vývoj](../dev-1-programovanie-a-softverovy-vyvoj.md)

## Nástroje

S čím programátorovi pomáha IDE?::Autocomplete, navigácia, refaktoring, statická analýza, debugger, integrácia s Gitom a testami, scaffolding

Aké skupiny nástrojov potrebuje vývoj veľkého systému?::IDE, Git, build a balíčky, CI/CD, testy, monitoring, kontajnery a orchestrácia, issue tracking

Continuous delivery vs. deployment?::Pri delivery je každá verzia pripravená na nasadenie. Pri deployment sa do produkcie nasadí automaticky.

Ako sa rieši problém s výkonom?::Zmerať (profiler, monitoring, záťažové testy), potom caching, indexy a dopyty, async, škálovanie

Načo je mockovanie?::Nahradí závislosti v unit teste, aby sa testovala len jedna jednotka

## Princípy a architektúry

Čo je softvérová architektúra?::Zásadné rozhodnutia o štruktúre systému: komponenty, ich zodpovednosti, komunikácia a obmedzenia

Rozpíš SOLID.
?
**S** Single Responsibility: jeden dôvod na zmenu
**O** Open/Closed: rozšíriť áno, meniť nie
**L** Liskov: potomok nahradí predka
**I** Interface Segregation: radšej viac malých rozhraní
**D** Dependency Inversion: závisieť od abstrakcií

Čo je dependency injection jednou vetou?::Modul dostáva svoje závislosti zvonku, nevytvára si ich sám

IoC vs. DI vs. DI kontajner?::IoC je princíp obrátenia riadenia, DI jeho realizácia, kontajner závislosti automaticky zostaví a dodá

Singleton, Scoped a Transient v .NET DI?::Jedna inštancia na aplikáciu, jedna na request, nová pri každom vyžiadaní

Monolit vs. mikroslužby?::Monolit: jednoduchý štart, ťažšie škálovanie. Mikroslužby: nezávislé nasadenie a škálovanie, distribuovaná zložitosť.

Čím sa líši vrstvená architektúra od SOA?::SOA je distribuovaná, tvoria ju služby komunikujúce cez sieťové rozhrania

Čo je event-driven architektúra?::Komponenty komunikujú cez udalosti. Voľná väzba a škálovanie, ale ťažšie ladenie.

## Vzory

Ako delíme návrhové vzory (GoF) a uveď príklady?
?
**Tvorivé:** Factory Method, Abstract Factory, Builder, Singleton, Prototype
**Štrukturálne:** Adapter, Facade, Decorator, Proxy, Composite, Bridge
**Správania:** Observer, Strategy, Command, Iterator, State, Template Method

Repository vs. Unit of Work?::Repository abstrahuje prístup k dátam. Unit of Work sleduje zmeny a uloží ich v jednej transakcii.

Prečo mať Repository, keď existuje DbContext?::Abstrakcia nad ORM, dopyty na jednom mieste, ľahšie testovanie

Čo je Facade a kde sa používa?::Jednoduché rozhranie nad viacerými službami, napr. medzi prezentačnou a business vrstvou

Načo je DTO?::Prenáša dáta medzi vrstvami, aby vyššia vrstva nezávisela od entít

Čo je Identity Map?::Jeden riadok DB zodpovedá jednej inštancii entity v pamäti

## Vrstvy a MVC

Tier vs. layer?::Tier je fyzické nasadenie na zariadení, layer je logické rozdelenie kódu

Aké vrstvy má typický informačný systém?::Prezentačná, business, infrastructure/DAL, dátová (databáza)

Aké sú výhody a nevýhody vrstvenej architektúry?
?
**Výhody:** špecializácia tímov, testovateľnosť, vymeniteľnosť vrstvy, oddelenie záujmov
**Nevýhody:** réžia, zmena často prejde všetkými vrstvami, riziko anemického modelu

Čo robí Model, View a Controller?::Model drží dáta a logiku, View ich zobrazuje, Controller prijme vstup, naplní model a vyberie view

Čo všetko rieši controller v ASP.NET Core MVC?::Routing k akcii, autorizáciu, validáciu vstupu, volanie business vrstvy, výber View

MVC vs. MVVM?::MVVM má ViewModel prepojený s View cez data binding, zmeny sa prejavia automaticky

## REST, frontend, backend

Aké sú úrovne Richardsonovho modelu?
?
- L0: jedna metóda, jedna URI
- L1: viac URI (resources)
- L2: viac HTTP metód
- L3: HATEOAS

PUT vs. PATCH?::PUT nahradí celý zdroj, PATCH ho čiastočne upraví

Uveď typický backend stack v .NET a v Jave.::ASP.NET Core s EF Core, Spring Boot s JPA/Hibernate

Uveď technológie pre web, cross-platform a natívny mobil.::Web: React, Angular, Vue. Cross-platform: Flutter, React Native. Natívne: Swift, Kotlin.

Authentication vs. authorization?::Overenie identity vs. určenie prístupových práv

OAuth 2.0 vs. OpenID Connect?::OAuth rieši delegovanú autorizáciu, OIDC nad ním pridáva identitu (SSO)

Z čoho sa skladá JWT?::Header, payload (claims) a signature

Encoding vs. encryption vs. hashing?::Encoding nechráni (Base64), encryption je vratná s kľúčom, hashing je nevratný

## ORM

Čo je ORM a aký problém rieši?::Mapuje objekty na relačné tabuľky, rieši impedance mismatch

Aké sú výhody a nevýhody ORM?::Menej kódu, práca s objektmi, migrácie. Horšia kontrola výkonu a ťažšia optimalizácia.

Ako sa mapuje 1:1, 1:N a M:N?::1:1 cez FK na jednej strane, 1:N kolekcia a FK na strane N, M:N cez spojovaciu tabuľku

Eager, explicit a lazy loading?::Eager načíta súvisiace dáta hneď, explicit na požiadanie, lazy automaticky pri prvom prístupe

Čo je N+1 problém?::Jeden dopyt na zoznam a ďalší na každú položku, typicky pri lazy loadingu. Rieši ho eager loading.

IQueryable vs. IEnumerable v EF Core?::IQueryable sa vyhodnotí v databáze, IEnumerable filtruje v pamäti

Načo sú migrácie?::Verzovaná zmena schémy databázy bez straty dát, dá sa aj vrátiť späť

JPA vs. Hibernate?::JPA je špecifikácia, Hibernate jej implementácia
