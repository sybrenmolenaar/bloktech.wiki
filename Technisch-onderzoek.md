# Linters

Een linter is een tool die code analyseert en onder andere mogelijke technische en stilistische fouten in jouw code detecteert, en ze aan jou laat zien. Het is vooral handig om een linter te gebruiken wanneer je in teamverband werkt, omdat een linter regels aan de code verbind die vertellen hoe de code gevisualiseerd moet worden. Op deze manier komt alle code die door verschillende mensen is geschreven er allemaal hetzelfde uit te zien. 

Hier een voorbeeld van hoe een linter code analyseert:

```
function greetMe(firstName){
console.log("Hello" + firstName)
}
firstName = "Sybren"
greetMe(firstName)

```
De linter wijst je op een aantal punten die nog niet helemaal juist zijn:

Expected one space between ')' and '{'. function sayHello(name){   
undeclared 'firstName'. `firstName = "Sybren'`
undeclared 'firstName'. `greetMe(firstName)'`

## Research naar linters 

Ik heb onderzoek gedaan naar de twee meeste gebruikte linters: JSlint en ESlint. Hier wat informatie over beiden.

## JSlint

Geschreven door Douglas Crockford, een van de mensen die betrokken is en is geweest bij het development van Javascript. Hij heeft ook een grote rol gespeeld in het op de markt brengen van JSON.    
JSlint is voorgeconfigureerd wanneer je het installeert, wat het voor de beginnende JavaScript programmeur heel makkelijk maakt om te gebruiken. Jij schrijft je code en JSlint geeft aan wat er verkeerd aan is volgens de regels van deze linter.  
Dit kan echter ook een nadeel zijn aangezien de regels van de linter niet kunnen worden gewijzigd of kunnen worden verwijderd. Hierdoor kan het dus meldingen geven van stijlfouten die jij niet als fouten ziet. 

## ESlint

ESlint is een linter gericht op de kwaliteit van de code. De linter komt met een goed aantal default lint regels, en deze zijn volledig aanpasbaar door de programeur, alles kun je zelf aanpassen en je kunt zelf dingen toevoegen door een plug-in te schrijven. Dit maakt ESlint een goede linter voor de developer die weet wat hij aan het doen is, maar ook een goede linter voor de beginnende JavaScript programmeur.   
Daarnaast kun je in een .eslintignore bestand aangeven welke bestanden je niet wilt laten nakijken door ESlint. Ook dit is een voordeel.  

 

### Courses 

Wikipedia contributors. (2020, June 26). Lint (software). Wikipedia.Com. https://en.wikipedia.org/wiki/Lint_(software)    
Wikipedia contributors. (2020a, June 10). Douglas Crockford. Wikipedia. https://en.wikipedia.org/wiki/Douglas_Crockford  
The Top Five JavaScript Linting Tools. (2018, March 18). Codeguru.Com. https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html
