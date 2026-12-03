# Resource Explorer Releases
Dit zijn de Release Notes voor de Resource Explorer. Release Notes voor de overige onderdelen van CallPro zijn [hier](/releases/v5/release-notes) te vinden.

<br/>

***
## v5.1.2 - 2026-11-30
### Fixed
- Bij het instellen van rechten op resources werden de instellingen niet correct bewaard. Via het control panel en de security role kon wel een resource worden gekoppeld. Met deze update is het direct rechten toekenne op de resource weer functioneel.

### Changed
- In de resource lijst kun je op resource koppelingen met <kbd>Alt+Dubbelklik</kbd> of <kbd>Alt+Enter</kbd> direct de eigenschappen van de resource openen. Dit is hetzelfde als <kbd>right-click</kbd> op de koppeling en de keuze `Resource Eigenschappen` in het context-menu alleen sneller.

### New
- Bij het exporteren van een bellijst kan nu ook als uitvoer json worden gebruikt. Omdat dit een gestructureerd data formaat is kan bij dit formaat ook worden aangegeven dat de belpogingen moeten worden geexporteerd. 
![export json instellingen](media/5.1.2-export-json-settings.png)

Van de belpoging worden een aantal vaste velden geexporteerd. Er kan worden aangegeven of geen, alle of een beperkt aantal belpogingen moet worden geexporteerd. 

|  |  | 
| -- | -- |
| * Sys_calllistid | * Sys_calllistname |
| * Sys_callstatusid | * Sys_callstatusname |
| * Sys_callstatusdatetime | * Sys_attemptid |
| * Sys_campaignid | * Sys_campaignname |
| * Sys_clentryid | * Sys_callagentid |
| * Sys_callagentname | * Sys_entrynote |
| * Sys_attemptnr | * Sys_telnr |
| * Sys_cli | * Sys_dialmode |
| * Sys_trunkid | * Sys_waitbegindatetime |
| * Sys_callsetupdatetime | * Sys_callbegindatetime |
| * Sys_callwrapupdatetime | * Sys_callenddatetime |
| * Sys_righttoobjectstatus | * Sys_righttoobjectstatusname |
| * Sys_createddatetime | * Sys_modifieddatetime |

Als afspraken worden geexporteerd dan komen deze velden mee:

|  |  | 
| -- | -- |
| * Sys_appid | * Sys_appstatusname |
| * Sys_appbegindatetime | * Sys_appenddatetime|
| * Sys_calendarid | * Sys_calendarname |
| * Sys_createddatetime | * Sys_modifieddatetime | 
| * Sys_externalcalendarmodifieddatetime | |
| * Sys_latitude | * Sys_longitude |


> Dit is een experimentele feature, bij vragen of aanvullende wensen laat het ons weten.

***
## v5.1.1 - 2026-09-24
### Fixed
- Het automatisch verversen van de Rapportages werkte niet. De weergave werd wel vernieuwd, maar geen nieuwe data werd opgehaald. Dat is in deze release opgelost.

### Changed
- Als de Resource Explorer wordt gestart en er zijn actieve logmeldingen dan krijgt die folder de focus.

***
## v5.1.0 - 2026-08-17
### New
- Een extra optie bij de `Wijzigen belopdrachten` wizard om bij het wijzigen van de status datum een random tijdstip op de dag te kiezen. Dit kon altijd al maar we hebben er nu een snel-keuze voor gemaakt. De expressie die gebruikt wordt stelt de `status datum` in op een willekeurig tijdstip op de dag. 
> Dit kan worden gebruikt om een import die is gedaan waarbij de belopdrachten in een volgorde stonden die niet de bedoeling is, zoals wanneer de volgorde op bedrijfsnaam stond waardoor nu eerst alle *autobedrijf ...* worden aangeboden.
- In de Maandoverzicht calendar kunnen nu ook weeknummers worden afgebeeld.
![Weeknummers in het maandoverzicht](media/5.0.38-weeknummers-maandoverzicht.png)
- **(vanaf database versie 5.2.0)** Bij de statuscategorie selectie in het Details tabblad van de bellijst kan vanaf v5.2.0 een percentage worden gekozen van belopdrachten die ongeacht de status prioriteit worden aangeboden. Dit is vooral bedoeld om `Nieuwe belopdrachten` aan te bieden voor bellijsten die heel veel actieve terugbellers hebben. Normaal gesproken komt dan de status categorie van de `Nieuwe belopdracht` niet aan bod totdat alle andere belopdrachten met een hogere status prioriteit (lagere waarde) op zijn, of een status datum hebben die in de toekomst ligt. 

    Met deze optie kan worden geforceerd dat in `X %` van de gevallen een belopdracht uit de betreffende statuscategorie wordt aangeboden. Het blijft nodig dat de terugbeltijd in het verleden ligt.

