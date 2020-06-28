# Wat is progressive enchancement?
Een website zou eigenlijk altijd moeten werken. Het maakt dan niet uit wat voor device of browser je gebruikt. Maar je moet nog steeds de belangrijke informatie kunnen weergeven. 

Eigenlijk kan je het als volgt zien zoals de afbeelding hieronder.
De basis bestaat uit HTML, dit is overal te zien en op iedere device te laden. De belangrijkste informatie is aanwezig en je kan het gewoon gebruiken. Het ziet er alleen niet heel mooi uit. Vandaar dat je er een mooi laagje overheen doet. Dit mooie laagje is dan de CSS van de website. Hierdoor ziet de pagina er veel mooier en overzichtelijker uit. En hier is nog steeds de belangrijkste informatie aanwezig. En om het af te maken en ook alles mooi te laten werken word er nog Javascript toegevoegd. Hierdoor is de website veel dynamischer en heb je meer interactie met de pagina.

![partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0](https://user-images.githubusercontent.com/60734114/85838485-eea6a780-b799-11ea-8a23-ba52e6e0e284.gif)

Maar een pagina zou moeten werken zonder Javascript en CSS te gebruiken. Ondanks dat veel apparaten dit tegenwoordig wel kunnen doen zijn er misschien toch devices waardoor het niet zou werken. Eigenlijk heeft YouTube hier niet echt een heel goed voorbeeld in. Zodra je javascript uitzet op de website is het niet meer mogelijk om video's te kunnen kijken. Zie foto hieronder:

<img width="1195" alt="Screenshot 2020-06-26 at 10 57 18" src="https://user-images.githubusercontent.com/60734114/85840058-27478080-b79c-11ea-88b3-e70daa9e7025.png">


 

Maar wat wel een mooi voorbeeld is, is google. Zodra je daar de Javascript uitzet kan je de informatie en afbeeldingen blijven zien. Het werkt allemaal wel iets minder mooi maar de belangrijke informatie is nog aanwezig. Zie foto hieronder: 


<img width="705" alt="Screenshot 2020-06-26 at 11 00 54" src="https://user-images.githubusercontent.com/60734114/85840247-77bede00-b79c-11ea-9ef9-b7b9fa5daf07.png">




# Zelf toepassen
Mijn idee was om al je matches op een pagina te weergeven. Per match kan je op een een button drukken, hierdoor word de informatie weergeven van deze persoon. Zodra je Javascript uitzet staat de informatie standaard onder de match. Het is hierdoor wel minder dynamisch maar de informatie is nog steeds te zien. Als je dan ook nog de CSS uit zou zetten ziet de pagina er niet heel mooi meer uit maar je kan de informatie + foto nog per match zien. Ik bouw het als volgt op:

### HTML:
Ik maak basis elementen aan. In deze elementen zet ik informatie neer van de matches + abeeldingen.

### CSS:
Ik voeg vormgeving toe aan de pagina. Hierdoor kan je de matches in een mooi overzicht zien.

### JS:
Ik voeg dynamische elementen toe waardoor het mogelijk is om op een button te drukken en de informatie op het scherm te weergeven. Daarnaast is het ook mogelijk als je naar beneden scrollt dat de matches van auto's in het scherm faden.

### Dus: 
Als alles bij elkaar gevoegd is werkt het op zijn best. Maar als javascript het niet doet dan werken de fade en de button om dingen te weergeven niet meer. Dan staat de info van de button altijd open en de matches van de auto's zijn gewoon normaal weergeven.


### Bronnen 
* Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care

* YouTube. (z.d.). Geraadpleegd op 26 juni 2020, van https://www.youtube.com/

* Google. (z.d.). Geraadpleegd op 26 juni 2020, van https://www.google.nl