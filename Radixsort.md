**Radixsort** se utiliza para ordenar según el tamaño de los archivos
Este algoritmo de ordenamiento utiliza una lista auxiliar donde se irán guardando ciertos datos para ir acomodando la lista que le enviamos
* Comenzando la lista auxiliar se va a crear según la base que utilicemos, siendo decimal una lista de 0 a 9 siendo así 10 posiciones, octanal 0,7 siendo así 8 posiciones entre otras bases numéricas que podemos utilizar
* Radixsort ordena iniciando desde las unidades,decenas, centenas y así sucesivamente, iniciando acomodando los números según sean mayores o menores pero solo 1 numero, ya sean unidades luego decenas,etc.
* En la lista auxiliar es donde se irán guardando los datos cada vez que pase por una de las posiciones de los números(unidades,decenas,etc) luego de pasar por unidad o alguna de estas variables, la lista principal copia la lista auxiliar y la lista auxiliar se vacía poniendo 0 en ella
* Y así sucesivamente hasta que se que se llegue a la ultima posición del número mayor que haya en la lista
![](https://d18l82el6cdm1i.cloudfront.net/uploads/hrUDdYC7OH-countingsort.gif)