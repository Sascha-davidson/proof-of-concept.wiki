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

IK heb deze techniek een tweede keer gebruikt voor mijn nav items. Mijn nav heeft veel lastige styling waar ik lang over heb gedaan om het goed te krijgen. Ik wilde mijn nav items perfecte vierkanten maken, dit heb ik gedaan met `aspect-ratio` dit was niet zo makkelijk als het klinkt. Ik kan nu geen tekst meer plaatsen en de background werkt niet gemakkelijk mee. IK had eerste op de nav & ul ook een `aspect-ratio` geplaatste van 5/1, dit maakte het moeilijker dat het hoefde te wezen. Hieronder zie je de code die uiteindelijk werkte + responsieve design (hier heb ik ook me zitten struggelen, maar ik ben blij dat het gelukt is).

```js
header nav {
  width: 100%;
}

header .menu-text {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.2em;
  padding: 0.5em;
}

header nav ul {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr 1fr;
  width: fit-content;
  justify-content: space-between;
  position: relative;
  width: 100%;
}

header nav li {
  list-style-type: none;
  z-index: 2;
}

header nav ul > .background {
  background-color: rgba(255, 255, 255, 0.5);
  border-radius: var(--border-radius);
  position: absolute;
  height: 100%;
  width: 20%;
  top: 0;
  left: 0;
  transition: all 2s ease-in-out;
}

header nav li button {
  padding: 0.5em;
  border: none;
  background: none;
  width: 100%;
  height: 100%;
  cursor: pointer;
  border-radius: var(--border-radius);
}

header nav li button:is(:hover, :focus) {
  background: rgba(255, 255, 255, 0.25);
}

@media (min-width: 640px) {
  header nav li svg {
    height: 3em;
  }
}

@media (min-width: 850px) {
  header nav ul {
    justify-content: flex-end;
    width: auto;
  }
}

@media (min-width: 1400px) {
  header nav {
    height: 91px;
    width: fit-content;
    aspect-ratio: 5/1;
    max-height: unset;
  }

  header nav ul {
    width: 100%;
    height: 100%;
  }

  header nav li {
    aspect-ratio: 1;
  }

  header nav li svg {
    height: auto;
    min-height: 8var (--border-radius);
  }
}
```

## 📅 10 juni 2023