### Changed
- Diverse kleine reistijdberekening verbeteringen voor de Agenda.

***
## v5.0.37 - 2026-07-10
### Changed
* De beperking van maximaal 10 campagnes uit de **Bellijst belvoorraad** rapportage is verwijderd. ![Bellijst belvoorraad meer dan 10 campagnes selecteerbaar](media/5.0.37-bellijst-belvoorraad-max-campagnes.png)Het is nu tevens mogelijk om via de bovenliggende campagne folders alle onderliggende campagnes in een keer te selecteren.
* Bij het importeren van een Suppressielijst kan er nu ook voor worden gekozen om niet het complete bestand te verwerken, maar alleen registraties die sinds een bepaalde datum zijn toegevoegd/bijgewerkt. ![Suppressielijst registraties importeren datum selectie](media/5.0.37-suppressielijst-registraties-importeren.png)Hierdoor kan een totaal bestand met meer dan 1 miljoen records veel sneller worden verwerkt omdat meestal oudere registraties al zijn verwerkt. Bijwerken snelheid gaat hier van meer dan 20 uur naar 15 minuten.

***
## v5.0.36 - 2026-06-30
### Changed
- In de agendamodule een extra optie toegevoegd om de Jaar/Weeknummer control boven de agenda weer zichtbaar te maken.

    ![Menu Beeld \ Week selectie](../script/media/script-agenda-weeknummer-weergave-v5.0.31.png)
- Tevens is in de weergave het weeknummer van de huidige week zichtbaar gemaakt ook als de Jaar/Weeknummer control niet zichtbaar is.

    ![Weergave weeknummer in agendamodule](../script/media/script-weergave-weeknummer-v5.0.31.png)

***
## v5.0.35 - 2026-06-04
### Changed
- Er zijn in het belvloer overzicht nu extra kolommen beschikbaar voor aanvullende inzichten. Het gaat om deze nieuwe kolommen:
    
    * `Positief aantal` - Eerder kon alleen het `Positief/uur` worden afgebeeld, nu is ook het aantal calls met een Positief (statuscategoriegroep) status beschikbaar.
    * `Live/uur` - Dit is `Live call aantal` / `Wait+Call+Wrapup`
    * `Belpoging positief%` - Dit is het percentage `Positief aantal` / `Belpoging aantal`
    * `Live positief%` - Dit is het percentage `Positief aantal` / `Live calls aantal`
- Bij de Importhistorie is de weergave van de importproblemen verbeterd door de cel die het probleem geeft met een kleur te markeren voor alle problemen.
- Bij de Importhistorie is een optie toegevoegd voor het geval het importbestand niet meer op de betreffende locatie staat om deze aan te wijzen zodat toch deze weergave gebruikt kan worden.

***
## v5.0.34 - 2026-04-17
Deze versie van de Resource Explorer komt niet automatisch mee als gebruikers een eerdere versie hebben geinstalleerd. De oorzaak ligt in het signing certificaat 
dat wordt gebruikt om de installer te beveiligen. Door een wijziging in de velden in het nieuwe certificaat, waar wij geen controle over hebben, werkt het nieuwe certificaat niet meer met het oude samen en krijgen gebruikers van v5.0.33 deze update niet aangeboden.
> Om deze versie te installeren dient eerst de oude versie te worden verwijderd van de computer en dan deze versie te worden geinstalleerd via https://installer.callpro.nl

### Fixed
- Het rapport "Bellijst Belvoorraad" kan nu echt maximaal 10 campagnes kiezen zoals de melding aangeeft als je er meer selecteert. Door een genrsgeval fout kon je er maximaal 9 selecteren!
- Het rapport "Agent sessietijden" gaf bij het uitklappen van de dagen een extra regel weer met de som van alle dagen. Die kolom is nu verwijderd!
- Bij het zoeken van campagnes kan nu ook worden gezocht op het "CLI voor uitgaande gesprekken" veld. Dit maakt het mogelijk om te zoeken naar campagnes die hetzelfde callerid gebruiken.
- In speciale situaties waar iemand de Resource Explorer heel lang open houdt (meerdere dagen) konden `licentie verstrijkt in xx dagen` meldingen worden afgevinkt door nieuw gestarte Resource Explorer en werden dan weer aangemaakt door de lang openstaande Resource Explorer. Dit is puur een cosmetisch probleem, maar dit is nu opgelost.
- In de belhistorie statistieken is een bug opgelost die optrad bij het draaien van de rapporten met het vinkje "Alleen actieve bellijsten" aangevinkt. Er wolgde dan een foutmelding over het veld `CLRESDEFS.ENABLED` dat niet werd gevonden. 
- Op de Agenda resource is het openen van het `Zoeken Gebeurtenissen...` applet hersteld. Deze was sinds enkele versies niet meer functioneel, maar kan nu wer worden gebruikt.

