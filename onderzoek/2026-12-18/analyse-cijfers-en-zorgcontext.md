# Diabetes in cijfers — analyse en uitvoeringsplan

**Historische analyse, eerste onderzoeksfase.** Later op 18-12-2026 zijn de IMA-exports wel gecontroleerd en is Diabetes in cijfers gepubliceerd. De samenwerkingscontext staat nu op de aparte pagina `lokale-cijfers-en-zorgcontext.html`. De eerdere bevindingen hieronder blijven als faseverslag behouden; zie `actualisering-na-publicatie.json` voor de actuele stand.

Onderzoeksdatum: 18 december 2026. Doel: bestaande uitleg en kaarten behouden en verbeteren, gegevens controleerbaar actualiseren en een afzonderlijk onderdeel over Hasselt en de eerstelijnszorg voorbereiden voor gebruik richting eind 2027.

Dit document is een analyse en implementatiespecificatie voor Diabetes in cijfers. Bijstelling: de strategische zorgcontext is inmiddels uitsluitend in het samenwerkingsdossier verwerkt; uitbreiding van Diabetes in cijfers blijft een afzonderlijke uitvoeringsstap. De website en de online kaarten zijn hiermee nog niet aangepast. Er is geen volledige nieuwe IMA-export gevalideerd.

## 1. Besluit

Behoud Diabetes in cijfers als herkenbaar geheel met een beknopt overzicht en afzonderlijke verdiepingspagina’s. Voeg een eigen onderdeel **Hasselt en omgeving — gezondheid en zorg** toe. Geef daarin Hasselt, inclusief Kortessem, en ELZ Herkenrode bijzondere aandacht. Blijf België en Limburg als vergelijkingskader gebruiken.

De belangrijkste verbetering is een gemeenschappelijke, controleerbare basis voor gebiedsgrenzen, cijfers, kaarten en uitleg. De nieuwsbrief is aanleiding voor uitbreiding met zorgcontext; ze bewijst geen nieuwe diabetesjaargang en vervangt geen controle van bestaande cijfers.

## 2. Wat het onderzoek heeft vastgesteld

### Actieve lokale toepassing

Het dashboard verwijst voor de lokale toepassing naar de centrale bron `Diabetes-Hasselt-website/diabetes-in-cijfers/`. De huidige ingang bestaat uit `index.html`, met twee aparte pagina’s voor België/provincies en Limburgse gemeenten. De oudere ingang `diabetes-in-cijfers.html` verwijst door naar deze map. Dit past bij de beheerafspraak van 7 december 2026: geen nieuwe ontwikkelkopie in de oude Documents- of Laragon-bron maken.

De plaats in de dashboardcatalogus is **Diabetescijfers**. Daar staat daarnaast een online kaartlink naar `https://fredje4711.github.io/belgie_evolutie/iframe%20versie/`, beschreven als evolutie 2013–2023. De lokale tabellen gaan tot 2024. Dat is een vastgesteld verschil tussen de verwijzingen en beschrijvingen. De actuele online kaartinhoud kon niet worden uitgelezen; daarom is niet vastgesteld of de online kaart zelf inmiddels verder is bijgewerkt. Een oudere bewaarde HTML-controle is geen bewijs van de huidige online toestand.

### Historische bedoeling

De eerdere conversatie “Interpreteren van diabetescijfers” bevestigt de keuze voor een overzichtspagina met aparte verdiepingspagina’s, duidelijke terugknoppen, weinig overbodige witruimte en publieksgerichte uitleg. Behoud die opzet.

In “Python script voor kaart” vroeg de gebruiker op 15 juli 2026 expliciet om de huidige situatie, alle vroegere gemeenten van het werkgebied ingekleurd en de vroegere grenzen binnen fusiegemeenten subtiel zichtbaar. Die kaartopdracht betreft de herkenbaarheid van het werkgebied. Zij bewijst op zichzelf niet dat alle statistische reeksen al correct naar nieuwe grenzen zijn omgerekend.

