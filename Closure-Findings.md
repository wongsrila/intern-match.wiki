Een closure is een functie in JavaScript waarbij een inner-functie toegang heeft tot de variabelen van de buitenste (insluitende) functie, een scope-chain.

De closure heeft 3 scope chains:
* Het heeft toegang tot zijn eigen scope.
* Het heeft toegang tot de functie die eromheen zit (outer function).
* Het heeft toegang to globale variabelen.

Een voorbeeld van een simpele closure:

``` javascript
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```

## Bronnen
Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4