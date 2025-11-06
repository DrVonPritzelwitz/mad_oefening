# Mobile App Development
Dit is een opdracht om je skills in react-native te testen. Doe de test voor jezelf, zie het als persoonlijk uitdaging. Lees de uitleg goed door en probeer de instructies zo goed mogelijk op te volgen.

Succes, en veel plezier!

## Uitleg
Je gaat een eenvoudige app maken met behulp van expo. Je mag gebruik maken van alle bronnen die je kan bedenken. Het gebruik van AI is toegestaan maar niet om de code voor je te schrijven. Gebruik AI alleen om te leren hoe en waarom dingen gedaan worden.

Je moet in 8 stappen de app op gaan bouwen, in elke stap staat wat je moet gaan toevoegen. Als je alle stappen correct doorloopt heb je de meeste vaardigheden geoefend die je nodig gaat hebben tijdens je examen. zorg dat je ze allemaal goed onder de knie krijgt.

## Instructies

- Bekijk eerst alle 8 stappen van de Backlog.
- Bekijk de design folder die bij de backlog horen.
- Start een expo applicatie in deze repository.
- Bouw één voor één items van de backlog op de juiste volgorde.
- **BELANGRIJK!!** Doe een git commit telkens nadat je een item hebt voltooid.

# BACKLOG:

### #1-Maak een 'hello world' app
- Start een expo app, verwijder alle onnodige elementen, en maak een 'hello world' pagina

---

### #2-Maak een 'action bar'
- Er moet een textInput zijn met (keyboardType: 'decimal-pad')
- Er moet een knop zijn met de text: 'Add'

``Alleen styling, het hoeft nog niet te werken.``

---

### #3-Maak een flatList met tijdelijke data
- Er moet een FlatList component gebruikt worden.
- Voor data moet een tijdelijke const gemaakt worden: [ 1,2,3 ].

``TIP: gebruik alvast useState voor de array``

``TIP: vergeet de keyExtractor niet.``

---

### #4-Maak de Add button werkend
- Als je op de 'Add' knop drukt en de input bevat een cijfer moet hij aan de lijst worden toegevoegd.
- Als je op de 'Add' knop drukt en de input is leeg dan moet er niets gebeuren.
- Als je op de 'Add' knop drukt en de input is GEEN cijfer moet er niets gebeuren.

---

### #5-Maak een 'Clear' button
- Er moet een tweede knop naast de 'Add' knop met de tekst 'Clear'
- Als je op de knop 'clear' drukt moet de lijst en input leeg gemaakt worden.

---

### #6-Maak een Plus en Min knopje op de regel
- Zorg dat op elke regel in de lijst een plus en een min knop staan.
- Als je op de 'Plus' knop drukt moet het cijfer op de rij 1 hoger worden.
- Als je op de 'Min' knop drukt moet het cijfer op de rij 1 lager worden.

---

## #7-Maak een totaal opteller
- Er moet een functie zijn die het totaal van de lijst uitrekend.
- Het totaal moet zichtbaar zijn boven de lijst.
- Telkens als de lijst veranderd moet het totaal opnieuw berekend worden.

``TIP gebruik useEffect``

---

### !EXTRA! #-Keyboard submit
- Op het nummer toetsenbord op je telefoon staat een bevestig knop, zorg ervoor dat het cijfer ook aan de lijst wordt toegevoegd als je op deze knop drukt.

---
-- Gevorderd --
---

### #8-Blijvende data
- Zorg dat de lijst niet meer verdwijnt als je de app herstart.

``TIP gebruik AsyncStorage``

``TIP vergeet de package niet te installeren. (zie expo docs)``