### Vep

* <HTML> element bevat geen <lang> kenmerk
1. Dit probleem treedt op wanneer de taal van de inhoud niet is gespecificeerd in het HTML-document. Om dit op te lossen, voeg je het lang-kenmerk toe aan het <html>-element met de juiste taalcode. Bijvoorbeeld, voor Engels zou je het volgende kunnen toevoegen:
1.  Hierdoor wordt de taal van de pagina expliciet aangegeven, wat nuttig is voor gebruikers van schermlezers en vertaaldiensten.
* Afbeeldingselementen hebben geen [Alt] kenmerken
1. Afbeeldingen zonder alternatieve tekst zijn ontoegankelijk voor mensen met visuele beperkingen, omdat ze de betekenis van de afbeelding niet begrijpen. Voeg voor elke afbeelding het alt-kenmerk toe met een beschrijvende tekst die de inhoud of het doel van de afbeelding uitlegt.
* Links hebben geen herkenbare naam
1. Als links niet beschikken over zinvolle linkteksten, kan dit verwarrend zijn voor gebruikers. Zorg ervoor dat de tekst van de link de gebruiker informeert over de bestemming of het doel van de link. Vermijd vage linkteksten zoals "Klik hier"
* Contrast verhouding van achtergrond- en voorgrond kleuren is niet voldoende
1. Een onvoldoende contrast tussen de tekst en de achtergrond maakt de tekst moeilijk leesbaar, met name voor mensen met slechtziendheid. Gebruik een contrastchecker om ervoor te zorgen dat de kleurcombinaties op je website voldoen aan de toegankelijkheidsrichtlijnen, zoals de Web Content Accessibility Guidelines (WCAG). Pas indien nodig de kleuren aan om een voldoende contrast te bereiken.

***

![fa5668fc-8623-420d-92e2-28e2afaaa22d (1)](https://github.com/Tindyy/all-human-wcag-audit/assets/124198442/c402b86f-fff8-4ff7-b7a7-ebfd6b91a6d7)


***

### ScWoerden

Scwoerden gaf een aantal dezelfde problemen aan dus ik zal alleen de problemen behandelen die ik hierboven nog niet heb gebruikt.


* Links do not have a discernible name
1. Dit probleem doet zich voor wanneer hyperlinks op een webpagina geen duidelijke of beschrijvende tekst hebben die de bestemming van de link aangeeft. Oplossing: Zorg ervoor dat alle links op de pagina beschrijvende tekst of alt-tekst hebben die duidelijk aangeeft waar de link naartoe leidt
* Select elements do not have associated label elements.
1. Dit probleem ontstaat wanneer keuzemogelijkheden in een formulier (zoals dropdown-menu's) niet worden geassocieerd met bijbehorende labeltekst. Oplossing: Koppel elke selectie met een label dat de selectie beschrijft. Dit maakt het voor gebruikers duidelijk welke informatie ze moeten kiezen.
*[id] attributes on active, focusable elements are not unique
1. Als meerdere elementen op een pagina hetzelfde [id]-attribuut hebben, kan dit leiden tot conflicten en toegankelijkheidsproblemen, vooral bij het gebruik van scripts. Oplossing: Zorg ervoor dat alle [id]-attributen uniek zijn op de pagina, zodat ze gemakkelijk kunnen worden geïdentificeerd en benaderd.
* Heading elements are not in a sequentially-descending order
1. Dit betekent dat de hiërarchie van koppen (h1, h2, h3, enz.) niet correct is gestructureerd, wat de leesbaarheid voor schermlezers en zoekmachines kan belemmeren. Oplossing: Structureer uw koppen in een logische volgorde, waarbij h1 de belangrijkste kop is, gevolgd door h2 voor subonderwerpen enzovoort. Dit helpt bij de juiste hiërarchie en begrijpelijkheid.
* Background and foreground colors do not have a sufficient contrast ratio.
1.  Dit probleem treedt op wanneer de kleuren op de website te weinig contrast hebben, waardoor de tekst moeilijk leesbaar wordt voor mensen met visuele beperkingen. Oplossing: Zorg ervoor dat de kleuren van tekst en achtergrond een voldoende contrastverhouding hebben volgens de geldende toegankelijkheidsrichtlijnen, zoals de Web Content Accessibility Guidelines (WCAG). Dit kan worden bereikt door het aanpassen van de kleuren of het gebruik van andere visuele cues, zoals randen of schaduwen, om de tekst beter zichtbaar te maken

***

![0d4bd8dd-95ca-4cd6-8a89-ea9ae0e905bf](https://github.com/Tindyy/all-human-wcag-audit/assets/124198442/5fed0839-6ec9-4747-a825-8778f446dead)

***
## Handmatige tests

Vep:
"Checklist 1 richt zich voornamelijk op webtoegankelijkheid en behandelt elementen zoals toetsenbordfocus, ARIA-rollen en interactieve besturingselementen. Checklist 2 beslaat een breder scala van webdesign- en ontwikkelingspraktijken, waaronder taalhelderheid, HTML-validatie en overwegingen voor mobiele apparaten. Afhankelijk van uw doelen kunt u een van beide of beide gebruiken om toegankelijkheid en bruikbaarheid te waarborgen.
Afbeeldingen hebben geen alt-tekst voor schermlezergebruikers.
Bij het toevoegen van nieuwe inhoud aan de website wordt de gebruiker onmiddellijk gericht op de wijzigende schuifregelaar met nieuwe informatie.
Er is geen echte zichtbare volgorde van tabbladen bovenaan."

ScWoerden:
De eerste checklist richt zich op webtoegankelijkheid, waardoor websites bruikbaar zijn voor personen met beperkingen. De tweede checklist behandelt webgebruiksvriendelijkheid en codekwaliteit, en zorgt voor een goede gebruikerservaring voor alle gebruikers. Beide zijn essentieel voor het creëren van inclusieve en hoogwaardige webinhoud.

Net als de Vep-website heeft ScWoerden geen alternatieve naam voor schermlezergebruikers. Het "formulier" element ontbeert een label, wat het voor gebruikers met schermlezers moeilijk maakt om het doel van het formulier te begrijpen. Elk invoerelement moet worden gekoppeld aan een bijbehorend label met behulp van de attributen "for" en "id". Zorg ervoor dat de socialemedia-links tekst bevatten die hun doel beschrijft. Schermlezers kunnen moeite hebben met het interpreteren van alleen pictogrammen.
