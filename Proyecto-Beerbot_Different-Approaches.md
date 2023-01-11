# Proyecto Beerbot -
En esta página me dedicaré a hablar acerca de nuestro proyecto, Beerbot; y de nuestro camino para lograr materializarlo.

***

# Beerbot
Para nuestro proyecto, "Beerbot", de ahora en adelante, el proyecto; queremos crear un robot que sea capaz de servir bebidas en un vaso.

Es una idea divertida y atractiva para nosotros, lo que nos motiva a hacerlo de la mejor y más ambiciosa forma posible, aún así, hemos planteado desde la primera chispa de la idea que será un proyecto con el que empezaremos despacio y de forma humilde, planteando pequeños objetivos menos ambiciosos en comparación a todo lo que nos gustaría conseguir; y al ir logrando realizar estos objetivos, iremos añadiendo y modificando nuevas funciones.

Para llevar a cabo la idea que queremos conseguir, en un principio plantamos tener una base rectangular, sobre la que construiríamos dos estructuras: una que fuese capaz de levantar la botella e inclinarla para servir su contenido(utilizando un motor con un cilindro sin fin para levantarla, como en una impresora 3D; y un servo para inclinarla y poder servir); y otra capaz de sujetar un vaso, e inclinarlo cuando se está sirviendo la suso dicha bebida(también con un servo que lo permitiera girar).

---fotos???

Este primer planteamiento fue el primero que nos pareció algo que podíamos logar, ya que tenia sentido a la hora de poder construirlo; y resolvía todo lo que en un comienzo queríamos, que el líquido de la botella pasara al vaso de la mejor y más eficiente manera posible. Pero también planteaba muchos problemas bastante importantes a los que conseguíamos dar respuesta, pero no acabamos muy convencidos, como podían ser: ¿cómo conseguir que la botella no se cayera al inclinarla para servir? Frente a lo que pensábamos crear una cápsula para la misma, que también debería girar a la vez y sobre el mismo eje que la botella.

Esta, como ya digo, era una solución no muy mala, pero que nos complicaba muchísimo el diseño; y no nos permitiría tener la soltura que pretendíamos tener cuando pensamos esta idea, ya que una capsula para la botella debe estar hecha a medida, por lo que, por ejemplo, haría que solo funcionara para un tamaño de botella; y nosotros necesitábamos más.

Y con la idea en la cabeza y tratando de ver con que más opciones podíamos contar, apareció ante mi una bomba peristáltica, una bomba de líquidos que funciona de la siguiente manera: cuenta con un servo en su interior que gira haciendo presión en diferentes puntos sobre un tubo de plástico por el que pasa el líquido, lo que lo mueve en la dirección, la forma, y la velocidad que deseásemos, al controlarse a través del servo de su interior.

Usar esta bomba nos facilitaría enormemente la tarea que queremos conseguir, nos solucionaría gran parte de los problemas con los que íbamos a tener que lidiar, además de facilitar también el diseño del proyecto en general; e incluso abrirnos un nuevo abanico de opciones y posibilidades.

***

Escribo esto una semanas más tarde, habiendo avanzado ya con nuestro proyecto. Lo quiero escribir así para que se vea nuestro avance, las ideas que hemos ido teniendo, como hemos ido resolviendo los problemas...

El primer aspecto que quiero comentar es que nuestro enfoque hacia el proyecto ha cambiado. Anteriormente hablé de como una bomba peristáltica iba a ser capaz de facilitarnos todos los aspectos de nuestra idea, diseño, programación... pero en resumen, no fue así. Pensamos esto en un principio; y en teoría iba a ser algo alcanzable, sin embargo, al ir haciendo diseños e intentar cuadrar todo, nos encontramos con otra multitud de problemas, el primero, el diseño, ya que por ejemplo incorporar un tubo retráctil que entrase y saliese de la botella es algo que a día de hoy no hemos conseguido hacer.

Por esto, hemos vuelto a nuestras raíces, hemos vuelto al primer enfoque que le dimos, al que dándole más vueltas hemos conseguido hacer algo asequible para nosotros.

Nuestro nueva perspectiva consiste en simplemente dos servos, hemos eliminado el tercero, que haría que la botella se levantara; y esto lo compensamos con un nuevo diseño. Este diseño nos permite colocar la botella en un lugar algo más elevado; y que así, con un simple movimiento de giro, seamos capaces de servir el contenido de la misma.

Debemos cambiar también el método de sujeción de la propia botella, para que al girar no se acabe precipitando al vacío; y se mantenga en su lugar, para después volver a su posición inicial.

Fuera de eso, tanto el soporte como la manera de girar el vaso serían exactamente iguales.

Ahora bien, nos hemos dividido las tareas a realizar y yo haré más hincapié en las que se me han asignado, o al menos he participado activamente; ya que son con las que he tenido que aprender de manera práctica y enfrentarme a los diferentes problemas que han ido surgiendo.

### Soporte del vaso

