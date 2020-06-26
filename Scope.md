# Wat is scope?
Er zijn verschillende scopes aanwezig. Een scope is een gedeelte van de code waar je toegang tot hebt. Een global scope als voorbeeld is eigenlijk overal aan te roepen. Een local scope werkt al weer anders. Hieronder geef ik uitleg met een aantal voorbeelden van de verschillende scopes.

## Global scope
Als een variabel niet tussen { } staat dan is die overal op de pagina aan te roepen. Dit zou je ook binnen functies kunnen doen.
Hieronder staat een voorbeeld van een variabel die overal op de pagina aan te roepen is.
```js script
const slider = document.querySelector('.slider');
```

Het is dus ook mogelijk om die variabel aan te roepen in een functie:
```js script
function rightKlik() {
    indexGetal = (indexGetal < 11) ? indexGetal + 1 : 11;
    slider.style.transform = 'translate(' + (indexGetal) * -25 + '%)';
};
```

## Local scope
In een local scope is het niet mogelijk om elementen overal aan te roepen. Vandaar dat ze local zijn ze zijn maar in een gedeelte aan te roepen zijn. In javascript zijn er 2 verschillende local scopes: Function scope en Block scope.


### Function scope
Als je bijvoorbeeld een variabel aanmaakt binnen een functie zal je die alleen binnen die functie aan kunnen roepen. In het voorbeeld hieronder is de variabel info aangemaakt. Als je deze probeert te loggen zal deze niet verschijnen in de console. Dit komt omdat die binnen de functie staat.

```js script
function showInfo() {
    const info = "informatie van de match"
};

console.log(info)
```
### Block scope
In bijvoorbeeld een block scope staat de variabel aangegeven tussen de  { }. Je hebt alleen toegang naar deze variabel binnen de { }. Daarbuiten zal de code niet herkennen dat dit aangemaakt is.

```js script
{
    const test = "kan ik deze aanroepen?"
}
```

### Bronnen 
* Liew, Z. (2019, 16 januari). JavaScript Scope and Closures. Geraadpleegd van https://css-tricks.com/javascript-scope-closures/