***
## v5.0.33 - 2026-03-26
### New
- Kleine toevoeging aan de `Markeer als crashed` optie bij de Agent. Deze stuurt nu ook een `kill` bericht naar de dialer die wordt opgepakt en naar de Scriptmodule van de betreffende Agent wordt gestuurd om af te sluiten. Zowel het opruimen van de dialer processen als het afsluiten van de scriptmodule (zonder gebruiker interventie) betekent dat deze Agent sneller opnieuw kan inloggen op een andere computer. Dit is niet vaak nodig omdat de dialer al controleert of er nog verbinding met de Scriptmodule is, maar in sommige randgevallen kan dit toch handig zijn. Denk aan een computer die nog wel aan staat, maar niet reageert, of een computer van een thusiwerker die nu op kantoor is maar zijn computer niet had uitgezet.
> Deze functie werkt samen met Dialerservice v5.0.11 en Scriptmodule v5.0.26.

### Fixed
- Op diverse plaatsen crashte de Zoeken tool als deze werd opgeroepen, dat is nu verholpen.
- Sommige resource-lijsten gaven nieuw toegevoegde resources wel weer, maar dubbelklikken om de eigenschappen te openen werkte niet. Dat is nu verholpen.

***
## v5.0.32 - 2026-03-17
### New
- In de Resource Explorer is nu ook een realtime belvloer overzicht opgenomen vergelijkbaar met het overzicht dat in CallProPortal beschikbaar is. Het belvloer overzicht is te vinden in het control panel. ![Belvloer overzicht met realtime gegevens](media/5.0.32-belvloer-overzicht.png) 
In dit overzicht staat elke Agent die is ingelogd met zijn of haar status, in welke belfase ze staan, aantallen gesprekken en andere statistieken. De weergave van de kolommen kan worden ingesteld. Dit zijn de beschikbare kolommen. ![Kiezen weergave kolommen in Belvloer overzicht](media/5.0.32-belvloer-overzicht-kiezen-kolommen.png) 

    Er is ook een volledig schermvullende modus beschikbaar door op `F11` te drukken of het symbool rechtsonder te drukken. Verlaat deze modus door weer op `F11` of op `ESC` te drukken. In deze modus zijn de kolommen los van de normale weergave in te stellen. Ook is er voor deze modus een instelling om het font groter te maken. ![Instelling tekengrootte voor volledige scherm weergave van Belvloer overzicht](media/5.0.32-belvloer-overzicht-tekengrootte.png)


***
## v5.0.31 - 2026-03-10
### New
- Er zijn nieuwe rapporten toegevoegd die zijn overgenomen van SQL Reportserver veries voor Inbound projecten in het menu Extra\Overzichten.
    * **Wachtrij overzicht** - Dit overzicht geef voor een periode en een selectie van de wachtrijen de aantallen inkomende gesprekken, of ze voordat ze naar de wachtrij gingen zijn opgehangen (pre-queue), of ze zijn beantwoord, of abandoned in de wachtrij, of tijdens het wachten met optie 9 de wachtrij hebben verlaten (post-queue). ![Rapportage Wachtrij overzicht](media/5.0.31-wachtrij-overzicht.png)
    * **Wachtij details** - Voor 1 wachtrij de verdeling van gesprekken over de dag. ![Rapportage Wachtrij details](media/5.0.31-wachtrij-details.png)
    * **Wachtrij gesprekstijden** - Dit overzicht geeft dezelfde gegevens als `Wachtrij overzicht` alleen nu aangevuld met de belpogingen registratie. ![Rapportage Wachtrij gesprekstijden](media/5.0.31-wachtrij-gesprekstijden.png)
- Tevens is een **Belvoorraad rapportage** overgenomen die per campagne aangeeft hoeveel belbare adressen er zijn. Hierbij wordt rekening gehouden met ingestelde filters. Zo is direct zichtbaar hoeveel belopdracht per direct, en hoeveel na 1 of meerdere dagen/weken beschikbaar komen voor een verbeterde campagne planning. Binnen de periode is een uitsplitsing naar specifieke statussen beschikbaar voor nog meer details. ![Rapportage Bellijst belvoorraad](media/5.0.31-bellijst-belvoorraad.png)
- Als laatste zijn ook twee **Agent Sessietijden** rapportages overgenomen uit SQL Reportserver. De eerste laat per Agent en per dag de inlog en pauze sessies zien. ![Rapportage Agent sessietijden](media/5.0.31-agent-sessietijden.png) En het tweede rapport laat per Agent per inlogsessie op de dag de sessietijden en de belpoging tijden zien. ![Rapportage Agent sessietijden per inlogsessie](media/5.0.31-agent-sessietijden2.png)

