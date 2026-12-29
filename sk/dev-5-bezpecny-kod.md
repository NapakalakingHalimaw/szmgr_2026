# DEV 5 Bezpečný kód

> [!abstract] Zadanie otázky
> **Metódy autentizácie a riadenie prístupu. Biometrické metódy autentizácie, ich dopady a problémy. Elektronický podpis a jeho použitie. Autentizácia strojov a aplikácií. Zásady a princípy bezpečného kódu. Typické bezpečnostné chyby na úrovni kódu, súbežnosť, ošetrenie vstupov. Detekcia bezpečnostných zraniteľností, penetračné testovanie. Príklady z praxe pre všetko vyššie uvedené.** (PV157, PV286 || PV017 || PV276)

> [!tip] Ako sa na to pýta komisia (súhrn z reportov)
>
> - **Vždy chcú rozlíšiť autentizáciu × autorizáciu × riadenie prístupu** a 4 faktory autentizácie.
> - Pri **biometrikách** chcú: typy, FAR/FRR (vedieť nakresliť graf!), živosť, hlavnú nevýhodu (nedá sa zmeniť, nie je tajná), multimodalitu.
> - **Digitálny/elektronický podpis** je najčastejšia otázka vôbec: ako funguje (hash → podpis privátnym kľúčom), prečo sa hashuje, vlastnosti hashu, PKI, CA, overenie platnosti certifikátu, **revokácia**, čo robiť pri kompromitácii privátneho kľúča.
> - **Bezpečný kód:** typické chyby (SQLi, buffer overflow, XSS), **stack vs heap**, súbežnosť (race condition), ošetrenie vstupu, statická × dynamická analýza, penetračné testovanie.
> - Skúšajúci typicky **napovedajú**, chcú príklady z praxe, ocenia nakreslenú schému.

---

## 0. CIA triáda – základný rámec bezpečnosti

> [!important] CIA triáda (komisia s tým často otvára – Macák 2026)
> Tri základné vlastnosti bezpečného systému; všetko ostatné v tejto otázke slúži na ich zaistenie.
>
> |Vlastnosť|Čo znamená|Ako zaistiť|Útok, ktorý ju narušuje|
> |---|---|---|---|
> |**Confidentiality** (dôvernosť)|dáta vidia len oprávnení|šifrovanie, riadenie prístupu, autentizácia|odpočúvanie, únik dát, eskalácia práv|
> |**Integrity** (integrita)|dáta nemožno nepozorovane zmeniť|hashe, MAC/HMAC, digitálny podpis|modifikácia, MiTM, tampering|
> |**Availability** (dostupnosť)|systém je dostupný oprávneným|redundancia, zálohy, rate-limiting|DoS/DDoS, ransomware, výpadok|

Často sa dopĺňa o **autenticitu** (overenie pôvodu – autentizácia, podpis) a **nepopierateľnosť** (non-repudiation – digitálny podpis, audit logy). Mapovanie na hrozby viď **STRIDE** v §8.5.

## 1. Metódy autentizácie

### 1.1 Štyri faktory autentizácie

Autentizácia = **overenie identity** entity. Cieľ: čo najjednoduchšie pre oprávnených, čo najťažšie pre neoprávnených. Na autentizáciu nadväzuje **riadenie prístupu** (access control).

|Faktor|Princíp|Príklad|
|---|---|---|
|**Niečo, čo poznáme**|znalosť|heslo, PIN, passphrase|
|**Niečo, čo máme**|vlastníctvo tokenu|čipová karta, kľúč, autentizačný kalkulátor, telefón|
|**Niečo, čo sme**|inherencia / biometrika|odtlačok prsta, dúhovka, hlas|
|**Niekde, kde sme**|kontext / lokalita|GPS, IP, blízkosť zariadenia|

> [!note] Viacfaktorová autentizácia (MFA/2FA)
> Kombinácia **rôznych** faktorov. Pozor: PIN + heslo NIE JE 2FA (oboje „čo poznáme“). Token + PIN je 2FA. Trojfaktorová = token + PIN + biometrika. Klasická chyba na skúške (Bartek 2019): pri opise hesla zabudnúť, že ho možno kombinovať s ďalším faktorom.

### 1.2 Autentizácia tajnou informáciou – heslá a PINy

**Tri kategórie tajomstiev:**

1. Krátke/slabé (pre ľudí) – heslá, PINy.
2. Dostatočne dlhé – kryptografické kľúče → protokoly **výzva–odpoveď**.
3. Protokoly s nulovým rozšírením znalosti (**zero-knowledge**).

**Požiadavky na bezpečnú tajnú informáciu:**

- musí byť **naozaj tajná** (nie meno psa, dátum narodenia),
- vybraná z **veľkého priestoru** hodnôt,
- pravdepodobnosť všetkých hodnôt podľa možnosti **rovnomerná**,
- pri kompromitácii sa musí dať **nastaviť nová** (kľúčová vlastnosť – biometrika toto nespĺňa!).

**Ukladanie hesiel** (od najhoršieho k najlepšiemu):

- **Otvorený tvar** – NIE (dôvera v admina, kópia súboru).
- **Šifrovaná podoba** – ochrana súboru → ochrana kľúča, kľúč musí byť dostupný systému. Použitie len vtedy, keď potrebujeme otvorený tvar hesla.
- **Hashovaná podoba** – ✅ štandard. Ukladá sa len výsledok hashu.
    - **Jednosmernosť** hashu – z hashu nezískam heslo.
    - **Pomalá funkcia** (key stretching) – sťaženie útoku hrubou silou (bcrypt, scrypt, Argon2, PBKDF2).
    - **Soľ (salt)** – náhodná hodnota pridaná k heslu, ukladá sa `userid, soľ, f(soľ,heslo)`. Rieši: rovnaké heslá → rôzne hashe, bráni rainbow tables, predlžuje efektívne heslo.
    - **Korenie (pepper, čes. pepř)** – _tajná_ soľ uložená oddelene (napr. v aplikácii/HSM), nie v DB.

> [!example] UNIX/Windows ukladanie hesiel
>
> - **UNIX:** predtým `crypt` (modifikovaný DES, len 8 znakov!). Dnes `$6$soľ$hash` = SHA-512 (`$1`=MD5, `$5`=SHA-256, `$6`=SHA-512), v `/etc/shadow`.
> - **Windows:** LM hash (starý, slabý – uppercase, 14 znakov delených na dve 7-znakové polovice → ľahký útok), NT hash (MD4 nad Unicode), dnes **NTLMv2**.

**Komunikácia heslom:** neposiela sa heslo, ale jeho **hash** (kto odpočúva, nezíska heslo priamo – ale hash možno zneužiť na „pass-the-hash“). Lepšie: **challenge-response** (Alice pošle náhodné číslo, Bob ho podpíše/zahashuje s tajomstvom – odpočutie výzvy ani odpovede útočníkovi nepomôže).

**Útoky na heslá:**

- **Cielený × plošný** (konkrétny používateľ × ktokoľvek zo skupiny).
- **Online** (tipy na verifikátor – možno spomaľovať, limit pokusov, 3 pokusy pri bankomate) × **offline** (útočník má súbor s heslami).
- **Hádanie:** slovníkový útok, permutácie (l33t náhrady I→1, S→5), informácie o používateľovi, hrubá sila, **rainbow tables**, paralelizácia.
- Nástroje: **John the Ripper, hashcat, RainbowCrack, Aircrack-NG**.
- **Obnova hesla** – útok na slabšiu „záložnú“ autentizáciu (reset cez e-mail/SMS).
- **Krádež** – keylogger, malware, sociálne inžinierstvo, kamera, odpočúvanie.

