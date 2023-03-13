# Table of Contents
[Version Control](#version-control)

[Linters and Formatters](#linters-and-formatters)

[Local Dev Environment](#local-dev-environment)

# Version Control

## Work Method
Het version control systeem dat wordt gebruikt voor dit project is Git. Zodra een onderdeel van het project is uitgewerkt (het kan iets klein zijn zoals code opschonen, of groter zoals de CSS van een pagina uitwerken) dan wordt dit gecommit en daarna gepusht.

Bij commit messages wordt er eerst kort verteld wat er **gedaan** is (bijv. Create connection to database, Update lincense, Edit readme, etc.).

Daaronder kan nog meer uitgelegd worden wat er precies is gedaan en of er nog iets extra’s gedaan moet worden (bijv. “Added code so that the database can be connected, but so far it can’t fetch data yet”, “Finished adding the final sections to the readme”, etc.).

Bij het individuele gedeelte van het project worden branches niet sterk gebruikt. De enige keer wanneer het van toepassing kan zijn is wanneer een aangepast onderdeel van het project mogelijk wat code kan breken.

## Applications Used
Voor het pushen werd Git Bash in het begin van het project gebruikt om bekend te worden met de commandline, maar voor het grootste gedeelte van het project is Github desktop gebruikt. De set up is wel via commandline gedaan door `git init` en `git clone` commando’s (access tokens zijn hierbij niet gebruikt).

Via GitHub Desktop gaat alles zonder problem (cloning, branching, meging, etc.).

# Linters and Formatters

## Linters
Waarom gebruik je _
Andere linters waar ik naar heb gekeken zijn:
- Eslint
De reden waarom ik deze niet heb gekozen
## Formatters
De formatters die ik gebruik tijdens het project heet _Prettier_. _Prettier_ is namelijk bruikbaar voor heel veel verschillende talen en is makkelijk aan te passen zodat je je eigen regels bij kan toevoegen. (NOG NIET KLAAR)
Andere formatters waar ik naar heb gekeken zijn:
- Editor config
De reden waarom ik deze niet heb gekozen is omdat _Prettier_ wat duidelijker was in zijn set-up, en vooral hun flexibele en brede werking was net wat beter dan de andere opties.

## Configuration
.
How did you configure the linters and what rules are you using?

## Refractoring
Naast linters en formatters heb ik ook voor speciek CSS wat extra regels neer gezet om te zorgen dat het overzichtelijk blijft. Hier volgt een template die ik heb gebruikt als guideline tijdens het project.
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

## Usage
De linters en formatters draaien elke keer als ik een file opsla. Ze zijn opgeslagen als een extensie.
(MISSCHIEN IN LINTERS EN FORMATTERS KOPJE TE GOOIEN)

# Local Dev Environment

Write about your local development set-up.

* What code editor do you use and why? Tried any different editor?
* What themes and fonts are you using and why?
* Do you use any specific extensions that you find handy?
* Did you tweak your settings.json in your code editor do enable / disable features?
* Do you have any custom dotfiles?
* Did you change your CLI (shell), change your prompt, create aliases?
