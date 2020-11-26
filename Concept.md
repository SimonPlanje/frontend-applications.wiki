# Concept

## De opdracht

![logo volkskrant](images/volkskrantlogo.png)

Het Datalab van de Volkskrant heeft ons meerdere datasets voorgeschoteld die gaan over "auto's in de stad", de datasets bevatten vooral data over de parkeerplaatsen door heel Nederland.

Voor ons de uitdaging om uit deze verschillende datasets interessante relaties te vinden. Door de datasets door te spitten, en zelf nieuwsgierig te worden over de gemeten data, kunnen er leuke en boeiende hypotheses worden opgesteld. Het is de bedoeling om deze bevindingen te documenteren en vooral visualiseren zodat een journalist van de Volkskrant hier eventueel een artikel over zou kunnen gaan publiceren. Het eindwerk wordt een interactieve datavisualisatie op een zelf gebouwde web-app aan de hand van het framework React. De visualisatie verteld een verhaal die de gevonden bevinding uit de datasets duidelijk maakt.

## Het Concept
### Onderzoeksvraag

> **Waar in Nederland kan het best worden geparkeerd om direct bij een wandel- of fietsroute uit te komen?**
### Subvragen

- Waar lopen de wandelroutes door Nederland?
- Welke parkeerplaatsen liggen dichtbij wandelroutes?
- Bij welke parkeerplaatsen kunnen er invaliden mee met de wandeling?
- Bij welke parkeerplaatsen kan de elektrische auto worden opgeladen?
- ~~Bij welke parkeerplaatsen moet je betalen tijdens het wandelen?~~
- ~~Bij welke wandelroutes is de lucht het schoonst?~~

Om deze vraag te kunnen beantwoorden heb ik twee grote datasets gebruikt. Een dataset met alle wandelroutes door heel Nederland en de RDW-dataset met daarin alle parkeerplaatsen. 
Ik ga deze twee datasets met elkaar combineren in een visualisatie. Dit wordt een map waarop de gebruiker kan zien welke parkeerplaatsen in de buurt van een wandeling liggen. Ook wordt de gebruiker hier bewuster de hoeveelheid wandelingen er zijn in Nederland.

### Welke data heb ik nodig?

1. [Route databank](https://kaarten.routedatabank.nl/index.php?@RaadplegenWandelroutes)  
    - Longitude
    - Latitude
    - Afstand - hoelang is de wandeling
    - Plaats - in welke plaats/ gebied ligt de wandeling

2. [RDW-Data](https://opendata.rdw.nl/browse?category=Parkeren&provenance=official&page=1)
    - Longitude
    - Latitude
    - Chargingpoint - Heeft de parkeerplaats een oplaadpunt voor elktrische auto's
    - DisabledAccess - Heeft de parkeerplaats plaatsen voor invaliden

## De data story

Ik wil voor mijn user journey de gebruiker zelf "zijn aantal keer wandelen per maand" laten invullen en dit vergelijken met wat een gemiddelde Nederlander per maand wandeld. Zo wordt de gebruiker bewust van het feit dat wij als Nederlanders vaker zouden kunnen lopen, omdat het gemiddelde per persoon best laag ligt.

Wanneer de gebruiker dit heeft ingevuld leest hij een klein stukje over wandelen in Nederland. Hierin gaat het over hoeveel Nederlanders wandelen per jaar, en dat Nederlanders meer behoefte hebben gekregen aan het naar buiten gaan sinds de coronacrisis. 

Vervolgens kan de gebruiker doorklikken naar de visualisatie. Hieruit zal duidelijk worden dat er heel veel wandelingen in Nederland zijn, en veel daarvan ook dicht bij een parkeerplaats liggen. Omdat de kaart interactief is kan de gebruiker inzoomen, eventueel filteren op oplaadpalen en/of invaliden parkeerplaatsen. Zo krijgt de gebruiker een beter inzicht over wat de mogelijkheden zijn voor het maken van wandelingen binnen Nederland.

Dit een statisch voorbeeld van de visualisatie:
Check [hier](https://simonplanje.github.io/frontend-applications/) de live versie

![Concept foto](images/conceptimage.png)