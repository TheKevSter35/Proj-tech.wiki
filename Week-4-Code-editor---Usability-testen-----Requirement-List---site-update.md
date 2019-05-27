## Code editor 

### Atom vs Vscode 

**Atom** 

Plus
+ Package kunnen downloaden
+ Workspaces inzetten
+ Omgeving kunnen aanpassen. Theme, font, enz

Min
- Terminal niet ingebouwd

**VS code**

Plus
+ Package kunnen downloaden
+ Workspaces inzetten 
+ Terminal ingebouwd
+ Omgeving kunnen aanpassen. Theme, font, enz.

Conclusie toch overgestapt
Ik heb voor VS code gekozen omdat ik binnen dit project veel met de terminal gaat werken. Wanneer je iets aanpast aan de backend dan zie je meteen of het werkt of niet. Ook is je omgeving aanpassen een stuk makkelijker en uitgebreider dan die van atom.

### een lijst met extensions die ik gebruik voor VS code
* Auto rename tag - Tags worden automatisch aangepast. Dus wanneer je een tag veranderd word het ook aangepast bij de sluittag
* Beautify - om code netter te maken.
* Dutch Code spell checker - voor de Nederlandse grammaticale foutjes.
* Color highlight - css hexcodes worden met een achtergrond kleur aangegeven
* HTML Boilerplate - standaard HTML opzet kunnen plaatsen zonder dat helemaal te typen.
* Power Mode - extreem niet nuttig maar heel leuk. wanneer ik typ komt er vlammen tevoorschijn.

## Linter
Ik heb gekozen voor eslint. Met eslint kan je makkelijk regels maken voor bijvoorbeeld het gebruik van '' in plaats van "". Voor als je in een team werkt kan iedereen de regels aanhouden. De linter support ook es6 javascript.

[eslint](https://www.npmjs.com/package/eslint)

## Usability test
Getest door 3 personen.


**vragen **

1. _Je ziet 1 persoon die je leuk vindt. Je wilt haar profiel bekijken hoe doe je dat?_
- Alle test personen vonden het duidelijk dat je op het profiel moet klikken om naar een profile te kijken. 
1. _Je wilt de persoon liken hoe doe je dat_
- Alle test personen wisten dat om het hartje drukken dat dat een like betekent. (Ook wisten ze dat om de overzicht pagina ook kon liken )
1. _Je wilt met een van je matches mee chatten hoe doe je dat?_
- Alle test personen konden zonder problemen de chat pagina vinden
1. _Je wilt alle meldingen terug zien. Hoe doe je dat?_
- Alle test personen konden zonder problemen de meldingen terug vinden.
1. _je wilt je profile aanpassen hoe doe je dat?_
- de edit button was niet duidelijke genoeg er moet dus een achtergrond kleur om de button komen.

**Conclusie**
De flow van de site is goed. op een paar visuele punten na is de styling en structuur in orde. 

## Requirement List
* gebruiker moet kunnen registeren.
* gebruiker moet kunnen inloggen.
* gebruiker moet een profile kunnen liken.
* gebruiker moet zijn profile kunnen aanpassen (info en foto).
* gebruiker moet zijn profile kunnen verwijderen.

## Website updates
### Wat is gelukt
1. het is volledig responsive!!!
![df5d3c250d5108d9544ca2400799eb0e](https://user-images.githubusercontent.com/43183768/58423702-05119980-8096-11e9-905e-ad9eee51e1d4.jpg)

1. de static html is volledig overgezet naar EJS (Backend gedeelde)
1. Gebruikers pagina is gebaseerd om de ingevulde registratie formulier.  
1. Profile kan aangepast worden (database gegevens kunnen aanpassen).
1. Profile kan gewist worden.


### wat moet nog gebeuren 
1. pop up krijgen van wanneer je een match hebt. 
1. foto kunnen uploaden tijdens het registreren.
1. Na een pop up een update krijgen op de notificatie pagina (nieuw match)
1. setting pagina met content verwerken.
1. aparte database maken voor de andere gebruiker waarmee je gematched kan worden.


## functies die niet door gaan
1. Chat functie (wordt lastig om het te maken en kost veel tijd)
1. Settings pagina werkbaar maken. (wordt nu gefaked. het is ook het minst belangrijke functie van de site)
1. Vragenlijst maken. Wordt nu vervangen op filters net als Tinder. Filters zoals leeftijd. afstand enz. Filters worden verwerkt in de settings pagina dus het wordt gefaked.



 