**Kvalitné heslá:** ľahko zapamätateľné, ťažko uhádnuteľné → **passphrase** (`PlSeMk,VTCO;o24zI`). Výskum: vynútená expirácia hesiel je **málo účinná** (ľudia volia slabšie heslá, MojeHeslo09→MojeHeslo10). Lepšia investícia = jednorazová voľba kvalitného hesla + **blacklist** (slovníky, prezradené heslá, haveibeenpwned). Pre bežných používateľov je vhodný **správca hesiel**.

### 1.3 Autentizácia tokenom (niečo, čo mám)

**Dilema:** cena výroby (čo najnižšia, klesá v sériách) × cena falšovania (čo najvyššia). Falšovanie závisí od motivácie útočníka, času prístupu k originálu, legislatívneho postihu.

**Typy tokenov v IT:**

- **Karta s magnetickým prúžkom** – ~250 B, ľahko sa kopíruje, falošné bankomaty, „libanonská slučka“.
- **Čipové karty:**
    - Pamäťové (chipcard) / pamäťové s logikou / **procesorové (smartcard)**.
    - **Kontaktné** (čítačka napája) × **bezkontaktné** (obmedzený výkon, operácie bez vedomia používateľa; elektronické pasy).
    - Logická štruktúra súborov: **MF** (master file = koreň), **DF** (dedicated = adresár), **EF** (elementary = súbor).
    - **Aktívny prvok:** môže počítať krypto operácie; **privátny kľúč nikdy neopustí kartu** (podpis sa vytvára na karte). Symetrické algoritmy ľahko, asymetrické vyžadujú koprocesor.
- **Autentizačné kalkulátory** (s tajomstvom, s hodinami → TOTP).

**PIN management:** PINy v samostatných EF, počet pokusov obmedzený (3–5) → blokácia → odblokovanie cez **PUK** (pri SIM). Aj počet odblokovaní je obmedzený. Analýza 3,4 mil. PINov: najčastejšie `1234` (10,7 %), `1111`, `0000`. PIN možno odpozorovať (kamera, teplo z kláves – pokus na FI: 35 % s krytom, 80 % bez krytu PINpadu).

**Bezpečnosť kariet:**

- **Fyzická bezpečnosť** – prekážky proti prístupu.
- **Tamper resistance** (odolnosť voči narušeniu) – chráni proti modifikácii.
- **Tamper evidence** (zistiteľnosť narušenia) – narušenie je viditeľné.

---

## 2. Riadenie prístupu (Access Control)

Funkcia riadiaca, ktorý **subjekt** (používateľ, proces) má aký prístup k akému **objektu** (súbor, DB, tlačiareň). Vychádza z bezpečne implementovanej **identifikácie & autentizácie**, presadzuje ju **referenčný monitor**.

**Pojmy:** vlastník (owner), správca (custodian), používateľ (user). **Typy práv k objektu:** `R` (read), `W` (write), `RW`, `X` (execute) + obmedzenia časom/miestom/obsahom/typom služby. **Správa:** centralizovaná (1 správca, konzistencia, vysoká réžia) × decentralizovaná (vlastník = správca, vysoká zodpovednosť, horšie sa presadzuje politika).

### 2.1 Matica prístupových práv a jej reprezentácia

Matica subjekty × objekty (aj 3D s rozmerom „program“). V praxi obrovská a riedka → ukladáme po riadkoch alebo stĺpcoch:

|Reprezentácia|Ukladá maticu po|Výhoda|Nevýhoda|
|---|---|---|---|
|**ACL** (Access Control List)|objektoch|ľahko zistím, kto má prístup k objektu; obmedzenie na jednotlivca|ťažko zistím, k čomu má prístup používateľ|
|**C-list** (Capabilities)|subjektoch|efektívna kontrola pri prístupe|ťažko zistím, kto má prístup k objektu (dnes často certifikáty)|

> [!example] Implementácia ACL
>
> - **UNIX klasický:** `rwx` pre vlastníka/skupinu/ostatných. Problém: nemožno zakázať prístup jednotlivcovi zo skupiny; nemožno zaistiť dôvernosť. **SUID/SGID** bity → program beží s právami vlastníka (napr. `passwd` zapisuje do `/etc/shadow`). SUID programy musia byť písané bezpečne (vstupy nedôveryhodné!). Príznaky `chattr`: `i` (immutable), `a` (append-only – vhodné pre logy).
> - **POSIX ACL:** `getfacl`/`setfacl`, výnimky pre `ACL_USER`, `ACL_GROUP`, maska.
> - **Linux Capabilities:** rozdrobenie práv roota (`CAP_NET_BIND_SERVICE`, `CAP_CHOWN`…).
> - **Windows:** jemnejšie práva, dedičnosť, Povoliť/Odoprieť + auditovanie, UAC.

### 2.2 Politiky riadenia prístupu

> [!important] DAC × MAC × RBAC
>
> - **DAC (voliteľné, discretionary):** o prístupe rozhoduje **vlastník** objektu. Jednoduché, flexibilné, ale **neodolné voči trójskym koňom** (systém sa nestará o ďalšie využitie dát). Typicky podporované OS.
> - **MAC (povinné, mandatory):** rozhoduje **systémová politika** nezávisle od vôle subjektov. Kategórie subjektov (dôveryhodnosť) × klasifikácia objektov (dôvernosť). Bezpečnejšie, ale zložité a drahé na správu.
> - **RBAC (role-based):** samostatná kategória. Používateľom sú priradené **roly**, rola = sada práv (jemnejšie než ACL). Roly sú špecifické pre každý IS. (Macák 2026 chce: role-based + ACL + matica oprávnení + typy prístupu r/w/rw/x.)

### 2.3 Bell-LaPadula (dôvernosť) a Biba (integrita)

**Bell-LaPadula (BLP)** – primárny MAC model (1973, US Air Force), chráni **dôvernosť**.

- Bezpečnostná úroveň `L = (C, S)`: `C` = klasifikácia (TS > S > C > U), `S` = množina kategórií.
- **Dominancia:** `L1 ≥ L2 ⟺ C1 ≥ C2 ∧ S1 ⊇ S2`.
- Stav systému `S = (b, M, f)`: aktívne prístupy, matica práv, úrovňová funkcia.

> [!important] Dva axiómy BLP
>
> - **ss-property (No Read Up, NRU):** subjekt nesmie čítať dáta na **vyššej** úrovni, než je jeho oprávnenie.
> - **\*-property (No Write Down, NWD):** subjekt nesmie zapisovať dáta na **nižšiu** úroveň. (Bráni úniku cez trójskeho koňa.)
> - plus **discretionary property** (musí mať právo aj v matici M). Stav je bezpečný, ak sú splnené všetky tri.

**Biba** – „prevrátený“ BLP, chráni **integritu**: čítať možno len dáta **vyššej** úrovne (spoľahlivejšie), zapisovať len „nadol“. (Win Vista+ integritné úrovne: Untrusted < Low < Medium < High < System < Installer; nižšia nemodifikuje vyššiu.)

**Problémy MLS:** ako klasifikovať dáta, tendencia k príliš striktnej klasifikácii, drahý vývoj, zníženie klasifikácie, prepojenie neekvivalentných systémov (USA × UK). **Skrytý kanál (covert channel):** zneužitie zdieľaného prostriedku na komunikáciu medzi úrovňami (zaplnenie disku, záťaž CPU, zamykanie súborov). Obrana: zníženie šírky pásma, šum, kvóty. **Skutočné MLS systémy:** SELinux (vyvinutý s NSA, trojica `identita:rola:typ` + MLS, enforcing × permissive), AppArmor, Trusted Solaris, TrustedBSD.

### 2.4 Princípy riadenia prístupu (kľúčové pre „bezpečný kód“)

