## 📅 6 juni 2023
Ik heb vandaag mijn server opgestart. Dit is iets dat ik lastig vind zo hier wilde ik zelf in oefenen (het leukte makkelijker dan ik dacht). Ik heb de volgende packages geinstaleer:
* `npm init` om packege-lock.json te installeren + de documenten lijst ingevuld
* `npm install` om package.json te installeren
* `npm install node-package` om node_module te installeren 
* `npm install` opnieuw gedaan zodat node_module actieve te koppelen met mijn document 
* onderdelen toegevoegd in `package.json` & `package-lock.json`    
* een `.gitignore` file gemaakt waar ik node_module niet publish

Nadat ik deze heb geïnstalleerd heb ik mijn index.js & views/index.ejs opgezet zodat het te openen is op het web.
```js
// Importeer express uit de node_modules map
import express, { json, response } from "express";
// Maak een nieuwe express server aan
const app = express();

// Stel ejs in als template engine en geef de 'views' map door
app.set("view engine", "ejs");
app.set("views", "./views");

// Gebruik de map 'public' voor statische resources
app.use(express.static("public"));

// Maak een route voor de index)
app.get('/', function (request, response) {
  response.render('index', {active: '/'})
})

// Stel het poortnummer in waar express op gaat luisteren
app.set("port", process.env.PORT || 7000);
// Start express op, haal het ingestelde poortnummer op
app.listen(app.get('port'), function () {
  // Toon een bericht in de console en geef het poortnummer door
  console.log(`application started on http://localhost:${app.get('port')}`)
})
```
Nu staat mijn document klaar om in te werken.


## 📅 9 juni 2023
### begin van mijn website
Vandaag ben ik begonnen met mijn website maken. ik heb eerst de juiste DOM structuur gemaakt, nu staan mijn elementen op de goede plekken met basis stijling. 

Ik ben begonnen met de background te doen. Dit is een eigen div die de hele pagina opvult, deze heb ik naar de achtergrond gezet. De hoogte & breete is het formaat van de scherm, het heeft een `background-size` om de achtergrond groter te maken dan het formaat dat je ziet. Nu kan ik met deze element de background animeren.

background graydiant & menu

```js
<body>
  <div class="background">
  </div>
</body>

body > .background {
  background: rgb(122, 241, 176);
  background: linear-gradient(
    315deg,
    rgba(135, 206, 235, 1) 0%,
    rgba(197, 135, 235, 1) 20%,
    rgba(209, 255, 127, 1) 40%,
    rgba(255, 75, 127, 1) 60%,
    rgba(122, 241, 176, 1) 80%,
    rgba(122, 228, 241, 1) 100%
  );
  position: absolute;
  height: 100%;
  width: 100vw;
  top: 0;
  left: 0;
  z-index: -1;
  background-size: 500% 500%;
  transition: all 2s ease-in-out;
}
```
### navigatie
IK heb deze techniek een tweede keer gebruikt voor mijn nav items. Mijn nav heeft veel lastige styling waar ik lang over heb gedaan om het goed te krijgen. Ik wilde mijn nav items perfecte vierkanten maken, dit heb ik gedaan met `aspect-ratio` dit was niet zo makkelijk als het klinkt. Ik kan nu geen tekst meer plaatsen en de background werkt niet gemakkelijk mee. IK had eerste op de nav & ul ook een `aspect-ratio` geplaatste van 5/1, dit maakte het moeilijker dat het hoefde te wezen. Het was niet makkelijk om mijn nav een responsieve design te geven (hier heb ik ook me zitten struggelen, maar ik ben blij dat het gelukt is). Hier kan je alle commits zien die ik heb gemaakt, alle commits met responsive of nav in de naam zijn pushes geweest waar ik de nav drastisch heb verbeterd.

### @keyframe animatie
Ik heb met `@keyframe` mijn background geanimeerd. Ik ben heel snel achter meerdere problemen gekomen die ik heb. 1 is dat mijn background niet eindigt en op nieuw begint, maar raar door blijft lopen. 2 is dat het sneller is dat de animatie tijd die ik neer zet. 3 het kan niet stil staan voor 1 minute (niet zonder moeilijke berekeningen). Ik heb het proberen laten stil staan door 1/2 present voor de eind animatie een percentage toe te voegen en deze op de vorige tijd te zeten zodat het niet beweegt, maar dit werkte niet. 

```js
@keyframes animate {
  0%{
    background-position: 0% 0%;
  }
  20%{
    background-position: 100% 100%;
  }
  40%{
    background-position: 200% 200%;
  }
  60%{
    background-position: 300% 300%;
  }
  72%{
    background-position: 300% 300%;
  }
  80%{
    background-position: 400% 400%;
  }
  98%{
    background-position: 400% 400%;
  }
  100%{
    background-position: 500% 500%;
  }
}
```

### animatie test hulpje
Tijdens het maken van de animatie heb ik een tool nodig om mijn huidige tijd te zien. Dit heb ik nodig gehad om te kijken hoelang mijn animatie kayframes zijn om deze te kunne fine tunen. Ik weet dat het makkelijker kan maar ik wilde lekker snel door werken. Ik heb de volgende regel javascript gebruikt om dit te kunnen zien:

```js
const displayTime = document.querySelector(".display-time");
// Time
function showTime() {
  let time = new Date();
  displayTime.innerText = time.toLocaleTimeString("en-US", { hour12: false });
  setTimeout(showTime, 1000);
}

