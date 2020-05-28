### Desarollo de la partida una vez terminado el primer turno

Como ya se ha jugado la primera ficha en el tablero, ahora los jugadores juegan por turnos colocando piezas con numero igual al de uno de los margenes del tablero o robando piezas del pozo (si no pueden jugar)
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

Más adelante se cubre la parte del elemento gráfico, en esta página esas lineas han sido quitadas para facilitar la lectra y explicación del programa.

Como se puede observar en el programa arriba, se hace uso de la funcion **siguienteturno** para pasar de jugador.

La verificación de la variable repetición se debe a la regla del dominó en la que si un jugador juega en su turno y todos los demás jugadores no pueden colocar ficha, de manera que dicho jugador juega tres veces de seguida en el tablero, entonces se atribuye victoria automática a dicho jugador