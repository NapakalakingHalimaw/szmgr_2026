#flashcards/dev-6

# Kartičky: DEV 6 Používateľské rozhrania

Poznámky: [DEV 6 Používateľské rozhrania](../dev-6-pouzivatelske-rozhrania.md)

## UX a princípy

UX vs. UI?::UI je viditeľná vrstva, cez ktorú sa produkt ovláda. UX je celý zážitok pred použitím, počas neho a po ňom. UI je súčasť UX.

Vymenuj 7 faziet UX Honeycomb.::Useful, usable, desirable, findable, accessible, credible, valuable

Čo znamená CRAP?
?
**Contrast:** odlíšiť, čo je iné, a zvýrazniť dôležité
**Repetition:** opakovať štýl kvôli konzistencii
**Alignment:** všetko zarovnať k niečomu
**Proximity:** súvisiace prvky dať k sebe

Čo hovorí Hickov a Fittsov zákon?::Hick: viac volieb predlžuje rozhodovanie. Fitts: väčší a bližší cieľ sa zasiahne rýchlejšie.

Affordance, signifier, mapping?::Čo prvok umožňuje, čo to naznačuje, a či ovládanie zodpovedá efektu

Vymenuj 5 atribútov použiteľnosti podľa Nielsena.::Learnability, efficiency, memorability, errors, satisfaction

Usability vs. utility?::Utility: robí to, čo potrebujem. Usability: dá sa to dobre používať. Spolu dávajú usefulness.

Vymenuj aspoň päť Nielsenových heuristík.::Viditeľnosť stavu, zhoda s reálnym svetom, možnosť vrátiť krok, konzistencia, prevencia chýb, rozpoznanie namiesto spomínania

Čo by malo spĺňať dobré UI?::Použiteľné, konzistentné, zrozumiteľné, prístupné, so spätnou väzbou a prevenciou chýb

## Proces a výskum

Aké sú fázy design thinking?::Empathize, Define, Ideate, Prototype, Test. Proces je iteratívny, nie lineárny.

Aké tri hľadiská sa stretávajú v UCD?::Desirability (ľudia), viability (biznis), feasibility (technológia)

Čo je Double Diamond?::Najprv nájsť správny problém (Discover, Define), potom správne riešenie (Develop, Deliver)

Aké sú fázy vývoja UI?
?
1. Výskum a analýza
2. Koncept a wireframy
3. Prototyp
4. Vizuálny dizajn
5. Testovanie použiteľnosti
6. Implementácia
7. Nasadenie, meranie a ďalšia iterácia

Aké metódy má user research?::Interview, pozorovanie, think-aloud, dotazníky, card sorting, analytika, desk research

Čo je think-aloud?::Používateľ pri úlohe nahlas hovorí, čo robí a čaká. Ukáže to jeho mentálny model a problémové miesta.

Persona vs. user journey map vs. empathy map?::Fiktívny typický používateľ, jeho cesta cez dotykové body, čo hovorí, myslí, robí a cíti

Načo je card sorting?::Na návrh informačnej architektúry podľa toho, ako si ľudia obsah zoskupujú

Kvalitatívny vs. kvantitatívny výskum?::Kvalitatívny zisťuje prečo na malej vzorke. Kvantitatívny meria koľko na veľkej vzorke.

## Prototypovanie a testovanie

Wireframe vs. mockup vs. prototyp?::Statická štruktúra, statický verný vzhľad, interaktívny model, ktorý sa dá preklikať

Prečo robiť prototyp skôr než kód?::Lacné a rýchle overenie s používateľmi, zjednotenie predstavy v tíme, ľahká iterácia

Low-fi vs. hi-fi prototyp?::Papier alebo klikací wireframe vs. model takmer ako finálny produkt

Aké metriky má kvantitatívne testovanie použiteľnosti?::Úspešnosť úlohy, čas na úlohu, počet chýb, konverzia

Čo je A/B testovanie a čo potrebuje?::Dva varianty naraz pre rôzne skupiny, porovná sa metrika. Potrebuje dosť používateľov na štatistickú významnosť.

Eye-tracking vs. heatmapa?::Meranie pohybu očí vs. agregovaná vizualizácia pozornosti, klikov alebo scrollu

Čo je SUS a aký je priemer?::Dotazník s 10 otázkami na 5-bodovej škále, skóre 0 až 100, nie percentá. Priemer je asi 68.

Čo vedia a nevedia automatizované UI testy?::Overia funkčnosť toku v prehliadači (Playwright). Neoveria zážitok a sú krehké pri zmenách.

Prečo hľadať prvky cez getByRole a nie cez CSS selektor?::Zodpovedá to tomu, ako stránku vníma používateľ, a test prežije zmenu štýlov

## Platformy a technika

Ako sa líši UI pre mobil a desktop?
?
- dotyk a gestá vs. myš a klávesnica
- väčšie ciele a málo miesta vs. vyššia hustota informácií
- prístup ku kamere, polohe a senzorom
- krátke použitie v pohybe vs. dlhá sústredená práca

Čo musí navyše riešiť web?::Responzivitu, kompatibilitu prehliadačov a latenciu siete

Capturing vs. bubbling?::Capturing ide zhora nadol k cieľu, bubbling od cieľa nahor k rodičom

Element, session a persistent state?::Zanikne s elementom, so zatvorením okna, alebo ostáva uložený na disku či serveri

Server-side vs. client-side rendering?::Server vráti hotové HTML, alebo UI zostaví klient z dát z API

MVC vs. MVP vs. MVVM pri UI?::Controller mení model podľa udalostí. Presenter imperatívne aktualizuje pasívny View. ViewModel je prepojený cez data binding.

Čo je Shadow DOM?::Vnútorná štruktúra webového komponentu oddelená od okolitého DOM a CSS

Ako zobraziť tisíce položiek bez straty výkonu?::Virtual list, v DOM sú len viditeľné položky

Načo je bundler, transpiler a linter?::Webpack zabalí moduly, Babel prevedie nový JS na kompatibilný, ESLint hľadá chyby

Uveď príklad zlého UX.::Apple Magic Mouse s nabíjacím portom zospodu, počas nabíjania sa nedá používať
