# Scriptmodule Releases
Dit zijn de Release Notes voor de Scriptmodule. Release Notes voor de overige onderdelen van CallPro zijn [hier](/releases/v5/release-notes) te vinden.

<br/>

***
## v5.1.1 - 2026-11-30
### New
- Verbeterde weergave als de dialer probeert een belopdracht met een leeg telefoonnumemr te bellen. Voorheen werd alleen gezegd "Call failure" nu staat er een extra uitleg over de reden bij, w.o. een leeg telefoonnummer veld
- Extra optie in het Help menu voor `Herstel window posities` om alle popup venster locaties te herstellen naar de default locatie. Dit is een herstel optie voor het geval gebruikers vensters op andere monitoren hebben verplaatst die nu niet meer zijn aangesloten. CallPro probeert dit automatisch te herkennen, maar voor het geval dit toch niet werkt kan deze functie uitkomst bieden.

***
## v5.1.0 - 2026-08-17
### New
- In de Maandoverzicht calendar kunnen nu ook weeknummers worden afgebeeld.
![Weeknummers in het maandoverzicht](../resource-explorer/media/5.0.38-weeknummers-maandoverzicht.png)
### Changed
- Diverse kleine reistijdberekening verbeteringen voor de Agenda.

***
## v5.0.32 - 2026-07-15
### Fixed
- De belpoging begrenzing werkte niet betrouwbaar als een belopdracht meerdere actieve telefoonnummers heeft die verschillende belresultaten geven. Vaak is er 1 actief nummer dat gebeled wordt en worden extra telefoonnummers uitgesloten voor de dialer. Ze kunnen dan nog steeds in het script met een knop gebeld worden. Als meerdere telefoonnummers actief zijn voor de dialer probeert de dialer ze allemaal. Als dit dan tegenstrijdige resulaten gaf, zoals `Informatietoon` en `Geen gehoor` (belangrijk is dat een resultaat een verwerkt status is)  ging de Belpoging begrenzing hier niet goed mee om waardoor de ingestelde limiet overschreden kon worden. Dat is in deze update opgelost.

***
## v5.0.31 - 2026-06-30
### Changed
- In de agendamodule een extra optie toegevoegd om de Jaar/Weeknummer control boven de agenda weer zichtbaar te maken.

	![alt text](media/script-agenda-weeknummer-weergave-v5.0.31.png)
- Tevens is in de weergave het weeknummer van de huidige week zichtbaar gemaakt ook als de Jaar/Weeknummer control niet zichtbaar is.

	![alt text](media/script-weergave-weeknummer-v5.0.31.png)

***
## v5.0.30 - 2026-06-11
### Changed
- Agendamodule gebruikt nu ook de afspraak instellingen voor gevonden agendablokken zoals de afspraak duur instellingen. Verbetering weergave reistijd vrijeblokken.
- Enkele interne aanpassingen van de reistijdberekening. Azuremaps gaat niet altijd goed om met verkeerd geschreven straat en plaatsnamen, waardoor er soms ee nvreemd gps coordinaat wordt gevonden. We kijken nu voorlopig alleen naar de postcode. In Nederland is dat een straat dus voor reistijdberekening al voldoende.

***
## v5.0.29 - 2026-06-04
### Fixed
- Bij het gebruik van de `#SCRIPT_DIAL?TELNR=` script commando w.o. in het autoscript wordt het telefoonnummer meegegeven zoals het op het scherm staat. 
Hier werd niet goed de telefoonnummer normalisatie op toegepast waardoor in speciale situaties niet de juiste landcode werd gebruikt wat er voor zorgde dat het nummer als `Informatietoon` 
(telefoonnummer bestaat niet) werd aangemerkt. Dit probleem is in deze versie opgelost.
- Bij het zoeken naar een beschikbaar blok in de agendamodule werd de afspraak altijd aan het begin van het blok geplaatst, ook als het een agendablok was waar meerdere afspraken in kunnen. Ook werd het blok niet getoond als er nog een afspraak tussen past in het geval van een blok voor meerdere afspraken. Beide problemen zijn opgelost met deze fix.
- Extra opties voor het zoeken naar agendablokken met reistijd.
	* Zoek alleen in de huidige agenda. Dit is nuttig als een campagnes meerdere agenda's heeft maar op basis van bepaalde condities maar 1 agenda relevant is. Het is dan zonde om steeds alle agenda's mee te nemen in het zoeken.
	* Toon alleen agendablokken als er een afspraak voor of na staat en de reistijd correct is.
	* Zoek automatisch na openen agenda scherm indien `Vrije blokken in opgegeven tijdvak` geselecteerd is.
