**Bubblesort** se utilizo para ordenar segun las fechas, este algoritmo de ordenamiento va comprobando nodo con el nodo.siguiente, si nodo es mayor intercambia el dato del nodo con nodo.siguiente a través de un swap de datos, todo esto dentro de un ciclo que mientras haya cambios sigue entrando y cuando no haya ningun tipo de cambio no entra al while y devuelve la lista totalmente ordenada de menor a mayor.
* Cabe recalcar que si el nodo no es mayor que el nodo.siguiente solamente se adelantan las posiciones sin cambiar ningún dato, y cuando se cambia un dato igual se adelantan las posiciones de los nodos siendo así Nodo=nodo.siguiente y nodo.siguiente=nodo.siguiente.siguiente

* para un mejor entendimiento del ordenamiento bubbleort esta este gif
![](https://upload.wikimedia.org/wikipedia/commons/0/06/Bubble-sort.gif)

* En el caso de usar listas enlazadas el final del ciclo donde se ordena y se reciben cuantos cambios hubo, sera que el nodo.siguiente sea null, de esta manera no entrara al ciclo que se encarga de los swaps para que no tire el error del Null.Point que significa que uno de los datos es null y no se puede operar