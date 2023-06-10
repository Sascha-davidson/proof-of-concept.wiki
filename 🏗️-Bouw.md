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
begin gemaakt met bouwen

## 📅 10 juni 2023

background graydiant & menu