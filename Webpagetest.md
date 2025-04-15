
![Screenshot 2025-04-15 at 19 41 59](https://github.com/user-attachments/assets/7177defc-1163-40f2-adaa-84d485954255)

![Screenshot 2025-04-15 at 19 41 49](https://github.com/user-attachments/assets/db61abf6-2303-436e-a6ab-93c11c463041)


![waterfall](https://github.com/user-attachments/assets/06322d38-bf8c-4683-84fa-790b8e654db2)
------------------
Largest Contentful Paint element
- Dit was het grootste LCP. Dat is de carrousel. Het is te zien dat op regel 5 dat het daarmee begint en dat het best lang duurt voor het laden. Pas bij regel 6 begint het laden van de rest van de html.

Avoid an excessive DOM size
- Er is te zien dat er een heleboel css en javascript files zijn die moeten worden ingeladen. Hier zou je dus de styling kunnen minimaliseren.

Preload Largest Contentful Paint image
- De image in de carrousel zou je kunnen preloaden. Zoals te zien is de afstand van nummer 5 dat is de carrousel en de 6 dit is de rest van de html groot.

Serve images in next-gen formats
- Er is te zien dat bij nummer 50 t/m 52 er png en jpg images worden gebruikt. Het duurt ook best lang voor het inladen.

Preconnect to required origins
- Bij nummer 64 tot ongeveer 90 zie je dat er veel van derde partijen tussen zitten. ook is te zien dat er lange wachttijd voor het inladen.

