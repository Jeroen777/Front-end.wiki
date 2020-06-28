# What is context?
Context is de waarde van het This keyword. This verwijst naar het object dat de eigenaar is van de code die uitgevoerd of waarnaar gekeken wordt.


**This =** The object that is excecuting the current function(“JavaScript this Keyword”, 2018, 00:15–02:20).

### Global
Als je alleen this console logt dan krijg je het globale object windows te zien in de browser. 
```js script
function speelPlaystation() {
    console.log(this);
};
 
speelPlaystation();
```
Het resultaat:  
<img width="965" alt="Screenshot 2020-06-28 at 01 59 59" src="https://user-images.githubusercontent.com/60734114/85934467-19504780-b8e3-11ea-9973-a18aca139e9d.png">

### Function
In het voorbeeld hieronder word this.type = type; gedaan. Als je een nieuwe operator maakt word er ook een nieuw leeg object gemaakt. This verwijst bij de operator naar het nieuwe object {}. Hierdoor wordt Canon als een nieuw object met type: canon weergeven.
```js script
//
function Camera(type) {
this.type = type;
console.log(this);
}


const C =  new Camera('Canon');//{}
```
Het resulaat ```canon```

<img width="231" alt="Screenshot 2020-06-28 at 01 51 57" src="https://user-images.githubusercontent.com/60734114/85934379-fec99e80-b8e1-11ea-8502-59ed9ebbcf37.png">


### Bron 
* Witkowski, M. (2017, 6 september). The many faces of `this` in javascript. Geraadpleegd van https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e
* Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786
* This. (2020, 2 juni). Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
* JavaScript this Keyword. (2018, 15 mei). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=gvicrj31JOM&t=94s