
# Problemas frecuentes

- cuando se llena la data de un estado que es array, se llama varias veces seguidas, solo agrega el ultimo valor, esto es porque agregar el item al estado no es algo inmediato, para solvertarlo, se setea el dato de forma diferentes, El problema ocurrió cuando se llamo un endpoint que traía un array y se agregaba con una función que agregaba de uno en uno, haciendo que agregue solo el último elemento, entonces según la documentación se debe llamar asi:<br>ref:https://en.reactjs.org/docs/react-component.html#setstate

 ```jsx
 const [state,setState]=useState([])
 setState(state=>[...state,newItem])
 ```

- Renderizar html directo como un string, se mostrará todo el html, para renderizarlo como html se tiene que usar un metodo peligroso o usar una librería, o tranformarlo en un componente,<br>ref:https://stackoverflow.com/questions/27934238/rendering-raw-html-with-reactjs

 ```typescript jsx
 import React from 'react'
import createDOMPurify from 'dompurify'
import { JSDOM } from 'jsdom'

const window = (new JSDOM('')).window
const DOMPurify = createDOMPurify(window)

const rawHTML = `
<div class="dropdown">
  <button class="btn btn-default dropdown-toggle" type="button" id="dropdownMenu1" data-toggle="dropdown" aria-expanded="true">
    Dropdown
    <span class="caret"></span>
  </button>
  <ul class="dropdown-menu" role="menu" aria-labelledby="dropdownMenu1">
    <li role="presentation"><a role="menuitem" tabindex="-1" href="#">Action</a></li>
    <li role="presentation"><a role="menuitem" tabindex="-1" href="#">Another action</a></li>
    <li role="presentation"><a role="menuitem" tabindex="-1" href="#">Something else here</a></li>
    <li role="presentation"><a role="menuitem" tabindex="-1" href="#">Separated link</a></li>
  </ul>
</div>
`

const YourComponent = () => (
  <div>
    { <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(rawHTML) }} /> }
  </div>
)

export default YourComponent
 ```

- renderizado condicional: 

```typescript jsx
return ({ <CONDICION> && <LO QUE RENDERIZA SI ES TRUE>})
```

- Tipo array en las interfaces

```typescript jsx
import type {UserDto} from "./UserDto";
import type {VoteDto} from "./VoteDto";

export interface CommentDto {
    votes: VoteDto[],
}
```

- Crear un objeto desde una interfaz

```typescript jsx
var instanceIComment :IComment={}
```