showTime();

// Date
function updateDate() {
  let today = new Date();

  // return number
  let dayName = today.getDay(),
    dayNum = today.getDate(),
    month = today.getMonth(),
    year = today.getFullYear();

  const months = [ "January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December", ];
  const dayWeek = [ "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday",
  ];
  const IDCollection = ["day", "daynum", "month", "year"];
  const val = [dayWeek[dayName], dayNum, months[month], year];
  for (let i = 0; i < IDCollection.length; i++) {
    document.getElementById(IDCollection[i]).firstChild.nodeValue = val[i];
  }
}
updateDate();
```

Na een halve dag proberen ben ik op de conclusie gekomen dat het niet kan zonder javascript. Ik heb opgezocht dat je met javascript een functie een duration kan geven en een interval. Hiermee zou ik een loop kunnen maken waarbij mijn css elke 1 minute een andere styling krijgt in de loop van de functie. Wanneer de functie af is laat ik het opnieuw afspelen, hiermee maak ik een vervanging voor mijn scc `keyframe`.

## 📅 10 juni 2023
Met javascript heb ik een functie kunnen maken die elke 60 seconden mijn CSS styling aanpast. Mijn HTML elementen moeten een andere css waardes krijgen, dit doe ik door een let te maken waar ik de percentage van de verandering in plaats (als een lijst). Nu kan ik elke 60 seconden door deze lijst heen lopen tot dat we bij het einden zijn. Wanneer het aan de einde is verandert mijn styling terug naar de eerste lijst item `0`. Dit is een loop die zich blijft herhalen. Ik kan de pagina langer het zelfde laten door de `pageLoopInterval` langer te laten duren, zoals bijvoorbeeld van 60000 naar 120000 (het staat in milliseconden), dat zou het nu 2 minuten moeten wezen.

```js
// al mijn HTML elementen
const menuBackground = document.querySelector(`body nav .background`);
const background = document.querySelector(`body > .background`);
const content = document.querySelector(`.content-container`);

// al mijn CSS styling waardes
let backgoundPositions = [0, 50, 100,];
let contentPositions = [-0, -33.33, -66.66,];
let currentPosition = 0;
let menuBackgroundPositions = [0, 100, 200,];

// functie die mijn HTML elementen optellend CSS laat oplopen (voort de functie uit)
function NextPosition() {
  currentPosition += 1;
  if (currentPosition >= backgoundPositions.length) currentPosition = 0;
  UpdateBackgroundPosition();
}

// voort de functie uit
function SetPosition(newpostion) {
  currentPosition = newpostion;
  UpdateBackgroundPosition();
}

// Dit is de stijling die word toegepast elke 60 seconden
function UpdateBackgroundPosition() {
  // Mijn background die een andere styling krijgt
  background.style.backgroundPosition = backgoundPositions[currentPosition] + `% ` + backgoundPositions[currentPosition] + `%`;
  // Mijn menu background die een andere styling krijgt
  menuBackground.style.transform = "translateX(" + menuBackgroundPositions[currentPosition] + "%)";
  // content block die een andere styling krijgt
  content.style.transform = "translateX(" + contentPositions[currentPosition] + "%)";
}

// Deze loopt door mijn function lijst elke 60 seconden,
// als dit gebeurt dan telt het de stijging op tot dat het ge-refresh word.
pageLoopInterval = setInterval(() => {
  NextPosition();
}, 60000);
```

## 📅 13 juni 2023
test voor vul screen & nosleep

## 📅 13 juni 2023
vraag de api op

feature support

## 📅 14 juni 2023
verbeterde responsive nav (onodige apectratio verwijderen)
eerste toevoeging van de api
content page + responsive design

## 📅 15 juni 2023
mobile, tablet & desktop responsive verbetering
