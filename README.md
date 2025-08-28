Explicacion del codigo de la calculadora

Primeramente baje el archivo del GitHub del docente como base de la calculadora, la practica en si era ordenar en base al uso de sync y defer lo que lo hice en el index.html

El Loader.js lo comente porque basicamenten no hacia nada, solo simulaba una carga, la calculadora y la app (js) lo hice como defer porque estas tenian la programacion neta de la
calculadora, los otros dos archivos como ui y validador (js) como sync porque estas daban inicio al documentByID del resultado y hacia una pequenia validacion en esta, por lo que
netamente se veia en el html

Con eso ya funcionaba correctamente la calculadora, pero el reto era ponerle creatividad a mi calculadora

Yo me base en el modelo de una calculadora CASIO FX-991, entonces empece a poner atributos a mis clases en un archivo styles.css

Body.- En esta solamente puso el fondo y el tipo de letra que tendria
app.- Aqui me enfoque en la carcasa de la calculadora CASIO por lo que lo hice ploma y un poco grandecito para que entre el resultado, los inputs y el select
button.- le puso un fondo naranja y letra de color negra, para despues darle tamanio tanto a la letra como al boton.
select/input.- como basicamente son botones iguales en una calculadora, tienen los mismos atributos solamente cambia en el widht con uno de 85% y el otro 50%.
result.- Primero reposicione el id=resultado en el index.html para que se viera antes de los inputs y despues solo le di un color verde y letras negras y que se ajuste a un tamanio de
85% en widht y 40px el height.
