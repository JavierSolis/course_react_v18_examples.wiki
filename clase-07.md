## Clase 07
### Notas
- Se aplicara rutas, para poder mostrar una pagina segun el link que este activo
- Para eso se instala react routes: https://reactrouter.com/en/main

```shell
npm install react-router-dom localforage match-sorter sort-by
```

- Se encierra en briser route

```typescript jsx
...
import {BrowserRouter} from "react-router-dom";

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <BrowserRouter>
        <App />
    </BrowserRouter>
);
```

- useCallback para que no se cree otroa definicion de una funcion u otros campos, el callback mantiene los datos anteriore
- usememo, se usa para las variables, si se cree una varuable esta se crea cada tanto seguns se renderize un componenete y su valor no es confiable, asi persiste los datos, tambien ya tiene dependecias
- 
![img.png](img.png)

- se debe agreag el key para que react sepa cual solo renderizar, sino react renderiza todo de nuevo porque al no tener una key no sabe
- Se piede agregar parametros /:userId/:otro, se obtiene desde el componente desde useParams
- Para ir desde una pagina a otra por codigo se usa const nav=useNavigate(), para ir a una ruta nav(<ruta>)