La primera, el soporte del vaso. Esto supone crear "algo" que sea capaz de sujetar el vaso en una posición firme en un principio, pero que le otorgue cierta libertad para un segundo paso, tiene que ser capaz de girar sobre un eje para poderse inclinar. Me puse a hacer esta tarea antes de tener un vaso en concreto con el que fuéramos a realizar tanto las pruebas como la presentación, lo que me llevó a tener que cambiar parámetros de este diseño cuando lo adquirimos, lo cual es algo bastante liviano gracias a las restricciones de FreeCAD, que permite cambiar parámetros de este tipo de manera muy accesible y sencilla, aun ya teniendo la figura al completo.

<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/svaso1.PNG" alt="svaso1" width="1200"/>
</p>

Este fue mi primer modelo. Resuelve la problemática de contener el vaso, al contar con una estructura personalizada para nuestro modelo de vaso en concreto, que lo contiene hasta la mitad de su altura, lo que pensamos que será suficiente; y este soporte cuenta con un eje en la parte superior, lo que resuelve, junto con ese pequeño cilindro colocado en un extremo, donde colocaremos la corona del servo; el dilema de como sujetarlo a la vez que permitimos el giro.

No obstante, aunque este diseño cumpla con nuestros requerimientos, puede perfeccionarse.

El primer punto a cambiar se encuentra en ese cilindro lateral, que será donde esta figura se una con el propio servo. La manera en la que anclar la corona del servo a esta parte del modelo era incierta; y la resolvimos haciendo una foto a la corona, calcando su silueta en Inkscape, extruyendo este calcado en FreeCAD y recortando esta extrusión en ese cilindro lateral. Gracias a esto conseguimos tener una representación fiel a la realidad de la corona del servo hecha un hueco en la figura, en la que, por tanto, se puede introducir. Así logramos transmitir el movimiento, a falta de comprobarlo en la vida real, donde quizá nos acabe haciendo falta otro tipo de sujeción extra.

Otro aspecto a retocar fue el propio soporte del vaso, esa estructura en la que introducirlo. Esta primera estructura es algo muy grande, lo que lo hace lento y tedioso de imprimir en 3D; y con una nueva aproximación menos precisa, menos única para nuestro vaso en concreto; podría incluso funcionar correctamente con un vaso parecido. Esto lo resolví haciendo de este soporte un anillo, en lugar de la "maceta" que había antes. La función es exactamente la misma; y la cumple exactamente de la misma manera.

<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/svaso2.png" alt="svaso2" width="1200"/>
</p>

Esta parecía un gran modelo, pero una vez lo tuvimos todo impreso, las medidas no cuadraban, el vaso era demasiado grande para el diámetro del anillo; y los ejes sobre los que gira, demasiado finos para el peso del vaso, por lo que, con estos pequeños retoques, esperamos que funcione.
Después de varias versiones intermedias, acabe con esto:

<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/svaso3.png" alt="svaso3" width="1200"/>
</p>

En efecto, de esta manera funcionaba, pero no exactamente como queríamos, ya que al montar todo el mecanismo, la botella y el vaso no estaban alineados como pretendíamos que lo estuvieran; y además ahora sobraba diámetro del soporte, en si, del vaso.

Resolvimos ambas problemáticas con una idea que tenia en la recámara, un anillo interior al de la figura, en este caso con silicona, que redujera el diámetro a la vez que proporcionaba más sujeción al vaso de la que teníamos. Hice esto primero con un folio y una pistola de silicona, al ver que cumplía su función, diseñé un anillo auxiliar que colocarle a la pieza que ya tenía, que pudiera ir a la vez rellena de esta silicona.

<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/svaso4.png" alt="svaso4" width="1200"/>
</p>

## Impresión 3D

Otra de las tareas que se me encomendaron era el laminado e impresión 3D de todas las figuras que requiramos, ya que cuento con una de estas impresoras en mi hogar, lo que me abre muchas posibilidades en este aspecto, ya que, al contrario quizá que imprimiéndolo en otro lugar; cuento con total control sobre todos los aspectos, tanto de modelado como de impresión. La contraparte a esto es que también soy la persona que tiene que lidiar con todos los problemas que ocurran en este proceso, ya digo, tanto de laminación, con el programa para hacerlo.

Esta tarea, sinceramente, me ha forzado a enfrentarme a todas los problemas con los que me había topado al intentar alguna impresión en 3D; y que antes había podido evitar, de lo cual me alegro; ya que he aprendido muchísimo en cualquiera de estos aspectos.

Estos problemas los voy a dividir, para así poder hablar de ellos en conjunto; y como los he intentado resolver.

### Laminación e impresión

Lo primero a hacer para imprimir una pieza en 3D es el diseño, teniendo esa parte resuelta pasas al laminador.

El laminador es un programa cuya función es transformar un objeto diseñado en 3D en, como su propio nombre dice; láminas, láminas que se traducen en instrucciones que una impresora 3D puede leer y seguir. Estamos hablando del formato .gcode.

