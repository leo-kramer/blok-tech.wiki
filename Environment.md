# Table of Contents
[Version Control](#version-control)

[Linters and Formatters](#linters-and-formatters)

[Local Dev Environment](#local-dev-environment)

# Version Control

## Work Method
Het version control systeem dat wordt gebruikt voor dit project is Git. Zodra een onderdeel van het project is uitgewerkt (het kan iets klein zijn zoals code opschonen, of groter zoals de CSS van een pagina uitwerken) dan wordt dit ge-commit en daarna gepusht.

Bij commit messages wordt er eerst kort verteld wat er **gedaan** is (bijv. Create connection to database, Update lincense, Edit readme, etc.).

Daaronder kan nog meer uitgelegd worden wat er precies is gedaan en of er nog iets extra’s gedaan moet worden (bijv. “Added code so that the database can be connected, but so far it can’t fetch data yet”, “Finished adding the final sections to the readme”, etc.).

Bij het individuele gedeelte van het project worden branches niet sterk gebruikt. De enige keer wanneer het van toepassing kan zijn is wanneer een aangepast onderdeel van het project mogelijk wat code kan breken.

## Applications Used
Voor het pushen werd Git Bash in het begin van het project gebruikt om bekend te worden met de commandline, maar voor het grootste gedeelte van het project is Github desktop gebruikt. De set up is wel via commandline gedaan door `git init` en `git clone` commando’s (access tokens zijn hierbij niet gebruikt).

Via GitHub Desktop gaat alles zonder problemen (cloning, branching, meging, etc.).

# Linters and Formatters
## Linters
### Chosen Linter
De linters voor het project waren lastig te vinden. Uiteindelijk heb ik besloten _ESLint_ te gebruiken. _ESLint_ wordt gebruikt voor JavaScript validatie, maar met plug-ins kan je het ook werkende krijgen voor CSS en HTML.
Andere linters waar ik naar heb gekeken zijn:
- W3C HTML Validator
> _W3C HTML Validator_ heeft vooral één groot voordeel en één groot nadeel. Wat _W3C HTML Validator_ uniek maakt is dat het een online tool is. Dit betekent dat je je code via hun website checkt, dit zorgt er wel voor dat het een tool is die niet heel flexibel is en ook niet sterk te implementeren tijdens het codeer proces. Wel geeft _W3C HTML Validator_ een gedetailleerd rapport van je code waardoor je sneller begrijpt wat er verandert moet worden om alles semantisch correcter te schrijven.
- Stylelint
> _Stylelint_ wordt gebruikt voor CSS validatie. Heel veel van de kwaliteit die _ESLint_ heeft bevat _Stylelint_ ook, maar is dus specifiek voor CSS code in plaats van JavaScript.
De reden waarom ik deze niet heb gekozen en wel voor _ESLint_ komt omdat _ESLint_ via plug-ins bruikbaar is voor meerdere talen (dat maakt het flexibel).
### Configuration
Via de command line heb ik de volgende configuratie meegegeven:

<img src="img/Screenshot-14-03-01-34.png" width="500px" alt="Een screenshot van de configuratie bij ESLint">

### Usage
_ESLint_ werkt op de achtergrond en checkt alle JavaScript bestanden. Zelf heb ik wel vertrouwen dat mijn CSS en HTML vrij kloppend is dus, daarom ben ik bij grotere updates van plan _W3C HTML Validator_ te gaan gebruiken.


## Formatters
### Chosen Formatter
Tijdens het project maak ik gebruik van _Prettier_. _Prettier_ is namelijk een -_”highly opinionated”_ codeformatter die veel programmeertalen ondersteunt, waaronder JavaScript, HTML, CSS. Het is makkelijk in te stellen, omdat het wordt geleverd met een vooraf gedefinieerde regels. _Prettier_ kan de meeste opmaaktaken aan, waaronder inspringen, regellengte en codestijl.

Andere formatters waar ik naar heb gekeken zijn:
- Editor config
> _EditorConfig_ is een configuratiebestand dat kan gebruikt om regels op te stellen. Het is daarom eenvoudig in te stellen kan gebruikt worden door een groot aantal code-editors. Het heeft alleen geen standaardregels waarop je al kan werken.
- Beautify
> _Beautify_ is zeer aanpasbaar, zodat je je eigen opmaakregels kunt specificeren of een van de vele vooraf gedefinieerde regelsets kunt gebruiken. Een van de belangrijkste voordelen van _Beautify_ is dat het eenvoudig te installeren en te gebruiken is en dat het kan worden gebruikt met een groot aantal talen.

Wat vooral mij aantrok om _Prettier_ te gebruiken was het feit dat _Prettier_ een opinionated formatter is. Het misschien iets minder flexibel dan non-opinionated formatters, maar het is wel consistenter in formatting. Ook is het beschikbaar voor ontzettend veel programmeertalen en code editors waardoor ik deze ene formatter voor het hele project zo’n beetje kan gebruiken.

### Configuration
Bij de configuratie heb ik de meeste settings hetzelfde gehouden. Hieronder is te zien de regels die ik zelf nog aangepast had om mijn eigen stijl te kunnen onderhouden:

<img src="img/Screenshot-14-03-01-14.png" width="300px" alt="Een screenshot van de configuratie bij Prettier">

### Usage
_Prettier_ runt elke keer als een bestand opgeslagen wordt. Ook kan ik direct via Visual Studio Code het document formatten.

<img src="img/Screenshot-14-03-01-09.png" width="300px" alt="Een screenshot die laat zien hoe Prettier een document kan formatten">

## Refractoring
Naast linters en formatters heb ik ook voor specifiek CSS wat extra regels neergezet om te zorgen dat het overzichtelijk blijft. Hier volgt een template die ik heb gebruikt als guideline tijdens het project.
```
/* TEMPLATE */

selector {
visbility
variables
display

positioning
transform
margin
border
padding
box-shadow

overflow
cursor
size

list
font
text
color
outline
background

z-index
animation
transition
}
```

# Local Dev Environment

## Code editor
De code editor die ik gebruik is _Visual Studio Code_. Ik gebruik om de volgende redenen
- Het is een standaard bij CMD. Daardoor is het communiceren van problemen binnen de code editor makkelijker.
- Grote aanbieding aan extensies.
- Gebruiksvriendelijke interface.
- Goede integratie met andere tools zoals Git.
- Wordt nog steeds geüpdatet.

## Customisation
### Themes
De thema die ik gebruik heet Electron. De achtergrond kleur is niet te storend voor de ogen, en de thema gebruikt zo veel mogelijk kleuren (de palette zelf nogmaals zien er fijn uit). In mijn code editor wil ik zo veel mogelijk kleur mogelijkheden hebben aangezien ik dan code iets makkelijker van elkaar kan onderscheiden (dat is waarom ik geen thema’s gebruik zoals Monokai, het ziet er mooi uit maar is minder praktisch).
### Extensions
Ik gebruik de volgende extensies:
- Auto Rename Tag
Bij deze extensie als je een HTML tag aanpast, dan gaat de extensie ook gelijk de tag mee aanpassen die daaraan verbonden is.
- Colorize
Colorize geeft alle kleur waardes een highlight waardoor je ook gelijk de kleur kan zien waarvoor die staat.
- Live Server
Met Live Server kan ik een HTML pagina laadden die automatisch update. Zo hoef ik niet telkens de pagina te herladen.
- Material Icon Theme
Material Icon Theme voegt meer iconen toe in de explorer. Zo kan je bestanden en folders beter onderscheiden.
- Suble Match Brackets
Deze extensie geeft subtiel aan welke haakjes aan elkaar verbonden, zo kan je sneller zien of je haakjes mist of moet toevoegen.
- vscode-pets
Vscode-pets is geïnstalleerd voor mijn mentale gezondheid. Het werkt uitstekend.

### Settings.json and Custom Dotfiles
Ik gebruik geen `settings.json` en ook geen custom dotfiles. De enige dotfile die custom is mijn `.env` bestand, waarbij ik de inloggegevens van mijn database in opsla.

## CLI
De CLI die ik gebruik is _Git Bash for Windows_. Aangezien ik voor het meerder deel van het project _Visual Studio Code_ en _GitHub Desktop_ gebruik, heb ik voor de rest niet veel aangepast aan het basis programma of de prompts.

