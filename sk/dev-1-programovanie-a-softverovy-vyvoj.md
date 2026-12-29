# DEV 1 Programovanie a softvérový vývoj

> [!abstract] Zadanie otázky
> **Nástroje a prostredia na softvérový vývoj rozsiahlych systémov. Základné koncepty softvérových architektúr z pohľadu implementácie. Viacvrstvová architektúra moderných informačných systémov, architektúra model-view-controller. Technológie a jazyky vhodné na frontend a backend vývoj. Perzistencia, ORM. Príklady z praxe pre všetko vyššie uvedené.** _(PA165 || PV179, voľba Programovanie, SA200)_

> [!tip] Ako na to pred komisiou (zhrnutie z reálnych skúšaní)
>
> - Komisia chce **základy + porozumenie + príklady z praxe**, nie hĺbku do najmenších detailov.
> - Veľmi často: _„vyber si jednu architektúru / jeden vzor a popíš ho“_. Stačí vedieť **hovoriť všeobecne, výhody/nevýhody a ako to spolu komunikuje**.
> - Pri MVC chcú **čo s čím komunikuje**, pri vrstvenej architektúre **že vrstvy komunikujú jednosmerne** a **špecializáciu tímov**.
> - Pri ORM/perzistencii: **princíp, výhody, mapovanie vzťahov (1:1, 1:N, M:N), lazy loading**.
> - Neboj sa nakresliť obrázok (vrstvy, MVC trojuholník). Keď sa zasekneš, navádzajú ťa.

## 1. Nástroje a prostredia na vývoj rozsiahlych systémov

Cieľom nástrojov je zvládnuť **zložitosť, veľkosť tímu a tempo zmien** veľkého systému. Patria sem:

### 1.1 IDE (Integrated Development Environment)

> [!quote] Reálna otázka (Bühnová, SWE1)
> Chce počuť **nejaké nástroje na vývoj (IDE, Git, …)**, viac sa dopytuje na IDE – _z praxe, s čím programátorovi pomáha, ako využívame jeho schopnosti_.

IDE = integrované vývojové prostredie, ktoré združuje editor, kompilátor/build, debugger a ďalšie nástroje. Čo programátorovi reálne uľahčuje:

- **Syntax highlighting** a **IntelliSense / autocomplete** (našepkávanie API, parametrov).
- **Navigácia v kóde** – go to definition, find usages, refaktoring (premenovanie, extrakcia metódy).
- **Statická analýza a linting** – upozornenie na chyby ešte pred spustením.
- **Integrovaný debugger** – breakpointy, krokovanie, watch premenných.
- **Integrácia s VCS, testy, package managerom, kontajnermi**.
- **Generovanie kódu** (scaffolding) – napr. v ASP.NET vygeneruje controllery/views.