- Plaatsing afspraken met reistijdcontrole tussen twee bestaande afspraken zet de afspraak nu dichtbij de afspraak met de kortste reistijd.
- Het zoeken naar beschikbare tijdvakken in de agenda wordt nu duidelijker aangegeven.
- In hele speciale situaties als gebruik wordt gemaakt van een `SetCallProAutoSelectStat` functie was sinds 5.0.28 een bug ontstaan waarbij CallPro 2x probeerde af te boeken. Hierdoor kwamen navigates van de browser in de war wat kon leiden tot scripts die niet gevuld werden, en in sommige situaties tot applicatie crashes. Dit is nu gefixt.

***
## v5.0.28 - 2026-05-27
- Wijziging in de Agendamodule icm reistijdcontrole. Als een afspraak nog geen coordinaten heeft wordt dit bij het zoeken naar geschikte agendablokken alsnog gedaan. Dit treedt vooral op als een agenda eerst geen reistijdcontrole gebruikte en later, terwijl er al afspraken zijn, dit alsnog wel gaat doen. Voor reistijdcontrole is minimaal een gevuld postcode veld (addr_zip) nodig.

*** 
## v5.0.27 - 2026-04-17
Deze versie van de Script module komt niet automatisch mee als gebruikers een eerdere versie hebben geinstalleerd. De oorzaak ligt in het signing certificaat 
dat wordt gebruikt om de installer te beveiligen. Door een wijziging in de velden in het nieuwe certificaat, waar wij geen controle over hebben, werkt het nieuwe certificaat niet meer met het oude samen en krijgen gebruikers van v5.0.33 deze update niet aangeboden.
> Om deze versie te installeren dient eerst de oude versie te worden verwijderd van de computer en dan deze versie te worden geinstalleerd via https://installer.callpro.nl

***
## v5.0.26 - 2026-03-26
### New
- De scriptmodule reageert op `kill` berichten van de dialer om af te sluiten.
> Deze functie werkt samen met Dialerservice v5.0.11 en Resource Explorer v5.0.33.

***
## v5.0.25 - 2026-02-09
### New
- Voorbereiding op nieuwe Code-signing certificaat per 31-03-2026 waardoor de appinstaller updates niet meer  automatisch gaan doordat de certificaat subject wijzigt!

***
## v5.0.24 - 2026-01-22
### CHanged
- Voor database versie 5.1.0 de #SCRIPT_REGDONOTCALL script actie aangepast zodat deze vastlegd of de actie is gebruikt bij elke belpoging. Dit was nodig omdat het nu niet inzichtelijk te maken is of het is aangeboden, maar alleen als iemand zich had afgemeld (Recht van Bezwaar).
- Dubbele weergave van 'telefoon gaat over' opgelost. Dit was puur cosmetisch, maar gebruikers dachten dat dit ook iets te maken had met het bellen.
- Met deze versie wordt de Webview2 browser engine de standaard als niet expliciet de `Webview2Enabled` variabele op de Seat op `false` wordt gezet. Voorheen was het omgekeerd en werd Webview2 juist alleen gebruikt als deze variabele `true` was, dat is nu de standaardwaarde.

