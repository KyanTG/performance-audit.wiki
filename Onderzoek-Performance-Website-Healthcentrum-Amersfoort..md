# Healthcentrum Amersfoort

De website is een website van de sportschool waar ik sport, ik ga deze website testen omdat ik denk dat deze website nog niet goed is getest voor de gebruikers omdat dit een kleine sportschool is. Performance is wel heel belangrijk voor deze sportschool omdat hier veel oudere mensen sporten ( en die staat er om bekend om vaak oudere devices te hebben ).

## Lighthouse test

### Mobile

**Metrics en Score**

Zoals hieronder te zien is de performance van de website op mobile niet bepaald goed namelijk maar een cijfer van 63/100. Vooral zaten er problemen met het inladen van de **First Contentful Paint** en de **Largest Contentful Paint**. Dit houdt in dat de eerste DOM ( Afbeeldingen, niet witte canvas elementen en SVG's ) langzaam worden ingeladen vanaf 3 seconden of langer word dit als langzaam beschouwt ( bij ons 4.1 seconden ). En de grootste inhoudselementen zijn langzaam vanaf 5 seconden ( bij ons is dit 12.3 seconden ). **De Total Blocking Time** ( hoe snel de gebruiker ergens kan klikken voordat de website er op reageert ) was daarintegen 0ms dit is het snelste wat mogelijk is, ook was de **Cumulative Layout Shift** ( berekent hoeveel de layout van je webpagina onverwachts verschuift terwijl de pagina nog aan het laden is. ) een score van 0 wat het snelst is wat kan. **De Speedindex** ( hoe snel de inhoudt visueel word weergegeven ). had een matige score van 4.1 seconden, dit zou goed zijn geweest als het 3.4 seconden of minder was.

<img width="1507" alt="Screenshot 2025-04-15 at 12 03 10" src="https://github.com/user-attachments/assets/6e608365-9ea4-4ce0-8af6-0816f4d9b7b0" />
<img width="495" alt="Screenshot 2025-04-15 at 12 05 43" src="https://github.com/user-attachments/assets/46640d9a-3aa2-4d5d-b51c-2fd5fd2ffe8c" />


**Diagnostics**

Zoals hieronder te zien waren er veel problemen die zorgen voor de traagheid, de **Largest Contentful Paint Element** ( hierboven uitgelegd wat dat is ) komt door de afbeelding op de achtergrond. De **Enable Text Compression** houdt in dat text-based resources gecompressed moeten worden zodat de total network bytes minder worden. De **Eliminate Render-Blocking Recources** houdt in dat bepaalde resources de First Paint van de website blokkeren, dit kan je weghalen door alleen critical CSS / JS mee te geven. De **Reduce Unused CSS** houdt in dat je onnodige CSS regels kan weghalen voor een snellere laadtijd. De **Reduce Unused JS** houdt in dat je onnodige Javascript kan weghalen voor een snellere laadtijd. De Minify CSS heb ik geen idee er staat niks bij. 

<img width="495" alt="Screenshot 2025-04-15 at 12 21 44" src="https://github.com/user-attachments/assets/7488392d-a3f6-40c5-b3e1-bc1fb76e4a44" />




### Desktop 

**Metrics en Score**

Zoals hieronder te zien is de score van desktop een stuk beter dan van de mobile, zo is er op desktop 83/100. Ook is er maar 1 rode metrics namelijk weer de **Largest Contentful Paint**, deze is dit keer wel een stuk sneller namelijk ipv 12 seconden doet ie er nu 2.6 seconde over. Ook is dit keer de **First Contentful Paint** veel sneller namelijk ipv 4.3 seconden maar 0.8 seconden.

<img width="1512" alt="Screenshot 2025-04-15 at 14 45 12" src="https://github.com/user-attachments/assets/e3d95a84-11ce-44c5-8ce1-c98a7354f441" />
<img width="508" alt="Screenshot 2025-04-15 at 14 49 06" src="https://github.com/user-attachments/assets/500b71ae-4302-4f29-9ab8-99a071f1cded" />

**Diagnostics**

Zoals bij de mobile is dezelfde Diagnostic toegewezen.

<img width="508" alt="Screenshot 2025-04-15 at 14 50 30" src="https://github.com/user-attachments/assets/dbb1713a-1a1e-465c-8f3c-418ff93b16b6" />


## Pagespeed Insights

### Mobile

Zoals hieronder te zien zijn de resultaten redelijk gelijk, het grootste verschil zit in de **Speed Index**. Voor de rest is alles redelijk gelijk!

<img width="1509" alt="Screenshot 2025-04-15 at 14 53 32" src="https://github.com/user-attachments/assets/b1c95619-37bd-42ff-bc04-8eba2b966c9a" />

### Desktop

Zoals hieronder te zijn zijn de resultaten weer redelijk gelijk, weinig verschil met de Lighthouse test.

<img width="1509" alt="Screenshot 2025-04-15 at 14 55 42" src="https://github.com/user-attachments/assets/99bd9ac3-4bd8-4ba5-8e98-c8ff5a5b3c88" />

## WebPageTest

### Waterfall 

Aan de hand van deze image hieronder duurt het laden van javascript en plaatjes het allerlangste, dit omdat deze de hoogste MS hebben en vooral de ws.clarity plaatjes zitten op de langste laadtijd. Ook de facebook HTML doet er erg lang over.

<img width="519" alt="Screenshot 2025-04-15 at 15 05 13" src="https://github.com/user-attachments/assets/741d8541-5968-45f5-abc0-2f195d4941fb" />


