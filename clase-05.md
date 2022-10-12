## Clase 05
### Notas
- Se trabajara con firebase realtime una base de datos no relacional.
- Se crea una Realtime Database en firebase y a la url de la base de datos se le puede agregar al final .json, haciendo que retorne un JSON
- Anexo: desde una constante, quise insertar HTML, es posible con un médoto dangerousInnerHtml, pero no es recomendable, tambien se puede usar una librería que limpia este html, al final opte por hacer un componente en ves de escribir html puro para este caso que era el POWERED BY<br>ref:https://stackoverflow.com/questions/27934238/rendering-raw-html-with-reactjs

 ```jsx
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

- para la prueba de concepto, de obtener data, realizamos todo en el componente
```typescript jsx
import DATA from "../Modules/ModuleData";
import FrameWhite from "../Components/FrameWhite";
import CommentCard from "../Components/Comment/CommentCard";
import CommentNew from "../Components/Comment/CommentNew";
import {useEffect, useState} from "react";

const BASE_URL = "https://miscelaneo-b8920-default-rtdb.firebaseio.com"
const NODE_COMMENTS = "comments"

const PageComments = () => {

    const [comments, setComments] = useState([])

    const onNewComment = (id,newComment) => {
        console.log("new comment>"+id)
        let newCommentItem = {
            "id": id,
            "content": newComment,
            "createdAt": "1 second ago",
            "score": 0,
            "user": {
                "image": {
                    "png": "https://cdn.pixabay.com/photo/2017/12/01/08/02/paint-2990357_640.jpg",
                    "webp": "./images/avatars/image-amyrobson.webp"
                },
                "username": "you"
            },
            "replies": []
        }

        setComments(comments =>[...comments,newCommentItem])
    }


    const commentsAllUrl=BASE_URL+"/"+NODE_COMMENTS+".json"

    useEffect(() => {
        fetch(commentsAllUrl)
            .then((response) => {
                console.log(response)
                if (!response.ok) {
                    throw new Error(
                        `This is an HTTP error: The status is ${response.status}`
                    );
                }
                return response.json();
            })
            .then((actualData) => {
                console.log("actualData:")
                console.log(actualData)
                if(actualData==null){
                    actualData=[]
                }
                actualData.map(item=>onNewComment(item.id,item.title))
                return actualData
            })
            .catch((err) => {
                console.log("Error:"+err.message);
            });
        
    }, []);

    return (
        <div>
            <CommentNew onAdd={onNewComment}/>
            { comments.length===0 &&
                <div
                    className="flex-row text-gray-500 m-[15px]">
                    Sin comentarios
                </div>
            }
            { comments.length>0 &&
                comments.map(comment =>
                    (<FrameWhite key={comment.id}>
                        <CommentCard
                            index={comment.id}
                            vote={comment.score}
                            user={comment.user}
                            comment={comment.content}
                            createdAt={comment.createdAt}
                        />
                    </FrameWhite>)
                )
            }
        </div>
    )
}

export default PageComments
```

- Lo refactorizamos con la arquitectura del rest client, se tomará de ejemplo los post y repositorio:<br>  https://github.com/bezkoder/react-typescript-api-call <br>https://dev.to/rubemfsv/clean-architecture-applying-with-react-40h6

- Definimos los tipos en src/Data/Dto/CommentGetAllNamespace.jsx, por ex:

```typescript jsx
export interface DtoUser {
    id?: any | null,
    name: string,
    avatar: string,
    create_at: string
}

export interface DtoVote {
    userId?: any | null,
    type_vote: string,
    create_at: string
}

export interface DtoComment {
    id?: any | null,
    userCreator: DtoUser,
    comment: string,
    votes: DtoVote[],
    summaryVote: number,
    replies?: DtoComment[] | null,
    isReply: boolean
}
```

- Definimos el api, esto aún se podría definir por una interfaz:

```typescript jsx
//src/Data/Rest/CommentApi.jsx
import HttpCommon from "../HttpCommon";
import {NODE_COMMENTS} from "../../Constants/ConstantApi";

