# Table of Contents
[Progressive Enhancement](#progressive-enhancement)

[Client-side Component](#client-side-component)

[API's](#apis)

[Consistency with CSS](#consistency-with-css)

# Progressive Enhancement
## Definition
Progressive Enhancement is een ontwerpfilosofie waarbij je gelaagd werkt in de ontwikkeling van je product. De eerste laag is de essentiële functionaliteit die op alle apparaten en browsers zou moeten werken. De tweede laag voegt verbeteringen en extra functionaliteit toe voor gebruikers met meer geavanceerde technologie. Daarna heb je nog de derde laag waarbij je bij de gebruikers meer interactiviteit aanbiedt met je product.
Door deze strategie toe te passen in je ontwerp krijg je een website die voor iedereen beschikbaar is.

Een heel duidelijk voorbeeld van progressive enhancement zijn de programmeertalen zelf. Niet iedereen kan een pagina laden met de nieuwste versie van HTML of CSS. Sommige hebben ook JavaScript helemaal uitstaan. Als je niet je product hebt gebouwd met progressive enhancement in gedachten, dan kan dit soort dingen je code breken.

Daarom is het beter om gelaagd te werken zodat zelfs als iemand geen toegang heeft tot JavaScript of zelfs CSS, dan kunnen ze alsnog je product gebruiken.
Een ander voorbeeld van progressive enhancement is de technologie van de gebruiker zelf. Gebruikers hebben een grote variatie aan apparaten mobiel tot desktop. Met progressive enhancement kijk je dus ook naar responsive design (waarbij iemand met een mobiel dezelfde content zou kunnen zien als iemand met desktop).

Het laatste voorbeeld is conditional loading. Conditional loading is wanneer je een deel van de pagina laadt afhankelijk van wat de gebruiker nodig heeft. Dit past zich ook toe op progressive enhancement aangezien de apparaten die gebruikers gebruiken allemaal hun eigen sterktes en zwaktes hebben. Hele oude mobiels of computers kunnen niet alles zo makkelijk of snel laden, daarom met conditional loading zorg ervoor dat er wat druk op de machine wordt afgezet.

## Within My Feature
In het vorige hoofdstuk heb ik al verschillende voorbeelden genoemd van progressive enhancement. Sommige van deze voorbeelden zijn prima toe te passen in SandScript.

De eerste is de server-side. NPMs, databases, API’s, al deze onderdelen kunnen fallbacks voor gemaakt worden (voorbeeld: Quill is een NPM package die als de tekst editor werkt in de applicatie, hiervan kunnen we er een tekst-area van maken als fallback). Ook zag ik bij vele websites dat de dynamische content gedeelte vaak heel snel stuk gaat zonder JavaScript (waaronder dus het contact met de database). Hierbij kunnen we ook mogelijk een fallback voor bedenken (of anders een duidelijk uitleg geven aan de gebruiker waarom sommige functionaliteiten niet werken).

Het belangrijkste (en wat ook heel veel handige informatie zal geven over hoe progressively enhanced mijn product is) om echt naar de lagen binnen de code te gaan kijken. Hoe ziet de HTML eruit? Moeten afbeeldingen kleiner zijn om het overzichtelijker te maken? Hoe gaat de website eruit zien als ik daarna CSS toevoeg? En hoe gaat het eruit zien nadat ik JavaScript aan heb staan?

Met al dit in gedachten heb ik de volgende schetsen gemaakt om af te beelden hoe ik van plan ben sommige functionaliteiten meer progressively enhanced eruit te gaan laten zien.

<img src="img/PESchetsen.jpg" width="500px" alt="Een foto van mijn ideeën om progressive enhancement toe te passen in mijn eigen project">

# Client-side Component
## Component
Mijn component is een kleine filter functie. Voordat je een fles gooit heeft de gebruiker de optie om hun "trajectory" aan te passen. Daarmee kan dan SandScript profielen gaan filteren op basis van deze voorkeuren.
Aangezien een match functie al hele klus heb, heb ik dit component simpel gehouden om alleen maar te kunnen illustreren hoe het zou werken in de praktijk:
Met de plan trajectory component filtert JavaScript de informatie uit de form op basis van de gender die de gebruiker heeft geselecteerd. Daarna, uit de (nep) selectie krijgt de gebruiker een resultaat daaruit. De reden waarom ik heb besloot niet één resultaat weer te geven is omdat als later het component verder uitgewerkt zou worden, dan zouden meerdere resultaten juist beter zijn. Elke categorie waarop de gebruiker een trajectory mee aanpast wordt dan gefilterd door alle profielen en gecombineerd. Pas **daarna** selecteer je één resultaat daaruit.
Hieronder is de code die deze functionaliteit laat werken.

HTML

```
        <section id="trajectory" class="hidden">
            <img
                id="close-trajectory"
                src="static/img/close-button-black.svg"
                alt="Stop writing your letter"
            />

            <h1>Plan Trajectory</h1>

            <form action="bottle" method="post">
                <input type="submit" value="Save settings" />

                <p>Age range</p>

                <!-- This code was taking from the following source on 15/03/2023: https://codepen.io/tylerama/pen/YwvpBW?editors=0110 -->

                <section class="range-slider container">
                    <span class="output outputOne"></span>
                    <span class="output outputTwo"></span>
                    <span class="full-range"></span>
                    <span class="incl-range"></span>
                    <input
                        name="rangeOne"
                        value="10"
                        min="0"
                        max="100"
                        step="1"
                        type="range"
                    />
                    <input
                        name="rangeTwo"
                        value="90"
                        min="0"
                        max="100"
                        step="1"
                        type="range"
                    />
                </section>

                <p>Gender</p>
                <div class="radio-buttons">
                    <input id="radio1" type="radio" name="gender" value="male" />
                    <label class="radio-option" for="radio1">Male</label>
                    <input id="radio2" type="radio" name="gender" value="female" />
                    <label class="radio-option" for="radio2">Female</label>
                    <input id="radio3" type="radio" name="gender" value="non-binary" />
                    <label class="radio-option" for="radio3">Non-binary</label>
                </div>
            </form>
        </section>
```

JavaScript

```
// fake data
const profiles = [
    {
        username: "LeoWolff",
        gender: "non-binary", // nonbinary = 2
    },
    {
        username: "ApolloTheGod",
        gender: "male", // male = 0
    },
    {
        username: "Dumbledore",
        gender: "male", // male = 0
    },
    {
        username: "MirrorVisitor",
        gender: "female", // female = 1
    },
];

app.post("/bottle", (req, res) => {
    console.log("posted");

    if (req.body.content == null) {
        const preference = req.body.gender;

        // console.log(preference)

        const filteredProfiles = profiles.filter((genderIdentity) => {
            return genderIdentity.gender == preference;
        });

        console.log(filteredProfiles);

        return preference;
    } else {
        const db = client.db("bloktech");
        const collectionLetters = db.collection("letters");
        CreateNewDraft(collectionLetters, req.body.content, req.body.signed);
    }

    res.render("bottle.hbs");
});
```

## ES6
Ik heb niet alleen in het component ES6 features toegepast. Ik heb ook bij de volgende snippets aan code ES6 gebruikt.
Arrow functie waarbij je met de druk van een knop een pop-up opent.
```
// POP-UPS
document.getElementById("close-button").addEventListener("click", () => {
    stopPopup.classList.remove("hidden");
    console.log("Open stop writing letter pop-up");
});
```
Omdat er bij meerdere pagina’s sommige eventlisteners worden geladen die niet mogelijk zijn (bijvoorbeeld in Pagina A staat knop 1 met een eventlistener daarop en bij Pagina B (die dezelfde script runt) staat knop 2 met een eventlistener erop. Als dit gaat runnen dan zal knop 2 het niet doen omdat knop 1 niet werkt op Pagina B).
```
// bottle.hbs pop-ups
if (document.getElementById("confirm-bottle") != null) {
    document.getElementById("confirm-bottle").addEventListener("click", () => {
        planPopup.classList.remove("hidden");
        trajectoryPopup.classList.add("hidden");
        console.log("Open plan trajectory pop-up");
    });
}
```
Voorbeeld van mijn gebruik in asynchronisch programmeren.
```
async function connectToCluster() {
    try {
        console.log("Connecting to MongoDB Atlas cluster...");
        await client.connect();
        console.log("Successfully connected to MongoDB Atlas!");
        return client;
    } catch (error) {
        console.error("Connection to MongoDB Atlas failed!", error);
        process.exit();
    }
}
```

# API's

## API Research
De volgende API’s heb ik naar gekeken:
- CSS Font Loading
> De CSS Font Loading API is een API waarbij je via JavaScript fonts kan inladen (in plaats van fonts inladen via CSS). Het is vrij makkelijk om te gebruiken, maar aangezien fonts meer te maken hebben met CSS dan JavaScript is het logischer om deze API niet te gebruiken (ook als JavaScript het niet doet laad je daardoor dus je fonts niet meer, het is dus ook niet progressively enhanced).
- Performance
> Performance API is een API waarbij je de prestatie kan meten van je website. Hierbij krijg je handige informatie zoals de aantal events dat wordt toegepast op dat moment, render tijd, server response tijd, etc. Het is handige informatie en zal ook veel helpen om uit te vinden of de website niet te zwaar is voor slome apparaten, maar het duurt wel een tijd om echt te leren hoe je er effectief mee kan werken.
- HTML Drag and Drop
> Met Drag and Drop kan je een element binnen een element slepen naar een ander element (bijv. één plaatje verplaatsen naar een andere container element). Deze Web API voegt echt een functionaliteit toe aan het product, alleen past het niet totaal bij het concept. In principe kan het gebruikt worden om draft containers heen en weer te slepen, maar dat is niet per se nodig voor de gebruiker.
- FileReader
> De FileReader API maakt gebruikt van de File API. Deze combinatie zorgt ervoor dat de gebruiker bestanden kan uploaden naar de app en met FileReader leest de Web API dan deze bestanden (hiermee kan je dan weer verschillende dingen doen). Deze API past bij het concept aangezien er een knop is in de app die precies deze API’s nodig heeft.

Zoals het eigenlijk al te lezen is in de uitleg, heb ik besloten met de **FileReader API** te gaan werken. Vooral omdat de FileReader API **progressively enhanced** is. Aangezien de API los werkt van de File API (en deze API werkzaam is met alleen HTML), kan de gebruiker alsnog afbeeldingen uploaden zelfs als CSS en JavaScript niet werkende is. Met deze API krijg ik dus niet alleen een API die echt past bij het concept, maar ook nog eens meer toevoegt aan mijn progressive enhancement.

## File API
### How It Works
De File API is een API waarbij je bestanden kan uploaden in bijvoorbeeld een formulier. De basis is vrij simpel maar met andere API zoals een "drag-and-drop" systeem of de FileReader API kan je er heel veel mee. Het begint als volgt:
`                <input type="file" />`

Daarnaast kan je nog de volgende attributen aangeven in het element:

`multiple` = dit attribuut heeft geen value nodig. Hiermee sta je de gebruiker toe om meerdere bestanden te selecteren.

`accept` = zorgt ervoor dat een gebruiker alleen een bepaalde aantal bestanden kan selecteren. Dit kan in bestand categorieën zijn of specifieke bestandstypes (bijv. de values `.pdf` `image/*`. Hierbij geeft `/*` dat alle soorten afbeeldbestanden toegelaten wordt).

De File API maakt dan je bestand een object dat de volgende informatie bevat:

Name = de bestandsnaam, als string

Size = de bestandsgrootte, als bytes

Type = het bestandstype, als string of als `""` als het type onbekend is

Ook kan je via JavaScript specifieke bestanden selecteren die de gebruiker heeft ingevoerd. Dit doe je met `.files[]` waarbij je tussen de [] haakjes een waarde geeft (0 is het eerste bestand, 1 het tweede, enz.)

### My Implementation
Dit is het stukje code die wordt gebruikt met de File API:
```
                <input id="insert-input" class="hidden" type="file" accept="image/*" />
                <label for="insert-input">Upload photo</label>
``` 
Ik heb een `class="hidden"` gedaan om te zorgen dat ik meer vrijheid heb in mijn styling. Door de input veld weg te halen en de label te verbinden aan mijn input kan de gebruiker op de label klikken om hetzelfde te doen als de gebruiker op input zou klikken op de pagina.

Als ik geen label zou willen gebruiken zou ik dit ook kunnen regelen via JavaScript door een eventlistener aan te maken (met een klik voor de knop die de gebruiker op wilt klikken) en daarna in de eventlistener het volgende te zetten `document.getElementById("insert-input").click()`.

## FileReader API
### How It Works
De FileReader API is een object dat de bestanden "leest" die de File API oppakt. FileReader leest de inhoud van je bestand en met deze informatie kan je er allerlei dingen mee. Wat de FileReader alleen niet leest is het pad waar je bestand vandaan komt, hiervoor kan je dan de File System Access API gebruiken.

Door `new FileReader()` te gebruiken binnen je functie maak je een FileReader aan. Deze gaat dan gelijk proberen het bestand dat ingevoerd is proberen te lezen (je moet dus zorgen in je code dat de FileReader alleen wordt aangeroepen wanneer er een bestand ingevoerd is, anders leest de FileReader niks en krijg je een error).

Terwijl dit gebeurt kan je de volgende dingen allemaal gebruiken:
`error` = als er een error gebeurt tijdens

`readyState` = de huidige status van de FileReader (EMPTY = geen data geladen, LOADING = data worden geladen, DONE = data is geladen)

`result` = het resultaat van de geladen data

`abort()` = stopt het leesproces van de FileReader

`readAsArrayBuffer` = leest het bestand als een binair array (oftewel cijfers)

`readAsDataURL` = leest het bestand als een link

`readAsDataText` = leest het bestand als een string tekst (oftewel de tekst in een .txt bestand)

`onerror`= wanneer de FileReader een error heeft

`onprogress`= wanneer de FileReader een bestand aan het lezen is

`onloadend` = wanneer de FileReader klaar is met lezen en het is goed gegaan

`onload` = wanneer de FileReader klaar is met lezen en het maakt niet uit of het goed of slecht is gegaan

`onabort` = wanneer de FileReaders leesproces is gestopt met `abort()`

### My Implementation
Met de FileReader wou ik een soort preview laten zien van de foto die de gebruiker gaat uploaden naar de database (in dit geval is het niet verbonden met de database en is het dus gefaket).

HTML
```
            <div>
                <input id="insert-input" class="hidden" type="file" accept="image/*" />
                <img
                    id="output"
                    class="hidden"
                    alt="A preview of the image you have uploaded"
                />
                <label id="upload-photo" for="insert-input">Upload photo</label>
                <p id="confirm-photo" class="hidden">Select photo</p>
            </div>
```

De `<p>` element gaan we later in onze JavaScript laten zien. Met JavaScript heb ik het zo gemaakt dat wanneer de gebruiker een plaatje selecteer (en dus de FileReader het bestand aan het lezen is), dan verdwijnt de label en verschijnt `<p>`. Ook heb ik nog wat gebruiksvriendelijkheid toegepast (zoals een foto laten zien in de fles als een foto is geüploade en de optie geven om een nieuwe foto te "uploaden").

JavaScript
```
// FileReader API
if (photoInput != null) {
    photoInput.addEventListener("change", (e) => {
        let reader = new FileReader();

        reader.onload = () => {
            document.getElementById("output").src = reader.result;
        };

        reader.readAsDataURL(e.target.files[0]);

        // output is hidden so that the border style only shows when an image is uploaded
        document.getElementById("output").classList.remove("hidden");

        // show a different button to fake a confirm button
        document.getElementById("upload-photo").classList.add("hidden");
        document.getElementById("confirm-photo").classList.remove("hidden");
    });
}

// Add photo to bottle
if (document.getElementById("confirm-photo") != null) {
    document.getElementById("confirm-photo").addEventListener("click", () => {
        document.getElementById("bottle").src =
            "static/img/bottle-letter-photo-open.svg"; // add a polaroid photo into the bottle when a photo is selected

        photoPopup.classList.add("hidden"); // hide the select photo pop-up

        //make it so that when the user clicks on the pop-up again, they can upload a different photo
        document.getElementById("upload-photo").classList.remove("hidden");
        document.getElementById("confirm-photo").classList.add("hidden");
    });
}
```

#### Is It Progressively Enhanced?
Op dit moment is dit component niet progressively enhanced. Dat komt omdat alle pop-ups tevoorschijn komen met JavaScript, zodra dat uit staat is het uploaden van een foto dus niet meer mogelijk.

Dit is wel op te lossen. De pagina ziet er namelijk zo uit:

<img src="img/BottlePage.png" width="200px" alt="Een screenshot van de bottle editor pagina">

Als je op de camera knop klikt dan krijg je de pop-up te zien of de gebruiker een foto wilt uploaden. Dit is gedaan voor de gebruiksvriendelijkheid: soms kan een gebruiker op de knop klikken om te kijken wat het doet of om nog na te denken of ze een foto willen uploaden. De pop-up geeft hun wat extra ademruimte hierin.

Maar in principe voor progressive enhanced hoef je de pop-up helemaal niet te zien. Je kan de camera knop zelf `input=file` geven om te zorgen dat de gebruiker een foto kan uploaden zonder JavaScript (of CSS eigenlijk).

## Consistency with CSS
De eenheid die ik vooral gebruik bij mijn CSS is `em`. Deze eenheid is heel handig voor responsiveness van de app (het is niet per se een focus, maar wel altijd mooi meegenomen).

Wel is er in mijn code te zijn dat ik nog twee eenheden toepas: `px` en `%`. Hierbij mijn beredenering daarachter:

`em` = de standaard eenheid dat wordt gebruikt, als andere eenheid niet per se nodig zijn dan wordt deze toegepast.

`px` = wordt gebruikt wanneer em niet op fijne getallen uitkomt (wanneer `px` dus niet makkelijk te delen is door 16). In praktijk wordt dit eigenlijk alleen toegepast bij de attributen `border`, `border-radius`,  `outline`, en `box-shadow`. Dit komt omdat deze waardes altijd vrij klein zijn (3px, 5px, etc.). Ook zijn dit allemaal attributen die te maken heeft met de uitlijning van een element, deze waardes moeten altijd eigenlijk hetzelfde blijven (terwijl `em` op sommige manieren nog best wel mee schaalt met het scherm).

`%` = wordt gebruikt voor positionering en breedte vergeleken met het browser scherm. Hierdoor bewegen element relatiever dan `em` en werkt dus in sommige gevallen beter voor responsiveness. In praktijk wordt dit voor toegepast voor `width`, `top, right, bottom, left`, en heel af toe `padding`.
