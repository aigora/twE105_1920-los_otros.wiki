### Desarollo de la partida una vez terminado el primer turno

Como ya se ha jugado la primera ficha en el tablero, ahora los jugadores juegan por turnos colocando piezas con numero igual al de uno de los margenes del tablero o robando piezas del pozo (si no pueden jugar).
```
do //este bucle contiene el desarrollo de la partida
	{
		do
		{
			switch(turno)
			{
				case 0: // turno del jugador 1
					jugadorlocal(fichas, fichasjugador1, tablero, &contadortableroderecha, &contadortableroizquierda, contadorpozo, &repeticion, &final);
					if(repeticion==0&&contadorpozo!=-1)
					{
						robarficha(fichasjugador1, pozo, &contadorpozo);
					}

					if(repeticion==1)
						ganador=1;
					break;
				case 1: // turno del jugador 2
					desarrollo(fichas, fichasjugador2, tablero, &contadortableroderecha, &contadortableroizquierda, &repeticion, &final, dificultad);
					if(repeticion==0&&contadorpozo!=-1)
					{
						robarficha(fichasjugador2, pozo, &contadorpozo);
					}

					if(repeticion==1)
						ganador=2;
					break;
				case 2: // turno del jugador 3
					desarrollo(fichas, fichasjugador3, tablero, &contadortableroderecha, &contadortableroizquierda, &repeticion, &final, dificultad);
					if(repeticion==0&&contadorpozo!=-1)
					{
						robarficha(fichasjugador3, pozo, &contadorpozo);
					}

					if(repeticion==1)
						ganador=3;
					break;
				case 3: // turno del jugador 4
					desarrollo(fichas, fichasjugador4, tablero, &contadortableroderecha, &contadortableroizquierda, &repeticion, &final, dificultad);
					if(repeticion==0&&contadorpozo!=-1)
					{
						robarficha(fichasjugador4, pozo, &contadorpozo);						
					}

					if(repeticion==1)
						ganador=4;
					break;
			}
		} while(repeticion==0&&contadorpozo!=-1);
		if(repeticion==0)
			final+=1;
		comprueba(fichasjugador1, fichasjugador2, fichasjugador3, fichasjugador4, &final, turno);
		repeticion=0;
		siguienteturno(jugadores, &turno);
		introducirfichero(jugadores, dificultad, turno, fichasjugador1, fichasjugador2, fichasjugador3, fichasjugador4, tablero, pozo, contadortableroderecha, contadortableroizquierda, contadorpozo, final, ganador);
		printf("\t\t\tTURNO DEL JUGADOR %i\n\n\n", turno+1);
		
	} while(final<3);

```

Más adelante se cubre la parte del elemento gráfico, en esta página esas lineas han sido quitadas para facilitar la lectura y explicación del programa.

Como se puede observar en el programa arriba, se hace uso de la funcion **siguienteturno** para pasar de jugador.

La verificación de la variable repetición se debe a la regla del dominó en la que si un jugador juega en su turno y todos los demás jugadores no pueden colocar ficha, de manera que dicho jugador juega tres veces de seguida en el tablero, entonces se atribuye victoria automática a dicho jugador.

En el turno del jugador 1 se llama la funcion **jugadorlocal** que permite al utilizador del programa introducir su jugada o en caso de no poder hacerlo robar una pieza del pozo (si todavía queda alguna, caso contrario simplesmente se pasa el turno).
```
case 0: // turno del jugador 1
	jugadorlocal(fichas, fichasjugador1, tablero, &contadortableroderecha, &contadortableroizquierda, contadorpozo, &repeticion, &final);
	if(repeticion==0&&contadorpozo!=-1)
	{
		robarficha(fichasjugador1, pozo, &contadorpozo);
	}

	if(repeticion==1)
		ganador=1;
	break;
```
Siendo que la funcion **jugadorlocal** hace uso de una otra funcion **analiza** para saber si la jugada escogida por el jugador es permitida y de la variable del programa _contadorpozo_ que representa cuantas fichas quedan en el pozo (para saber si se puede robar ficha).

Una vez selecionada una jugada posible, se llama **colocarderecha** o **colocarizquierda** dependiendo del lado del que se vaya a jugar la pieza.
```
void jugadorlocal(ficha fichas[], int fichasjugador1[], int tablero[], int *contadortableroderecha, int *contadortableroizquierda, int contadorpozo, int *repeticion, int *final)
{
	int i, eleccion, posibilidad=0, eleccionficha, eleccionlado;
	for(i=0; i<27; i++) // este bucle sirve para comprobar si puede poner alguna ficha
		analiza(fichas, fichasjugador1, tablero, contadortableroderecha, contadortableroizquierda, &posibilidad, i);
	do
	{
		printf("Opciones para este turno:\n");
		printf("1: Poner ficha\n");
		if(contadorpozo!=-1)
			printf("2: Robar ficha\n");
		if(contadorpozo==-1)
			printf("2: No puedo colocar\n");
		scanf("%i",&eleccion);
		if(posibilidad==0&&eleccion==1)
		{
			do
			{
				if(contadorpozo!=-1)
					printf("No puede poner ficha. Hay que robar\n");
				if(contadorpozo==-1)
					printf("No puede poner ficha. Hay que pasar.\n");
				scanf("%i",&eleccion);
			}while(eleccion!=2);
		}
	} while(eleccion<1||eleccion>2);
	posibilidad=0;
	switch(eleccion)
	{
		case 1: // en el caso de que se haya escojido poner ficha y se pueda poner
			printf("Escoja que ficha quiere poner (empieza por la ficha 1):\n");
			scanf("%i",&eleccionficha);
			analiza(fichas, fichasjugador1, tablero, contadortableroderecha, contadortableroizquierda, &posibilidad, eleccionficha-1);
			while(posibilidad==0)
			{
				printf("Esa ficha no se puede poner, escoja otra.\n");
				scanf("%i",&eleccionficha);
				analiza(fichas, fichasjugador1, tablero, contadortableroderecha, contadortableroizquierda, &posibilidad, eleccionficha-1);
			}
			if(posibilidad==1)
				colocarderecha(fichas, fichasjugador1, tablero, contadortableroderecha, eleccionficha-1);
			if(posibilidad==2)
				colocarizquierda(fichas, fichasjugador1, tablero, contadortableroizquierda, eleccionficha-1);
			if(posibilidad==3)
			{
				printf("¿Por que lado la quiere colocar?\n1: Derecha\n2: Izquierda\n");
				scanf("%i",&eleccionlado);
				if(eleccionlado==1)
					colocarderecha(fichas, fichasjugador1, tablero, contadortableroderecha, eleccionficha-1);
				if(eleccionlado==2)
					colocarizquierda(fichas, fichasjugador1, tablero, contadortableroizquierda, eleccionficha-1);
			}
			*repeticion=1;
			*final=0;
			break;
		case 2:
			*repeticion=0;
			break;
	}
}

```