El laminador que he utilizado es uno de software libre, Cura.

<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/Captura-cura.PNG" alt="cura" width="1200"/>
</p>

El programa en si es muy intuitivo y fácil de manejar, con un simple vistazo se es capaz de reescalar el objeto, moverlo, girarlo... pero también; ya mirando mas en detalle, este programa es increíblemente customizable, para poder así adaptarse a cualquier impresora; cambiando parámetros para conseguir una impresión perfecta, parámetros que van desde la temperatura de la cama o el extrusor de la impresora, como a la retracción que debe hacer el extrusor cada vez que haya un movimiento en un eje determinado, como cambiar la velocidad de extrusión en determinadas capas.

Por supuesto que esta customización es maravillosa, pero requiere, o bien saber lo que estás haciendo, o bien prueba y error hasta conseguir una impresión de la calidad deseada.

Por comentar por encima mis ajustes y lo que he aprendido:
- Existen diferentes tipos de soportes sobre los que se imprimen las figuras, los cuales está muy bien conocer para ir cambiando según lo que el objeto requiera, hay algunos que ofrecen mas sujeción, a cambio, por supuesto de mas espacio y mas tiempo de impresión(lo que supone más material); y otros que son completamente opuestos, ofrecen poca sujeción, pero se imprimen mucho mas rápido y apenas ocupan espacio(menos material).

- Habilitar la retracción cuando hay un movimiento en el eje z es una muy buena idea, para evitar que se queden muchos pequeños hilos de filamento pegados al extrusor cuando se realiza un movimiento de este tipo.

- Para mi impresora en concreto, me fije en que en cada comienzo de la impresión, el extrusor, aún estando a la temperatura indicada, no imprimía desde el principio de la misma, el filamento tardaba en salir del extrusor, mientras la impresora avanzaba sin compasión en el recorrido del objeto, por lo que el comienzo no se realizaba, y esto lo he solucionado gracias también a los ajustes de Cura, en los que puedes configurar lo que desees que haga la impresora, tanto al principio como al final de la impresión. Configuré este apartado para que, al comienzo de la impresión el extrusor se moviera por el borde de la cama, haciendo una simple línea recta en ella, luego se levanta y comienza a imprimir la figura en si; y gracias a este pequeño ajuste, me aseguraba de que, aunque la línea no se hiciera bien, cuando llega a la parte que importa, la figura; tanto como el extrusor como el filamento están ya listos y funcionando a la perfección.

- Dado que lo importante es que la impresión sea lo más perfecta posible, es primordial adecuar los ajustes a tu impresora, existen muchos modelos, y cada vez más, y las pequeñas diferencias que hay entre ellas marcan realmente si el modelo se imprimirá bien o no. Esto hace que merezca mucho la pena conocer tu impresora. Aunque eso si, como dije antes, si estás entrando en este mundillo, no queda otra que hacerlo a base de prueba y error y con las ganas suficientes, para irla ajustando poco a poco y que tus impresiones acaben con una notable calidad. En mi experiencia, recomiendo a más no poder crear un perfil para tu impresora en el que guardar todos los ajustes. Esto ahorra muchísimas perdidas de tiempo y por ende, de material, con algo tan simple como configurar los límites de impresión de tu impresora(alto, largo, fondo), por ejemplo.


<p align="center">
<img src="https://github.com/benjapm/Mecatronica-2022-2023/blob/main/FreeCAD-dise%C3%B1o_3d/Im%C3%A1genes_wiki/Captura-cura-config.PNG" alt="curaconfig" width="1200"/>
</p>

### Impresora

Por si no ha quedado claro, me gustaría recalcar que el laminador se encarga de todas las instrucciones que maneja la impresora 3D mientras está imprimiendo cualquier cosa.

Por esto, la impresora en si misma tiene poco que configurar, lo único que hay que hacer; y hay que hacerlo bien o de lo contrario nada saldrá como tiene que salir, es calibrar la cama de la impresora con respecto al extrusor. Esto significa que debe estar todo a una altura uniforme, o de lo contrario las capas no se posicionarán como deben sobre la propia cama, ni por tanto unas sobre otras.

Esto se hace moviendo el extrusor por la cama, y asegurando que siempre haya el mismo espacio entre ambos, el equivalente a algo mas del grosor de un folio, yo utilizo una cartulina. Asegurando que se desliza entre los dos, pero oponiendo algo de resistencia en todos los puntos de la cama, está a la altura adecuada. Para ajustar la altura, la impresora cuenta con unos ejes en sus esquinas, que retienen un muelle, ajustando estos se ajusta la altura.

Además de esto, lo único que se puede hacer en la impresora es precalentarla, aunque al cargar un diseño está previamente concretada la temperatura, por lo que no es necesario precalentar, solo ahorra tiempo; y en mi caso, pongo un poco de laca en la cama de la impresora, gracias a la cual las figuras se adhieren mucho más a ella (lo vi en YouTube y efectivamente funciona).