const getAll = () => {
    return HttpCommon(NODE_COMMENTS)
};

const CommentApi = {
    getAll
}

export default CommentApi
```

```typescript jsx
//src/Constants/ConstantApi.jsx
export const BASE_URL = "https://miscelaneo-b8920-default-rtdb.firebaseio.com"
export const NODE_COMMENTS = BASE_URL+"/comments.json"

```

```typescript jsx
//src/Data/HttpCommon.jsx
export default (urlEndpoint)=>fetch(urlEndpoint)
    .then((response) => {
        console.log(response)
        if (!response.ok) {
            throw new Error(
                `This is an HTTP error: The status is ${response.status}`
            );
        }
        return response.json();
    })
```

- Pudiendo cambiar el llamado a

```jsx
useEffect(() => {
        CommentApi.getAll()
            .then((actualData:DtoComment[]) => {
                console.log("actualDat:")
                console.log(actualData)
                if(actualData==null){
                    actualData=[]
                }
                actualData.map(item=>onNewComment(item.id,item.title))
                return actualData
            })
            .catch((err) => {
                console.log("Error:"+err.message);
            });
    }, []);
```

- Igual para borrar y editar, como vimos antes hacemos un callbac del componente de comentario y le asignamos un metodo del componente padre, masomenos asi:

```typescript jsx
...
const PageComments = () => {

    const [comments:DtoComment[], setComments] = useState([])

    const onDeleteComment=(id)=>{
        console.log("onDeleteComment")
        CommentApi.toDelete(id)
            .then((commentNewResponse:DtoCreateCommentResponse)=> {
                const filtered = comments
                    .filter(entry => entry.id !== id)
                    .map(entry => ({...entry}))
                setComments(comments =>[...filtered])
            })
    }
    const onEditComment=(id,newValue)=>{
        console.log("onEditComment",id,newValue)

        let newCommentItem:DtoComment = {
            comment:newValue,
            create_at:new Date().toISOString()
        }
        CommentApi.update(id,newCommentItem)
            .then((commentNewResponse:DtoCreateCommentResponse)=> {
                const filtered = comments
                    .filter(entry => {
                        if(entry.id == id){
                            entry.comment = newValue
                        }
                        return true
                    })
                    .map(entry => ({...entry}))
                setComments(comments =>[...filtered])
            })
    }
   ...
    

    return (
        <div>
            ...
            { comments.length>0 &&
                comments.map(comment =>{
                    const propsCommentCard:CommentCardProps={
                        id:comment.id,
                        vote:comment.summary_vote,
                        user_name:comment.user_creator.name,
                        user_img:comment.user_creator.avatar,
                        comment:comment.comment,
                        create_at:comment.create_at,
                        onDelete:onDeleteComment,
                        onEdit:onEditComment
                    }
                    return (<FrameWhite key={comment.id}>
                        <CommentCard {...propsCommentCard}/>
                    </FrameWhite>)}
                )
            }
        </div>
    )
}

export default PageComments
```

- Para el Api de Comment, se agrego los metodos:

```typescript jsx
...
const update = (id:string,newComment:DtoComment)=>{
    return HttpCommon(NODE_COMMENT+id+".json","PATCH",newComment)
}
const toDelete = (id:string)=>{
    return HttpCommon(NODE_COMMENT+id+".json","DELETE")
}
const CommentApi = {
    ...
    update,
    toDelete
}

export default CommentApi
```

- HttpCommon, se modifica para ser mas generico con los demas tipos de llamadas

```typescript jsx
export default (urlEndpoint,methodType="GET",param=null)=>
    fetch(
        urlEndpoint, {
            method: methodType,
            body: (param==null)?null:JSON.stringify(param)
        })
        ...
```

- Para hacer una pagina mas funcional, veremos la necesidad de guardar el token, para persitir estos datos tenemos el local storage, que se usa como un diccionario de clave valor

```typescript jsx
localStorage.setItem("user_token","12121")
console.log(localStorage.getItem("user_token"))
```