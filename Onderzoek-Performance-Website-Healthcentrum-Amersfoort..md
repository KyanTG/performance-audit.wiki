# Healthcentrum Amersfoort

De website is een website van de sportschool waar ik sport, ik ga deze website testen omdat ik denk dat deze website nog niet goed is getest voor de gebruikers omdat dit een kleine sportschool is. Performance is wel heel belangrijk voor deze sportschool omdat hier veel oudere mensen sporten ( en die staat er om bekend om vaak oudere devices te hebben ).

## Lighthouse test

### Mobile

**Metrics en Score**

Zoals hieronder te zien is de performance van de website op mobile niet bepaald goed namelijk maar een cijfer van 63/100. Vooral zaten er problemen met het inladen van de **First Contentful Paint** en de **Largest Contentful Paint**. Dit houdt in dat de eerste DOM ( Afbeeldingen, niet witte canvas elementen en SVG's ) langzaam worden ingeladen vanaf 3 seconden of langer word dit als langzaam beschouwt ( bij ons 4.1 seconden ). En de grootste inhoudselementen zijn langzaam vanaf 5 seconden ( bij ons is dit 12.3 seconden ). **De Total Blocking Time** ( hoe snel de gebruiker ergens kan klikken voordat de website er op reageert ) was daarintegen 0ms dit is het snelste wat mogelijk is, ook was de **Cumulative Layout Shift** ( begreep dit niet helemaal ) een score van 0 wat het snelst is wat kan. **De Speedindex** ( hoe snel de inhoudt visueel word weergegeven ). had een matige score van 4.1 seconden, dit zou goed zijn geweest als het 3.4 seconden of minder was.

<img width="1507" alt="Screenshot 2025-04-15 at 12 03 10" src="https://github.com/user-attachments/assets/6e608365-9ea4-4ce0-8af6-0816f4d9b7b0" />
<img width="495" alt="Screenshot 2025-04-15 at 12 05 43" src="https://github.com/user-attachments/assets/46640d9a-3aa2-4d5d-b51c-2fd5fd2ffe8c" />


**Diagnostics**

Zoals hieronder te zien waren er veel problemen die zorgen voor de traagheid, de **Largest Contentful Paint Element** ( hierboven uitgelegd wat dat is ) komt door de afbeelding op de achtergrond. De **Enable Text Compression** houdt in dat text-based resources gecompressed moeten worden zodat de total network bytes minder worden. De **Eliminate Render-Blocking Recources** houdt in dat bepaalde resources de First Paint van de website blokkeren, dit kan je weghalen door alleen critical CSS / JS mee te geven. De **Reduce Unused CSS** houdt in dat je onnodige CSS regels kan weghalen voor een snellere laadtijd. De **Reduce Unused JS** houdt in dat je onnodige Javascript kan weghalen voor een snellere laadtijd.

<img width="495" alt="Screenshot 2025-04-15 at 12 21 44" src="https://github.com/user-attachments/assets/7488392d-a3f6-40c5-b3e1-bc1fb76e4a44" />






### Desktop 