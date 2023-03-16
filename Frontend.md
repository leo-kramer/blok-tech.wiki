# Table of Contents
[Progressive Enhancement](#progressive-enhancement)

[Client-side Component](#client-side-component)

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
Mijn component is een kleine filter functie. Voordat je een fles gooit heeft de gebruiker de optie om hun “trajectory” aan te passen. Daarmee kan dan SandScript profielen gaan filteren op basis van deze voorkeuren.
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