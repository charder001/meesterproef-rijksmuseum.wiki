# De huidige orderstraat is niet toegankjelijk/bruikbaar voor iedereen.

Wij willen de huidige situatie op de volgende punten verbeteren:

* Ticket opties groeperen: denk aan regulieren tickets bij elkaar, cjp/museumkaart bij elkaar, dit kan het makkelijker maken voor de gebruiker om een keuze te maken.

* Kosten overzicht aan het eind, om de gebruiker niet te veel informatie te geven tijdens het order proces.

* Breadcrumbs

* Pre-fill bepaalde opties afhankelijk van waar de user in de orderstraat komt

* Next/previous altijd in beeld

* Tijden bij de datum grouperen, voor een sterkere visuele hierarchie

* Ticketflow moet alleen met het toetsenbord gebruikt kunnen worden

* Minder cognitieve lading voor mensen met een screenreader door slimme autofocus/defaults te gebruiken


* Datepicker alleen met text field te bedienen, zonder rigid format



[[Designing The Perfect Date And Time Picker- Vitaly Friedman](https://www.smashingmagazine.com/2017/07/designing-perfect-date-time-picker/)]

* skip to content

[https://www.w3.org/TR/wai-aria-practices-1.1/](aria guidelines)

* hoe werkt de flow over de telefoon?

* Pre-fill aan de hand van verschillende entry points

* Skip to content misschien niet, moet getest worden

* Laat mensen vantevoren kiezen of ze op datum of ticket willen beginnen

## Legacy goals

* Datepicker uit elkaar trekken: het huidige jaar word prefilled, met mogelijkheid om het volgende jaar ook te selecteren wanneer tickets beschikbaar zijn. Verder word de maand en de dag een apart scherm, dit maakt het makkelijker voor mensen met een beperking om de datum te selecteren (vermoeden we) omdat het element groter gemaakt kan worden en hierdoor andere input manieren mogelijk beter ondersteund worden.

We hebben deze aanpak laten vallen omdat dit veel onnodige stappen veroorzaakte, en het moeilijker maakt om later de datum aan te passen.

* Op de dag selectie komt een preview met welke activiteiten die dagen beschikbaar zijn.

We hebben dit anders opgelost door men eerst de datum te laten kiezen en dan een overzicht van activiteiten te krijgen. Indien een tour niet beschikbaar is, willen we data laten zien waarop deze wel beschikbaar is en de mogelijkheid geven aan de gebruiker om deze snel te selecteren.

* Aan de hand van leeftijd bepaalde tickets weergeven

Dit word altijd lastig i.v.m. uitzonderingen op verwachtingen, en het feit dat men dan de leeftijd moet weten van iedereen waar hij/zij voor boekt.