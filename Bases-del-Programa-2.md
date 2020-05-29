### Inicio del juego

Una vez repartidas las fichas, según las reglas del dominó juega primero el jugador que tenga en su mano la pieza que suma más puntos (sumando sus dos números).

Para determinar el turno de jugada se emplea la función **fichaalta**, que busca la ficha más alta en juego, es decir, busca la que tiene asociada el número más alto
```

int fichaalta(int fichasjugador1[], int fichasjugador2[], int fichasjugador3[], int fichasjugador4[])
{
	int i, max=fichasjugador1[0];
	for(i=0; i<7; i++)
	{
		if(fichasjugador1[i]>max)
			max=fichasjugador1[i];
		if(fichasjugador2[i]>max)
			max=fichasjugador2[i];
		if(fichasjugador3[i]>max)
			max=fichasjugador3[i];
		if(fichasjugador4[i]>max)
			max=fichasjugador4[i];
	}
	return max; // la funcion devuelve cual es la ficha mas alta de entre todas las repartidas. Recordemos que no tener ficha se simboliza con el 0
}

```
y el número de la ficha es usado en la función **primerturno** para que el jugador que tiene la ficha más alta juegue primero (y juegue esa ficha)

```
int primerturno(int fichasjugador1[], int fichasjugador2[], int fichasjugador3[], int fichasjugador4[], int fichagrande)
{
	int i, turno;
	for(i=0; i<7; i++) // recorro una a una las casillas de los vectores que contienen a las fichas
	{
		if(fichasjugador1[i]==fichagrande) // si la casilla coincide con la ficha mas alta, le toca a ese jugador
			return 0; // el turno del jugador 1 lo simbolizo con el numero 0
		if(fichasjugador2[i]==fichagrande)
			return 1; // el turno del jugador 2 lo simbolizo con el numero 1
		if(fichasjugador3[i]==fichagrande)
			return 2; // el turno del jugador 3 lo simbolizo con el numero 2
		if(fichasjugador4[i]==fichagrande)
			return 3; // el turno del jugador 4 lo simbolizo con el numero 3
	}
}

```
Una vez localizado el jugador que tiene la ficha más alta, un bucle en la funcion principal **modomultijugador** trata de colocar la ficha en el tablero y quitarla de la mano del jugador que la tiene

```

// este bucle sirve para ejecutar el primer turno, el cual se realizara de forma automatica
// como ya sabemos quien empieza la partida, pone la ficha mas alta en el tablero y se la quita al jugador correspondiente
for(i=0; i<28; i++)
{
	if(fichasjugador1[i]==fichagrande)
	{
		tablero[27]=fichagrande; // coloca la ficha en el tablero
		fichasjugador1[i]=0; // le quita la ficha al jugador
	}
	if(fichasjugador2[i]==fichagrande)
	{
		tablero[27]=fichagrande;
		fichasjugador2[i]=0;
	}
	if(fichasjugador3[i]==fichagrande)
	{
		tablero[27]=fichagrande;
		fichasjugador3[i]=0;
	}
	if(fichasjugador4[i]==fichagrande)
	{
		tablero[27]=fichagrande;
		fichasjugador4[i]=0;
	}
}

for(i=0; i<7; i++)
{
	if(turno==0)
		if(fichasjugador1[i]==0)
			for(j=0; j<27-i;j++)
				fichasjugador1[i+j]=fichasjugador1[i+1+j];
	if(turno==1)
		if(fichasjugador2[i]==0)
			for(j=0; j<27-i;j++)
				fichasjugador2[i+j]=fichasjugador2[i+1+j];
	if(turno==2)
		if(fichasjugador3[i]==0)
			for(j=0; j<27-i;j++)
				fichasjugador3[i+j]=fichasjugador3[i+1+j];
	if(turno==3)
		if(fichasjugador4[i]==0)
			for(j=0; j<27-i;j++)
				fichasjugador4[i+j]=fichasjugador4[i+1+j];
}

```