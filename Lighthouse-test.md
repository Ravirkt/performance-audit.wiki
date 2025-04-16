Gekozen website: https://www.demix.nl/almere/

# Lighthouse test op mobiel

Lighthouse test eisen:
- clear storage aan
- Throttling op default
- test voor mobile

![Screenshot 2025-04-15 at 10 08 17](https://github.com/user-attachments/assets/b9c6fb90-00ac-44c4-9e0e-30cd1b748f46)

## Diagnostics (Gevonden fouten)

Largest Contentful Paint element (6,790 ms)
 - Dit geeft aan dat dit de grootste LCP is in de pagina. In dit geval is het een carrousel met images.

Avoid large layout shifts 
 - Dit geeft aan dat er verschuivingen zijn in de layout bijvoorbeeld dat elementen van positie veranderen. Dit gaat over de pijl-icon en de tekst in de carrousel. 

Serve images in next-gen formats 
 - Dit betekend dat er images zijn die een ouderwetse afbeeldingformat hebben bijvoorbeeld PNG of JPEG. Je kan inplaats van deze oudere formaten de WEBP gebruiken.

- Eliminate render-blocking resources
 - Deze resources kunnen zijn javascript files, css files, fonts links en of libary links die je in de header linkt. 

hoe zou je dit kunnen versnellen:
- je kan de belangrijke css en javascript inline in de html verwerken en de minder bruikbare in de stylesheet en of script file zetten.

- Defer of async gebruiken bij je javascript file zodat deze pas wordt ingeladen wanneer de zodra de pagina is ingeladen.

- je kan met css ook preload gebruiken in de <link>. Als je de belangrijke css inline in de html hebt kun je vervolgens preload in de stylesheet zetten voor de minder belangrijke css.([info](https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources?utm_source=lighthouse&utm_medium=devtools&hl=nl))

<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">

Defer
Hier wordt de pagina eerst geladen en dan pas de javascript

async
Hier wordt de script gelijk ingeladen en uitgevoerd.

In de pagina die ik onderzoek krijg ik deze melding wegens externe derde partijen waaronder google fonts, jquery

Avoid an excessive DOM size ([info](https://developer.chrome.com/docs/lighthouse/performance/dom-size?utm_source=lighthouse&utm_medium=devtools&hl=nl))
- Dit betekend dat de website een te grote DOM structuur heeft. De website heeft dus teveel elementen. Bijvoorbeeld een blog met waarin je een lijst hebt van een heleboel artikelen.

Je zou dit kunnen verbeteren door:
- Als je website een grote hoeveel artikelen of producten heeft, kun je lazy loading gebruiken. Dit zorgt ervoor dat de elementen alleen worden opgehaald zodra ze nodig zijn.
- Als je een grote DOM-tree hebt en dan ook nog complexe styling, bijvoorbeeld animaties en effecten. Dit kan de weergaven en interactie van de pagina ook vertragen.
- Niet gebruiken van algemene queryselectors is javascript, waarbij je bijvoorbeeld alle "li" ophaalt.


Minimize main-thread work ([info](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?utm_source=lighthouse&utm_medium=devtools&hl=nl))
- Deze melding betekent dat er veel tijd wordt besteedt aan het inladen van de main elementen voor het inladen van de pagina (css , javascript, html, renderen van de pagina etc..)

In de website die ik onderzoek wordt er aangegeven dat er veel tijd wordt besteedt aan het parsen, compilen en uitvoeren van de javascript.

Dit kan je verbeteren door:
- In de pagina kan je bijvoorbeeld javascript functionaliteiten hebben die je niet nodig hebt op het begin van de pagina. het wordt wel allemaal opgehaald. Je zou dus beter de javascript voor functionaliteiten die nog niet nodig zijn pas inladen zodra ze nodig zijn. ([info](https://web.dev/articles/reduce-javascript-payloads-with-code-splitting)) 
- Minder complexe styling gebruiken
- Het verminderen van de complexiteit van paint areas ([info](https://web.dev/articles/simplify-paint-complexity-and-reduce-paint-areas)).

Preconnect to required origins
Dit betekend dat het handig is om van te voren verbinding te maken met externe derde partijen zoals google fonts en libraries.

De pagina die ik onderzoek krijgt deze melding voor "googletagmanager"

Dit kan je verbeteren door:
- Gebruik te maken van de preconnect ([info](https://developer.chrome.com/docs/lighthouse/performance/uses-rel-preconnect?utm_source=lighthouse&utm_medium=devtools&hl=nl))

<link rel=preconnect>

Efficiently encode images (info)
- Dit betekent dat de alle of bepaalde images geoptimaliseerd kunnen worden. De lighthouse test compressed de de afbeeldingen in op 85 en vergelijkt het met de huidige staat. Als het de besparing meer dan 4kib is krijg je deze melding dat je images hebt die je kunt optimaliseren.

Dit kan je verbeteren door:
- Lazy loading voor afbeeldingen ([info](https://web.dev/articles/browser-level-image-lazy-loading))
- Afbeeldingen comprimeren ([info](https://web.dev/articles/use-imagemin-to-compress-images))
- [meer opties](https://developer.chrome.com/docs/lighthouse/performance/uses-optimized-images?utm_source=lighthouse&utm_medium=devtools&hl=nl)

----------------------------
Preload Largest Contentful Paint image (info)
Dit betekend dat de LCP element van te voren ingeladen moet worden om LCP te verbeteren.

In het geval van de website is dit de carrousel met images in de hero-section.

Dit kan je verbeteren door:
- preload toevoegen in de head: <link rel="preload" as="image" href="image".>

----------------------------
Minify CSS (info)
Dit betekend dat je de css files kunt verkleinen om prestaties te verbeteren ([info](https://developer.chrome.com/docs/lighthouse/performance/unminified-css?utm_source=lighthouse&utm_medium=devtools&hl=nl))
Dit kan je verbeteren door:
- Styling die overeenkomt met bepaalde selectors kun je samenvoegen

/* fout */
h1 {
  background-color: #000000;
}
h2 {
  background-color: #000000;
}

/* goed */
h1,
h2 {
  background-color: #000000;
}

----------------------------
Minify JavaScript ([info](https://developer.chrome.com/docs/lighthouse/performance/unminified-javascript?utm_source=lighthouse&utm_medium=devtools&hl=nl))
Dit betekend je de javascript files kunt verkleinen door bijvoorbeeld witregels, spaties en onnodige code te verwijderen.

Dit kan je verbeteren door:
- witruimte verwijderen
- Onnodige code verwijderen
- Gebruik maken van een compressie tool zoals Terser

----------------------------
Properly size images ([info](https://developer.chrome.com/docs/lighthouse/performance/uses-responsive-images?utm_source=lighthouse&utm_medium=devtools&hl=nl))
Dit betekend dat bepaalde of alle afbeeldingen niet de juiste grootte hebben. bijvoorbeeld als je een image gebruikt van 200px en je het op de website gebruikt op 100px. Voor betere performance is het beter om de juiste image formaten te gebruiken.

Dit kan je verbeteren door:
- Het gebruik van SVG's voor bepaalde images
- Gebruik geen images van groottes die je niet gebruikt

----------------------------
## Passed audits

Defer offscreen images
Images buiten de viewport worden pas ingeladen als het nodig is. Dit kan dan gaan over bijvoorbeeld images in een carrousel of images onder de huidige sectie waarop je nu kijkt.

Hoe kan je dit toepassen:
- Je kan gebruik maken van de amp-img tag
- [je hebt een loading tag die je in je img kan zetten](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Lazy_loading)  

Enable text compression (info)
textuele resources kun je voor performance compressen

initial server response time was short (info)
Dit is de tijd die de browser van een gebruik nodig heeft om de eerste byte van de pagina inhoud te ontvangen, nadat het verzoek is gedaan.

Avoid multiple page redirects
Deze snap ik niet echt

Use HTTP/2
Dit is de verbeterde versie van HTTP/1 ([info](https://developer.chrome.com/docs/lighthouse/best-practices/uses-http2?utm_source=lighthouse&utm_medium=devtools&hl=nl))

Use video formats for animated content ([info](https://developer.chrome.com/docs/lighthouse/performance/efficient-animated-content?utm_source=lighthouse&utm_medium=devtools&hl=nl))
Als je voor video's geen geanimeerde gifs gebruikt maar videos van MPEG4 of WEBM format gebruikt

Remove duplicate modules in JavaScript bundles (info)
Als je bijvoorbeeld in je head links hebt van externe libarys en dat je er meerdere hebt maar de link is een andere versie, terwijl 1 link gewoon alle functionaliteiten biedt. Je hoeft ze dus niet alle drie mee te nemen.


Avoid serving legacy JavaScript to modern browsers ([info](https://web.dev/articles/codelab-serve-modern-code?utm_source=lighthouse&utm_medium=devtools))
Als je gebruik maakt van oudere javascript features terwijl veel overbodig zijn voor moderne browsers.

Avoids document.write()
gebruik van deze javascript functie kan de weergave van de pagina inhoud vertragen en is niet gunstig voor gebruikers met langzame verbinding.

Image elements have explicit width and height
Dat elke image een height en een width heeft zodat layout shifts kunnen worden beperkt en CLS kan worden verhoogt.

Has a <meta name="viewport"> tag with width or initial-scale
Dat je deze tag hebt in je head hebt staan met een with of scale.

Page didn't prevent back/forward cache restoration([info](https://developer.chrome.com/docs/lighthouse/performance/bf-cache?utm_source=lighthouse&utm_medium=devtools&hl=nl))

---------------------------------

# Lighthouse test op desktop

Lighthouse test eisen:
- clear storage aan
- Throttling op default
- test voor desktop

![Screenshot 2025-04-15 at 17 43 53](https://github.com/user-attachments/assets/e8c05b1b-42b1-438d-9c1e-f71700c4dc32)

----------------------------------

![Screenshot 2025-04-15 at 17 53 47](https://github.com/user-attachments/assets/382b5c99-051f-4d0b-bdda-ea09b42b82d4)

![Screenshot 2025-04-15 at 17 53 41](https://github.com/user-attachments/assets/843727a8-ce51-4527-bf3b-c55593d0e215)

Zoals te zien is op de desktop de performance flink verbetert. Elke metric vergeleken met die van mobiel is aanzienlijk verbetert.

