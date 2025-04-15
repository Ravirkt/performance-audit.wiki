Gekozen website: https://www.demix.nl/almere/

Lighthouse test eisen:
- clear storage aan
- Throttling op default
- test voor mobile

![Screenshot 2025-04-15 at 10 08 17](https://github.com/user-attachments/assets/b9c6fb90-00ac-44c4-9e0e-30cd1b748f46)

Diagnostics

Problemen:
- Largest Contentful Paint element (6,790 ms)
 - Dit geeft aan dat dit de grootste LCP is in de pagina. In dit geval is het een carrousel met images.

- Avoid large layout shifts 
 - Dit geeft aan dat er verschuivingen zijn in de layout bijvoorbeeld dat elementen van positie veranderen. Dit gaat over de pijl-icon en de tekst in de carrousel. 

- Serve images in next-gen formats 
 - Dit betekend dat er images zijn die een ouderwetse afbeeldingformat hebben bijvoorbeeld PNG of JPEG. Je kan inplaats van deze oudere formaten de WEBP gebruiken.

- Eliminate render-blocking resources
 - Deze resources kunnen zijn javascript files, css files, fonts links en of libary links die je in de header linkt. 

hoe zou je dit kunnen versnellen:
- je kan de belangrijke css en javascript inline in de html verwerken en de minder bruikbare in de stylesheet en of script file zetten.

- Defer of async gebruiken bij je javascript file zodat deze pas wordt ingeladen wanneer de zodra de pagina is ingeladen.

- je kan met css ook preload gebruiken in de <link>. Als je de belangrijke css inline in de html hebt kun je vervolgens preload in de stylesheet zetten voor de minder belangrijke css.

<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">

Defer
Hier wordt de pagina eerst geladen en dan pas de javascript

async
Hier wordt de script gelijk ingeladen en uitgevoerd.

In de pagina die ik onderzoek krijg ik deze melding wegens externe derde partijen waaronder google fonts, jquery

Avoid an excessive DOM size ([info](https://developer.chrome.com/docs/lighthouse/performance/dom-size?utm_source=lighthouse&utm_medium=devtools&hl=nl))
- Dit betekend dat je 
