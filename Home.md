# The Client - Layout in CSS

## Basic Layouts

### Basic Layout 1

![](https://media.discordapp.net/attachments/798575793617502239/1030437228129833010/IMG_2345.jpg?width=1378&height=1034)

De code maakt een grid van 6 vakken, en gebruikt grid-area om de dom elementen op de goede plek te zetten.

### Basic Layout 2

![](https://media.discordapp.net/attachments/798575793617502239/1030437228519890984/IMG_2346.jpg?width=1378&height=1034)

Bij layout 2 maakt de code een 'grid' van maar 1 kolom, die 4 rijen lang is.
Hier was een grid-area overbodig, omdat de elementen al in de goede volgorde in de html stonden.

### Basic Layout 3

![](https://media.discordapp.net/attachments/798575793617502239/1030437228922556436/IMG_2347.jpg?width=1378&height=1034)

Hier heb ik een grid gemaakt die twee kolommen breed is, en daarna weer grid-area gebruikt om ervoor te zorgen dat sommige elementen beide kolommen in beslag namen.

### Basic Layout 4

![](https://media.discordapp.net/attachments/798575793617502239/1030437229321007215/IMG_2348.jpg?width=1378&height=1034)

Layout 4 was eigenlijk heel simpel. Ik heb een grid gemaakt van 2x2 en daar grid-area weer gebruikt om de elementen in de goede hoek te zetten.

### Basic Layout 5

![](https://media.discordapp.net/attachments/798575793617502239/1030440650316984340/IMG_2349.jpg?width=1378&height=1034)

De schets bij layout 5 spreekt ook wel voor zich. Ik heb wederom grid-area gebruikt om de elementen op de goede plek te zetten.

### Basic Layout 6

![](https://media.discordapp.net/attachments/798575793617502239/1030440650740604949/IMG_2350.jpg?width=1378&height=1034)

Bij de schets van layout 6 is weer te zien dat ik grid-area heb gebruikt om de elementen op de juiste plek te krijgen.

### Basic Layout 7

![](https://media.discordapp.net/attachments/798575793617502239/1030440651063570452/IMG_2351.jpg?width=1378&height=1034)

Bij layout 7 heb ik grid-area weer gebruikt om onder anderen de nav area aan de linkerkant van het scherm te zetten.

### Basic Layout 8

![](https://media.discordapp.net/attachments/798575793617502239/1030440651407503401/IMG_2352.jpg?width=1378&height=1034)

Layout 8 is bijna hetzelfde als 7, maar hier heb ik grid-area gebruikt om de header aan de bovenkant van het scherm te zetten.

### Basic Layout 9

![](https://media.discordapp.net/attachments/798575793617502239/1030440651784998942/IMG_2353.jpg?width=1378&height=1034)

Layout 9 spreekt ook voor zich. Ik heb de pagina ingedeeld in een 2x3 grid en grid-area gebruikt om de elementen te positioneren.

### Advanced Layout 1

![](https://media.discordapp.net/attachments/798575793617502239/1030440653617909780/IMG_2354.jpg?width=1378&height=1034)

Bij advanced layout 1 heb ik de pagina opgedeeld in een 3x4 grid, en de elementen allemaal 2 van de drie kolommen in beslag laten nemen. Daarnaast heb ik grid-area ook gebruikt om het tweede element in de eerste en tweede kolom te zetten, en de rest van de elementen in de tweede en derde kolommen.

### Advanced Layout 2

![](https://media.discordapp.net/attachments/798575793617502239/1030440652607070208/IMG_2357.jpg?width=776&height=1035)

Bij advanced layout 2 heb ik de eerste twee elementen in een container gezet, en vervolgens de pagina opgedeeld in een 1x3 grid. Ik heb de bovenste rij gegeven aan de container via grid-area en heb het vervolgens 3 keer zo hoog gemaakt als de andere twee rijen. Vervolgens heb ik met transform: translate() en rotate() de positie van de twee elementen in de container veranderd.

### Advanced Layout 3

![](https://media.discordapp.net/attachments/798575793617502239/1030440652921643098/IMG_2358.jpg?width=776&height=1035)

Voor advanced layout 3 heb ik de eerste 3 elementen in een container gezet, en vervolgens de pagina horizontaal in tweeën gedeeld. Ik de container aan de linkerkant van het scherm gezet, en de body aan de rechterkant. Vervolgens heb ik van de container een flex container gemaakt , en justify-content: space-evenly; gebruikt om de child elementen op de goede plek te krijgen. Daarnaast heb ik de linker margin van het body element een negatief getal gemaakt, zodat het doorloopt naar links, achter de rest van de elementen.