***
## v5.0.30 - 2026-02-09
### New
- Voorbereiding op nieuwe Code-signing certificaat per 31-03-2026 waardoor de appinstaller updates niet meer automatisch gaan doordat de certificaat subject wijzigt! Dit houdt in dat na die datum de oude versie moet worden verwijderd en via https://installer.callpro.nl een nieuwe versie van de Resource Explorer en Script module moeten worden geinstalleerd.
- In de belhistorie statistieken is vanaf database versie 5.1.0 een optie erbij gekomen om het aantal keer dat het Recht-van-Bezwaar is aangeboden, of succesvol doorlopen (afmelding) te tellen. Bij de migratie van de Compliance module was de mogelijkheid om deze aantallen centraal te tellen verloren gegaan. Om dit te herstellen is een database wijziging nodig, vandaar dat dit in database versie 5.1.0 is opgenomen. De voorbereiding zit wel al in de Resource Explorer. Deze wordt alleen weergegeven vanaf database 5.1.0!
![Telling van aantal Recht-van-Bezwaar](media/5.0.30-belhistoristatistieken-kolom-telling-rechtvanbezwaar.png)

    * `Niet aangeboden` betekent dat de Agent in het gesprek geen gebruik heeft gemaakt van de niet-meer-bellen button om de beller door te zetten naar de Recht van Bezwaar IVR.
    * `Aangeboden` betekent dat de Agent wel de beller heeft doorgezet naar de IVR, maar dat de IVR niet volledig is doorlopen tot een geldige afmelding.
    * `Succesvol afgerond (afmelding)` betekent dat de beller de IVR helemaal heeft doorlopen en zich heeft afgemeld volgens Recht-van-Bezwaar.

***
## v5.0.29 - 2025-11-27
### New
- Right-click Open... op de snelkoppeling naar de Agenda in een Campagne opent nu de Agenda weer.
- De Resource Explorer laat nu bij elke nieuwe versie deze Release notes zien om de zichtbaarheid van nieuwe en verbeterde features te vergroten.
- Bij de Agenda is nu een Email veld toegevoegd. Dit staat op het Geavanceerd/Eigenaar tabblad. Voorlopig wordt dit uitsluitend gebruikt in de Fulfilment als `%CALENDAR.EMAIL%` en dan alleen als er niet al een variabele `APP.EMAIL.TO` is gedefinieerd. Om dit veld te gebruiken kan ook de variabele `APP.EMAIL.TO` die bij de scriptdefinitie wordt vastgelegd als waarde `%CALENDAR.EMAIL%` krijgen om langzaam de overgang te maken. De variabelen die gebruikt worden door de fulfilment kunnen zelf ook weer fulfilment expressies bevatten.

### Changed
- Als je een nieuwe bellijst maakt en je staat in een bellijst-groep folder dan opent de wizard nu ook met in stap 1 deze folder geselecteerd. Dit spaart veel kliks en navigatie. Hetzelfde geldt ook voor het maken van een nieuwe Scriptdefinitie.
- Bij het verplaatsen van resources naar een folder die **niet actief** is, worden de resources die in deze folder worden verplaatst ook **niet actief** gemaakt. Dit maakt het bijvoorbeeld eenvoudiger om agenten die uit dienst zijn in een "uit dienst" folder te verplaatsen en ze meteen inactief te maken. Hetzelfde geldt voor Bellijsten, Agenda's en Werkplekken. 
- Bij de weergave van de `compatibility` tussen import, export en scriptdefinities is verduidelijkt. Voorheen was dit een onoverzichtelijke lijst met velden en problemen, dat is nu duidelijke weergegeven. Ook wordt in de preview nu meer problemen weergegeven, zoals veldlengte problemen zodat sneller duidelijk is wat er mis is met een importbestand.
- Ondersteuning voor multiple-select van resources in de Belopdracht zoeken, Afspraken zoeken en Gebeurtenissen zoeken tools. Je kunt nu meerdere bellijsten selecteren en het zoeken gaat dan over al die resources.

***
## v5.0.28 - 2025-10-21
### New
- De Resource Explorer kan nu diverse vensters tegelijkertijd openen. Voorheen kon een Eigenschappen scherm maar 1 keer worden geopend. Door de optie `Multiple Document Interface` aan te zetten kunnen meerdere Eigenschappen vensters naast elkaar worden geopend wat het vergelijken van instellingen een stuk eenvoudiger maakt. Ook andere vensters die voorheen slechts 1 keer konden worden geopend kunnen nu meerdere keren worden geopend.

![Multiple Document Interface](media/5.0.28-multi-document-interface.png)

- Bij het maken van een nieuwe variabele krijg je intellisense suggesties op basis van de reeds bestaande variabelen.

![Intellisense suggesties](media/5.0.28-resource-variabelen-intellisense.png)

