## 📅 21 juni 2023
Mijn website is gemaakt met best veel nieuwe technieken. Nu word mijn website gemaakt spciaal voor een tv/monitor, de kans dat deze technieken niet werken hierop is klein. Ik heb mijn website gecontroleerd op screenreader, keyboard navigatie & performance. Hieruit kommen de volgende resultaten:

### screenreader
De screenreader werkt niet. Hij doet raar over het laden van de pagina en hierdoor doet het dingen dubbel en slaat onderdelen over. Ik weet niet hoe ik dit kan veranderen.

### keyboard 
Ik heb maar 3 knoppen op mijn website waar je mee kan interacteren en deze werken goed. ze zijn duidelijk aangegeven en doen wat ze moeten doen. Het enige minpunt is is dat deze knoppen niet geschikt zijn voor screenreaders omdat de pagina niet anders word opgevouwen.

### pagespeed
Mijn website kan af en toe last hebben van layout shift. Dit komt doordat mijn javascript de helle stijl aan past. Ik kan dit vermijden door de `transition` die op de elementen staat later te laten inladen. Dan zou mijn pagina goed kunnen laden en de functies alsnog werken. 

Ook heb ik een div geplaatst in een `ul`, blijkbaar mag dit niet. Dit is iets dat ik moet aanpassen. (weet niet of ik het sloop als ik het aanpas)

Hier kan je de resulaat bekijken: https://pagespeed.web.dev/analysis/https-tiny-teal-rattlesnake-tutu-cyclic-app/vdrd6jqx5r?form_factor=mobile