***
## v5.0.23 - 2025-10-06
### Fixed
- In de nieuwe Webview2 (Chomium) engine werd de script pagina scrollbalk naar de top teruggezet bij het klikken op hyperlinks in de pagina. Dit valt het meest op als er eerst naar beneden wordt gescrolled om de entrynote te lezen, en vervolgens op de `bellen` knop wordt gedrukt. De scrollbalk behoud nu zijn positie.

***
## v5.0.22 - 2025-10-01
### Changed
- De Scriptmodule sluit de ingelogde agent sessie af als de computer wordt afgesloten zonder CallPro netjes af te sluiten. Dit voorkomt onnodig crashed sessies als gebruiker de Scriptmodule niet afsluiten voordat ze hun computer afsluiten/uit zetten.

***
## v5.0.21 - 2025-09-04
### Fixed
- Deze versie bevat nog een kleine aanpassing die een potentieel probleem bij inbound calls oplost als heel snel inbound calls achter elkaar komen en het script geen tijd heeft om de inbound wacht pagina te tonen voordat alweer een volgende inbound call wordt geladen. We hebben geen meldingen gehad, maar dit zou potentieel de gegevens van de vorige inbound call kunnen gebruiken voor de nieuwe, wat verwarring kan opleveren als de Agent dit niet direct merkt.

***
## v5.0.20 - 2025-09-02
### Fixed
- Sommige gebruikers melden dat v5.0.19 niet kon worden geinstalleerd en een foutmelding gaf. De melding lijkt te zeggen dat de bestanden corrupt zijn maar hoe kunnen veel andere gebruikers deze versie dan wel installeren. Gelukkig was het probleem te reproduceren op een test computer. Alleen het opnieuw maken van de installer lijkt het probleem op te lossen.
Voor de zekerheid hebben we een nieuw versie nummer gemaakt. Deze versie is identiek aan v5.0.19.

***
## v5.0.19 - 2025-09-01
### Fixed
- Door een fout in de configuratie van de Seq logging konden we voor diagnose alleen Trace logs zien. Met deze fix is dit opgelost en zien we nu alle loglevels weer in de Script client logs. 
- Bij inbound kregen we een melding dat in sommige gevallen als de inbound call direct komt ndat de agent een call afboekt een vreemde popup kwam met alleen de tekst "Failed". Dit is nu afgevangen en veroorzaakt geen App crash meer.

*** 
## v5.0.18 - 2025-08-28
### Fixed
- De verkeerde werkstation naam werd genoemd in de melding die volgt al de Agent al is ingelogd op een andere werkplek.
### Changed
- Optimalisatie van de WebView2 engine waardoor deze stukken sneller is geworden in het uitlezen van de velden.
- Verbetering van de detectie dat een werkplek is gecrashed, of uit is gezet zonder uit te loggen, de Script module netjes af te sluiten.
- Interne wijzigingen om beter een diagnose te kunnen stellen, vooral toevoegen van logging.

***
## v5.0.17 - 2025-05-22
### Changed
- Vanaf deze versie is de Scriptmodule alleen als x64 versie beschikbaar. De afgelopen maanden hebben we gezien dat de x86 versie helemaal niet meer in gebruikt is wat de overstap naar volledig x64 mogelijk maakte.
- In de WebView2 Engine is ingesteld dat Autofill en PasswordAutosave voor scriptvelden uitgeschakeld is na feedback dat in he tscript de browser nu soms aanbied om velden te vulden met eerder gebruikte waarden. Dat is in een belscript zeer onwenselijk en met deze instelling zou dit nu niet meer moetne gebeuren. Het is mogelijk dat reeds bewaarde gegevens nog worden aangeboden!
### Fixed
- In de vorige versie was een fout geslopen waardoor het zoeken van belopdrachten op de systeem scriptvelden zoals achternaam, postcode, plaats etc.. geen resultaten opleverden.