- Niet specifiek van deze versie, maar als gebruik wordt gemaakt van database versie 5.1.0 dan kan bij de belopdrachtstatus ene uitgebreidere manier van terugbelroosters worden ingesteld die per belopdracht per dag van de week tussen 08:00-22:00 in half uur blokken instelbaar is. Hierdoor is in te stellen dat terugbeltijden bijvoorbeeld elke dag tussen 09:00 en 17:00 mogeen, maar op maandagochtend van 08:00-13:00 niet. Zie hier voor meer informatie [uitgebreide terugbel roosters](../../../manual/callpro-in-het-gebruik/belopdrachtstatus-terugbel-rooster-v510.md)

### Changed
- Bij het tabblad variabelen worden nu ook de `inherited` variabelen die op hoger gelegen folders zijn gedefinieerd afgebeeld. Zo is meteen duidelijk welke variabelen actief zijn op een Resource. Deze variabelen worden lichtgrijs afgebeeld. Ook kan door te dubbelklikken op de variabele die waarde worden veranderd. Dit geldt dan voor alle Resources die deze `inherited` waarde overnemen, niet alleen voor de Resource die op dat moment wordt afgebeeld. Via de `Kiezen kolommen...` optie kan ook de waarde van de hoger gelegen variabele worden weergegeven als kolom in de lijstweergave.

![Resource Variabelen](media/5.0.28-resource-variabelen-properties.png)

Via het context menu kan de waarde worden overschreven voor de huidige Resource (ie. op dat niveau worden ingesteld) 

![Overschrijven van standaard waarde](media/5.0.28-resource-variabelen-override.png)

En voor variabelen die zijn overschreven kan via het context menu de waarde worden teruggezet naar de default (de variabele wordt op het niveau van de Resource verwijderd).

![Herstellen naar standaard waarde](media/5.0.28-resource-variabelen-reset-to-default.png)

***
## v5.0.27 - 2025-10-09
### Fixed
- Vreemd gedrag als twee scriptdefinitie vensters open zijn en je wijzigt iets in de ene dan waren die wijzigingen ook in het andere venster te zien. Dat is nu opgelost.
- Als er geen printer op de computer is gedefinieert kreeg je een foutmelding bij het weergeven van Rapportages, ook al deed je dat op het scherm.

***
## v5.0.26 - 2025-09-30
### Changed
- Interne audioplayer heeft een optie gekregen om de opname in CallProPortal te openen.
![Native audioplayer](media/v5.0.26-native-audioplayer.png)
- Import voorgangsscherm compacter gemaakt.
- Knoppen in filter scherm breder gemaakt.

***
## 5.0.25 - 2025-09-23
### Changed
* Met database versie 5.1.0 wordt de lengte van de importdefinitie en exportdefinitie naam verlengd. Deze versie bevat de voorbereidende stappen om dit mogelijk te maken.

### Fixed
* Met het wijzigen van de manier waarop opnames worden afgespeeld was verzuimd om ook de manier om opnames te downloaden bvij te werken. Doordat deze functie afhankelijk was van CallProPortal en het inmiddels uit CallProPortal is gehaald werkte het kopieren van opnames in de Resource Explorer niet meer. Dat is nu opgelost door de nieuwe manier te gebruiken via de ProxyService.

***
## 5.0.24 - 2025-08-19
### Changed
* Vanuit de Resource Explorer is een nieuwe audioplayer geintroduceerd die de opnames native kan afspelen. Deze vervangt het gebruik van de audioplayer uit CallProPortal. We gebruiken nu de api vande ProxyService om opnames te benaderen.
![Native audioplayer](media/v5.0.24-native-audioplayer.png)

Om deze nieuwe audioplayer te gebruiken moet de ProxyService url worden geconfigureerd in het control panel Systeem configuratie\Geavanceerd\Overig.

*** 
## 5.0.23 - 2025-07-15
### Fixed
* Probleem met enkele resourcelijsten dat dubbelklikken niet de eigenschappen opent is opgelost.
* Een probleem in de Belhistorie statistieken waarbij het niet mogelijk was om de "Alle statussen" optie te kiezen voor een kolom is opgelost.
* Oplossing voor een specifieke issue waarbij een belopdracht met een afspraak status, waarvan de afspraak in het verleden ligt in inbound mode niet kon worden geannuleerd vanwege de controle dat bij de status afspraak een geldige toekomstige afspraak aanwezig moet zijn. Dit kan nu wel.
* Het veranderen van de volgorde van velden in een scriptdefinitie is nu beperkt tot het veranderen wanneer de velden in de actuele sorteervolgorde staan. We kregen een melding dat iemand zijn scriptdefinitie flink door elkaar had gegooid door de lijst met velden eerst te sorteren op bijvoorbeeld naam, en dan enkele velden te verschuiven in de lijst. Bij het opslaan zet CallPro de velden in de huidige volgorde in de lijst (wat zeker niet de bedoeling is!). De volgorde kan nu alleen worden aangepast als de sorteervolgorde van de lijst met scriptvelden staat op de huidige Volgorde kolom, anders werken de 4 knoppen onder aan om velden heen en weer te schuiven **niet**!