- **Princíp najmenších privilégií** (least privilege) – subjekt má len práva nevyhnutné pre svoju rolu.
- **Default deny** – povolené je len to, čo je explicitne nastavené (typicky firewall/iptables; blacklisty sú náchylné na chyby, lepší je whitelist).
- **Separácia oprávnení** (separation of duties) – akciu musí schváliť viac osôb (veľká banková transakcia = 2 úradníci); často nutná podpora až v aplikácii.
- **Spúšťanie nedôveryhodného kódu:** sandbox (JVM applety), minimálne práva (`nobody`), autentizácia kódu (Authenticode), kontrola/heuristiky (všeobecne nerozhodnuteľné).
- **HW podpora:** režimy procesora (ringy ochrany – zmena len v ring 0), fence/segmentové adresovanie, DEP/ASLR (viď §9).

---

## 3. Biometrické metódy autentizácie, dopady a problémy

> [!definition] Biometriky
> = automatizované metódy identifikácie/overenia identity na základe merateľných **fyziologických** alebo **behaviorálnych** vlastností človeka.

### 3.1 Režimy a proces

- **Verifikácia (1:1)** – identita je známa, overujeme ju.
- **Identifikácia (1:n)** – identita je neznáma, prehľadávame celú DB (náročnejšie; clustering).
- **Proces:** 1) **Registrácia** (enrollment) – prvotné nasnímanie, kontrola kvality, vytvorenie a uloženie registračnej vzorky. 2) **Verifikácia/identifikácia** – nové snímanie + porovnanie.

> [!warning] Zásadný rozdiel oproti heslu/tokenu – VARIABILITA
> Biometrické dáta **nikdy nie sú 100% zhodné** → musíme povoliť určitú mieru tolerancie. 100% zhoda = buď útok (útočník má registračné dáta), alebo chyba snímača. To je zdroj chybovosti.

### 3.2 Chyby biometrických systémov (komisia sa pýta VŽDY)

> [!important] FAR / FRR / EER
>
> - **FAR (False Acceptance Rate)** = nesprávne **prijatie** = chyba I. druhu = prijmem podvodníka (bezpečnostné riziko).
> - **FRR (False Rejection Rate)** = nesprávne **odmietnutie** = chyba II. druhu = odmietnem oprávneného (komfortný problém, nahnevaní používatelia).
> - **EER (Equal Error Rate)** = bod, kde FAR = FRR (spoločná metrika porovnania).
> - Nastavením prahu sa FAR a FRR vyvažujú: prísnejší prah → nižší FAR, vyšší FRR.
> - **FTE** (Failure To Enroll) – nepodarilo sa registrovať (poškodený/chýbajúci orgán). **FTA/FTC** (Failure To Acquire/Capture) – nepodarilo sa nasnímať pri použití.
> - FPIR = FAR, FNIR = FRR + FTA + iné.
> - ⚠️ Samotné FAR/FRR bez znalosti podmienok testu **nehovoria nič** a nemusia byť porovnateľné.

![Priebeh FAR a FRR podľa prísnosti prahu](img/far_frr.svg)

> [!info] Doplnené pri preklade
> Originál graf nemá, hoci upozorňuje, že ho treba vedieť nakresliť. Krivky sú ilustračné. Os x je prísnosť prahu: FAR s ňou klesá, FRR rastie, priesečník je EER. Banka volí bod vpravo od EER (menej podvodníkov), telefón skôr vľavo alebo pri EER (pohodlie).

### 3.3 Typy biometrík

**Delenie:** fyziologické (statické: odtlačok, geometria ruky) × behaviorálne (dynamické, vyžadujú akciu: podpis, hlas). Genotypické (DNA) × fenotypické (odtlačok – ovplyvnený vývojom).

|Biometrika|Presnosť|Poznámka|
|---|---|---|
|**Odtlačok prsta**|FAR ~0,1 % pri FRR 2–20 %|najstaršie, snímače optické/kapacitné/ultrazvukové/tepelné; markanty (ISO 19794-4); možnosť podvodu|
|**Geometria ruky**|FAR aj FRR 3–5 %|málo presné, nie je jedinečné, nevhodné na identifikáciu (OH Atlanta 1996)|
|**Očná dúhovka**|FAR ~0 pri FRR ~3 %|veľmi presné, vhodné na identifikáciu, IrisCode 256 B, milióny porovnaní/s|
|**Očná sietnica**|nízke FAR, vyššie FRR|cievy, IR svetlo, 96 B, nepríjemné snímanie|
|**Rozpoznávanie tváre**|FAR/FRR jednotky %|mení sa v čase, problém osvetlenia/pozadia; výrazné zlepšenie v posl. rokoch|
|**Hlas**|FAR/FRR <2 % ideálne|ovplyvnené šumom; možnosť kontinuálnej + challenge-response|
|**Dynamika podpisu**|FAR/FRR desiatky %|nízka presnosť, ale populárna (historický význam podpisu)|
|**Dynamika písania na klávesnici**|–|bez špeciálneho HW, **kontinuálna autentizácia**|

### 3.4 Dopady a problémy (kľúčová časť otázky!)

> [!warning] Hlavné poznatky o biometrikách
>
> 1. **Nie sú tajné** – tvár, hlas, odtlačky nechávame všade. Kopírovanie nie je triviálne, ale ani ťažké.
> 2. **Nedajú sa zmeniť** – pri kompromitácii ich nemožno „resetovať“ ako heslo (Batko 2021 to chce počuť!). Jedna charakteristika navyše býva použitá vo viacerých systémoch.
> 3. **Citlivé osobné údaje** – GDPR (osobitná kategória), ochrana súkromia.
> 4. **Spoľahlivosť** – nemožno zabudnúť/stratiť/ľahko odovzdať.
> 5. **Nikdy nie 100% bezchybné** – použitie nemusí automaticky znamenať vyššiu bezpečnosť.
> 6. **Nová ochrana → nové útoky** (bezpečnostná „klasika“).

**Živosť (liveness):** Pochádza vzorka od **živej** osoby a od **tej správnej**? Testovanie živosti → väčší senzor, vyššia cena, vyššie FRR, žiadna metóda nie je 100% (Matsumoto 2002: gumové prsty zo želatíny oklamali snímače).

**Forenzné × komerčné/IT:** komerčné = nízka presnosť, automatizované, miniaturizácia, lacné, ukladá len charakteristiky, výsledok v sekundách. Forenzné = vysoká presnosť, manuálny zásah expertov, ukladá aj pôvodné vzorky, registráciu nemožno opakovať, výsledok aj dni.

**Biometriky a kryptografia:** generovať krypto kľúče z biometrík je v podstate **nezmysel** (obmedzený priestor, nie je tajné, problém s prezradením/zmenou). Správna rola: biometriky chránia **prístup k tajnému kľúču** (ideálne + tajná informácia), autentizujú **používateľa**, nie počítač/dáta. Najlepšie ako **doplnková** metóda.

**„Biometrický podpis“** – viac variantov, treba sa pýtať na detaily: (1) podpis na _vlastnom_ tablete v dôveryhodnej aplikácii → dynamika + dokument sa podpíše privátnym kľúčom. (2) podpis na _cudzom_ tablete = používateľ nevie, čo sa deje s dátami → problém.

---

## 4. Elektronický podpis a jeho použitie

### 4.1 Ako digitálny podpis funguje

> [!important] Princíp (komisia chce počuť presne)
> **V teórii:** `Privátny kľúč + dokument → podpis`; `Verejný kľúč + podpis + dokument → áno/nie`. **V realite:**
>
> 1. Dokument sa **zahashuje** (prečo? rýchlosť – asymetrika je pomalá; pevná dĺžka; nepodpisuje sa celý súbor).
> 2. Hash sa **zašifruje privátnym kľúčom** podpisujúceho → digitálny podpis.
> 3. Overenie: príjemca **dešifruje podpis verejným kľúčom** → získa hash, sám si **spočíta hash** dokumentu a **porovná**.
>
> Zaisťuje: **integritu** (zmena dát → iný hash), **autenticitu** (len vlastník privátneho kľúča), **nepopierateľnosť** (non-repudiation). ⚠️ „V skutočnosti nepodpisuje človek, ale **počítač**“ – privátny kľúč je v PC/karte, odomyká sa PINom/heslom; trójsky kôň alebo admin môže kľúč zneužiť pri použití.

