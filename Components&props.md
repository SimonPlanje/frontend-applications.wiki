## Components and props react

Een website is vaak opgebebouwd uit components, kijk bijvoorbeeld naar twitter. Twitter heeft een startpagina, verkennen, meldingen enz. Dit zijn allemaal losse components. Binnen deze components zitten weer nieuwe components die bijvoorbeeld de verschillende post op je feed laten zien.

Zo een component based structure ziet er visueel zo uit:

![components visually](images/component-visual.PNG)

Deze components kunnen dus met elkaar "communiceren" dit gebeurd a.d.v. import en export als methods.  
![components and props nesting](images/componentsAndProps.PNG)

```js
import Comp from './components/Comp'

//CODE VAN DE COMPONENT

//en hier wordt de code weer geexporteerd om het ergens anders weer te gebruiken
export default COMPcode
```

Een component kan er als volgt uitzien:

```js
const Comp = ({ name, birthday }) => {
  return (
    <div className="namebirth">
      <h2>{name}</h2>
      <h3>{birthday}</h3>
    </div>
  )
}
```

In deze component zitten 2 props die worden opgehaald uit de component boven deze component: App.js. De variablen in deze component worden dus gebruikt in de component Comp door de variables `name={name}` op deze manier toe tevoegen.

```js
function App() {
  //dit zijn de twee constaten die in de andere component worden ingeladen
  const name = 'Simon Planje'
  const birthday = '19-07-2000'
  return (
    <div className="App">
      <h1>hi react</h1>
      //hier worde de component Comp aangeroepen en de name en birthday meegegeven
      <Comp name={name} birthday={birthday} />
    </div>
  )
}
```
