### Condición de Parada

Para que el juego finalice se tiene que cumplir una de dos condiciones:
- que uno de los jugadores se quede sin piezas
- que se pase el turno 3 veces sin que nadie coloque ficha

Para ambas condiciones la variable _final_ toma valores dependendo del cumplimiento de estas
```
...
...

if(repeticion==0)
	final+=1;
comprueba(fichasjugador1, fichasjugador2, fichasjugador3, fichasjugador4, &final, turno);

} while(final<3);
printf("\n\n\t   ¡¡¡EL JUGADOR %i HA GANADO!!!\n", ganador);

```
Siendo que en el caso de que se pase turno 3 veces la variable _final_ toma el valor 3 y si la función **comprueba** detecta que un jugador no tiene piezas entonces _final_ toma el valor 4, terminando en los dos casos la partida, y dado que la variable _ganador_ tiene siempre como valor la posición del ultimo jugador que ha jugado, si se para el bucle (porque la condición de parada se cumple) se usa _ganador_ para imprimir en la consola que jugador ha ganado

```
void comprueba(int fichasjugador1[], int fichasjugador2[], int fichasjugador3[], int fichasjugador4[], int *final, int turno)
{
	int i, sinfichas=1;
	for(i=0; i<28; i++)
	{
		switch(turno) //este bucle sirve para comprobar que todos siguen teniendo fichas
		{
			case 0:
				if(fichasjugador1[i]!=0)
					sinfichas=0;
				break;
			case 1:
				if(fichasjugador2[i]!=0)
					sinfichas=0;
				break;
			case 2:
				if(fichasjugador3[i]!=0)
					sinfichas=0;
				break;
			case 3:
				if(fichasjugador4[i]!=0)
					sinfichas=0;
				break;
		}
	}
	if(sinfichas==1)
		*final=4;
}
```