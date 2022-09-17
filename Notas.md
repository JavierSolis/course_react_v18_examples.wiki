
# Notas importantes
- Los componentes se ubica en src/Components dentro un index.js
- Estandar de nombre de componentes es CamelCase
- Para agregar comentario en el html 
```js
 {/*comentario*/}
```
- Para agregar imágenes se importa indicando su ruta y luego se usa lo que se importó

```js
import holamundo from './holamundo.jpeg'
...
  return (
    ...
    <img src={holamundo} />
    ...
  );
...
```
- React site https://es.reactjs.org/


```cmd
## Crear aplicación
npx create-react-app curso-reat-v18

## Lanzar
npm start
```



