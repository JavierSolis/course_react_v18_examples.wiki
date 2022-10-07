## Clase 03

### Notas

- Se revisarás los useState,variables de estados para los componentes

- UseState es un hook, es una función que me permite modificar el valor de la variable de estado, se espera que el componente reaccione al este cambio
- Para el continuar con el reto de fronmentor, se usara estado en el botón de voto de comentario
- Para tener estilos separados por componente se esta usando SASS, la desventajas es que si se tiene un componente con el mismo nombre se sobreescribira, aun estoy invetigando que se puede hacer en estos casos
  - Una opción es usar styled componentes, pero eso hace el archivos mas grande que usando archivos SASS

- Se agregó el style.scss

```scss
.vote-comment{
  border-radius: 7px;
  justify-content: center;
  padding-left: 7px;
  padding-right: 7px;
  width: 30px;
  background: rgba(203, 201, 201, 0.51);

  >button{
    color: #C8C5E4;
    font-size: 23px;
    width: 15px;
  }

  >label{
    font-size: 13px;
  }
}
```

- Y se importa el estilo

```tsx
import styles from './style.module.scss'
import {Props} from "./props";
import {useState} from "react";

const CommentVote = (model:Props) => {
  const [countVote, setCountVote] = useState(model.countVote)

  return (
          <div className={styles.voteComment}>
            <button onClick={()=> setCountVote(countVote+1)}>
              +
            </button>
            <label>{countVote}</label>
            <button onClick={()=> setCountVote(countVote-1)}>
              -
            </button>
          </div>
  )
}

export default CommentVote
```

- Para mejorarlo la restricción del componente se definira una interfaz

```tsx
export  interface Props {
    countVote: number;
    onClick(): any;
}
```

- En caso se desee comunicar el estado de un componente a otro y estan en diferentes ramas segun la estructura, se tiene que comunicar al componente padre y este al otro componente hijo, este pase de estado, desde abajo hacia arriba se hace por callbacks y de arriba hacia abajo pasandolo como propiedad.

 <img src="imagenes/clase03_stateup.png">

- Este caso podría volverse mas complejo si los componentes son mas profundos, el que pase este caso dependerá de como se estructura, una solución para estos casos es usar el hook userContext o Redux que es mas robusto.<br>
  Ejemplo: https://dmitripavlutin.com/react-context-and-usecontext/
  <br>
  <br>
  Del artículo, tener en cuenta que usarlo aumenta la complejidad para las pruebas y mantener el proyecto. 

- Ejemplo de user context :<br>https://replit.com/@JavierSolis7/Learn-UseContext#src/Components/Pages/Page1.jsx