Het historische werkgebied omvatte twaalf vroegere gemeenten: Alken, Bilzen, Borgloon, Diepenbeek, Hasselt, Herk-de-Stad, Herstappe, Hoeselt, Kortessem, Tongeren, Wellen en Zonhoven. Met de drie betrokken fusies correspondeert dat met negen huidige gemeenten. Dit historische werkgebied mag niet automatisch als een bevestigd toekomstig werkgebied of als ELZ Herkenrode worden gepresenteerd.

### Bestaande cijfers

De hoofd- en detailpagina’s bevatten verschillende gebiedsindelingen. Voorbeelden: Tongeren-Borgloon 86 per 1.000 op de hoofdpagina, tegenover Tongeren 88 en Borgloon 79 in de detailreeks; Bilzen-Hoeselt 81 op de hoofdpagina, tegenover Bilzen 79 en Hoeselt 86 in de detailreeks. Dit bewijst een verschil in presentatie en afbakening, niet welke waarde fout is. De oorspronkelijke exportmetadata moeten uitsluitsel geven.

De hoofdtabel telt 38 huidige gemeenten inclusief de rij voor Herstappe zonder waarde; de historische detailtabel telt 41 rijen met waarden. Het verschil past bij fusies en ontbrekende waarden en vereist uitleg. Herstappe mag niet als nul worden verwerkt of uit andere gemeenten worden afgeleid.

De ongewogen gemiddelden zijn opnieuw berekend uit de 41 detailrijen: 50,3171 in 2014 en 82,8293 in 2024. De gepubliceerde afrondingen 50,3 en 82,8 en de afgeronde jaarreeks stemmen daarmee overeen. Dit bevestigt de rekenkundige consistentie. Het is geen nieuwe validatie van alle invoercijfers en geen provinciale prevalentie. Gebruik voor uitspraken over Limburg bij voorkeur de officiële provinciale reeks.

## 3. Gemeentegrenzen en kaarten

### Voorkeursoplossing

Gebruik de huidige grenzen als standaard voor de actuele overzichtskaart. Toon vroegere grenzen subtiel als extra herkenningslaag. Vermeld het grensjaar apart van het gegevensjaar. Toon bij Hasselt bijvoorbeeld expliciet of Kortessem in het cijfer is inbegrepen.

Voor historische reeksen heeft een volledig naar dezelfde grenzen herrekende officiële reeks de voorkeur. Als die ontbreekt, behoud dan de oude gebieden als afzonderlijke historische reeksen met hun eigen labels. Verbind een oud Hasselt-cijfer niet ongemerkt met een cijfer voor Hasselt inclusief Kortessem. Alleen de naam veranderen is geen herberekening.

Hanteer afzonderlijk:

| Kaartlaag | Betekenis | Gebruik |
|---|---|---|
| Diabetesregistratie | Waarde voor een bepaalde indicator, periode en gebied | Omvang en spreiding |
| Huidige gemeenten | Bestuurlijke grenzen met vastgelegd grensjaar | Herkenning en vergelijking |
| Vroegere grenzen | Historische onderverdeling | Uitleg bij fusies en oude reeksen |
| ELZ Herkenrode | Werkgebied van de eerstelijnszone | Samenwerking en zorgcontext |
| Werkgebied van de werking | Eigen geografische focus, indien bevestigd | Bereik en activiteiten |

ELZ Herkenrode omvat Alken, Diepenbeek, Hasselt, Herk-de-Stad en Zonhoven. Kortessem ging met de fusie naar deze zone. Een ELZ-reeks op oude grenzen is daardoor niet zonder meer vergelijkbaar met een actuele reeks.

### Rekenregels