### Changed
* In de afgelopen maanden is het enkele keren gebeurd dat gebruikers per ongeluk een verkeerde bellijst verwijderen. We hebben daarom dubbele bevestiging voor het verwijderen van Bellijsten en Agenda's toegevoegd. Je moet bij de tweede bevestiging ook je wachtwoord invullen.

*** 
## 5.0.22 - 2025-06-25
### Fixed
* Kort na de release van 5.0.21 kwam een melding binnen dat er in 5.0.20 een fout was geintroduceerd die bij de Events, alle recurring events van alle agenda's weergeeft bij elke agenda. Dat is in deze release opgelost.

*** 
## 5.0.21 - 2025-06-25
### Changed
* De vorige release gaf bij sommige gebruikers problemen bij de installatie. Wij konden het reproduceren op nieuwe Windows 11 installaties. Door eerst de Scriptmodule te installeren kon v5.0.20 wel worden geinstalleerd. Deze nieuwe 5.0.21 versie heeft dit probleem niet en installeert wel op een nieuwe Windows 11 computer.

*** 
## 5.0.20 - 2025-06-03
### Fixed
* Bij het maken een een herhalende Gebeurtenis in de Agenda gaf een foutmelding `Invalid column name 'Source'`. Hierdoor konden vanuit de Resource Explorer geen herhalende Gebeurtenissen worden aangemaakt.

### Changed
- Vanaf deze versie is de Resource Explorer alleen als x64 versie beschikbaar. De afgelopen maanden hebben we gezien dat de x86 versie helemaal niet meer in gebruikt is wat de overstap naar volledig x64 mogelijk maakte.
- Bij de eigenschappen van de agenda worden voor de gebeurtenissen nu niet meer alle gebeurtenissen opgehaald. In sommige uitzonderlijke situaties haalde CallPro meer dan 1000 gebeurtenissen op. Nu wordt van de eenmalige gebeurtenissen alleen een beperkte datum reeks opgehaald.
![Agende gebeurtenis filter](media/v5.0.20-agenda-gebeurtenis-filter.png)
- Bij het zoeken naar belopdrachten kan in het zoek filter nu voor karakter velden ook gebruik worden gemaakt van de lijst operator `in lijst` om een hele reeks comma gescheiden waarden mee te geven. Hiermee wordt het eenvoudiger om belopdrachten te vinden die een bepaalde `unieke` waarde in een veld hebben staan waarvan je snel een sub-set wilt opzoeken.
![Karakter filter in operator](media/v5.0.20-karakter-filter-in-operator.png)
Door te dubbelklikken in het invoerveld opent een grotere editor veld voor eenvoudige invoer, of knippen plakken.

***
## 5.0.19 - 2025-04-24
### Changed
* Diverse zoek vensters hebben nu de mogelijk om de zoek criteria in te klappen zodat het venster meer ruimte heeft voor de zoek resultaten.

### Fixed 
* Een bug bij het opslaan van de exporthistorie als de `Melding` kolom zichtbaar was is opgelost.
* De `Volgorde...` en `Volgorde groep...` opties om de volgorde van statussen in te stellen sorteert nu correct op de `Volgorde` kolom. Voorheen werd dit als string-waarde gedaan in plaats van de numerieke waarde waardoor het onmogelijk was deze functie te gebruiken.
* Het export formaat `Excel (ODBC)` is vanaf deze versie als `deprecated` gemarkeerd en zal in een toekomstige versie worden verwijderd. Bij het gebruik van dit formaat volgt nu ook een melding. Gebruik de native `Excel` formaat.

***
## 5.0.18 - 2025-04-03
### Fixed
- Opnieuw uitgebrachte versie van 5.0.17 omdat deze vorige versie niet bij klanten wilde installeren?

***
## 5.0.17 - 2025-04-02
### Changed
- De Resource Explorer ondersteunt nu zowel x86 als x64 en is hiermee officieel ook 64-bits. Voor sommige acties is nu meer geheugen beschikbaar. Mogelijk zal in de toekomst de x86 (32-bits) versie verdwijnen omdat niemand meer oude computers heeft die alleen 32-bits Windows kunnen draaien.
- We hebben de maken van variabelen vereenvoudigt. Als je de naam van een variabele begint te typen krijg je een lijstje met bestaande variabelen die met deze letters beginnen. Zo kun je snel een variabele kiezen die elders al in gebruik is. Vooral voor het opnemen van veel voorkomende variabelen maakt dit de invoer sneller en eenvoudiger.

