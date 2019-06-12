# Linters onderzoek

## Wat is een linter

Een linter is een tool dat je kan helpen met het debuggen van je code. de tool scant door je code heen om geeft aan voor eventuele bugs en errors die in je code zitten die je kan proberen op te lossen. 

met linters kan je ook aangeven hoe je code opgebouwd moet worden. Bijvoorbeeld altijd eindige met een punt comma of "" in plaats van ''. 

Ik heb 2 JS linters onderzocht om te kijken welke het best voor mij past.

## JSLint

![1322663515_JSLInt-little1](https://user-images.githubusercontent.com/43183768/59355689-be739e80-8d27-11e9-8656-fc7cabeade2d.png)

met Jslint wordt je JS code nagekeken of de code goed is geschreven. er is een browser versie maar ook een NPM pakket beschikbaar. 
https://www.jslint.com/
https://www.npmjs.com/package/jslint
**Plus**
makkelijk te installeren

**Min**
- Verouderend vergeleken met andere linters
- Geen goeie documentaties 
- Kan configuraties niet aanpassen.

## ESLint

![ws_eslint_show_description](https://user-images.githubusercontent.com/43183768/59357169-a2253100-8d2a-11e9-98b2-8b24bb1bd828.png)

ES lint is een open source project ontwikkeld door Nickolas C. Zajas in 2013. Met ESLint wordt je code gescand om fouten op te sporen. Ook is het mogelijke om een guideline te maken voor bijvoorbeeld een team project om te zorgen dat iedereen 1 manier heeft om JS te gebruiken.

**plus**
- Regels kunnen opzetten.
- Wordt duidelijk aangeven waar fouten worden gemaakt en waar ze staan. 
- Veel regels opties
- Goede documentatie 

## Conclusie

Ik heb gekozen om met ESlint te gaan werken. ESlint is veel duidelijker en makkelijker te gebruiken in vergeleken met JSlint. Ook is de documentatie erg goed gemaakt. ESlint is helemaat perfect als je in een team werkt zodat iedereen ongeveer op 1 manier kunnen coderen. Zelf gebruik ik "" dan '' omdat ik dat al gewend ben.
```
{
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["off", "double"]
    }
}
```
## Bronnen 
https://en.wikipedia.org/wiki/JSLint

https://eslint.org/