Neem officiële fusie- en ELZ-cijfers rechtstreeks over als de definities passen. Bereken een gecombineerd cijfer alleen met de passende tellers en noemers uit dezelfde bron, hetzelfde jaar en dezelfde populatie. Voor prevalentie per 1.000 is de basis `1.000 × som tellers / som noemers`. Neem nooit het gewone gemiddelde van gemeentelijke percentages als cijfer voor een fusiegemeente of ELZ. Met uitsluitend afgeronde percentages ontstaat hoogstens een benadering; geef die niet de status van een officieel cijfer.

Gebruik geen actuele Statbel-bevolking om een exact aantal IMA-patiënten te suggereren. De IMA-indicator heeft een eigen populatieafbakening. Voor gestandaardiseerde waarden is eenvoudig samenwegen evenmin voldoende.

### Kaartbediening

Behoud de herkenbare kaart en voeg een leesbare tabel toe als volwaardig alternatief. Een aanklikbaar gebied toont naam, afbakening, indicator, jaar, eenheid, waarde en bron. Historische grenzen krijgen een andere lijnstijl. Gebruik kleur nooit als enige informatiedrager. Geef ontbrekende gegevens een expliciete status en geen kleur die nul betekent. Voor vergelijkingen door de tijd blijven legenda en klassengrenzen gelijk; toon een gewijzigde schaal duidelijk.

## 4. Inhoudelijke correcties en broncontrole

De officiële IMA-metadata beschrijven behandeling met medicatie en/of opvolging via diabeteszorgsystemen. De eenheid is aantal per 1.000 rechthebbenden van de Belgische ziekteverzekering. Gebruik daarom een korte, begrijpelijke beschrijving van geregistreerde behandeling/opvolging, met de precieze definitie beschikbaar bij de bron. Stel deze cijfers niet gelijk aan alle werkelijke diabetes of uitsluitend type 2.

Controleer bij iedere export indicatorcode, meetjaar, noemer, leeftijd, geslacht, gebiedsversie, standaardisatie, eenheid en ontbrekende waarden. De metadata bevatten een spanning tussen codering per 1.000 en een formule met factor 100. Controleer daarom de expliciete uitvoereenheid van de gebruikte export; neem geen conversie aan op basis van alleen die formule.

Een geografisch verschil kan mede met leeftijdsopbouw samenhangen. Beschrijf de ruwe waarde als lokale geregistreerde omvang; gebruik een beschikbare gestandaardiseerde reeks afzonderlijk voor vergelijkingen. Een hogere ruwe waarde bewijst geen slechter lokaal beleid. Een stijging is evenmin vanzelf een stijging van nieuwe diagnoses: opsporing, registratie, behandeling en overleving kunnen meespelen. Toets mogelijke wijzigingen in zorgregistratie voordat oorzaken aan de reeks worden verbonden.

Vermeld afzonderlijk: gegevensjaar, bronpublicatie indien bekend, controledatum en datum van aanpassing. De huidige tekst “IMA-AIM update 2024” kan duidelijker als “Gegevensjaar 2024”. Een controle in december 2026 maakt de gegevens geen cijfers van 2026.

## 5. Afzonderlijk onderdeel: Hasselt en omgeving — gezondheid en zorg

Plaats op de bestaande hoofdpagina een kort blok na de Limburgse informatie en vóór het wereldwijde kader, met een opvallende knop naar een nieuwe verdiepingspagina. Bijvoorbeeld:

> Wat betekenen de cijfers voor Hasselt en de omliggende gemeenten? Bekijk diabetes, zorggebruik en toegankelijkheid in hun lokale context.

Gebruik binnen de nieuwe pagina de volgende inhoudelijke volgorde:

1. **Hasselt in beeld.** Geverifieerde diabeteswaarde, gegevensjaar, gebied inclusief/exclusief Kortessem, vergelijking met Limburg en Vlaanderen waar definities overeenkomen. Een korte uitleg bij de leeftijdsopbouw.
2. **De regio in beeld.** ELZ Herkenrode en haar vijf huidige gemeenten. Toon een officieel zonecijfer als dat beschikbaar en passend is; anders afzonderlijke gemeentecijfers zonder een verzonnen ELZ-totaal.
3. **Zorggebruik en toegankelijkheid.** Beperkte selectie uit de lokale IMA-rapporten, met per onderwerp een begrijpelijke betekenis en gebruiksgrens.
4. **Wat kan dit lokaal betekenen?** Concreet beschreven aanknopingspunten voor begrijpelijke informatie, bereikbare activiteiten, ontmoeting en warme doorverwijzing.
5. **Bronnen en leeswijzer.** Bronnen, exportdatum, afbakening, definities en een korte uitleg van verschillen tussen bronnen.

### Keuze van aanvullende onderwerpen

| Onderwerp | Prioriteit | Waarde voor het dossier | Grens aan de interpretatie |
|---|---|---|---|
| Leeftijd en bevolking | Hoog | Omvang en samenstelling van de lokale doelgroep | Geen exacte IMA-teller uit inwoneraantal afleiden |
| Huisartsencontacten | Hoog | Context voor aansluiting op eerstelijnszorg | Alle inwoners zijn niet hetzelfde als diabetespatiënten; meer contacten bewijst geen betere zorg |
| Verhoogde tegemoetkoming | Hoog | Aanwijzing voor vragen over financiële toegankelijkheid | Geen individuele armoedediagnose |
| Polyfarmacie | Middel | Context voor complexe zorg en begrijpelijke ondersteuning | Geen indicator uitsluitend voor diabetes of automatisch verkeerd medicatiegebruik |
| Mondzorg | Middel | Breder beeld van zorggebruik en toegankelijkheid | Een algemeen bezoekcijfer bewijst geen diabetescomplicaties |
| Spoedgebruik | Later | Brede zorgcontext wanneer goed uitlegbaar | Niet voorstellen als vermijdbare diabetesopnames |
| Perinatale zorg | Later/gericht | Alleen relevant bij een duidelijk afgebakende vraag | Niet vermengen met de diabetesindicator die zwangerschapsdiabetes uitsluit |

Presenteer aanvankelijk hoogstens vier tot zes kernindicatoren. Voeg geen omvangrijke algemene gezondheidsdatabank toe. Verwerk bevragingssignalen uit de ELZ-omgevingsanalyse naast registratiedata met hun eigen bron en datum. Verschillende meetmethoden mogen elkaar toelichten, maar zijn geen gezamenlijke rekenreeks.

De Lokale Kerncijfers zijn volgens de geraadpleegde bronnen beschikbaar voor verhoogde tegemoetkoming/vervangingsinkomen, huisartsencontacten, mondzorg, perinatale zorg en polyfarmacie. Diabetes is hiermee niet als nieuw lokaal rapport bevestigd. Gebruik voor diabetes de bestaande Atlas-indicatoren.

## 6. Betekenis voor de samenwerking tegen eind 2027

Het bestaande zelfstandige samenwerkingsdossier voor Hasselt bevat al beleidsbronnen, mogelijke partners en onderzoek naar zorgdrempels. Houd dat dossier als plaats voor strategie en opvolging. Diabetes in cijfers krijgt de openbare, neutrale onderbouwing. Een koppeling tussen beide voorkomt twee tegenstrijdige cijferverhalen.

Het ELZ-beleidsplan 2027–2032 sluit aan bij begrijpelijkheid en bekendheid van zorg, samenwerking en geïntegreerde zorg. Formuleer bijdragen van jullie werking als voorstellen die daarop kunnen aansluiten. Een bronverwijzing is geen partnerschap, erkenning of toezegging.

