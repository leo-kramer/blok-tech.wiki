# Table of Contents
[NPM Packages](#npm-packages)

[Templating](#templating)

[Application Structure](#application-structure)

[Database Structure](#database-structure)

# NPM Packages
De volgende NPM Packages heb ik allemaal geïnstalleerd:
- Express
> _Express_ is een NPM waarmee je routing kan opzetten in je server. In je code geef bij _Express_ aan “als de gebruiker op deze pagina zit, laat dit dan zien”. Ook is het makkelijk te gebruiken met templating engines, omdat je ook in dit geval data kan inladen met de pagina.
- Handlebars
> _Handlebars_ is een templating engine. Ik leg er meer over uit in [het Templating hoofdstuk](#templating).
- MongoDB
> Met het _MongoDB_ NPM-package kan ik verbinden naar mijn database bij _Mongo_.
- Quill
> _Quill_ is een WYSIWYG (What You See Is What You Get) tekst editor. Hiermee kan de gebruiker niet alleen tekst typen in een tekstveld, maar deze dus ook stijlen. Dit doet _Quill_ d.m.v. HTML, dit betekent dus dat deze data ook op te halen naar de database en makkelijk met styling te printen is bij een ander gedeelte van de website. Ook heeft _Quill_ heel veel configuratie opties.
- ESLint
> _ESLint_ is een linter die checkt of je code niet alleen semantisch correct is, maar ook consistent in stijl.
- Nodemon
> Met _Nodemon_ gaat automatisch je server runnen zodra je iets geüpdatet hebt. Normaal zou je bij elke verandering in de terminal `node server.js` moeten runnen om je pagina te kunnen herladen. Door middel van de run script hieronder kan _Nodemon_ automatisch `node server.js` in de terminal doen bij elke verandering.
```
"scripts": {
    "start": "nodemon server.js"
  },
```
Daarna run je `npm run start` in de terminal om je de run script te laten werken.

# Templating
_Handlebars_ is de templating engine die ik gebruik tijdens mijn project. _Handlebars_ is een populaire templating engine die heel flexibel werkt en ook nog vrij makkelijk is om bij in te springen. 

Andere templating engine waar ik naar gekeken heb zijn:
- EJS
> _EJS_ is een templating engine waarbij je JavaScript code kunt integreren in HTML-templates. De syntax is dus nog eenvoudiger hierbij dan bij _Handlebars_
De reden waarom ik toch alsnog voor _Handlebars_ heb gekozen is omdat het net wat meer mogelijkheden heeft dan _EJS_. Het kost dan misschien net wat meer tijd om in te springen ermee, maar uiteindelijk heb je wel meer mogelijkheden.

Bij _Handlebars_ heb je de volgende onderdelen:
- Expressions
> Met expressions kan je data op verschillende manieren aanroepen waardoor je net even een andere output krijgt. Features die mij zelf heel handig uitkwamen was HTML-escaping (waarbij _Handlebars_ dan data met HTML erin uitprint met de HTML werkende) en “Changing the context” (dit zijn functies zoals `{{each}}{{/each}}` waarbij je elk datapunt apart uitprint.
- Helpers
> Helpers zijn functies waarmee je extra functionaliteiten kan toevoegen aan _Handlebars_ (bijv. de data in hoofdletters uitprinten). Aangezien helpers eigenlijk gewoon functies zijn heb je ontzettend veel mogelijkheden in hoe je ze kan toepassen.
- Partials
> Met partials kan je delen aan code hergebruiken in je templates. Deze partials registeer in je JavaScript en kan je dan oproepen in je .hbs bestand. Ook bij deze feature heb je meerdere mogelijkheden hoe de partial precies werkt en wat voor output je precies krijgt.

Aangezien dit al vrij veel features zijn om te ontdekken heb ik nog niet gekeken naar plugins of settings om nog meer toe te voegen aan _Handlebars_.

# Application Structure
## Client-Server Flow
Alle client gerelateerde pagina’s zijn zo gestructureerd:

<img src="img/Screenshot-15-03-07-44.png" width="200px" alt="Een screenshot van de mappenstructuur, client-side">
 
Door middel van _Handlebars_ heb ik contact met de server en de data daaruit.
Voor de server gerelateerde bestanden is het zo gestructureerd:

<img src="img/Screenshot-15-03-07-47.png" width="200px" alt="Een screenshot van de mappenstructuur, server-side">
 
Server.js is eigenlijk het bestand waaraan voorgewerkt wordt verbinding te maken met de server en deze door te communiceren naar de client-side.

## Data Flow
Op dit moment de data die naar de database wordt verstuurd is wanneer je een brief ondertekent. De huidige datum en de inhoud van de brief wordt dan opgeslagen in de database. Deze data kan je dan weer zien in de drafts pagina.

Form die de data verstuurd naar de database:

```
            <form action="bottle" method="post">
                <input type="text" id="signature" />

                <input type="submit" value="Sign your letter" />
            </form>
```

Functie de data registreert in de database:

```
app.post("/bottle", (req, res) => {
    console.log("posted");
    const db = client.db("bloktech");
    const collectionLetters = db.collection("letters");
    CreateNewDraft(collectionLetters, "hier komt de draft te staan"); 
    res.render("bottle.hbs");
});

async function CreateNewDraft(collection, content) {
    const draft = {
        Letter: content,
        Date: new Date().toISOString().slice(0, 10),
    };

    await collection.insertOne(draft);
}
```

JavaScript en HTML waarbij de data wordt uitgeprint in drafts.hbs:

```
app.get("/drafts", async (req, res) => {
    let draft = await getDataFromDatabase("letters");
    res.render("drafts.hbs", {
        letters: draft,
    });
});

        {{#each letters}}
            <div class="draft-item">
                <p>{{{this.text}}}</p>
                <p>- {{this.signed}}</p>
                <p>Last updated: {{this.dateUpdated}}</p>
            </div>
        {{/each}}
```

## Route structure
De routes zijn minimaal zo opgesteld:
```
app.get("/", (req, res) => {
    res.render("home.hbs");
    res.status(200);
});
```
Deze stuk code wordt voor elke pagina herhaald maar dan volgens de informatie nodig voor deze pagina.

# Database Structure
Ik gebruik drie collections binnen mijn database:
- bottles
> Dit geeft aan of er een brief in de fles zit (technisch gezien is dit altijd waar, maar als het op magische wijze niet zo is dan is dat in ieder geval te zien). Het geeft ook aan of er andere voorwerpen in de fles zitten zoals foto’s en “trinkets”.

<img src="img/Screenshot-15-03-08-12.png" width="600px" alt="Een screenshot van de collection bottles">

- letters
> Letters bevat alle data over de brieven die je schrijft. Het heeft data voor de tekst, de laatste datum waarop de brief is geüpdatet (oftewel is ingeschreven), en of de brief een handtekening bevat.

<img src="img/Screenshot-15-03-08-13.png" width="600px" alt="Een screenshot van de collection letters">

- profiles
> Profiles bevat profielen waarmee je zou kunnen matchen.

<img src="img/Screenshot-15-03-08-14.png" width="600px" alt="Een screenshot van de collection profiles">