***
## v5.0.16 - 2025-05-21
### Fixed
- Voor WebView2 is een probleem opgelost dat de browser (script pagina) actief bleef terwijl de Scriptmodule afboekt en de volgende belopdracht ophaalt. Dit kon vreemd gedrag opleveren als de Agent opnieuw probeert af te coderen terwijl het oude script nog in beeld is, maar wel al de nieuwe belopdracht is opgehaald. De nieuwe belopdracht wordt dan afgeboekt, terwijl de Agent in beeld nog de oude belopdracht ziet! Nu is het script in de tijd direct na afcoderen tot aan het compleet weergeven van de nieuwe belopdracht disabled.

***
## v5.0.15 - 2025-04-07
### Fixed
- In de vorige update is een fout geslopen waardoor de reistijdcontrole van de agendamodule niet meer werkte en een foutmelding gaf voro elk adres dat werd gecontroleerd.

***
## v5.0.14 - 2025-04-07
### Changed
- De Script module ondersteunt nu zowel x86 als x64 en is hiermee officieel ook 64-bits. Voor sommige acties is nu meer geheugen beschikbaar. Mogelijk zal in de toekomst de x86 (32-bits) versie verdwijnen omdat niemand meer oude computers heeft die alleen 32-bits Windows kunnen draaien.
- Om de overstap naar de nieuwe WebVew2 broweser engine te vereenvoudigen kan de WebView2Enabled variabele nu ook op de Seat groep worden vastgelegd en geldt dan voor alle Seats in en onder deze groep. Door de variabele op de Seats groep te plaatsen zijn alle werkplekken overgestapt. Uitzonderingen kunnen dan nog wordne gemaakt door op lagere Seat groepen, of direct op de Seat een WebView2Enabled variabele te definieren.

***
## v5.0.13 - 2025-03-10
### Changed
- (5.1.0 only) Bij het afcoderen van een Terugbellen status waarbij op de belopdracht een tijdrestrictie (terugbel rooster) staat ingesteld en de gekozen terugbeltijd valt buiten dit rooster dan is in de popup melding die volgt een checkbox toegevoegd om aan te geven dat de terugbeltijd mag worden bijgesteld zodat deze in het terugbel rooster valt. Daarna zal het afcoderen normaal vervolgen.

### Fixed
- In de MSHTML engine zijn de namen van CallPro functies die via `window.external` worden benaderd niet case-sensitive. De nieuwe Webview2 engine is wel case-sensitive waardoor enkele javascript functies niet correct werken doordat de schrijfwijze in de javascript afwijkt bij de source-code van CallPro. Met deze release worden onderstaande fouten opgelost die we hebben gevonden:

	- loAgent.Short**c**uts(i)
	- loAgent.Short**c**utsCount


***
## v5.0.12 - 2025-01-09
### Changed
- Support voor #SCRIPT_SENDDTMF om vanuit het script bijvoorbeeld IVR menu's te navigeren (buiten de softphone om)
- (intern) Diverse code optimalisaties en kleine cosmetische/functionele wijzigingen in generieke controls

***
## v5.0.11 - 2024-11-06
### Changed
- (intern) nieuwe callback schedule optie voor per belopdracht aangeven van tijden waarop de belopdracht aangeboden kan worden. Deze staat gepland voor versie 5.1.0 Dit is alleen in test databases te gebruiken, niet in productie (bij klanten)
- Maximale waarde voor enkele spinner controls voor de tijd opgave bij o.a. belopdrachtstatussen verhoogd van 100 naar 9999 omdat anders bij de eenheid minuten niet ver in de toekomst ingevuld kan worden.

### Fixed
- Variabelen tabblad werd soms niet weergegeven ondanks dat de gebruiker rechten had.
- Reistijdcontrole werkte niet bij alle installaties (klanten) door verschillen in de lokale situatie. Dit is in deze versie opgelost zodat het nu altijd werkt.

***
## v5.0.10 - 2024-07-30
### Changed
- synchronisatie release voor Resource Explorer
- Beta support voor WebView2 migratie van de oude MSHTML engine voor weergave van scripts. Om dit te gebruiken dient een variabele `WebView2Enabled` van type boolean met waarde `true` te worden gezet op de werkplek.

