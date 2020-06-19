Herontwerp de ticketflow van het Rijksmuseum zodat deze accessible is voor iedereen.

# Inhoudsopgave

## De case

Het Rijksmuseum is het drukst bezochte museum van Nederland. Om het te kunnen bezoeken moet je tegenwoordig online een ticket boeken. Naast dit ticket kun je ook extra activiteiten en producten bestellen. Het Rijksmuseum wil dit voor iedereen op een eenvoudige en toegankelijke manier aanbieden. Dat is nu nog niet het geval.

Niet iedereen kan op dit moment succesvol zijn of haar bezoek online samenstellen en boeken. Jij gaat de front-end ontwerpen en ontwikkelen waarmee iedereen op een eenvoudige en toegankelijke manier zijn of haar bezoek aan het museum kan realiseren.

## Doel

Iedereen moet een ticket kunnen bestellen. Dit houdt in dat mensen met en zonder een beperking eenvoudig door de ticketflow kunnen navigeren en zo een ticket kunnen samenstellen. Voor de front-end betekent dit dat er een interface moet komen die voor iedereen duidelijk is en in gebruik geen problemen geeft. Iedereen die de site raadpleegt voor een ticket moet in staat zijn deze ook te kunnen samenstellen en bestellen.

## Design challenge
Hoe kunnen we een toegankelijke manier creëren om tickets te boeken voor een bezoek aan het Rijksmuseum?

## Oplossingen
### Flow navigeerbaar met toetsenbord
Door de toetsenbord UX te optimaliseren op de website verbeter je de accessibility al enorm. Zo zorg je ervoor dat mensen met slecht of geen zicht en mensen die motoriek beperkt zijn de website al een stuk beter kunnen navigeren. Een semantisch correcte HTML speelt hierin ook een grote rol. 

Waar je wel rekening mee moet houden is dat een website niet helemaal te bedienen is met enkel tabs, formulieren die bijvoorbeeld een radio button gebruiken moeten met pijltjes bediend worden, dit is een vaste standaard.
Door slim gebruik te maken van tab indexen en aria labels kan je de flow heel fijn en logisch laten aanvoelen als je de website met een screenreader en toetsenbord gebruikt.

### Aria labels voor screenreaders
Om de interface voor screenreaders vriendelijker te maken maken we gebruik van aria labels. Deze kunnen ondersteunende instructies/extra informatie bieden of bepaalde elementen simpeler maken door onnodige informatie weg te laten.

### Minder acties per pagina = minder cognitieve lading
Door het aantal acties per pagina laag te houden zorg je dat er focus blijft op het hoofddoel van een pagina. Een bijkomstig voordeel is dat de cognitieve lading op deze manier laag blijft en mensen minder snel verward raken door alle informatie. Het nadeel is dat je meer stappen krijgt wat de snelheid niet ten goede komt, maar zo krijg je wel meer kans dat mensen zonder vast te lopen jouw ticket straat doorlopen. 


### Datepickers kunnen beter
In de huidige ticketflow worden alle data en tijden weergeven aan de gebruiker die mogelijk zijn voor zijn/haar ticket selectie. Dit werkt okay voor mensen zonder beperkingen, maar voor mensen met een screen reader of een motorische beperking kan dit problematisch zijn. Veel informatie en veel acties kunnen tot irritaties leiden. Hier hebben wij een paar oplossingen ontwikkeld en geïmplementeerd. 

ChronoJS natural language datepicker
Een van deze oplossingen is het gebruik van een natural language input. Denk hierbij aan een input veld waarbij men “volgende week maandag, morgen, etc.” kan invullen, en hierdoor niet door een ongemakkelijke datepicker heen hoeft. 

Om deze functionaliteit te implementeren hebben we de npm package ChronoJS gebruikt. Dit is een natural language datepicker, die een input kan vertalen naar een datum op een flexibele wijze.

In additie tot deze datepicker hebben wij ook de datepicker van w3 als alternatief. Deze datepicker werkt fantastisch, door zijn toetsenbord navigatie, aria labels en het feit dat deze volgens de W3 guidelines gemaakt is. We bieden dit alternatief omdat dit voor gebruikers zonder beperking makkelijker kan werken dan de natural language input, en we hierin meer feed forward kunnen geven over welke data beschikbaar zijn.


### Verschillende entry points/funnels
Om de gebruiker te helpen door de flow te komen kunnen we bepaalde elementen al slim van tevoren invullen. Dit doen wij door meerdere entry points voor de flow in de website te zetten. Denk hierbij bijvoorbeeld aan een detailpagina van een rembrandt tour waarin je een call to action hebt die naar de ticketflow verwijst. 

Mocht een gebruiker hierdoor in de flow belanden, kan het tourselectie scherm uit de flow. Dit systeem kan de rijksmuseum website zelf gebruikt worden, maar ook op externe websites of in bijvoorbeeld een advertentie.

### Progressive disclosure
Door content pas te laten zien wanneer het relevant is zorg je ervoor dat mensen gefocust blijven op hetgeen wat belangrijk is op dat moment. Hoe wij dit toegepast hebben is op de ticket keuze. Je krijgt van tevoren een vraag of je in bezit bent van een kortingspas, als je deze aanvinkt krijg je pas de korting tickets te zien. Laat je deze dus uit krijg je enkel de reguliere tickets te zien. Op de huidige ticket straat van het Rijksmuseum krijg je direct al alles te zien waardoor de informatie wat overweldigend kan overkomen Op onze manier houd je de relevante info beschikbaar en de niet relevante data houdt je verborgen voor de gebruiker om de cognitieve lading te beperken. 

## Conlusie
Door genoeg onderzoek te hebben gedaan naar diverse oplossing en hoe deze toe te passen hebben we de flow met name voor de toetsenbord gebruikers verbeterd. Het was zeer leerzaam om deze diverse technieken te onderzoeken en te gebruiken in ons ontwerp. 
Ook was het implementeren van ChronoJS een enorme aanwinst voor de UX, op deze manier kunnen gebruikers op een natuurlijke wijze een datum select. 

Al met al kunnen we concluderen dat met een degelijk onderzoek je een website een enorme UX boost kan geven op gebied van accessibility.




