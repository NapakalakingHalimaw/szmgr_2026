#flashcards/dev-5

# Kartičky: DEV 5 Bezpečný kód

Poznámky: [DEV 5 Bezpečný kód](../dev-5-bezpecny-kod.md)

## Autentizácia a prístup

Čo je CIA triáda?::Confidentiality (dôvernosť), Integrity (integrita), Availability (dostupnosť)

Autentizácia vs. autorizácia vs. riadenie prístupu?::Overenie, kto som. Určenie, čo smiem. Mechanizmus, ktorý to pri každom prístupe presadí.

Aké sú 4 faktory autentizácie?::Niečo, čo poznám, čo mám, čo som, a kde som

Je heslo + PIN dvojfaktorová autentizácia?::Nie, oboje je znalosť. 2FA potrebuje rôzne faktory, napr. token + PIN.

Ako správne ukladať heslá?::Pomalý hash (Argon2, bcrypt) s náhodnou soľou, prípadne s korením uloženým mimo databázy

Soľ vs. korenie (pepper)?::Soľ je náhodná, uložená pri hashi, bráni rainbow tables. Korenie je tajné a uložené oddelene.

ACL vs. capabilities?::ACL je pri objekte (kto k nemu smie). Capabilities sú pri subjekte (kam smie).

DAC vs. MAC vs. RBAC?::Rozhoduje vlastník objektu, systémová politika, alebo rola používateľa

Bell-LaPadula vs. Biba?::BLP chráni dôvernosť: no read up, no write down. Biba chráni integritu: no read down, no write up.

Least privilege, default deny, separation of duties?::Len nevyhnutné práva, zakázané všetko nepovolené, citlivú akciu schvaľuje viac osôb

## Biometrika

Verifikácia vs. identifikácia?::Porovnanie 1:1 so známou identitou vs. hľadanie 1:n v databáze

FAR vs. FRR vs. EER?::FAR: prijatie podvodníka. FRR: odmietnutie oprávneného. EER: bod, kde sa rovnajú.

Čo sa stane s FAR a FRR pri prísnejšom prahu?::FAR klesne, FRR stúpne

Aké sú hlavné problémy biometriky?::Nedá sa zmeniť, nie je tajná, je to citlivý osobný údaj a zhoda nikdy nie je stopercentná

Čo je test živosti?::Overenie, že vzorka pochádza od živej a správnej osoby, nie z atrapy alebo fotky

Uveď fyziologické a behaviorálne biometriky.::Odtlačok, dúhovka, sietnica, tvár, ruka. Podpis, hlas, písanie na klávesnici.

## Podpis a PKI

Ako vzniká a overuje sa digitálny podpis?
?
1. Dokument sa zahashuje
2. Hash sa podpíše privátnym kľúčom
3. Overovateľ verejným kľúčom získa hash z podpisu
4. Porovná ho s vlastným hashom dokumentu

Prečo sa podpisuje hash a nie celý dokument?::Asymetrická kryptografia je pomalá a hash má pevnú krátku dĺžku

Čo zaisťuje digitálny podpis?::Integritu, autenticitu a nepopierateľnosť, nie dôvernosť

Aké vlastnosti má kryptografický hash?::Odolnosť voči nájdeniu vzoru, druhého vzoru a kolízií, pevná dĺžka, lavínový efekt

Hash vs. HMAC?::Hash je bez kľúča. HMAC používa zdieľaný kľúč a zaisťuje aj autenticitu.

Načo je certifikát, CA a RA?::Certifikát viaže identitu na verejný kľúč, CA ho podpisuje, RA overuje žiadateľa

Ako overiť platnosť certifikátu?::Reťaz podpisov po dôveryhodnú CA, časová platnosť, revokácia cez CRL alebo OCSP

Unikne privátny kľúč používateľa vs. CA?::Používateľ: revokácia a nový pár. CA: dajú sa vydať falošné certifikáty, padá celá hierarchia pod ňou.

Aké sú úrovne podpisu podľa eIDAS?::Jednoduchý, zdokonalený (čes. zaručený, AdES), kvalifikovaný (QES), ktorý je rovnocenný vlastnoručnému

Podpis vs. pečať podľa eIDAS?::Podpis patrí fyzickej osobe, pečať právnickej

## Stroje a protokoly

Ako funguje challenge-response?::Overovateľ pošle náhodnú výzvu, druhá strana z nej a tajomstva vypočíta odpoveď. Tajomstvo sa neprenáša.

Ako sa brániť proti replay útoku?::Nonce, sekvenčné číslo alebo časová pečiatka

Ako funguje Kerberos?::Dôveryhodný server (KDC) vydá ticket a relačný kľúč, klient sa ním preukáže službe

SDA vs. DDA pri EMV?::SDA overí len statické podpísané dáta. DDA odpovedá na výzvu kľúčom v karte a odhalí kópiu.

OAuth vs. OIDC vs. SAML?::Delegovaná autorizácia, autentizácia nad OAuth, XML štandard na SSO

## Chyby v kóde

Čo je SQL injection a ako sa jej brániť?::Vstup zmení dopyt. Obranou sú parametrizované dopyty (PreparedStatement).

Čo je XSS a ako sa mu brániť?::Cudzí skript sa spustí v stránke iného používateľa. Obranou je enkódovanie výstupu a CSP.

Čo je buffer overflow a čo hrozí na stacku?::Zápis za hranicu bufferu. Na stacku môže prepísať návratovú adresu a presmerovať beh.

Stack vs. heap?::Stack: lokálne premenné a návratové adresy. Heap: dynamicky alokovaná pamäť.

Aké ochrany sťažujú buffer overflow?::DEP, ASLR, stack canary, Control Flow Integrity, bezpečné jazyky

Prečo je printf(argv[1]) nebezpečné?::Útočník dodá formátovací reťazec a číta (alebo cez %n zapisuje) pamäť

Čo je TOCTOU?::Race condition medzi kontrolou práv a použitím objektu, útočník ho medzitým vymení

Čo spôsobilo Heartbleed?::OpenSSL verilo dĺžke z paketu a poslalo až 64 kB cudzej pamäte

## Detekcia

SAST vs. DAST?::SAST skúma kód bez spustenia. DAST sleduje bežiaci program s reálnymi vstupmi.

False positive vs. false negative?::Nahlásená chyba, ktorá neexistuje, vs. skutočná chyba, ktorú nástroj nenahlásil

Čo je taint analysis?::Sledovanie toku nedôveryhodných dát až do citlivej operácie

Čo je fuzzing a jeho typy?::Generovanie vstupov a sledovanie pádov. Mutation vs. generation-based, blackbox vs. coverage-guided.

Rozpíš STRIDE.::Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege

Aké sú fázy a typy penetračného testu?::Prieskum, skenovanie, exploitácia, post-exploitácia, report. Black, grey a white-box.

CWE vs. CVE?::CWE je katalóg typov slabín, CVE zoznam konkrétnych zraniteľností