***
## 5.0.16 - 2025-03-24
### Fixed
- Bij het kopieren van het 1e telefoonnummer veld in een scriptdefinitie ontstond een probleem dat er twee 1e telefoonnummer velden waren. Hierdoor kon de scriptdefintie niet worden bewaard. Je kon het extra veld ook niet meer verwijderen omdat dit als 1e telefoonnummer veld gemarkeerd was. Met deze release is deze bijzondere bug opgelost.

### Changed
- De minimale afmeting van rapportage vensters is verkleind zodat deze beter zijn af te stemmen op de inhoud. Dit is vooral handig als rapportage vensters open blijven met een auto-refresh.

***
## v5.0.15 - 2025-02-24
### Changed
- Voor database v5.1.0 is ondersteuning voor lange paden toegevoegd voor import en export bestanden. Met name bij gebruik van Onedrive/Sharepoint worden paden soms veel dieper dan gebruikelijk. Voorheen was de maximale lengte van het pad + bestandnaam 200 tekens, dit is nu verlengt tot de miaxmale lengte die Windows toestaat. Databases met lagere versie nummers hebben hier geen voordeel van omdat dit ook een wijziging in de database nodig heeft.
- Op de campagne folder is een mogelijkheid toegevoegd om naar belopdrachten te zoeken. Hierbij worden alle actieve bellijsten uit de campagne gebruikt, waarbij ook ingestelde filters worden toegepast.
- In zoeken vensters is een extra popup verwijderd die als je een zoekcriterium had ingesteld, maar niet toegevoegd elke keer vroeg of je die wilde toevoegen. CallPro gaat er nu van uit dat dit filter niet hoeft te worden meegenomen.
- Een niet gebruikte feature om met smileys een "agent mood" aan te geven wordt verwijderd. Deze functie is in 2019 toegevoegd maar wordt door niemand gebruikt. Het nut hiervan is ook bij test gebruikers nooit echt naar voren gekomen.

***
## v5.0.14 - 2025-01-15
### Fixed
- Agenda wijzigingen konden niet meer worden bewaard, en nieuwe agenda's konden niet worden aangemaakt doordat er in de code werd verwezen naar een database veld dat er niet is. Er waren nog geen meldingen van gebruikers, maar deze update lost het probleem op.

***
## v5.0.13 - 2025-01-09
### Changed
- Mogelijkheid om de Reistijdcontrole licentiesleutel in te vullen in het control panel

### Fixed
- Variabelen tabblad werd soms niet weergegeven ondanks dat de gebruiker rechten had.
- Als een importbestand op de laatste regel geen `newline` had eindigde de import met een foutmelding doordat regels verkeerd werden geteld en de import voorbij het einde van het bestand wilde lezen.

***
## v5.0.12 - 2024-07-30
### Changed
- De default voor scriptvelden **Fulfilment validatie** is nu `true` en de Fulfilment validatie in CallproPortal gebruikt dit veld om te bepalen of een veld zichtbaar moet zijn.

***
## v5.0.11 - 2024-06-19
### Changed
- We hebben de rapportage vensters aangepast zodat deze modeless kunnen worden gebruikt, los van de rapportage wizard. Hierdoor kun je de rapporten als los venster gebruiken en ook meerdere tegelijkertijd open hebben. 
- Ook is aan de rapport een auto-refresh functie toegevoegd in de rechter onderkant van het scherm kun je kiezen voor een auto-refresh interval zodat de rapport inhoud wordt geactualiseerd.
- Ook het handmatig verversen met de refresh button (die er al was) werkt nu en ververst het rapport handmatig.

***
## v5.0.10 - 2024-04-23
### Fixed
- Bij het kopieren van scriptvelden tussen verschillende scriptdefinities werden bestaande bellisjten die zijn gebaseerd op de scriptdefinitie die het nieuwe veld ontving **niet** bijgewerkt. Het probleem treedt alleen op bij het kopieren van velden tussen verschillende scriptdefintiies via het clipboard!

### Changed
- **v5.0 database only**: Op de seat kan worden aangegeven dat de auto-provisioning wel/niet moet worden uitgevoerd. Voor deze update erd altijd auto-provisioning gebruikt, en werd Microsip vervolgens automatisch opgestart. 
- **v5.0 database only**: Op de seat kan nu worden aangegeven dat bij het afsluiten van de Scriptmodule ook Microsip wordt afgesloten. Deze optie is alleen zichtbaar voor CallPro installaties die **database versie 5** hebben, en werkt ook alleen icm een Scriptmodule v5.0.10