**Vlastnosti hashovacej funkcie** (Zlatuška sa na ne pýta, pozor!):

- jednosmernosť (preimage resistance),
- odolnosť voči 2. vzoru (second-preimage),
- bezkolíznosť (collision resistance) – _pozn.: Zlatuška 2023 odmieta frázu „ideálne bezkolízna“; lepšie hovoriť o 1. a 2. preimage_,
- pevná dĺžka výstupu, lavínový efekt.

**Hashovanie s kľúčom × bez kľúča** (Krhovják 2021): bez kľúča = bežný hash (SHA-2/3); s kľúčom = **MAC/HMAC** (autenticita + integrita pomocou zdieľaného tajomstva).

### 4.2 PKI, certifikáty, CA

> [!important] PKI (Public Key Infrastructure)
>
> - **Verejný kľúč je kritický pre overenie** – musí byť zaistená jeho **integrita** → **certifikát verejného kľúča** (Matyášova skúšková otázka: integritu verejného kľúča zaistíme certifikátom).
> - **Certifikačná autorita (CA)** podpisuje certifikáty (viaže identitu na verejný kľúč). CA tvoria **strom autorít** (root CA → intermediate → koncové). Každý overovateľ dôveruje root CA.
> - **RA (Registration Authority)** – overuje totožnosť žiadateľa pred vydaním certifikátu.
> - **Overenie platnosti certifikátu** (Ošlejšek/Přenosil to chcú!): platná podpisová cesta k dôveryhodnej CA + **kontrola, že certifikát nevypršal a nebol revokovaný**.
> - **Revokácia:** **CRL** (Certificate Revocation List) alebo **OCSP** (online dopyt na stav).

> [!warning] Kompromitácia privátneho kľúča (Plhák/Batko/Plhák 2026)
>
> - Ak unikne **privátny kľúč používateľa** → útočník môže podpisovať jeho menom → treba kľúč **revokovať** (zneplatniť certifikát), vydať nový pár, predtým vytvorené podpisy sú spochybnené.
> - Ak unikne **privátny kľúč CA** → útočník môže vydávať **falošné certifikáty** komukoľvek → kompromitácia celej hierarchie pod CA (katastrofa).

### 4.3 Právny rámec – eIDAS (PV017/PV157 L01)

Nariadenie **eIDAS** (EU 910/2014, nahradilo smernicu 99/93/ES a zákon o el. podpise; teraz **eIDAS 2.0** + európska peňaženka digitálnej identity). Tri oblasti: el. identifikácia (eID), služby vytvárajúce dôveru (podpis, **pečať**, časová pečiatka, doporučené doručovanie, autentizácia webov), el. dokumenty.

> [!important] Úrovne elektronického podpisu (čl. 3 eIDAS)
>
> |Úroveň|Charakteristika|Právny účinok|
> |---|---|---|
> |**(Jednoduchý, čes. prostý) elektronický podpis**|dáta v el. podobe pripojené k iným dátam, použité na podpísanie (aj podpis v e-maile)|nesmie sa mu uprieť právny účinok len kvôli el. podobe|
> |**Zdokonalený (čes. zaručený, AdES), čl. 26**|jednoznačne spojený s podpisujúcim, umožňuje identifikáciu, vytvorený pod **výhradnou kontrolou** podpisujúceho, deteguje následnú zmenu dát|„niečo medzi“|
> |**Kvalifikovaný (QES), čl. 28**|zdokonalený + vytvorený **kvalifikovaným prostriedkom (QSCD)** + založený na **kvalifikovanom certifikáte**|rovnocenný vlastnoručnému podpisu|
>
> **Uznávaný el. podpis** (špecifikum ČR) = zdokonalený podpis založený na kvalifikovanom certifikáte (alebo QES) – používaný na komunikáciu s orgánmi verejnej moci. **Elektronická pečať** = obdoba podpisu pre **právnické osoby**. **Elektronická časová pečiatka** = dôkaz existencie dát v čase.

## 5. Autentizácia strojov a aplikácií

### 5.1 Stroje a zariadenia

- **Challenge-response so zdieľaným tajomstvom** – GSM/SIM: tajný symetrický kľúč `Ki` v SIM aj v AuC operátora; operátor pošle náhodné `RAND`, funkcia A3 vypočíta `SRES` na oboch stranách a porovná → 2FA (SIM = token + PIN).
- **Vzájomná autentizácia** cez certifikáty / TLS handshake (autentizácia servera, príp. aj klienta klientskym certifikátom).
- **HSM (Hardware Security Module)** – bezpečné úložisko kľúčov a krypto operácií; banky si nedôverujú → HSM + 3DES kľúče medzi prepínačmi.

### 5.2 EMV – platobné karty (príklad z praxe)

Štandard **EMV** (Europay, MasterCard, VISA). **Offline autentizácia dát** deteguje falošné karty pomocou RSA + PKI (terminál má verejný kľúč CA, tá certifikuje banky):

- **SDA (statická):** podpísané statické dáta v karte; deteguje zmenu po personalizácii, ale **nerieši kopírovanie karty**.
- **DDA (dynamická):** karta má vlastný RSA pár (privátny kľúč nikdy neopustí kartu), challenge-response s náhodnou výzvou terminálu → **deteguje falzifikáty/duplikáty**.
- **CDA (kombinovaná):** DDA + aplikačný kryptogram.

**Online verifikácia PINu:** PIN sa zašifruje do **PIN-bloku**, prenáša sa medzi bankami, na prepínačoch sa prešifrováva; originálny PIN sa v banke negeneruje pri registrácii, ale počíta z čísla účtu + tajného kľúča v HSM.

### 5.3 Autentizácia aplikácií a vývojárov (PV286 secure coding)

> [!tip] Najlepšia rada z praxe
> **NEROBTE si vlastný autentizačný systém!** Použite existujúce protokoly a služby.

- **OpenID / OIDC** – autentizácia („kto som“, Sign in via Google). OIDC = OpenID Connect nad OAuth 2.0.
- **OAuth 2.0** – autorizácia („aplikácia koná mojím menom“, post na Twitter).
- **SAML** – XML štandard na výmenu autentizačných/autorizačných dát (assertions: Subject, AuthnStatement, AttributeStatement, AuthorizationStatement). Obmedzenie: len prehliadač, nie mobilné/REST API.
- **SSO** (Single Sign-On) – cez OpenID alebo SAML.
- **API tokeny / JWT** – token nesie identitu/oprávnenia; pozor: lockdown účtu musí zneplatniť aj tokeny.
- **MFA/2FA**, role-based model (admin × user × support), impersonácia, reset hesla.

> [!warning] Vývojár = vysokohodnotný cieľ
> Má root na serveroch, R/W do DB, prístup k zdrojákom, CI pipeline, nasadeniam, releasom, 3rd party API (platobné brány), kópie dát. Časté chyby: zdieľané API kľúče, žiadna access policy, žiadne audit logy, tajomstvá v config súboroch. Riešenie: **secret management** (HashiCorp Vault / OpenBao) – dočasné tajomstvá, automatická expirácia/revokácia, audit logy, role & policies.

### 5.4 Autentizačné protokoly (PV157 L08)

> [!definition] Protokol
> **Protokol** = viacstranný algoritmus daný postupnosťou krokov. **Autentizačný protokol** dáva jednej (alebo obom) stranám istotu o identite protistrany. **Protokol na ustanovenie kľúča** ustanoví zdieľané tajomstvo; **autentizovaný** navyše s overenou identitou.

