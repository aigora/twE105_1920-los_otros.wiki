### Conceptos centrales del funcionamiento del Programa - Creación y uso de fichas

En el programa, para que el tablero, el pozo y los jugadores tengan piezas, en lugar de crear objetos para cada ficha individual lo que se hizo fue crear un vector de tipo **ficha**
```

ficha fichas[29];

```
que va a contener a todas las fichas del juego (28) más un objeto auxiliar del programa. Esto nos permite crear el programa de modo a que las fichas de los jugadores son números que indican la posición del objeto correspondiente en el vector **fichas**, permitiendo el uso de vectores de tipo entero.
```

int fichasjugador1[28]={0}; // vector donde voy a almacenar las fichas del jugador 1
int fichasjugador2[28]={0}; // vector donde voy a almacenar las fichas del jugador 2
int fichasjugador3[28]={0}; // vector donde voy a almacenar las fichas del jugador 3
int fichasjugador4[28]={0}; // vector donde voy a almacenar las fichas del jugador 4
int tablero[55]={0}; // vector donde voy a ir almacenando las fichas ya jugadas
int pozo[28]={0}; // este vector contrendra las fichas que no se hayan repartido al principio de la partida

```
Aqui puede parecer raro que un el vector **tablero** hecho para contener los números de 28 piezas totales tenga de tamaño 55, esto permite que en el vector se guarde las posiciones de las piezas sin tener que cambiar el orden cada vez que se juega a la izquierda (dado que habría que mover todo una posicion para que la ficha jugada quedara la primera a la izquierda). Su principal utilidad es que, a la hora de mostrar las fichas por pantalla en el elemento gráfico, ocupen siempre la misma posición en la pantalla.

Una vez creadas las fichas en el vector, un bucle las reparte entre el número de jugadores de la partida y el pozo:
```

srand(time(NULL));
		for(i=0; i<28; i++)
		{
			do
			{
				igual=0;
				aleatorio=1+(rand()%28); // genero valores aleaorios entre 1 y 28
				for(j=0; j<i; j++)
				{
					if(aleatorio==valores[j])
						igual=1;
				}
			}while(igual==1); // si un numero se repite, se genero otro
			valores[i]=aleatorio;
		}
``` 
Se generan valores de 1 a 28 en un orden aleatorio y sin repetición, guardándolos para repartir entrelos jugadores en el bucle siguiente

```

		// este bucle sirve para repatir las fichas entre el numero indicado de jugadores usando el vector "valores"
		// asocio 7 numeros consecutivos a cada jugador, es decir, los 7 primeros al jugador 1, del 8 al 15 al jugador 2 y asi sucesivamente
		for(i=0; i<7; i++)
		{
			fichasjugador1[i]=valores[i];
			fichasjugador2[i]=valores[i+7];
			fichasjugador3[i]=valores[i+14];
			fichasjugador4[i]=valores[i+21];
			if(jugadores==2)
			{
				for(j=0; j<14; j++)
					pozo[j]=valores[j+14];
				fichasjugador3[i]=0;
				fichasjugador4[i]=0;
				contadorpozo=13;
			}
			if(jugadores==3)
			{
				pozo[i]=valores[i+21];
				fichasjugador4[i]=0;
				contadorpozo=6;
			}

```