***
## v5.0.9 - 2024-02-28
### Fixed
- Bij het bewerken van variabelen van type Memo (er wordt dan een RichtEditbox gebruikt) gaat er iets fout als tekst wordt ingevoerd die foutief herkend wordt als hyperlink. Deze hyperlink detectie gaat de eerste keer goed, maar eenmaal herkende hyperlinks (die geen hyperlink zijn) worden soms verkeerd omgezet in platte tekst wat resultaat in `< >` om de hyperlink. Dit trad op in javascript code in de variabele die hierdoor niet meer correct werkte.
- Bij het exporteren van bellijsten naar Excel op een Onedrive locatie volgde soms ene foutmelding tijdens het exporteren doordat Onedrive het upload en CallPro geen exclusieve toegang kan krijgen. De melding is vervangen door een Herhaal optie zodat het openen van het exportbestand herhaald kan worden, wat meestal direct werkt, tenzij het uploaden naar Onedrive heel traag gaat, maar dan kan het meerdere keren geprobeert worden totdat het lukt. Een alternatieve optie is om de Onedrive synchronisatie tijdelijk te pauzeren.


***
## v5.0.8 - 2023-12-06
### Fixed
- In de rapportage werd bij het gebruik van de "Export naar Excel" optie cijfer kolommen niet gezien als cijfers, maar als tekst. Dit is opgelost. Een resterend probleem is dat tijdsduur kolommen nog steeds als tekst worden gezien en in Excel niet worden herkend als een tijdsduur. Als je de cell bewerkt herkend Excel de *handmatige* invoer wel als tijdsduur. We hebben hier nog geen oplossing voor kunenn vinden anders dan dat je als gebruiker `F2` en `Enter` moet uitvoeren op de cell.

### Changed
- Cosmetische verbeteringen in keuzelijsten met checkbox selectie.
- Er is een sneltoets toegevoegd `Ctrl-Shift+C` om het volledige pad van de huidige resource in het clipboard te zetten.


***
## v5.0.7 - 2023-10-18
### Fixed
- In de standaard zoekvelden was per abuis het filteren met `%` verwijderd waardoor er niet meer kon worden gezocht op bijvoorbeeld bedrijfsnaam bevat "bakker" door in het bedrijfsnaamveld "%bakker" te gebruiken. Voor alle duidelijkheid, met `%` geef je aan dat het niet uit maakt wat er voor staat, maar dat ergens "bakker" in de bedrijfsnaam moet staan. CallPro voegt standaard al een `%` achter de gebruiker-invoer toe (zodat je altijd zoekt op een `begint met`)

    Daarnaast kan ook een `_` worden gebruik om aan te geven dat hier elk willekeurig karakter kan staan of `[]` met tussen deze haken een 1- of meer tekens zoals `9[5678]` om aan te geven dat gezocht moet worden op postcodes die beginnen met "95, 96, 97 of 98". Deze reeks kan nog eenvoudiger als `9[5-8]` worden geschreven.


***
## v5.0.6 - 2023-10-17
### Fixed
- Extra applicatie icoon in Start menu voor Campagne Grid en Suppressielijsten import.

### Changed
- In de Agendamodule is een calendar maand control toegevoegd voor snellere navigatie door de agenda.

***
## v5.0.5 - 2023-07-18
### Changed
- De icons in de toolbar zijn nu uniform van afmeting. Dit ziet er een stuk beter uit

### Fixed
- In de terugbeltijd expressie berekening die gebruikt wordt voor de status datum berekening, specifiek voor TimeAdd, konden door een fout geen minuten meer gebruikt worden. De syntax `TimeAdd=5m` (5 minuten) werd niet herkend als geldig, maar `TimeAdd=1h` (1 uur) nog steeds wel. Dit was een feature regressie bug die snel kon worden opgelost.

***
## v5.0.4 - 2023-07-17
In deze versie is een begin gemaakt met de mogelijkheid om meerdere eigenschappen vensters tegelijkertijd open te kunnen hebben, veel CallPro vensters zijn "modal" wat betekent dat als dit venster open is, geen enkel ander programma venster kan worden gebruikt tot dit venster is gesloten. Voor diverse gebruik scenario's is het handig als je meerdere vensters naast elkaar open kunt hebben, en kunt gebruiken.

***
## v5.0.3 - 2023-03-01
Gebruikers op Windows 10 hadden veel problemen met automatische updates en installatie. Deze versie werkt alleen met het nieuwe developer certificaat en op zowel Windows 10 als Windows 11. Verwijder eerst voorgaande versies en installeer dan deze nieuwe versie.

***
## v5.0.2 - 2023-02-01
Door het verlopen van het developer certificaat werkten automatische updates niet meer. Deze versie gebruikt het nieuwe certificaat en ondersteunt op Windows 11 ook upgrade van het oude certificaat.

***
## v5.0.1 - 2022-02-01
Dit is de eerste officiele versie van deze client. Met deze versie gebruiken we https://installer.callpro.nl voor de installatie (voor Windows 10/11)


***
## v5.0.0 - unreleased
