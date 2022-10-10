## Clase 04
### Notas
- Esta clase se centra en el diseño
- Se explica la metodología BEM, básicamente es dividirlo en Bloque Elemento y modificador

 ![imagenes/clas04_login_github.png](imagenes/clas04_login_github.png)

- El bloque sería el formulario, los elementos dentro label, input, button, link, etc y los input puede tener un estado normal o con alerta, por ejemplo correo inválido, los nombres por ejemplo quedarían: 

```css
.form-login{
    ...
}  
.form-login__form-group{
    ...
}
.form-login__form-group__input-email--danger{
    ...
}
.form-login__form-group__input-email--success{
    ...
}
  
```
  
- Si se usa scss se puede usar el simbolo &

```scss
.form-login{
  ...  
  &__form-group{
    ...
    &__input-email{
      ...
      &--danger{
        ...
      }
      &--success{
        ...
      }
    }
  }
}
```

- Más detalles sobre la metodología en https://getbem.com/
- Algo común es como tratar los estilos que se repiten, valores del borde, color primario etc, para el caso de sass se tiene la opción del mixin

![imagenes/class_04_mixin.png](imagenes/class_04_mixin.png)

- Mixin es muy potente, se puede colocar paramtros como una función , valores por defecto, condicionales, etc: https://sass-lang.com/documentation/at-rules/mixin

 ```sass
 @mixin square($size, $radius: 0)
   width: $size
   height: $size

  @if $radius != 0
    border-radius: $radius

.avatar
  @include square(100px, $radius: 4px)
 ```

- En esta clase se habla de más detalles con sass, no anoto todos porque ya los conocía, pero pueden revisarlo.
- En el reto de frontmentor, se está usando más tailwind css, usando flex.
- Post que explican flex:
  - Introducción: https://lenguajecss.com/css/maquetacion-y-colocacion/flex/
  - Propiedades: https://lenguajecss.com/css/maquetacion-y-colocacion/flex-organizar/
  - Alinear: https://lenguajecss.com/css/maquetacion-y-colocacion/flex-alinear/
- Cambio de estilo segun el hover: https://tailwindcss.com/docs/hover-focus-and-other-states
- Canal donde explica como maquetar con ejemplos: https://www.youtube.com/watch?v=18t39WWEkkA
  