Príklady: **Visual Studio / VS Code / Rider** (.NET, C#), **IntelliJ IDEA / Eclipse** (Java), **PyCharm** (Python).

### 1.2 Verziovanie (VCS) – Git

- Distribuovaný systém správy verzií; sleduje históriu, umožňuje vetvenie (branch), zlučovanie (merge), spoluprácu v tíme.
- **Code review** cez pull/merge requesty (GitHub, GitLab, Bitbucket).
- Branching stratégie: Git Flow, trunk-based development.

### 1.3 Build systémy a správa závislostí

- **NuGet** (.NET), **Maven/Gradle** (Java), **npm/yarn/pnpm** (JS), **pip/poetry** (Python).
- Zostavenie, riešenie tranzitívnych závislostí, verziovanie knižníc.

### 1.4 CI/CD (Continuous Integration / Delivery / Deployment)

- Automatický build + testy pri každom commite (GitHub Actions, GitLab CI, Jenkins).
- Automatizované nasadenie do prostredí (dev/staging/prod).
- Znižuje riziko integrácie pri veľkom tíme.

### 1.5 Testovanie

- Frameworky: **xUnit / NUnit / MSTest** (.NET), **JUnit** (Java), **Jest** (JS).
- Mockovacie knižnice: **NSubstitute / Moq** (.NET), **Mockito** (Java) – izolácia závislostí v unit testoch.
- Druhy: jednotkové, integračné, end-to-end, akceptačné.

### 1.6 Ladenie výkonu a monitoring

> [!quote] Reálna otázka (Bühnová, SWE1)
> Prechod na **performance** – ako sa _monitoruje, testuje, ako riešime performance issues z hľadiska softvéru_.

- **Profilery** (CPU, pamäť) – nájdu „hot path“, úniky pamäte.
- **Logovanie** (Serilog, log4j), **APM / monitoring** (Application Insights, Prometheus + Grafana, OpenTelemetry).
- **Záťažové / výkonnostné testy** (k6, JMeter).
- Typické riešenie výkonu: caching, optimalizácia DB dopytov a indexov, asynchrónne spracovanie, škálovanie (horizontálne/vertikálne).

### 1.7 Infraštruktúra pre veľké systémy

- **Kontajnerizácia** (Docker) – izolácia, reprodukovateľnosť prostredia.
- **Orchestrácia** (Kubernetes) – škálovanie, self-healing, rolling updates.
- **Cloud** (Azure, AWS, GCP), **IaC** (Terraform).
- **Issue tracking / project management** (Jira, Azure DevOps).

---

## 2. Základné koncepty softvérových architektúr (z pohľadu implementácie)

**Softvérová architektúra** = množina zásadných rozhodnutí o štruktúre systému: aké sú komponenty, aké sú ich zodpovednosti, ako spolu komunikujú a aké pravidlá/obmedzenia platia. Mení sa ťažko, preto sa rozhoduje skoro.

### 2.1 Kľúčové princípy

- **Separation of Concerns (SoC)** – každá časť rieši jednu vec.
- **High Cohesion & Low Coupling** – vnútri komponentu silná súvislosť, medzi komponentmi slabá závislosť. (Explicitne spomínané v PV179 pri návrhu služieb.)
- **Modularita, zapuzdrenie, abstrakcia** – komunikácia cez rozhrania, nie cez detaily.
- **DRY** (Don't Repeat Yourself), **KISS**, **YAGNI**.

### 2.2 SOLID

|Princíp|Význam|
|---|---|
|**S** – Single Responsibility|Trieda má jediný dôvod na zmenu.|
|**O** – Open/Closed|Otvorená pre rozšírenie, uzavretá pre modifikáciu.|
|**L** – Liskov Substitution|Potomka možno použiť namiesto predka bez porušenia správania.|
|**I** – Interface Segregation|Radšej viac malých rozhraní než jedno veľké.|
|**D** – Dependency Inversion|Vyššie moduly nezávisia od nižších, oba závisia od **abstrakcií**.|

> [!note] Dependency Inversion (PV179)
> High-level trieda nemá volať `new` na low-level objekty a starať sa o ich životnosť – **má ich dostať zvonku**.

### 2.3 IoC, DI a DI kontajner

- **Inversion of Control (IoC)** – „pattern“, ako implementovať Dependency Inversion; obracia riadenie toku/vytváranie objektov. Varianty: Flow Inversion, **Creation Inversion** (Factory, Service Locator, Dependency Injection…).
- **Dependency Injection (DI)** – vezmem všetky závislosti modulu, vytvorím konkrétne objekty a odovzdám ich inštancii modulu **zvonku**.
    - **Constructor Injection** (preferované) a **Setter Injection**.
- **DI Container** – jednoduchá realizácia DI; nakonfigurujem závislosti a kontajner ich (rekurzívne) vyrieši. V .NET vstavaný `IServiceCollection` (lifetimes: Singleton, Scoped, Transient).

### 2.4 Architektonické štýly (prehľad)

|Štýl|Charakteristika|Výhody|Nevýhody|
|---|---|---|---|
|**Monolit**|Všetko v jednom nasadenom celku|Jednoduchý vývoj/nasadenie na začiatku|Zle škáluje, ťažká údržba vo veľkom|
|**Vrstvená (layered)**|Horizontálne rozdelenie podľa zodpovedností|Špecializácia tímov, testovateľnosť, výmena vrstiev|Réžia, „prestupovanie“ vrstvami|
|**Klient–server**|Klient žiada, server poskytuje|Centralizovaná logika/dáta|Server = úzke hrdlo / SPOF|
|**SOA**|Systém zložený z **voľne viazaných služieb** s rozhraniami|Znovupoužiteľnosť, integrácia heterogénnych systémov|Komplexita, latencia|
|**Mikroslužby**|Veľa malých, nezávisle nasaditeľných služieb|Nezávislé škálovanie a nasadenie, polyglot|Distribuovaná zložitosť, eventuálna konzistencia|
|**Event-driven**|Komunikácia cez udalosti/správy|Voľné viazanie, škálovateľnosť|Náročné ladenie, sledovanie toku|

> [!quote] Reálne otázky (DEV1/DEV2 – architektúry)
>
> - _Batko:_ monolit → vrstvená architektúra (chce **špecializáciu tímov** + komunikáciu **jednosmerne**) → **SOA** (chce počuť, že je **distribuovaná**), rozdiel vrstvená vs SOA.
> - _Lexa:_ modely SW systémov – **klient–server, viacvrstvová, mikroslužby**; stačí všeobecne popísať výhody/nevýhody.
> - _Dohnal/Ošlejšek:_ **softvérové architektúry a návrhové vzory, príklad na každý typ**.

### 2.5 Návrhové vzory (design patterns)

Znovupoužiteľné riešenia opakujúcich sa problémov. Delenie (GoF):

- **Tvorivé (creational; čes. tvořivé, slov. aj vytváracie):** Factory Method, Abstract Factory, Builder, **Singleton**, Prototype.
- **Štrukturálne (structural):** Adapter, **Facade**, Decorator, Proxy, Composite, Bridge.
- **Správania (behavioral):** **Observer**, **Strategy**, Command, Iterator, State, Template Method.

Vzory **z PV179** (vedieť vymenovať a vysvetliť):

- **Repository** – abstrakcia nad prístupom k dátam (CRUD na jednom mieste, nezávislosť od ORM).
- **Unit of Work** – sleduje zmeny entít v rámci transakcie, na konci `Commit`.
- **Query Object** – reprezentuje dopyt (filter, zoradenie, stránkovanie) ako objekt.
- **DTO (Data Transfer Object)** – prenos dát medzi vrstvami.
- **Facade** – jednoduché rozhranie nad viacerými službami.
- **Identity Map** – jeden riadok DB = jedna inštancia entity v pamäti.
- **Interceptor / Filter** – logika pred/po akcii (logovanie, autorizácia).

> [!quote] Reálna otázka (Jakubíček/Rambousek/Macák, DEV1/DEV2)
> _„Čo sú návrhové vzory, prečo ich používať, ako ich delíme, vyber si dva a popíš + príklady použitia v praxi.“_ + UML: **štrukturálne vs behaviorálne** diagramy.

---

## 3. Viacvrstvová architektúra moderných informačných systémov

Najčastejšia architektúra podnikových IS. Pozor na rozdiel:

- **Tier (vrstva fyzická / nasadzovacia)** – beží na samostatnom zariadení (klient / aplikačný server / DB server). → **3-tier**.
- **Layer (vrstva logická)** – logické rozdelenie kódu. Viac layers môže bežať v jednom tier.

### 3.1 Klasické 3 (–4) vrstvy

```
┌─────────────────────────────┐
│  Prezentačná vrstva          │  UI: MVC/Web API, Razor/React/Flutter
├─────────────────────────────┤
│  Vrstva business logiky      │  Services, Façades, DTO, Query objects
├─────────────────────────────┤
│  Infrastructure / DAL        │  Repository, Unit of Work
├─────────────────────────────┤
│  Dátová vrstva / Databáza    │  ORM → SQL
└─────────────────────────────┘
        závislosti smerujú LEN NADOL (jednosmerne)
```

> [!quote] Reálna odpoveď, ktorú komisia ocenila (Macák, SWE1/DEV1)
> 4-vrstvová architektúra: **DAL → Infrastructure → Business → Presentation**. Vrstvy komunikujú jednosmerne.

> [!important] Čo komisia chce počuť
>
> - **Vrstvy komunikujú len jedným smerom** (vyššia volá nižšiu, nikdy naopak). PV292 (Flutter) to formuluje ako _„Never reverse usage (imports) direction“_.
> - **Výhody:** špecializácia tímov (každý tím jedna vrstva), oddelenie záujmov, testovateľnosť, **vymeniteľnosť vrstvy** (napr. zmena UI alebo DB bez zásahu do zvyšku).
> - **Nevýhody:** výkonová réžia, riziko „anemického“ modelu, prestupovanie zmien cez všetky vrstvy.

### 3.2 Čo ktorá vrstva robí (podľa PV179 referenčnej architektúry)

**Dátová vrstva (DAL):**

- Vlastná implementácia DAL: trieda zapuzdrujúca prístup k DB (Select/Insert/Update/Delete cez `SqlConnection`/`SqlCommand`) → plná kontrola, ale veľa práce.
- Typicky namiesto toho **ORM** (EF Core) + vzory **Repository**, **Unit of Work**, **Query**.

**Business vrstva:**

- **Services** – aplikačná logika, dekomponovaná podľa Single Responsibility (High Cohesion, Low Coupling).
- **Façades** – jednoduché rozhranie pre prezentačnú vrstvu, kombinujú viac služieb; fasád je výrazne menej než služieb.
- **DTO + mapovanie** – aby vrstva nad business nebola závislá od entít (typicky 1 DTO = 1 use case; jedna entita sa mapuje na viac DTO). Mapovacie knižnice: **Mapster**, AutoMapper.

**Prezentačná vrstva:**

- **Web API** (HTTP služby, REST) alebo **MVC** (viď ďalej). Vracia dáta ako JSON/XML + HTTP status code.

---

## 4. Architektúra Model–View–Controller (MVC)

MVC rozdeľuje prezentačnú vrstvu na tri zodpovednosti:

- **Model** – dáta + (často) doménová/aplikačná logika; to, čo sa zobrazuje.
- **View** – prezentácia (HTML), vykreslí model používateľovi.
- **Controller** – prijme vstup používateľa, rozhodne, čo sa stane, naplní model a vyberie view.

![mvc|650](../claude/img/mvc.png)

### 4.1 Tok v ASP.NET Core MVC (podľa PV179)

```
Používateľ → (interakcia s UI)
   → Routing k príslušnej akcii controllera
       → overia sa práva a validita vstupných dát
       → akcia sa vykoná (zavolá business vrstvu)
       → vyberie View a odovzdá mu Model
   → Používateľ vidí novú stránku
```

> [!quote] Reálna otázka (Bühnová, DEV1)
> _„Vyber MVC, nakresli a vysvetli, čo s čím komunikuje.“_ – chce **trojuholník Controller ↔ Model ↔ View** a rolu každej časti. _(Macák, SWE1):_ detailnejšie **rola controllera** (autorizácia, routing), porovnanie s **MVVM** (hlavne **data binding**).

### 4.3 Príbuzné vzory

- **MVVM (Model–View–ViewModel):** medzi View a Model stojí ViewModel; kľúč je **data binding** (View sa automaticky aktualizuje pri zmene ViewModelu). Typické pre WPF, Blazor, DotVVM, mobilné UI.
- **MVP (Model–View–Presenter):** Presenter riadi View cez rozhranie; časté pri desktop/Android.

### 4.4 Web API a REST

- Web API = jednoúčelové HTTP služby, jednoduchá konfigurácia, **REST**.
- **Richardsonov model zrelosti REST:**
    - Level 0 – 1 HTTP metóda, 1 URI;
    - Level 1 – 1 metóda, n URI (resources);
    - Level 2 – viac HTTP metód, n URI;
    - Level 3 – + content negotiation a **HATEOAS**.
- **HTTP metódy:** GET (read), POST (create), PUT (replace), PATCH (update), DELETE.
- **HTTP status kódy:** 200 OK, 201 Created, 400 Bad Request, 403 Forbidden, 404 Not Found…

---

## 5. Technológie a jazyky pre frontend a backend

### 5.1 Backend

|Platforma|Jazyk|Hlavný framework|ORM|
|---|---|---|---|
|**.NET** (PV179)|C#|ASP.NET Core (MVC, Web API, Blazor)|Entity Framework Core|
|**JVM** (PA165)|Java|Spring Boot / Jakarta EE|JPA / Hibernate|
|**Node.js**|JS/TS|Express, NestJS|Prisma, TypeORM|
|**Python**|Python|Django, FastAPI, Flask|Django ORM, SQLAlchemy|
|Ďalšie|PHP, Go, Ruby|Laravel, Gin, Rails|Eloquent, GORM, ActiveRecord|

Backend rieši: business logiku, perzistenciu, API (REST/GraphQL/gRPC), autentizáciu a autorizáciu, integrácie.

**Autentizácia / autorizácia (PV179 – Identity):**

- **Authentication** = overenie identity; **Authorization** = určenie prístupových práv.
- **ASP.NET Identity** – správa účtov, RBAC, claims.
- **OAuth 2.0** – štandard pre **delegovanú autorizáciu** (používateľ nezdieľa heslo s aplikáciou); grant types/flows (Authorization Code, Client Credentials, Resource Owner Password…).
- **OpenID Connect (OIDC)** – identitná vrstva nad OAuth 2.0, umožňuje **SSO**; discovery endpoint `/.well-known/openid-configuration`.
- **JWT (JSON Web Token)** – self-contained, digitálne podpísaný; 3 časti (header.payload.signature); claims `iss`, `aud`, `sub`, `exp`, `iat`, `scope`…
- **Roles vs Claims vs Policies:** role = skupina oprávnení; claims = vlastnosti používateľa (flexibilnejšie); policies = pravidlá na povolenie/zamietnutie.
- **Ukladanie hesiel:** nikdy nie v kóde/plaintexte → **hashovanie** (jednosmerné, overenie porovnaním hashov), 2FA. _„Don't roll your own crypto.“_ Rozdiel **encoding (Base64 – bez bezpečnosti) vs encryption (vratná s kľúčom) vs hashing (nevratné)**.

### 5.2 Frontend

- **Základ webu:** HTML (štruktúra), CSS (vzhľad), JavaScript (správanie). _(PV179 priamo odkazuje na w3schools ako self-study.)_
- **SPA frameworky:** React, Angular, Vue (komponenty, virtuálny DOM, reaktivita).
- **Fullstack frameworky:** Next.js, Nuxt.js, SvelteKit
- **Cross-platform / mobil:** **Flutter** (PV292), React Native, .NET MAUI.
- **Natívny mobil:** Swift (iOS), Kotlin (Android)

> [!quote] Reálna otázka (Macák, SWE1)
> Začína sa **platformami a ich špecifikami** → konkrétne **frameworky a jazyky** → MVC → MVVM (data binding) → 4-vrstvová architektúra → perzistencia + ORM. _(Batko, DEV4):_ čím sa líši UI pre **telefón / web / desktop** – telefón má **dotyk namiesto myši** a prístup ku **kamere/polohe**.

---

## 6. Perzistencia a ORM

### 6.1 Perzistencia

**Perzistencia** = trvalé uchovanie dát (prežijú beh aplikácie), typicky v databáze. Dátová vrstva ju zapuzdruje, aby zvyšok aplikácie nezávisel od konkrétneho úložiska.

### 6.2 ORM (Object-Relational Mapping)

Technika prevodu dát medzi **objektovým** svetom (triedy, dedičnosť, referencie) a **relačným** svetom (tabuľky, riadky, cudzie kľúče) – rieši tzv. **impedance mismatch**.

|Výhody|Nevýhody|
|---|---|
|Výrazne menej kódu v DAL|Pozor na cenu/výkon dopytov|
|Práca s objektmi namiesto SQL|Ťažšia manuálna optimalizácia|
|Change tracking, migrácie|Obmedzená funkcionalita oproti raw SQL|

Príklady ORM: **Entity Framework Core**, NHibernate (.NET); **Hibernate / JPA** (Java); SQLAlchemy (Python). **Micro ORM** (Dapper, PetaPoco) – rýchlejšie, jednoduchšie, obmedzená funkcionalita, bližšie k raw SQL.

**Migrácie** – aktualizácia schémy DB **bez straty dát**; každá migrácia vie, ako sa dostať na novú aj späť na predchádzajúcu verziu (`add-migration`, `update-database`). **Seedovanie** dát cez `OnModelCreating`.

### 6.4 Dopytovanie

- **SQL** – databázovo závislé, bez kontroly kompilátorom.
- **LINQ to Entities** – IntelliSense, kontrola kompilátorom (preferované).
- **Vyhodnotenie dopytu:**
    - **na serveri** – filtrovanie v DB, `IQueryable` (dáta nie sú v pamäti),
    - **na klientovi** – filtrovanie v pamäti, `IEnumerable`.
- Operácie: `ToList/First/Find` (select), `Add/AddRange` (insert), `Update` (update), `Remove` (delete).

### 6.5 Vzťahy a načítanie (obľúbené u komisie)

> [!quote] Reálna otázka (Macák, SWE1)
> Perzistencia a ORM – **výhody, princíp**, detaily k **mapovaniu M:N a 1:1**, snaží sa vytiahnuť aj **lazy loading**.

**Mapovanie vzťahov:**

- **1:1** – jedna entita má referenciu na druhú; FK na jednej strane (často zdieľaný PK).
- **1:N** – jedna entita má kolekciu (`List<B>`), druhá referenciu + FK.
- **M:N** – cez **spojovaciu (join) tabuľku**; EF Core ju vie aj implicitne, klasicky sa modeluje explicitnou spojovacou entitou s dvoma FK.

**Načítanie navigation properties:**

- **Eager Loading** – vráti `A` rovno aj s `B` (`Include`).
- **Explicit Loading** – `B` sa dotiahne explicitne (`Load`).
- **Lazy Loading** – `B` sa načíta automaticky pri prvom prístupe (`virtual` + proxy); pozor na **N+1 problém**.

### 6.6 Transakcie a ACID (rýchlo)

- **Transakcia** = atomická skupina operácií; **ACID**: Atomicity, Consistency, Isolation, Durability.
- EF Core: `SaveChanges` beží v jednej transakcii; možno aj explicitne.

### 6.7 Java variant (PA165 – všeobecná znalosť)

- **JPA** = špecifikácia; **Hibernate** = najčastejšia implementácia.
- `EntityManager` ≈ `DbContext`; anotácie `@Entity`, `@Id`, `@OneToMany`, `@ManyToMany`, `@JoinColumn`.
- Dopyty: JPQL / Criteria API; Spring Data repozitáre (`JpaRepository`) ≈ Repository pattern.

---

## 7. Príklad z praxe – prepojenie všetkého

E-shop ako viacvrstvová webová aplikácia:

1. **Frontend (prezentačná vrstva):** React/Flutter/MVC View zobrazí katalóg. Používateľ klikne „Kúpiť“.
2. **MVC Controller / Web API** prijme HTTP POST, overí autorizáciu (`[Authorize]`, JWT/Identity), zvaliduje vstup (`ModelState`), namapuje request na **DTO**.
3. **Business vrstva (Service / Façade)** spočíta cenu, overí sklad, zaznamená objednávku – volá DAL.
4. **DAL (Repository + Unit of Work)** cez **EF Core** vytvorí entitu objednávky, EF ju preloží do SQL a v jednej **transakcii** uloží do DB.
5. **Perzistencia:** dáta trvalo v relačnej DB; vzťah Objednávka–Položky (1:N), Produkt–Kategória (M:N).
6. **Nástroje okolo:** kód v Gite, IDE s debuggerom, CI/CD nasadí kontajner do Kubernetes, monitoring sleduje výkon, profiler nájde pomalý dopyt → pridá sa index.

---

## Q&A – čo sa komisia reálne pýtala (a odpovede)

> [!note] Pozn.
> Otázky sú z reálnych zápisov (okruh **SWE / DEV – Programovanie a softvérový vývoj** a susedné architektonické otázky). Číslovanie okruhov sa medzi rokmi mení, sústreď sa na obsah.

**Q1 (Bühnová): Programovanie a SW vývoj – aké poznáš nástroje na vývoj? IDE – s čím pomáha programátorovi? Ako sa monitoruje/testuje výkon a riešia performance issues?**
A: Nástroje = IDE, Git, build/package manager (NuGet/Maven/npm), CI/CD, testovacie a mockovacie frameworky, profilery, monitoring, Docker/K8s. IDE pomáha: IntelliSense, navigácia, refaktoring, debugger, statická analýza, scaffolding. Výkon: profiling (CPU/pamäť), logovanie + APM (App Insights, Prometheus), záťažové testy (k6/JMeter); riešenie = caching, optimalizácia dopytov/indexov, async, škálovanie.

**Q2 (Macák): Platformy a ich špecifiká → frameworky a jazyky → MVC (rola controllera) → MVVM (data binding) → 4-vrstvová architektúra → perzistencia + ORM (M:N, 1:1, lazy loading).**
A: Platformy (web, desktop, mobil) majú rôzne UI a obmedzenia; FE jazyky/frameworky (HTML/CSS/JS, React/Angular/Flutter), BE (.NET/C#, Java/Spring). MVC: Controller rieši routing, autorizáciu, validáciu, naplní Model a vyberie View. MVVM pridáva ViewModel + **data binding**. 4 vrstvy: DAL → Infrastructure → Business → Presentation, jednosmerné závislosti. ORM mapuje objekty na tabuľky; 1:1 (zdieľaný/jeden FK), M:N (join tabuľka), **lazy loading** = navigation property sa načíta až pri prístupe (pozor na N+1).

**Q3 (Bühnová): Architektonické a návrhové vzory – vyber MVC, nakresli a vysvetli; nakresli SOA a vysvetli rozhrania; vymenuj návrhové vzory a ako ich delíme.**
A: MVC trojuholník (Controller prijme vstup → Model → View vykreslí). SOA = voľne viazané služby komunikujúce cez definované rozhrania (napr. REST/SOAP API, WSDL kontrakt). Vzory: tvorivé (Factory, Singleton, Builder), štrukturálne (Facade, Adapter, Decorator), behaviorálne (Observer, Strategy, Command).

**Q4 (Dohnal / Macák): Softvérové architektúry a návrhové vzory – príklad na každý typ.**
A: Architektúry: monolit, vrstvená, klient-server, SOA, mikroslužby, event-driven (+ výhody/nevýhody). Vzory po kategóriách – z každej jeden popísať: Factory (vytváranie), Facade (zjednodušené rozhranie), Observer (notifikácia o zmene).

**Q5 (Ošlejšek): Návrh architektúry – statické vs dynamické modely (UML), use case, object diagram vs ERD.**
A: Statické modely = štruktúra (class diagram, object diagram), dynamické = správanie (sequence, state, activity). Use case = aktéri + ich ciele. Object diagram = inštancie tried v čase; ERD = entity a vzťahy na úrovni dát/DB.

**Q6 (Lexa): Modely softvérových systémov – popíš jednu architektúru (klient-server / viacvrstvová / mikroslužby).**
A: Viacvrstvová: prezentačná/business/dátová vrstva, jednosmerné závislosti; nemusíš poznať presné názvy vrstiev, ale **čo sa na vrstve deje**. Výhody: SoC, testovateľnosť, výmena vrstiev. Nevýhody: réžia.

**Q7 (Batko): Čo je softvérový vývoj? Fázy? Architektúry – monolit → vrstvená (výhody, ako komunikujú vrstvy) → SOA (rozdiel voči vrstvenej).**
A: SW vývoj = proces od požiadaviek cez návrh, implementáciu, testovanie po nasadenie a údržbu. Architektúry: monolit (všetko pohromade), vrstvená (špecializácia tímov, vrstvy komunikujú **jednosmerne**), SOA = je **distribuovaná**, služby cez sieťové rozhrania.

**Q8 (Jakubíček / Rambousek): Návrhové vzory – čo to je, prečo, delenie, vyber dva a popíš + príklady; UML štrukturálne vs behaviorálne diagramy.**
A: Viď Q3/Q4. UML štrukturálne: class, component, deployment, object; behaviorálne: use case, sequence, activity, state.

**Q9 (Macák/PV179): Perzistencia a ORM – princíp, výhody, mapovanie 1:1 a M:N, lazy loading.**
A: Perzistencia = trvalé uloženie dát. ORM prevádza objekty ↔ tabuľky (rieši impedance mismatch), menej kódu, ale opatrne s výkonom dopytov. 1:1 / 1:N / M:N (join tabuľka). Lazy/eager/explicit loading; lazy = automaticky pri prístupe.

**Q10 (všeobecné k DAL/EF): Prečo vlastný Repository/Unit of Work, keď mám DbSet/DbContext?**
A: Kvôli **abstrakcii nad konkrétnym ORM** (dá sa vymeniť kvôli výkonu), modifikácia dát/dopytov na jednom mieste, prehľadnejšie transakcie a lepšia testovateľnosť (mockovanie).

**Q11 (Identity/PV179): Authentication vs authorization; ako bezpečne ukladať používateľov/heslá?**
A: Authentication = overenie identity, authorization = určenie práv. Heslá sa **hashujú** (jednosmerne, pri logine sa porovná hash), 2FA, žiadne vlastné crypto. OAuth2 = delegovaná autorizácia, OIDC = identita nad OAuth2 (SSO), JWT = podpísaný token s claims.

---

> [!success] Minimálny „must-know“ na odpoveď
>
> 1. Vedieť nakresliť **vrstvy** a **MVC trojuholník** a povedať, **kto s kým komunikuje** (jednosmerne).
> 2. Vymenovať **architektonické štýly** a **3 kategórie návrhových vzorov** + príklad.
> 3. **DI/IoC** jednou vetou (závislosti dostáva modul zvonku).
> 4. **ORM**: čo to je, výhody/nevýhody, 1:1 / 1:N / M:N, lazy vs eager loading.
> 5. **FE vs BE** technológie + jeden príklad z praxe.

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **Medzery v číslovaní:** originál nemá sekcie 4.2 a 6.3. Je možné, že kamarátovi z poznámok niečo vypadlo (6.3 mohla byť o Entity Framework Core).
> - **Smer šípok pri 4 vrstvách:** zápis „DAL → Infrastructure → Business → Presentation“ vymenúva vrstvy odspodu. Volania idú opačne, z Presentation nadol, ako na obrázku v 3.1.
> - **Virtuálny DOM:** používajú ho React a Vue, Angular nie.
> - **Heslá:** okrem hashovania patrí k správnej odpovedi aj **soľ** a pomalá funkcia (bcrypt, Argon2). Viac v DEV 5.
> - **OAuth Resource Owner Password:** dnes sa neodporúča, uprednostňuje sa Authorization Code s PKCE.
> - **Object diagram „v čase“:** presnejšie zachytáva inštancie v jednom konkrétnom okamihu.
