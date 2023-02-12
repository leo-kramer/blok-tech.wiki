# Table of Contents
[Project Tech](#project-tech)

[Backend Development](#backend-development)

[Frontend Development](#frontend-development)

# Project Tech

## Concept
Bij de les van Project Tech heb ik de volgende brainstorm gedaan om op mijn concept te komen:
(foto)
Het idee van een brief in de fles doen leek me heel aantrekkelijk. Het is niet alleen een idee die ik zelf niet vaak ben tegengekomen, maar ik denk dat een applicatie die personen matched op basis van een willekeurig proces ook heel interessant kan werken.
Hier zijn nog wat schetsen om te illustreren hoe ik het concept voor me zie na mijn brainstorm:

In hoofdstuk Technical Research(link) ga ik nogmaals nog maar concept kijken en aanpassen waar nodig, dus enige aanpassingen aan dit totaal concept zullen daar te vinden zijn.

## Job Stories
Bij de job stories besloot ik te focussen op de functie waarbij je brieven, foto’s, en (mogelijk) andere voorwerpen in een fles kan doen. Uiteindelijk gaat deze fles de oceaan in gegooid worden, dus dat gedeelte van het concept heb ik in gedachten gehouden voor de job stories.
(job stories)
Uit al deze job stories heb ik besloten te gaan focussen op de volgende:
(geselecteerde job story)
Een groot onderdeel van de functie is dat je de content moet maken die in de fles komt te zitten. Aangezien het concept zelf is gebaseerd op het idee van een brief in fles, zullen waarschijnlijk brieven de grote focus hierbij zijn. Voor die reden kies ik om dus vooral te focussen aan het schrijven van deze content. Ook denk ik dat het mooie uitdaging zou zijn om een soort tekst editor werkende te maken voor gebruikers.

Write ~5 (or more) Job Stories (to generate ideas) and pick one to continue working on. Also explain what features you looked at from other matching applications. Clearly explain why you decided to pick one Job Story to continue working on as a feature.

Methods that can be used for research:
* https://jtbd.info/replacing-the-user-story-with-the-job-story-af7cdee10c27

## Requirement List
| Requirements | MoSCoW |
| ------------- |:-------------:|
| De gebruiker moet een brief kunnen schrijven. | M |
| De gebruiker moet de tekst van hun brief kunnen stijlen. | C |
| De gebruiker moet de optie krijgen of de brief anoniem of publiek verstuurd kan worden. | M |
| De gebruiker moet zelf kunnen beslissen wat voor naam ze onder de brief zetten als ze die niet anoniem willen delen. | S |
| De gebruiker moet hun eigen foto’s kunnen toevoegen aan de fles. | C |
| De gebruiker moet zijn voortgang van de brief kunnen opslaan zodat die het later kan voortzetten. | M |
| De gebruiker moet kunnen werken aan verschillende brieven tegelijkertijd. | M |
| De gebruiker moet kunnen kiezen welke regio die hun brief naartoe zou willen sturen. | S |
| De gebruiker moet de mogelijkheid kunnen hebben om hun brief publiek te posten. | C |
| De gebruiker moet kunnen zien wie allemaal hun brief heeft gelezen en hun reacties daarop als ze die publiek gedeeld hebben. | C |

## Technical Research

### Target Audience
De doelgroep waarop ik vooral bij wil focussen zijn mensen die 
Think about your target audience. It always helps to have one core audience you will be designing for. For example; sport fanatics to match people based on sports, netflixers to match people based on what series they want to watch etc. 

- What do you know about these people
- What are their wishes and challenges? 
- Can you find more information about them online? 
- Can you talk to a few members of your target audience to ask them what they think is important?

Methods that can be used for research:
* https://cmdmethods.nl/cards/stepping-stones/empathy-map
* https://cmdmethods.nl/cards/field/interview
* https://cmdmethods.nl/cards/field/focus-group

### Market
#### Bottled
De _Bottled_ app heeft eigenlijk hetzelfde concept als die van mij. Hieruit kan ik dus sterke inspiratie nemen naar hun functies en hoe zij het concept hebben toegepast. De app bevat de volgende functies:
-	Je schrijft een brief (waarbij het lettertype en het papier zelf erbij kan aanpassen, je kan alleen niet bepaalde stukken van je tekst dikker maken).
-	Deze brief doe je in een fles en gooi in de oceaan en een willekeurig iemand (of iemand in de parameters die je hebt geselecteerd) krijgt je fles op hun strand.
-	Zodra de gebruiker een fles heeft gekregen heeft die 24 uur om die te houden of lost te laten.
-	Als ze de fles behouden, dan opent een chatroom tussen de twee personen.
-	Je kan ook elke dag publiek iets posten, dit zijn eilanden en deze eilanden kunnen of helemaal publiek zijn, of je kan een privé eiland maken met vrienden binnen de app.
-	De app limiteert hoeveel brieven je kan versturen: ze kunnen of gevonden in schatkisten die elk uur open gemaakt kunnen worden.

<img src="img/Bottled.jpg" width="700px" alt="Screenshots van de Bottled app">

#### Slowly
De _Slowly_ app is meer gefocust op het concept van pen pal, oftewel brieven heen en weer sturen naar elkaar om daaruit een vriendschap te vormen. De app bevat de volgende functionaliteiten:
-	Je schrijft een brief en _Slowly_ gaat automatisch je met iemand matchen op basis van parameters dat je vooraf aangeeft.
-	Je kan de brief als draft opslaan om deze later weer verder te gaan schrijven.
-	Brieven komen binnen in een postbus, dit gebeurt niet snel en je moet dus een vrij lange tijd wachten voordat je deze binnen krijgt.
-	Zodra je een brief hebt verstuurd naar iemand of eentje heb binnengekregen word je vrienden met deze persoon. Daarna heb je dus de optie om meer brieven te sturen.
-	Als een brief in jouw postbus binnenkomt moet je wachten voordat je brief kan lezen. De wachttijd is afhankelijk van de afstand tussen de twee personen die een correspondentie hebben. Dit doen ze om te zorgen dat het brief contact van een pen pal de zelfde waarde heeft als dat het vroeger was (je moest echt wel iets schrijven in die brief, want daarna was het gewoon wachten voor een antwoord).

<img src="img/Slowly.jpg" width="700px" alt="Screenshots van de Slowly app">

#### Daily Postcard
De _Daily Postcard_ app is een soort combinatie tussen _Bottled_ en _Slowly_. Deze app gebruikt het idee van ansichtkaarten, kleine brieven die een duif stuurt naar meerdere personen (hoe precies het selectie gedaan wordt en hoeveel mensen de brief tegenkomen is niet duidelijk). De app gebruikt ook de eiland setting net zoals bij _Bottled_. De app heeft de volgende functies:
-	Je schrijft een ansichtkaart, je kan de kaart zelf aanpassen.
-	Deze kaart wordt verstuurd naar meerdere mensen door de duif (of je parameters kan aangeven hierbij is onduidelijk, het lijkt dat dat niet kan).
-	In je brievenbus krijg je antwoorden binnen van je ansichtkaart of ansichtkaarten die zij zelf hebben verstuurd. Hierop kan je antwoorden met een ansichtkaart (als vervanging van gewoon een bericht sturen naar de persoon).
-	Er is ook een publieke plek om te posten, alleen in plaats van ansichtkaarten zijn dit foto’s.

<img src="img/Daily-Postcard.jpg" width="700px" alt="Screenshots van de Daily Postcard app">

#### Conclusion
Vooral de apps waar ik de meeste inspiratie uit krijg is ¬_Bottled_ en _Slowly_. Wat ik fijn vind aan _Slowly_ is het dat het meer gefocust op om lange term vrienden te kunnen vinden. Ook doordat het brief concept door de hele communicatie tussen matches doorgaat moedigt het gebruikers aan om echt zinvolle berichten naar elkaar te gaan sturen. Wat wel een nadeel is van _Slowly_ is dat het voor nieuwe gebruikers net wat te sloom gaat (in tegendeel door _Bottled_ waarbij je al heel snel te veel brieven in één keer krijgt waardoor het iets meer als een _Tinder_ begint aan te voelen).

_Bottled_ heeft ook een meer publiekere plek om brieven te posten (met hun eilanden). Dit had ik al soort van in gedachten, maar het thema van verschillende eilanden hebben is een hele goede toepassingen daarbij. Zo kan de gebruiker ook kiezen wie allemaal hun brieven mogen lezen (ook omdat de gebruiker elke 24uur pas iets kan plaatsen werkt het ook een soort publieke dagboek).

Allebei de apps gebruiken verschillende instellingen die de gebruiker kan invoeren om voor hun een betere selectie te maken naar wie ze precies zoeken voor contact. Hierbij verhoog je de kans dat een match goed is. Dit ga ik zelf ook meenemen in mijn concept.

Het idee van de postduif uit _Daily Postcard_ lijkt me ook heel goed passen bij de esthetiek van het concept.

Al deze informatie ga ik meenemen in mijn totaalconcept zoals al te zien was bij het hoofdstuk [Concept](#concept).


# Backend Development

## Package Research


# Frontend Development

## Progressive Enhancement Research

Explain in your own words what a progressive enhancement is. Then document the research you did on your progressive enhancement feature. 

* What examples did you find? 
* Did you make any sketches of your progressive enhancement idea?