**Naivná autentizácia heslom/hashom a jej útoky:**

- **Impersonácia** – Emil odpočuje heslo a vydáva sa za Alice.
- **Útok prehratím (replay)** – Emil nepozná heslo, ale prehrá odpočutý **hash** (preto hash sám nestačí).
- **Útok prelínaním (interleaving)** – Eva kombinuje správy z viacerých behov protokolu a vydáva sa za Alice voči Bobovi.
- **Slovníkový** (na heslá), **known-key** (na ustanovenie kľúča zo starých kľúčov).

> [!important] Challenge-response (výzva–odpoveď)
> Bob overí identitu Alice **bez získania jej tajomstva**. Odpočutie výzvy ani odpovede útočníkovi nepomôže. Proti replay slúžia **časovo premenné parametre**:
>
> - **Náhodné číslo (nonce, `r`)** – nepredikovateľné, zaisťuje čerstvosť.
> - **Sekvenčné číslo (`n`)** – monotónne rastúce, deteguje prehratie.
> - **Časová pečiatka (`t`)** – vyžaduje synchronizované hodiny (inak útok zmenou hodín).
>
> Techniky: **symetrické** (šifrovanie `Eₖ`, MAC `hₖ` – ISO 9798-2/4, protokoly SKID), **asymetrické** (dešifrovanie privátnym kľúčom, **digitálny podpis** – ISO 9798-3). Príklad obojstrannej: `A←B: r_B`; `A→B: certA, r_A, "B", S_A(r_A, r_B, "B")`; `A←B: certB, "A", S_B(r_B, r_A, "A")`.

> [!important] Kerberos (sieťová autentizácia, projekt Athena, MIT)
> Symetrická šifra + **dôveryhodná tretia strana** (autentizačný server T). Každá strana zdieľa kľúč len so serverom (`K_AT`, `K_BT`), klienti medzi sebou kľúče nezdieľajú.
>
> - **KDC** (Key Distribution Center) – server generuje a distribuuje kľúče. **KTC** (Key Translation Center) – kľúč dodá jedna strana, server len distribuuje.
> - **Ticket** = `E_{K_BT}(k, "A", L)`, **authenticator** = `E_k("A", T_A)`, `L` = doba platnosti.
> - Zjednodušene: (1) `A→T: "A","B",n_A` → (2) `A←T: ticketB, E_{K_AT}(k, n_A, L, "B")` → (3) `A→B: ticketB, auth` → (4) `A←B: E_k(T_A)`.
> - Cieľ: autentizácia A voči B + ustanovenie relačného kľúča `k` (volí T).

---

## 6. Zásady a princípy bezpečného kódu

### 6.1 Čo znamená bezpečnosť softvéru (PV286)

- **Safety × Security:** safety = náhodné chyby (CRC stačí); security = **úmyselný útočník** (prepočíta CRC po zmene).
- **Security je proces, nie produkt** → **Secure Development Lifecycle (SDL)** (Microsoft), Seven Touchpoints (Cigital).
- **Defensive programming** (Kernighan & Plauger 1981) – „písať program tak, aby zvládol malé katastrofy“; chyby sú nevyhnutné. Cieli hlavne na neúmyselné chyby.
- **„Security features ≠ Secure features“** – písanie bezp. funkcií je len ~10 % práce; 90 % je zaistiť, aby bol zvyšok kódu bezpečný.
- **„Secure software does what it is supposed to do, and nothing else.“** (Ivan Arce)
- **Usability:** ľahké použiť správne, ťažké zneužiť (API security, secure defaults, limit dopadu pri chybe).

> [!important] Kľúčové princípy
>
> - **Princíp najmenších privilégií, default deny, separácia oprávnení, defense in depth** (viac vrstiev obrany).
> - **Ošetrenie vstupu** – každý vstup je nedôveryhodný (parametre, stdin, env premenné, sieť, súbory). Validácia, sanitizácia, **whitelist** (nie blacklist).
> - **Nevynachádzať koleso** – nepísať vlastné krypto/auth knižnice (opakovanie cudzích chýb). Použiť overené (libsodium `crypto_secretbox_easy()` namiesto vlastného kódu).
> - **Secure by default** jazyky (Rust, Go) a hardened funkcie (`gets_s` namiesto `gets`, smart pointery v C++, `Math.addExact` v Jave, Secure C library ISO/IEC 9899:2011).
> - **Coding standards** (CERT C Coding Standard).
> - **Testovateľnosť** – „kód, ktorý nie je testovaný, nefunguje“ (Kent Beck); dekompozícia, unit testy, mock objekty.
> - **Software supply chain** – monitorovať závislosti (Dependabot), reproducible builds; útoky: typosquatting, dependency confusion, malicious dependency, package/account takeover (Axios 2026, npm postinstall hooky).

### 6.2 Životný cyklus zraniteľnosti (terminológia)

- **Bug** (buffer overflow) → **Vulnerability** (možnosť spustiť malicious code) → **PoC** (proof of concept, zhodí program) → **Exploit** (spustí payload, vytvorí root účet).
- **Zero-day**, responsible/coordinated disclosure, disclosure deadline, **bug bounty**.
- **Whitehats / blackhats, red team / blue team.**
- Trh so zraniteľnosťami: až milióny $ za nezverejnený exploit (Zerodium, NSO Group).

---

## 7. Typické bezpečnostné chyby na úrovni kódu, súbežnosť, ošetrenie vstupov

### 7.1 Kde sa učiť o chybách

- **CWE** (Common Weakness Enumeration) – _taxonómia_ typov zraniteľností (kategórie, príklady, mitigácie). CWE Top 25.
- **CVE** (Common Vulnerabilities and Exposures) – _zoznam konkrétnych_ reálnych zraniteľností.
- **OWASP Top 10** (web; + OWASP Top 10 for LLM). FindSecurityBugs (Java).
- **Ciele útočníka:** ukradnúť dáta, obísť ochranu (auth/access), spustiť malicious kód (ROP), spôsobiť DoS. Reálny útok kombinuje viac krokov.

### 7.2 Injection (SQL injection, XSS)