Gebruik telkens de opbouw **waarneming → betekenis → mogelijke bijdrage → wat nog moet worden getoetst**. Bijvoorbeeld: een bevragingssignaal over digitale drempels kan aanleiding zijn voor een voorstel voor een begeleide informatiesessie. De vraag of er lokaal behoefte aan en draagvlak voor bestaat blijft afzonderlijk te toetsen. Een gemeentelijke diabeteswaarde bewijst niet welke wijk een bepaalde activiteit nodig heeft.

Mogelijke proefactiviteiten: een begrijpelijke informatiesessie via een lokaal dienstencentrum; begeleide uitleg over bestaande verwijshulpen; een toegankelijke ontmoetings- of beweegactiviteit met passende doorverwijzing. Houd geregistreerde deelnemers, tevredenheid en bruikbaarheid van verwijzing als mogelijke procesmetingen bij. Beloof geen aantoonbare daling van gemeentelijke diabetesprevalentie door een korte proef.

Voor eind 2027 is een printbare samenvatting nuttig: gecontroleerde lokale cijfers, territoriale uitleg, enkele relevante zorgdrempels en één concreet samenwerkingsvoorstel. De OLE-pagina kondigt een editie in voorjaar 2027 aan zonder precieze datum; het netwerk biedt dus al vóór eind 2027 een mogelijk aanknopingspunt. Er is geen deelname namens jullie geregeld.

## 7. Technische uitvoering

Werk binnen de actuele centrale websitebron. Behoud bestaande URL’s en terugknoppen. Een nieuw hoofdproject, framework, database of bouwproces is voor deze uitbreiding niet nodig.

| Bestanden/onderdelen | Aanpassing |
|---|---|
| `diabetes-in-cijfers/index.html` | Korte lokale duiding, knop naar nieuw deel, heldere dateringen en eenheden |
| `evolutie-limburg-gemeenten.html` | Consistente gebiedslabels, fusie-uitleg, controle van gemiddelden en conclusies |
| `evolutie-belgie-provincies.html` | Brondefinitie, dateringen, eenheden en gevalideerde actualisering |
| Nieuwe `hasselt-en-omgeving.html` | Afzonderlijk onderdeel met lokale indicatoren en praktische betekenis |
| Nieuwe gegevens- en bronbestanden binnen dezelfde map | Eén bron voor gedeelde waarden en gebiedskoppelingen |
| Bestaande online kaarten | Eerst actuele bron en publicatiepad vaststellen, daarna gegevens en grenslagen afstemmen |
| Dashboardverwijzing en eventuele sitemap | Beschrijving en koppelingen laten aansluiten op het uiteindelijke resultaat |

Leg per waarde minimaal indicatorcode, waarde, eenheid, meetjaar, gebiedscode, grensversie, populatiegroep, bron en status vast. Gebruik stabiele gebiedscodes en expliciete fusiekoppelingen in plaats van alleen tekstnamen. Bewaar ruwe bronexports en controleberekeningen apart van de publieke presentatie. Kerninhoud en tabellen blijven leesbaar wanneer scripts of externe kaarten niet laden.

## 8. Uitvoeringsvolgorde en oplevercriteria

1. Leg bronstatus en bestaande versie vast; identificeer de actuele kaartbron.
2. Verzamel officiële exports en lokale rapporten voor dezelfde relevante perioden en gebieden. Controleer ook eventuele correcties aan reeds gepubliceerde jaren.
3. Leg het geografisch model vast: actuele gemeenten, historische gebieden, ELZ en het eventueel bevestigde eigen werkgebied.
4. Valideer cijfers, eenheden, ontbrekende waarden, aggregaties en conclusies. Maak één controlelijst met bronwaarden en afgeleide waarden.
5. Werk de drie bestaande pagina’s gericht bij en bouw de nieuwe lokale verdiepingspagina met gecontroleerde gegevens.
6. Stem kaarten, tabellen, bronkaders en dashboardbeschrijving af. Maak de lokale samenvatting afdrukbaar.
7. Controleer mobiel, tablet, desktop, toetsenbordbediening, kleuronafhankelijke herkenning, tabelalternatieven, terugknoppen en bestaande URL’s. Test ook ontbrekende gegevens en uitval van externe kaarten.

