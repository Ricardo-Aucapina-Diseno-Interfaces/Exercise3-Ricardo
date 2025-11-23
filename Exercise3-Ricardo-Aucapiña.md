**Ricardo Leonardo Aucapiña**

```html
1- For <p id="mission">
```
    List all rules that apply to its color.
        1- body = #333 (peso = 1)
        2- p = black (peso = 1)
        3- .text = #555 (peso = 10)
        4- #mission = darkorange (peso = 100)


    What is the final color, and why?
        El color final que se aplica es el 'darkorange', porque es el estilo más especifico que determina el color que va a utilizar.

```html
2- For <p id="team">
```
    List all rules that apply to its color.
        1- body = #333 (peso = 1)
        2- p = black (peso = 1)
        3- .text = #555 (peso = 10)
        4- etiqueda en el html: style="color: darkblue;" = darkblue (peso = 1000 - Estilo en línea)

    What is the final color, and why?
        El color final es el 'darkblue' porque en este caso se aplico estilo en línea css en el html, esto lo que hizo fue sobre escribir los estilos anteriores porque tiene más peso.

```html
3- For <p id="experience">
```
    List all rules that apply to its color.
        1- body = #333 (peso = 1)
        2- p = black (peso = 1)
        3- .text = #555 (peso = 10)
        4- #experience = darkgray (peso = 100)
        5- #about p:last-child = green (peso = 111)

    What is the final color, and why?
        El color final que se aplica es el 'green' porque al ser el estilo más y la suma de sus pesos es el mayor.

```html
4- For <p id="services-intro">
```
    List all rules that apply to its color.
        1- body = #333 (peso = 1)
        2- p = black (peso = 1)
        3- .text = #555 (peso = 10)
        4- .into = blue (peso = 10)

    What is the final color, and why?
        El color final que se aplica es el 'blue' porque a pesar de igualar en peso con la clase .text al ser el último en aplicarse, lo sobreescribe.

```html
5- For <p id="offer">
```
    List all rules that apply to its color.
        1- body = #333 (peso = 1)
        2- p = black (peso = 1)
        3- .text = #555 (peso = 10)
        4- etiqueta en el html: style="color: darkblue; (peso = 1000 - Estilo en línea)
        5- #offer = darkgreen !important (peso = 100)

    What is the final color, and why?
        El color final que se aplica es el 'darkgreen' porque al aplicar el '!important' esto ignora todos los demas estilos y aplica este estilo.