# What is Closure?
Een closure is een feature in javascript waar je inner functions toegang hebben tot outer functions variabelen. 

Alles in de outer function is beschikbaar in de inner function. 

### Voorbeeld
```js script
function buitenFunctie(buitenVariabel){
    return function binnenFunctie(binnenVariabel){
        console.log(buitenVariabel)
        console.log(binnenVariabel)
    }
}

const nieuweFunctie = buitenFunctie('buiten')
nieuweFunctie ('binnen')
```

Resultaat is  
``` buiten ```  
``` binnen ```

Je hebt de buitenfunctie daar zit de binnenfunctie in.
Onderin word weer een nieuwe functie aangemaakt.Daar wordt ook het variabel buiten aan toegevoegd. Wanneer je voor het eerst de buitenFunctie aanroept heb je daar een variabel bij (buitenVariabel). Deze variabel is dus ook beschikbaar in de binnenfuntie. Je kan deze dus aanroepen dankzij closures.

### Dus:
In other words, a closure gives you access to an outer function’s scope from an inner function. In JavaScript, closures are created every time a function is created, at function creation time (MDN, 2020).




### Bron

* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4#:%7E:text=A%20closure%20is%20a%20feature,to%20the%20outer%20function’s%20variables
* MDN. (2020, 23 juni). Closures. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Learn Closures In 7 Minutes. (2019, 3 december). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg