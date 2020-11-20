## Events

Events zijn in react nog veel makkelijker dan in vanilla javascript. Het kan er bijvoorbeeld als volgt uit zien:

```js
<button onClick={() => sayHelloHandler(name)}>Click</button>
```

Hier staat het event in het element zelf met daarna de functie die door dit event moet worden aangeroepen.

Een "statische" component zou er dan als dan zo uit kunnen zien:

```js
function App() {
  const name = 'Simon Planje'

  //create the event function
  const sayHelloHandler = (user) => {
    console.log(`hello ${user}`)
  }

  return (
    <div className="App">
      <h1>hi react</h1>
      <button onClick={() => sayHelloHandler(name)}>Click</button>
    </div>
  )
}
```