> [!example] SQL Injection (OWASP #2, CWE Top 25)
>
> ```java
> String query = "SELECT * FROM accounts WHERE custID='" + request.getParameter("id") + "'";
> ```
>
> Útočník zadá `id = ' or '1'='1` → `... WHERE custID='' or '1'='1'` → vráti všetko. **Mitigácia:** NIE vlastné filtrovanie vstupu! Použiť **parametrizované dopyty / PreparedStatement**, dedikované bezpečné API. (Komisia: Lexa 2025 chce SQLi + XSS ako príklady útokov.)

- **XSS (Cross-Site Scripting)** – vloženie škodlivého skriptu do stránky zobrazenej iným používateľom; mitigácia: výstupné enkódovanie, CSP.
- Všeobecný princíp: **chyba je v dôvere nedôveryhodnému vstupu**.

### 7.3 Buffer overflow (kľúčové – komisia často: Spurný, Jakubíček, Krhovják)

> [!important] Buffer overflow + stack vs heap
> Zápis za hranice bufferu. Klasika:
>
> ```c
> char buffer[20];
> bool isAdmin = false;
> gets(buffer);   // gets nekontroluje dĺžku → prepíše susednú pamäť
> ```
>
> **Process memory layout:** text (kód) | data/BSS | **heap** (rastie nahor, dynamická alokácia `malloc`/`new`) | **stack** (rastie nadol, lokálne premenné, návratové adresy).
>
> - **Stack overflow:** prepíše **návratovú adresu** → útočník presmeruje beh (vloží shellcode alebo ROP).
> - **Heap overflow:** prepíše dáta/metadáta na halde.
> - **Súvisiace:** use-after-free, double free, dangling pointer, off-by-one, buffer underwrite (CWE-124).

### 7.4 Type overflow (pretečenie typu)

Typy majú obmedzený rozsah (`char` 256 hodnôt, `int` 2³²). `unsigned char i = 250 + 10` → pretečenie. Klasická chyba:

```c
for (unsigned char i = 10; i >= 0; i--) { ... }  // nekonečný cyklus! unsigned nikdy < 0
```

- Signed × unsigned (pozor: `char` môže byť signed na x64, unsigned na ARM).
- CPU nastaví overflow flag, ale bez aktívnej kontroly sa to neprejaví → vedie k buffer overflow, chybným výpočtom (peniaze, hlasovanie, rakety – Ariane 5).
- **Mitigácia:** `__builtin_add_overflow`/`__builtin_mul_overflow` (GCC), `SafeInt` (MSVC), `Math.addExact` (Java → ArithmeticException).

### 7.5 Format string vulnerability

```c
printf(argv[1]);  // útočník zadá %x%x%x... → vypíše obsah zásobníka
```

- Vedie k **úniku informácií** (čítať pamäť: krypto kľúče, heslá, security cookie, návratová adresa, narušenie ASLR). Pri `%n` aj zápis.
- **Mitigácia:** `printf("%s", argv[1])` – nikdy nedovoliť útočníkovi vlastný formátovací reťazec.

### 7.6 Ošetrenie reťazcov – neterminované funkcie

`strncpy(buf, src, sizeof(buf))` – ak je zdroj ≥ veľkosť, **NEpridá `\0`** → následné čítanie pretečie. Bezpečnejšie varianty: `strncpy_s`, `strlcpy`.

### 7.7 Súbežnosť (concurrency) – race conditions

> [!important] Race condition (Jakubíček 2024 sa pýta explicitne)
> Výsledok závisí od **poradia/časovania** operácií, ktoré nie sú atomické. Pri neočakávanom prekladaní vlákien/procesov → nepredvídateľné správanie.
>
> - **TOCTOU (Time-Of-Check to Time-Of-Use):** overenie prístupových práv a ich použitie nie je atomické → medzi kontrolou a použitím útočník podmení objekt (zneužiteľné pri SUID/SGID programoch, CGI). (Spomína aj PV157 AC.)
> - Ďalšie: deadlock, data race nad zdieľanou pamäťou, nekonzistencia pri súbežnom zápise.
> - **Mitigácia:** zámky/mutexy, atomické operácie, transakcie, vyhnúť sa zdieľanému stavu, používať bezpečné jazyky/knižnice (detekcia: Valgrind **Helgrind**).

### 7.8 Heartbleed (príklad z praxe – Static checking lecture)

OpenSSL TLS heartbeat: skopíruje `length` bajtov payloadu, ale `length` preberá z útočníkovho paketu bez kontroly proti skutočnej dĺžke (`in_packet_len != length + 3`) → `memcpy` prečíta až 64 kB cudzej **pamäte haldy** (kľúče, heslá). Postihlo 17 % SSL serverov. Lekcia: **nedôveruj dĺžkam zo vstupu**.

---

## 8. Detekcia zraniteľností a penetračné testovanie

### 8.1 Ako hľadať chyby

- **Manuálne:** code review / **security code review**, manuálne dynamické testovanie.
- **Automaticky bez spustenia:** **statická analýza (SAST)**.
- **Automaticky so spustením:** **dynamická analýza (DAST)**.
- **Fuzzing.**
- ⚠️ **Žiadny jediný nástroj nezachytí všetky chyby.**

### 8.2 Statická analýza (SAST)

> [!important] Statická × dynamická
>
> - **Statická:** skúma kód **bez spustenia** (zdrojový aj binárny; zdrojový má viac metadát). Možno na **nedokončený** kód, aj pred commitom. Manuálny audit je „statická“ analýza.
> - **Dynamická:** kód sa **spúšťa**, dodávajú sa vstupy, sleduje sa pamäť. Nutná kompilácia + **vysoké pokrytie kódu (code coverage)**.

**Typy statickej analýzy:**

- **Type checking** (kompilátor) – chyby/varovania typov (`-Wall -Wextra`).
- **Style checking** (lint, PMD, Checkstyle, cpplint).
- **Formálna verifikácia** (matematický model, FSM – IA169).
- **Code metrics** – cyklomatická zložitosť (počet lineárne nezávislých ciest) → hotspoty.
- **Bug finding** – pattern matching, **taint analysis** (sledovanie propagácie nedôveryhodných dát: `user input → exec(data)`), **Control Flow Graph (CFG)**, symbolic execution.
- **Security review.**
- Nástroje: **Coverity (Synopsys), CodeQL, Veracode, FindBugs, cppcheck, Fortify.**

> [!warning] False positives × false negatives
>
> - **False positive** = nahlásená chyba, ktorá nie je reálna → príliš konzervatívna analýza, otravné, vývojári prestanú veriť nástroju.
> - **False negative** = reálna chyba **nenahlásená** → chýbajúce pravidlá.
> - **Limity:** nástroj nechápe architektúru programu, sémantiku aplikácie (vracia sa string používateľovi? môže obsahovať heslá?), ani sociálny kontext.
> - **Kompilátor** nesmie hlásiť chybu, ktorá ňou nie je (štandard) + nízke false positives (bežní vývojári). Nástroj na **manuálne review/pentest** môže mať viac false positives (filtruje expert).

### 8.3 Dynamická analýza

**Techniky:** debugger, vkladanie dát na vstupné body (fuzzing), proxy medzi programom a knižnicou, `strace`, inštrumentácia, ľahká VM (**Valgrind**), taint analysis, mocking, obmedzenie prostredia.

> [!example] Valgrind
>
> - **Memcheck** (najpoužívanejší): memory leaks, korupcia pamäte, dangling pointers, neinicializované premenné. Nahradí alokátor vlastným + guard bloky.
>     - Leaky: _definitely lost_ / _indirectly lost_ / _possibly lost_.
>     - Deteguje invalid read/write **len na halde** (nie na zásobníku/statických premenných!).
> - **Helgrind** – detekcia súbežnostných chýb (race conditions).
> - **Massif** – heap profiler, **Callgrind** – call graphs. Kompilovať s `-g` (debug symboly). Pozor: v **release** verzii vždy **stripovať debug symboly** (pomáhajú útočníkovi – NSAKey 1998).
> - **Sanitizery** (kompilátorové): AddressSanitizer (ASan), UBSan, ThreadSanitizer – inštrumentácia za behu.

### 8.4 Fuzzing

> [!important] Fuzzing
> Automatické generovanie (často náhodných/zmutovaných) vstupov a sledovanie, či aplikácia zlyhá (**crash, signál, výnimka, chyba**).
>
> - **Blackbox** (bez znalosti vnútra) × **coverage-guided/greybox** (sleduje pokrytie kódu – **AFL, libFuzzer**).
> - **Mutation-based** (mutuje validné vzorky – Radamsa) × **generation-based** (generuje podľa modelu/gramatiky – **Peach**, protokolovo aware).
> - **Fuzz vektory** = známe problematické hodnoty.
> - **Stavové protokoly:** fuzzing cez **proxy** (modifikuje validný tok).
> - Čo fuzzovať: súbory, sieť, funkcie, HTTP (OWASP **ZAP**), API (**RESTler**), krypto knižnice (**CryptoFuzz** – differential fuzzing, **tlsfuzzer**).
> - **Výhody:** opakovateľnosť (crash inputy sa ukladajú, bucketing). **Nevýhody:** nájde hlavne parser bugy, potrebuje pokrytie.
> - **OSS-Fuzz** (Google) – kontinuálny fuzzing open-source projektov.
> - **Detekcia „hitu“:** crash/signál/výnimka → uložiť seed a crashing input.

### 8.5 Threat modeling (PV286 PA193)

> [!important] Threat modeling
> Systematický proces identifikácie hrozieb. **Riziko = prienik aktív, hrozieb a zraniteľností.** Kroky: identifikácia **aktív** → **hrozieb** → **zraniteľností** → **mitigácie/protiopatrenia**.
>
> - **Attack trees** (stromy útokov) – koreň = cieľ útoku, vetvy = spôsoby; hľadanie mitigácií.
> - **STRIDE** (Microsoft) – taxonómia hrozieb:
>     - **S**poofing (identita) → autentizácia
>     - **T**ampering (integrita) → hashe/podpisy
>     - **R**epudiation (popieranie) → audit logy, non-repudiation
>     - **I**nformation Disclosure (dôvernosť) → šifrovanie
>     - **D**enial of Service (dostupnosť) → rate limiting
>     - **E**levation of Privilege (autorizácia) → least privilege
> - **DREAD** – hodnotenie rizík (Damage, Reproducibility, Exploitability, Affected users, Discoverability).
> - **Data Flow Diagrams** + trust boundaries, attack surface.

### 8.6 Penetračné testovanie

> [!important] Penetračné testovanie (Lexa 2025: „načo sú penetračné testy“)
> Simulácia reálneho útoku → praktické overenie bezpečnosti bežiaceho systému; ide ďalej než automatizovaná analýza (ľudská kreativita, reťazenie zraniteľností).
>
> - **Black-box** (bez znalostí) / **grey-box** (čiastočná znalosť) / **white-box** (prístup k zdrojákom, architektúre).
> - Fázy: **reconnaissance → scanning/enumerácia → exploitácia → post-exploitation (eskalácia, laterálny pohyb) → reporting.**
> - Nástroje: Nmap, **Metasploit**, Burp Suite, **OWASP ZAP**, nessus.
> - Súčasť **CI/CD** a SDL: statickú analýzu púšťať už pred commitom, dynamickú/fuzzing „cez noc“ na serveri, kontinuálny monitoring závislostí (Dependabot).

---

## 9. Hardening kompilátorom a platformou (prečo BO dnes nie je také ľahké)

|Útok|Ochrana|
|---|---|
|Spustiť kód na zásobníku (BO)|**DEP** (Data Execution Prevention) – non-executable bit, CPU kontroluje|
|Zistiť, kam zapísať/čítať|**ASLR** (Address Space Layout Randomization) – náhodné adresy pri každom behu|
|Prepísať návratovú adresu (**ROP**)|**Control Flow Integrity** – graf povolených skokov, vynútený za behu|
|Prepísať návratovú adresu na zásobníku|**Stack canary / cookie** (`/GS`) – kontrolná hodnota pred návratovou adresou|
|–|Sandboxing, HW izolácia, secure-by-default jazyky|

---

# 10. Q&A – otázky komisie a odpovede

> [!info] Pozn.
> Otázky sú vytiahnuté z reportov študentov (Excel komisie), týkajúce sa oblasti „Bezpečný kód“. Číslovanie v Exceli nezodpovedá zadaniu. Pri každej je zhrnuté, čo skúšajúci chce počuť, + stručná modelová odpoveď.

### Autentizácia, autorizácia, riadenie prístupu

**Q (Dohnal, Pitner): Vysvetlite rozdiel medzi autentizáciou a autorizáciou, aké sú metódy autentizácie, ACL.**
A: **Autentizácia** = overenie, _kto si_ (heslo, token, biometrika, kontext). **Autorizácia** = určenie, _čo smieš_ (aké práva). **Riadenie prístupu** to presadzuje cez referenčný monitor (ACL/capabilities, DAC/MAC/RBAC). 4 faktory: niečo, čo poznám/mám/som/kde som. ACL = matica práv uložená po objektoch (kto má prístup k objektu); capabilities = po subjektoch.

**Q (Macák 2026): Vlastnosti bezpečného systému + riadenie prístupu + typy prístupu.**
A: **CIA** – Confidentiality (šifrovanie), Integrity (hashe/podpisy), Availability (redundancia, rate-limiting). Útoky narušujú jednotlivé vlastnosti (odpočúvanie, modifikácia, DoS). Riadenie prístupu: **RBAC** (roly), **ACL**, **matica oprávnení**. Typy prístupu k objektu: `r`, `w`, `rw`, `x`.

**Q (Dohnal): Ako ukladať heslá? Hashovanie, solenie.**
A: Nikdy v otvorenom tvare. **Hash** (jednosmerný), **pomalá** funkcia (bcrypt/Argon2), **soľ** (náhodná, proti rainbow tables a rovnakým heslám), prípadne **korenie** (tajná soľ oddelene). UNIX: `$6$soľ$hash` (SHA-512).

### Biometrika

**Q (Bartek 2018, Oujezský 2024, Batko 2021): Typy biometrík, ako sa dajú zneužiť, hlavná nevýhoda, živosť, FAR/FRR.**
A: Typy: fyziologické (odtlačok, dúhovka, sietnica, geometria ruky, tvár) × behaviorálne (podpis, hlas, klávesnica). **Hlavná nevýhoda: nedajú sa zmeniť** pri kompromitácii (na rozdiel od hesla) a **nie sú tajné**. **FAR** = nesprávne prijatie (bezpečnostné riziko), **FRR** = nesprávne odmietnutie (komfort); vyvažujú sa prahom, **EER** = bod rovnosti (vedieť nakresliť graf). **Živosť** bráni podvodu gumovým prstom/fotkou. Multimodalita (viac biometrík) zvyšuje bezpečnosť; biometrika najlepšie ako **doplnková** metóda.

**Q (Batko 2024): Biometrika vs heslá.**
A: Biometriku nemožno zabudnúť/stratiť, ale nemožno ju zmeniť a nie je tajná; má variabilitu (FAR/FRR), heslo má binárnu zhodu a možno ho meniť/resetovať.

### Elektronický/digitálny podpis, PKI

**Q (Švenda, Ošlejšek, Sedmidubský, Krhovják 2024): Ako funguje digitálny podpis? Prečo sa dokument hashuje? Vlastnosti hashu? CA, PKI, RA, revokácia.**
A: Dokument sa **zahashuje** (rýchlosť – asymetrika je pomalá, pevná dĺžka), hash sa **zašifruje privátnym kľúčom** → podpis. Overenie: **verejným kľúčom** dešifrujem podpis a porovnám s vlastným hashom dokumentu. Zaisťuje integritu, autenticitu, nepopierateľnosť. **PKI:** integritu verejného kľúča zaisťuje **certifikát** podpísaný **CA** (strom autorít), **RA** overuje žiadateľa. **Overenie certifikátu** = cesta k dôveryhodnej CA + nevypršal + nie je revokovaný (**CRL/OCSP**).

**Q (Krhovják 2021): Druhy podpisov – elektronický, zaručený, uznávaný, digitálny.**
A: Podľa eIDAS: **(jednoduchý) elektronický** → **zdokonalený (čes. zaručený, AdES)** (jednoznačné spojenie, výhradná kontrola, detekcia zmeny) → **kvalifikovaný (QES)** (QSCD + kvalifikovaný certifikát = rovnocenný vlastnoručnému). **Uznávaný** (ČR) = zdokonalený na kvalifik. certifikáte / QES pre úrady. „Digitálny podpis“ = technický pojem (asymetrická krypto), „elektronický“ = právny pojem.

**Q (Plhák 2025/2026, Batko 2021): Čo sa stane pri kompromitácii privátneho kľúča?**
A: **Kľúč používateľa:** útočník podpisuje jeho menom → nutná **revokácia** certifikátu, nový pár; predtým vytvorené podpisy spochybnené. **Kľúč CA:** útočník vydáva falošné certifikáty → kompromitácia celej hierarchie.

**Q (Zlatuška 2023): Vlastnosti hashovacej funkcie.**
A: Jednosmernosť (preimage), odolnosť voči 2. vzoru, kolízna odolnosť, pevná dĺžka, lavínový efekt. (Zlatuška nemá v obľube frázu „ideálne bezkolízna“ – radšej hovoriť o 1./2. preimage.)

**Q (Krhovják): Hashovanie s kľúčom vs bez kľúča.**
A: Bez kľúča = bežný hash. S kľúčom = **MAC/HMAC** – integrita + autenticita pomocou zdieľaného tajomstva.

### Autentizácia strojov a aplikácií

**Q (Rebok 2025): Autentizácia počítačov, kto rozdáva kľúče v asymetrickej kryptografii, podpisovanie.**
A: Stroje: challenge-response so zdieľaným tajomstvom (GSM/SIM `Ki`), vzájomná autentizácia cez TLS/certifikáty. Verejné kľúče „rozdáva“/certifikuje **CA** v rámci PKI. Podpisovanie = privátnym kľúčom nad hashom.

**Q (secure coding): Ako riešiť autentizáciu v aplikácii?**
A: Nerobiť vlastný systém! Použiť **OIDC/OAuth/SAML/SSO**, MFA, API tokeny/JWT, role-based model, secret management (Vault).

### Bezpečný kód

**Q (Spurný/Ročkai 2024): Typické bezpečnostné chyby, SQL injection, buffer overflow, stack vs heap.**
A: SQLi (vstup do dopytu → mitigácia PreparedStatement), buffer overflow (zápis za buffer). **Stack** = lokálne premenné + návratová adresa (prepísanie → presmerovanie behu, ROP); **heap** = dynamická alokácia. Ochrany: DEP, ASLR, stack canary, CFI.

**Q (Jakubíček 2024): Typické chyby + súbežnosť + buffer overflow.**
A: BO = nedostatočná kontrola dĺžky vstupu (`gets`), súvisí s pamäťou (C, OS). **Súbežnosť** = race condition (neatomické operácie, **TOCTOU** – medzi kontrolou práv a použitím), deadlock; mitigácia zámky/atomické operácie, detekcia Valgrind Helgrind.

**Q (Lexa 2025): Princípy bezpečného kódu, penetračné testy, príklady útokov.**
A: Princípy: **validácia vstupu**, ukončiť spracovanie pri chybe, ošetriť výnimky, least privilege, default deny, defense in depth, nevynachádzať krypto. **Penetračný test** = simulácia reálneho útoku na praktické overenie. Útoky: **SQL injection, XSS**, buffer overflow.

**Q (Krhovják 2024): Bezpečný kód – podpis, hash, statická a dynamická analýza, injection, buffer overflow, elektronická známka.**
A: viď vyššie + **statická** analýza (SAST, bez spustenia, taint/CFG, false positives, Coverity/CodeQL) × **dynamická** (DAST, spustenie + pokrytie, Valgrind, fuzzing). Injection = vstup interpretovaný ako kód/príkaz. **Elektronická známka** ≈ elektronická pečať (podpis právnickej osoby).

**Q (Plhák 2024/2026): Prečo šifrovanie/hash/digitálny podpis a v akom poradí?**
A: Typicky **hash → podpis (šifrovanie hashu privátnym kľúčom) → šifrovanie správy** (symetricky, kľúč chránený asymetricky). Hash zaisťuje integritu, podpis autenticitu/nepopierateľnosť, šifrovanie dôvernosť. Poradie: podpísať (hash) a potom šifrovať (alebo podľa schémy).

**Q (Batko 2025): Módy blokových šifier, útoky na šifry.**
A: Módy (ECB/CBC/CTR/GCM), GCM/CCM zaisťujú autenticitu (AEAD). Prúdové × blokové. Útoky: pasívne/aktívne, kryptoanalýza, **MiTM**, **replay attack**.

**Q (L08, Batko 2025 replay): Autentizačné protokoly, challenge-response, replay attack, Kerberos.**
A: **Challenge-response** overí identitu bez vyzradenia tajomstva; proti **replay** sa používa nonce/sekvenčné číslo/časová pečiatka. **Kerberos** = symetrická autentizácia cez dôveryhodný server (**KDC**), ktorý vydá **ticket** a relačný kľúč; klienti spolu kľúče nezdieľajú. Útoky: impersonácia, replay, prelínanie, MiTM. **Diffie-Hellman** ustanoví kľúč, ale bez autentizácie je zraniteľný na MiTM. **Zero-knowledge** (Fiat-Shamir) dokazuje znalosť bez odhalenia.

---

## 11. Rýchle opakovanie pred skúškou (checklist)

- [ ] 4 faktory autentizácie + čo je/nie je 2FA
- [ ] Ukladanie hesiel: hash + soľ + korenie + pomalá funkcia; UNIX/Windows
- [ ] ACL vs capabilities; DAC/MAC/RBAC; Bell-LaPadula (NRU/NWD); Biba
- [ ] Princípy: least privilege, default deny, separation of duties, defense in depth
- [ ] FAR/FRR/EER (vedieť nakresliť), FTE/FTA, živosť, biometrika sa nedá zmeniť/nie je tajná
- [ ] Digitálny podpis: hash → podpis privátnym kľúčom → overenie verejným; prečo hash
- [ ] PKI: certifikát, CA (strom), RA, overenie platnosti, revokácia (CRL/OCSP)
- [ ] eIDAS úrovne: jednoduchý / zdokonalený (AdES) / kvalifikovaný (QES); uznávaný; pečať
- [ ] Kompromitácia privátneho kľúča používateľa × CA
- [ ] Autentizácia strojov: GSM/SIM challenge-response, EMV (SDA/DDA/CDA), HSM
- [ ] Autentizácia aplikácií: OAuth/OIDC/SAML/JWT, nerobiť vlastnú auth
- [ ] Typické chyby: SQLi (PreparedStatement), XSS, buffer overflow (stack vs heap), type overflow, format string, Heartbleed
- [ ] Súbežnosť: race condition, TOCTOU
- [ ] SAST vs DAST, taint analysis, false positive/negative, Valgrind, fuzzing (AFL/coverage), sanitizery
- [ ] Threat modeling: STRIDE, attack trees, DREAD
- [ ] Penetračné testovanie: black/grey/white-box, fázy, nástroje
- [ ] Hardening: DEP, ASLR, stack canary, CFI
- [ ] CWE vs CVE vs OWASP Top 10

---

## Na overenie v prednáškach

> [!warning] Miesta, ktoré preklad necháva tak, ako sú v origináli
>
> - **FAR ako chyba I. druhu (dôležité):** v biometrickej literatúre je to obyčajne naopak, FRR = chyba I. druhu a FAR = chyba II. druhu. Závisí to od zvolenej nulovej hypotézy. Bezpečnejšie je povedať „nesprávne prijatie“ a „nesprávne odmietnutie“ a čísla druhov si overiť v PV157.
> - **SQL injection ako „OWASP #2“:** poradie sa medzi vydaniami mení (v OWASP Top 10 2021 bola Injection na 3. mieste). Neuvádzaj číslo bez roku.
> - **Markanty a ISO 19794-4:** časť 4 popisuje obraz odtlačku, markanty (minutiae) sú v časti 2.
> - **NTLMv2:** je to autentizačný protokol typu výzva–odpoveď, nie formát uloženia hesla. Uložený je stále NT hash.
> - **„Hash sa zašifruje privátnym kľúčom“:** bežné zjednodušenie, ktoré sedí na RSA. Napríklad ECDSA nič nešifruje, podpis sa počíta a overuje inak.
> - **Odkaz na DEP/ASLR:** originál v sekcii 2.4 odkazuje na §6, správne je §9. V preklade je to opravené.