De update is pas inhoudelijk gereed wanneer elke kaartwaarde herleidbaar is tot een passende export, fusies geen verborgen reeksbreuk veroorzaken, een ELZ-cijfer geen ongewogen gemeentegemiddelde is en iedere aanvullende indicator duidelijk maakt welke bevolking en periode zij beschrijft.

Plan een gerichte broncontrole in het eerste kwartaal van 2027 en opnieuw vóór het bestuurlijke gebruik eind 2027. Volgens de IMA-metadata worden diabetesstatistieken jaarlijks in Q1 aangevuld met kalenderjaar minus twee. Dat maakt controle op 2025 in 2027 logisch, maar is geen garantie dat die gegevens al gepubliceerd zijn. Er is geen automatische bewaking ingesteld.

## 9. Bronnen en onderzoeksgrenzen

- Bijgevoegde IMA-nieuwsbrief december 2026: Lokale Kerncijfers; updates bevolking, huisartsenzorg en spoedgebruik tot 2024; geen aangekondigde nieuwe diabetesjaargang.
- Actuele lokale bronbestanden en dashboardroutering, gelezen op 18-12-2026; rekenkundige controle van de 41 detailrijen uitgevoerd.
- Historische chats “Interpreteren van diabetescijfers” en “Python script voor kaart”: ontwerpintentie en kaartwensen. Historische instructies zijn context, geen nieuwe uitvoeringsopdracht.
- [IMA-metadata prevalentie diabetes](https://metadata.ima-aim.be/nl/app/Atlas/stat_002_001_At): definitie, eenheid, uitsluitingen en updatefrequentie, online gelezen.
- [IMA Atlas diabetes](https://atlas.ima-aim.be/mosaic/nl-nl/ima-atlas/doelgroepenzorg/diabetes): ingang bereikbaar via zoektool, maar dynamische waarden niet volledig uitgelezen. Geen nieuwe export gedownload.
- [Lokale Kerncijfers — toelichting eerstelijnszones](https://www.eerstelijnszone.be/nieuws-van-onze-partners): thema’s en gebruik, online gelezen.
- [Over ELZ Herkenrode](https://www.eerstelijnszone.be/over-elz-herkenrode-0): gebied, netwerk en beleidsplan 2027–2032, online gelezen.
- [OLE Hasselt](https://www.eerstelijnszone.be/ole-hasselt): aankondiging voorjaar 2027, online gelezen.
- [VIVEL: fusies en eerstelijnszones](https://www.vivel.be/nieuws/nieuwe-fusies-lokale-besturen-en-impact-op-eerstelijnszones/?p=22688): zoekresultaat bevestigt overgang Kortessem; rechtstreekse pagina kon in deze ronde niet worden geopend.
- Bestaand project `Diabetes-Hasselt-samenwerking-2027`: README, wijzigingslog, bronregister en stadsscanextractie gelezen. Eerdere inhoudelijke broncontrole gedateerd 12-12-2026. De lokaal bewaarde stadsscan geeft Hasselt 8,1% en Vlaanderen 7,6% voor 2024; behandel dit als aanvullende controle op dezelfde IMA-basis, niet als onafhankelijk gemeten bevestiging. De oorspronkelijke beleids-PDF’s konden in deze ronde niet opnieuw via de zoektool worden geopend; ze zijn niet opnieuw volledig beoordeeld.

Nog open vóór een cijfermatige implementatie: actuele online kaartcode en gegevens, verse IMA-exports met gebiedsmetadata, gecontroleerde cijfers per aanvullend lokaal thema en de precieze afbakening van een eventueel toekomstig eigen werkgebied. Deze analyse geeft geen volledige numerieke audit of reeds voltooide implementatie weer.
