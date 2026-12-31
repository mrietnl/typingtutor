# Typeduik

De kinderversie van de typing tutor, in het Nederlands. Open `index.html` in een browser; er is geen server of build nodig.

- **4 tot 6 jaar**: letters zoeken, woordjes met plaatjes, de eigen naam, cijfers en tellen. Geen snelheid, altijd drie sterren.
- **7 tot 9 jaar**: tien vingers leren vanaf F en J, steeds een paar letters erbij, daarna korte zinnetjes. Alleen nauwkeurigheid telt.
- **10 tot 12 jaar**: blind typen, hoofdletters, leestekens, verhalen, cijfers en tempodoelen van 15 tot 30 woorden per minuut.

## Thema's

Er zijn zestien thema's, allemaal te kiezen op elke leeftijd. De passende thema's staan vooraan.

- **4 tot 6 jaar**: Boerderij, Dino's, Sprookjesbos, Eenhoorns, Bouwplaats
- **7 tot 9 jaar**: Ruimte, Jungle, Ridders en kastelen, Manege, Brandweer
- **10 tot 12 jaar**: Sport, Detective, Gamewereld, Mode en dans, Racen
- **Alle leeftijden**: Zee

Elk thema heeft een eigen wereld, gids, voertuig, dertien dingen om te verzamelen, woorden, zinnen en verhalen. De leeftijd bepaalt hoe moeilijk het is. Wisselen kan met de knop *Thema* op de kaart of op de ouderpagina; de sterren blijven staan.

Een nieuwe speler krijgt eerst uitleg van de gids van het thema, zoals Okto de octopus bij de zee, aangepast aan de leeftijd. De speler onderzoekt eerst zelf het toetsenbord, bijvoorbeeld welke twee letters een streepje hebben. Het toetsenbord op het scherm groeit stap voor stap mee. Daarna is de uitleg terug te vinden met de knop *Uitleg* op de kaart.

Elk level levert iets op voor de verzameling. Er is een profiel per kind, een lijst met eigen woorden en een ouderpagina.
Resultaten staan in localStorage, en in het Claude-account als de pagina daar draait.

Vanaf 7 jaar gaan nieuwe letters pas open als de vorige erin zitten: van de laatste 20 keer minstens 18 keer in een keer goed (cijfers 9 van 10, hoofdletters samen). Wie vlot typt, kan sneller door (zie hieronder). Balkjes laten de voortgang zien, extra rondes oefenen alleen de letters die nog ontbreken, en na elke paar levels volgt een herhaallevel.

## Vlotte route en niveau

- **Proefje** (vanaf 7 jaar), te starten met *Ik kan al typen* bij de eerste stap van de uitleg of op de kaart: een kort typetestje in stappen. Letters die vlot en foutloos gaan, zijn meteen bekend. Het programma ziet niet welke vinger typt, dus kijk als ouder even mee.
- **Overslaan**: gaat een ronde vlot (vanaf 8 woorden per minuut bij *Tien vingers*, 12 bij *Blind typen*) en voor minstens 95% goed, dan is een letter al bekend na 10 keer goed achter elkaar (cijfers 5 keer). Zijn alle letters bekend, dan mag het kind door naar het volgende level.
- **Herhaallevel**: een korte test. Bij 90% goed is het klaar; wie de letters al heel goed kent, mag de test overslaan.
- **Niveau** staat los van leeftijd en is te kiezen op de kaart en op de ouderpagina. Bekende letters blijven bekend.
- **Groeibladen** (vanaf 7 jaar): het kind wordt vergeleken met zijn eigen eerdere rondes. Een nieuwe letter of een verbetering geeft een blad aan de plant, een verbetering ook een extra ster.
- **Letteroverzicht** op de kaart: een klein toetsenbord waarop bekende letters oplichten, met de telling "14 van de 26". De letters van het huidige level hebben een streepjesrand. Bij *Letters zoeken* lichten gevonden letters op, zonder telling.
