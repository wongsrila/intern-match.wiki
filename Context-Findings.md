Wanneer ons programma start, wordt automatisch een JavaScript-object gemaakt met een lexicale omgeving op het hoogste niveau genaamd Global Scope. Functies en variabelen die in functies zijn genest of tussen accolades zijn ingekapseld, hebben hun eigen bereik.

Wanneer we werken met object oriented programmeren, is het belangrijk dat we weten welke object welke functie aanroept. `this` verwijst naar het object dat de momenteel de actieve functie aanroept. Dus we weten waar `this` naar verwijst als we de scope weten waar we in zitten.

Als we dit voorbeeld nemen, verwijst `this` naar een property in het object (de scope) waar `this` zich bevind (`dog`). In dit geval is `this.sound === 'woof'`

``` javascript
const dog = {
 sound: 'woof',
 talk: function() {
 console.log(this.sound)
 }
}

dog.talk();
```

Bij het aanroepen van een functie met behulp van puntnotatie zoals in het voorbeeld hierboven, verwijst `this` naar alles wat aan de linker kant staat van de punt.

## Explicit Binding
Er zijn een paar voorgedefinieerde methoden die het gedrag van `this` veranderen, je kan deze methoden onthouden met de afkorting CAB.

* Call
* Apply
* Bind

#### Call
Stel dat je een functie wilt aanroepen en deze een specifiek object wilt geven om aan `this` toe te wijzen. Je kan dit doen door `call(...)` te gebruiken.


E dfen v