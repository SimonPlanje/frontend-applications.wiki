# Mijn Concept

![Plaatje van gehele concept](/images/fullConcept.png)

## Hoe ga ik mijn components nesten
Mijn applicatie gaat uit twee delen bestaan, een storytelling deel waarbij de aanleiding van het maken van de visualisatie wordt uitgelegd, en het deel waar de visualisatie te zien is. Dit zijn de componenten "intro" en "visualisation". Deze componentne bestaan weer uit twee losse delen, ook deze heb ik hun eigen component gegeven om de code overzichtelijk te houden. In dit plaatje zie je hoe ik het er dan uiteindelijk uit moet gaan zien.
![Nesten van mijn componenten](/images/component-nesting.png)

Dit ziet er in mijn bestanden in VSCode als volgt uit: 

![Componenten stuctuur in VSCODE](/images/componentsStructure.PNG)


## Dataflow & States
Ik heb besloten om mezelf uit te dagen en te kijken of ik voornamelijk react de controle kan geven over d3. Door bijvoorbeeld het update pattern van d3 door react over te laten nemen. Om te beginnen moet de data worden opgehaald, deze kunnen in states worden gezet om later te kunnen gebruiken en updaten. In de volgend code maak ik voor elk data-endpoint een apparte state aan. Ik maak er 1 extra aan om straks de garages mee te kunnen updaten. Dit is namelijk de enige die ik voor nu wil kunnen updaten.

```js
  const [geoMap, setGeoMap] = useState(null)
  const [garages, setGarages] = useState(null)
  const [routes, setRoutes] = useState(null)
  const [filterData, setFilterData] = useState(garages)


  useEffect(() => {
fetchData(setGeoMap, setGarages, setRoutes, setFilterData)
  }, [])
```
Na het aanroepen van de states worden deze meegegeven aan een los js bestand die ik heb gewijd aan het fetchen van de data. In dit bestand worden de meegegeven states gelijk gezet aan de opgehaalde data. Door dit in een apart bestand te doen blijft de code goed leesbaar.

```js
const fetchData = (setGeoMap, setGarages, setRoutes, setFilterData) =>{
    const mapData = 'https://www.webuildinternet.com/articles/2015-07-19-geojson-data-of-the-netherlands/townships.geojson'
    const RDWData = 'https://raw.githubusercontent.com/SimonPlanje/frontend-data/main/onlineData/longLatDisabled.json'
    const routeData = 'https://raw.githubusercontent.com/SimonPlanje/frontend-data/main/geoData_0.json'

    json(mapData).then(data => {
        setGeoMap(data)
    })
    json(RDWData).then(data => {
        setGarages(data)
        setFilterData(data)
    })
    json(routeData).then(data => {
        setRoutes(data)
    })
}
```
Ik heb de state: filterData, ga ik gebruiken om de garages mee te updaten. Zo kan de de garages state gelijk blijven aan de volledige dataset en kan ik deze gebruiken om overheen te filteren om de filterData de goede data mee te geven. Als ik dit niet zou doen zou ik dus mijn data na 1 keer filteren "kwijt" zijn.

Het fijne aan react de controle geven, is dat ik het veel leesbaarder vind dan d3. Bij d3 gebeurd er veel zonder dat het vaak in een keer goed leesbaar is. Door react dit te laten doen wordt het een stuk leesbaarder, omdat ik letterlijk zelf de html kan schrijven in losse components. Bij het inladen van de d3 gaat het er dan als volgt uit zien: 
```js
return(
<div width="100%" height="100%" className='d3div'>
    <svg ref={svgEl} width="100%" height="100%">
        <g className='group' ref={svgGroup}>
            <g className='map'>
                <path d={pathGenerator(geoMap)} stroke="var(--bluegrey)" fill='transparent'  />
            </g>
            <g className='routes'>
                {routes.map((route, index) =>(
                <circle key={index} fill="var(--light)" r=".7" cx={projection([route.coordinates[1], route.coordinates[0]])[0]} cy={projection([route.coordinates[1], route.coordinates[0]])[1]} />
                ))} 
            </g>
            <g className='garages'>
                {filterData.map((garage, index) =>(
                <circle class={garage.id} key={index} fill='var(--pink)' r="2" cx={projection([garage.accessPointLocation[0].longitude, garage.accessPointLocation[0].latitude])[0]} cy={projection([garage.accessPointLocation[0].longitude, garage.accessPointLocation[0].latitude])[1]} />
                ))} 
            </g>
        </g>
    </svg>
</div>
)
 ```

Nu de map is geplot is de volgende stap om een filter toe te voegen die de parkeerplaatsen met invalidenplek en laadpaal uit de data kan filteren.
Hiervoor moet dus het filterData component worden geupdate. Doordat ik deze boven in de "component chain" heb aangeroepen kan ik deze verder naar beneden in de "component chain" updaten, dit heet: **state lifting**.

Hiervoor heb ik een simpel formulier gemaakt in een nieuwe component met een aantal radiobuttons. 
```js
<form className='filterForm'>
    <label><input onChange={showAll} name='radio' type="radio" />Alle parkeerplaatsen </label>
    <label><input onChange={showInvalid} name='radio' type="radio"/>Invaliden parkeerplaatsen </label>
    <label><input onChange={showCharge} name='radio' type="radio"/>Oplaad parkeerplaatsen </label>
</form>
```
Hierop heb ik een onchange event toegevoegd. Dit event roept voor ieder van de radiobuttons een apparte functie aan. Deze functie filter de garageData met een filter() functie en geeft deze terug aan de filterData state. Hierdoor blijft de garagestate gelijk en het filterData set kan worden geupdate. Toen ik dit had bedacht voelde ik me echt einstein en kon in voor mezelf concluderen dat ik het framework React redelijk goed in de gaten heb, voor zo een korte tijd. :)
Dit zijn de filterfuncties die worden aangeroepen door het onchange event: 
```js
function showAll(){
    setFilterData(garages)
}

function showInvalid(){
    const invalidGarage = garages.filter(d => d.id == 'disabled' || d.id == 'both')
    setFilterData(invalidGarage)
}

function showCharge(){
    const showCharge = garages.filter(d => d.id == 'charging' || d.id == 'both')
    setFilterData(showCharge)
}
```