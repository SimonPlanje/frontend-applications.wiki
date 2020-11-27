# Mijn toepassing van React

Ik ben zowel functional-programming als frontend-data als frontend-applications ingegaan met weinig ervaring in JavaScript. Ik heb daarom ook best wel veel opstart tijd nodig gehad bij de eerste twee vakken. Voor mijn gevoel liep ik mn eigen voeten voorbij. Ik had al enorm veel geleerd voor mijn gevoel, en toen mochten we er opeens ook nog eens een volledig framework bij gaan leren in twee weekjes tijd. Ik had er overigens wel heel veel zin in want dit dit zijn altijd van die dingen die op vacatures voor webdevlopers staan: "minimaal zoveel ervaring met framework zus en zo". Het werkveld komt dichterbij :O

Ik had dus nog geen ervaring met frameworks gelukkig was de documentatie van React goed te volgen en volg ik toevallig iemand op youtube die twee weken geleden een volledige React course heeft uitgebracht. Geen beter moment dus om me in React te gaan verdiepen. Na het volgen van de basic tutorials kon ik gaan beginnen met het implementeren van React in mijn eigen code.

## Hoe ga ik mijn components nesten
Mijn applicatie gaat uit twee delen bestaan, een storytelling deel waarbij de aanleiding van het maken van de visualisatie wordt uitgelegd, en het deel waar de visualisatie te zien is. Dit zijn de componenten "intro" en "visualisation". Deze componentne bestaan weer uit twee losse delen, ook deze heb ik hun eigen component gegeven om de code overzichtelijk te houden. In dit plaatje zie je hoe ik het er dan uiteindelijk uit moet gaan zien.
![Nesten van mijn componenten](images/component-nesting.png)

Dit ziet er in mijn bestanden in VSCode als volgt uit: 

![Componenten stuctuur in VSCODE](images/componentsStructure.PNG)


## D3 integratie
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
![Kaart eindwerk](images/mapplot.PNG)
Dit is hoe ik d3 in React heb geïntegreerd. 

Om de datastory compleet te maken heb ik een korte interactieve introductie toegevoegd waar ik onder andere ook states voor gebruik. 


### Introductie
Hiervoor heb ik net zoals voor de visualisatie een apparte component aangemaakt met daarin weer twee kleine components. 

```js
function Intro(){
    const [meer, setMeer] = useState('meer')
    const [numberState, numberUpdate] = useState('0')


    return(
        <div>
        <WalkCounter numberState={numberState} numberUpdate={numberUpdate} setMeer={setMeer} meer={meer}/>
        <Story numberUpdate={numberUpdate} numberUpdate={numberState}  meer={meer} setMeer={setMeer}/>
        </div>
    )
}
```
In deze component maak ik weer twee states aan: een voor de het weergeven van de ingevulde waarde door de gebruiker. Door deze op te slaan in een state kan deze direct op de pagina worden geupdate. En de ander is voor het weergeven aan de gebruik of hij MEER of MINDER vaak dan de gemiddelde Nederlander loopt. Ook dit wordt als volgt met een state aangepakt.

Wanneer er een aanpassing wordt gedaan van de input van de gebruiker wordt er met de volgende functie naar deze value gekeken. De waarde die wordt ingevoerd wordt direct toegevoegd aan de update van de state "numberUpdate", zodat deze direct kan worden weergegeven. Ook wordt er in deze functie op basis van het gemiddeld aantal wandelingen dat een Nederlander per maand maakt bepaald of de gebruiker "meer" of "minder" loopt. Dit wordt gedaan met de `if else` statement.

```js
  const userInputHandler = (e) => {
      if(e.target.value < 2 ){
        numberUpdate(e.target.value)
        setMeer('minder')
      } else if(e.target.value >= 2){
        numberUpdate(e.target.value)
        setMeer('meer')
      }
}
```
De input van de gebruiker wordt vergeleken met het aantal keer wandelen van een gemiddelde Nederlander per maand. Het verscihl wordt met de volgende functie berekend: 

```js
function difference(a,b){return Math.abs(a - b)}
```
In de return van de component wordt dan deze functie aangeroepen, waarbij numberUpdate de ingevoerde waarde van de gebruiker is: 
```js
<h2>dat is <strong>{difference(numberUpdate, 2)} </strong> keer <strong>{meer}</strong> dan de gemiddelde Nederlander per maand </h2>
```

### Local storage

Als laatst heb ik nog een local storage toegevoegd aan het input veld wat de gebruiker invult bij de introductie. Hiervoor gebruik ik een useEffect() zodat steeds als de numberState wordt aangepast de local storage wordt geupdate. 
In het volgende stukje code wordt de local storage gelijk gezet aan de numberstate.

```js

useEffect(() => {
    localStorage.setItem('numberState', (numberState))
}, [numberState])

```

Dan om te voorkomen dat er niets staat wanneer de pagina wordt in geladen gebruik ik bij het bepalen van de default van de state een if else statement. Deze kijkt of de local storage al een waarde heeft, en als dit niet zo is geeft deze een waarde van 0 terug, wat de default is van het input veld.
Dus in het volgende stukje code wordt de local storage opgehaald, en als deze nog leeg is wordt een een waarde 0 gereturned.

```js

    const [numberState, numberUpdate] = useState(() => {
        const localData = localStorage.getItem('numberState')
        return localData ? localData : '0'
    })

```