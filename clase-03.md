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

- Este caso podría volverse mas complejo si los componentes son más profundos, el que pase este caso dependerá de como se estructura, una solución para estos casos es usar el hook userContext o Redux que es más robusto.<br>
  Ejemplo: https://dmitripavlutin.com/react-context-and-usecontext/
  <br>
  <br>
  Del artículo, tener en cuenta que usarlo aumenta la complejidad para las pruebas y mantener el proyecto. 

- Ejemplo de user context :<br>https://replit.com/@JavierSolis7/Learn-UseContext#src/Components/Pages/Page1.jsx
- Para un ejemplo de state, crearé un componente CommentNew para agregar comentarios y este con el listado estará dentro de una página CommentPage, el nombre Page es solo para ordenar, no usa el concepto de página de react aún.

  ![](imagenes/componente_add_new.png)

- Los pasos base, que veo recién empezando, es crear un componente y sus props, creamos una interface con props para el componete de nuevo comentario, en CommentNew/props.jsx
 ```typescript jsx
export interface Props {
  onAdd(newComment:String): any;
  className?:string;
}
 ```
- Se declara un props, aquí iria los valores iniciales, los callbacks, y className, es para poder indicar styles en el elemento padre del componente.
- Ejemplo de uso de className de los props

```js
...
return (
<div>
<CommentNew className="bg-green-500" onAdd={onNewComment}/>
...
```

![img_2.png](imagenes/img_2.png)

- Luego el componente en CommentNew/index.jsx

```js
import type {Props} from "./props";
import {useState} from "react";

const CommentNew=(model:Props)=>{
  //estado para indicar si se mostrará la validación de descripción vacío
  const [showWarning,setShowWarning] = useState(false)

  /**
   * función para el evento submit del formulario
   * recibe parámetro del evento del formulario
   * desde él se puede obtener los datos del formulario
   * en otros ejemplos cada input se registra como estado,
   * asumo que de esta forma es menos compleja
   */
  const handleSubmit=(e)=>{
    //previene que siga el flujo normal y controlarlo
    e.preventDefault()
    //prueba de poder leer el input por nombre
    console.log(e.target.comment.value)
    const comments = e.target.comment.value
    //valida que el comentario e vacío
    if(comments.trim().length === 0){
      //alert("Debe escribir un comentario")
      //se actualiza el estado de showWarning
      setShowWarning(true)
    }
    else{
      setShowWarning(false)
      //se llama al callback para informar que se agrego un nuevo comentario
      model.onAdd(e.target.comment.value)
    }

    //se resetea los valores del formulario
    e.target.reset()
  }

  return (
          <form
                  //se nombra el formulario en caso necesité referenciarlo,
                  //esto pasa cuando se tiene más de un formulario
                  name="comment_new_form"

                  //captura el evento del submit
                  onSubmit={handleSubmit}

                  //se usa {} para poder insertar el className
                  //se usa {` para poder usar el string multiline
                  //para que cambie según el tamaño se usa el sm:flex
                  //es para condicionar el estilo flex cuando sea más grande que sm
                  className={`
            grid grid-cols-12 sm:flex bg-white mt-[15px] mx-[15px] pt-[27px] rounded-[10px] shadow 
            ${model.className}
            `}>

            {/**
             se usa region NOMBRE_REGION y endregion NOMBRE_REGION
             para agrupar con la IDE
             */}
            {/*region comentario*/}
            <div className="col-span-12 text-left mx-[15px] mb-[15px] sm:flex-1">
              {/**
               el name servirá en el evento del submit para obtener los valores
               */}
              <textarea
                      name="comment"
                      className="w-full px-5 py-3  border-b-gray-400 border-[1px] rounded-md h-[100px]
                 focus:outline-none"
                      placeholder="Agregar un comentario..."
              />

              <div className="col-span-12 text-left">
                <label className={`text-justify w-full text-red-700 text-sm ${showWarning?"":"hidden"}`} >
                  No puede agregar un comentario vacío
                </label>
              </div>
            </div>

            {/*endregion comentario*/}
            {/*region foto*/}
            <div className="col-span-6 sm:order-first mb-[15px]">
              <img
                      className="
                h-[40px]
                w-[40px]
                ml-[15px]
                rounded-full
                " src="https://cdn.pixabay.com/photo/2017/12/01/08/02/paint-2990357_640.jpg"/>
            </div>
            {/*endregion foto*/}
            {/*region boton*/}
            <div className="col-span-6 text-right pr-[15px]  mb-[15px">
              {/**
               Se usa el estilo hover: para indicar los estilos
               cuando el mouse este encima
               */}
              <button type="submit" className="text-white bg-blue-700 hover:bg-blue-800  font-medium rounded-lg text-sm  px-5 py-2.5 text-center">
                SEND
              </button>
            </div>
            {/*endregion boton*/}

          </form>
  )
}
export default CommentNew
```

![/imagenes/clase_03_componente_comment_new_preview.png](imagenes/clase_03_componente_comment_new_preview.png)

![img_1.png](imagenes/img_1.png)