***
## v5.0.9 - 2024-02-28
### Changed
Een extra parameter `BREAKID` in het script commando om pauze te activeren zodat vanuit custom scripting de pauze substatus kan worden meegegeven.

```
#SCRIPT_BREAK?[{SET | CLEAR}][&BREAKID={id}][&NOCONFIRM]
```
Met de optionele parameter `BREAKID` wordt aangegeven welke pauze-substatus gebruikt moet worden. Hiervoor wordt gebruik gemaakt van de unieke ID van de pauze-substatus. Deze parameter heeft alleen effect als de pauze-substatus feature is ingeschakeld. 
> **Let op** Als `NOCONFIRM` optie wordt gebruikt in combinatie met een pauze-substatus waarbij een notitie verplicht is, komt alsnog het dialoogvenster omhoog zodat een notitie kan worden ingevuld!

***
## v5.0.8 - 2023-12-11
### Fixed
- Voor  belscripts waar vanuit javascript code de gespreksopnames worden gestart is een bug gefixt die een javascript error gaf `Deze eigenschap of methode wordt niet ondersteund door dit object loScriptAction.CreateParms()` Onderstaande code leverde de genoemde fout. Er zijn geen aanpassingen nodig, de javascript code is correct.
```javascript
function Recording(action) {
	var loScriptAction = window.external.GetScriptAction();
	var loScriptParams = loScriptAction.CreateParams();
	var lcCommand = "SCRIPT_RECORDING";
	loScriptParams.Add("ACTION", action);	
	var llResult = loScriptAction.ExecCommand(lcCommand, loScriptParams);
	return llResult;
}
```

***
## v5.0.7 - 2023-12-06
### Fixed
- Bij het afcoderen met de `CALLBACKAGENT` parameter is een fout opgelost die de meegegeven resource interpreteerde als Bellijst in plaats van Agent. Hierdoor werkte deze functie niet.
- Bij het gebruik `MOVEENTRY` als de move niet lukte kon daarna niet worden afgecodeerd met een andere status doordat bepaalde settings bleven hangen van de moveentry. Dit is nu opgelost.
- Bij de `SELECTSTAT` commando worden nu ook de `MINCALLBACKEXPR` en `MAXCALLBACKEXPR` toegevoegd die nog ontbraken.

### Changed
- Cosmetische verbeteringen in keuzelijsten met checkbox selectie.

***
## v5.0.6 - 2023-10-17
### Fixed
- Bij het afcoderen via scripting werd de `MOVEENTRY` parameter genegeerd. De correcte werking van deze parameter is hersteld
- Bij het afcoderen via scripting werden alle status parameters  genegeerd en werden de op de status ingestelde instellingen gebruikt. Nu worden weer correct de via scripting ingestelde waarden gebruikt

### Changed
- In de Agendamodule is een calendar maand control toegevoegd voor snellere navigatie door de agenda.

***
## v5.0.5 - 2023-07-18
### Fixed
- In de terugbeltijd expressie berekening die gebruikt wordt voor de status datum berekening, specifiek voor TimeAdd, konden door een fout geen minuten meer gebruikt worden. De syntax `TimeAdd=5m` (5 minuten) werd niet herkend als geldig, maar `TimeAdd=1h` (1 uur) nog steeds wel. Dit was een feature regressie bug die snel kon worden opgelost.


***
## v5.0.4 - 2023-07-17
In deze nieuwe versie is het dialer popup venster modeless gemaakt. Hierdoor kun je terwijl de dialer het nummer belt, maar er nog niet is opgenomen, toch al door het script scrollen en navigeren. Je kunt uiteraard **niet** afcoderen of andere systeemacties uitvoeren.
Voor scripts die langer zijn dan een scherm hoog is biedt dit meer vrijheid om alvast alles door te nemen. Ook scripts met meerdere tabbladen, of meerdere pagina's.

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
