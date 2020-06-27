# What is hoisting?
Wanneer javascript je code verwerkt wordt, worden alle variabelen opgetild naar de bovenkant van de functie/local scope. Waneer een variabel in de global scope zit word die naar bovenkant van het document opgetild. Zit een variabel in een functie wordt deze boven in de functie opgetild.

Eigenlijk betekent dit dus dat je variabelen kan gebruiken voordat je ze gedeclareerd hebt. Je kan daarom functie variabelen declareren nadat ze al gebruikt zijn.

### Voorbeeld
Een simpel voorbeeld zou zijn dat je de functie aanroept terwijl de functie pas daarna gedeclareerd word. 

```js script
hoistFunctie();

function hoistFunctie() {
  console.log("hoist succesvol");
}
```

resultaat in de console
```hoist succesvol ```
### Bron
* Sandhu, S. (2020, 5 juni). What is Hoisting in JavaScript? - JavaScript In Plain English. Geraadpleegd van https://medium.com/javascript-in-plain-english/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1
* MDN. (2019, 23 maart). Hoisting. Geraadpleegd van https://developer.mozilla.org/nl/docs/Glossary/Hoisting