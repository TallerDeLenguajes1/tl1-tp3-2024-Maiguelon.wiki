### Explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una? 

La memoria estática es memoria que se reserva de forma fija teniendo en cuenta el tamaño de los elementos especificados y su cantidad. Por ejemplo, si declaro un array de 6 enteros, automáticamente se reserva memoria equivalente a 6 enteros para ese array. Las características distintivas de esta reserva es que es fija como mencioné, no se pude cambiar. 

La memoria dinámica reserva una cantidad de memoria definida por el usuario, que utiliza unidades de memoria definidas para ello. 

Cuando conozco la cantidad de elementos con los que voy a trabajar, puedo permitirme declarar todo con memoria estática. De otro modo, debo hacerlo con memoria dinámica. También, en los casos de strings, debo hacerlo con memoria dinámica, al menos en c. 