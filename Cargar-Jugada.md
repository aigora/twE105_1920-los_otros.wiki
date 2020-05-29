### Lectura de Ficheros

La función **modomultijugador** se inicializa con un conjunto de parametros (el número de jugadores y la dificultad) que son introducidos en el menu para empezar una nueva partida. No obstante, si se quiere continuar donde se ha dejado la última partida se puede usar el fichero partida.txt para cargar los valores de una partida dejada a medias mediante el siguiente trozo de código

```
if(cargar==2)
	{
		txt=fopen("partida.txt", "r");
		if(txt==NULL)
			printf("Error al abrir el archivo.\n");
		else
		{
			while(fscanf(txt, "%i", &jugadores)!=EOF)
			{
				cargarpartida[i]=jugadores;
				i++;
			}
		}
		fclose(txt);
		i=0;
		for(i=0; i<203; i++)
		{
			if(i==0)
				jugadores=cargarpartida[i];
			if(i==1)
				dificultad=cargarpartida[i];
			if(i==2)
				turno=cargarpartida[i];
			if((i>=3)&&(i<=30))
				fichasjugador1[i-3]=cargarpartida[i];
			if((i>=31)&&(i<=58))
				fichasjugador2[i-31]=cargarpartida[i];
			if((i>=59)&&(i<=86))
				fichasjugador3[i-59]=cargarpartida[i];
			if((i>=87)&&(i<=114))
				fichasjugador4[i-87]=cargarpartida[i];
			if((i>=115)&&(i<=169))
				tablero[i-115]=cargarpartida[i];
			if((i>=170)&&(i<=197))
				pozo[i-170]=cargarpartida[i];
			if(i==198)
				contadortableroderecha=cargarpartida[i];
			if(i==199)
				contadortableroizquierda=cargarpartida[i];
			if(i==200)
				contadorpozo=cargarpartida[i];
			if(i==201)
				final=cargarpartida[i];
			if(i==202)
				ganador=cargarpartida[i];
		}
```
Aqui en lugar de usar las funciones documentadas en "Bases del Programa" y "Bases del Programa 2" el programa saca valores ordenados del fichero y los guarda como el estado de la partida en el momento de cierre, empezando directamente la fase de desarrollo de la partida documentada en "Bases del Programa 3"

### Escritura de Ficheros

A cada turno del juego una funcion escribe los valores de las distintas variables de control en un fichero para que si se da el caso de que la partida es interrumpida se pueda volver a cargar, mediante el uso de la función "introducirfichero"
```
void introducirfichero(int jugadores, int dificultad, int turno, int fichasjugador1[], int fichasjugador2[], int fichasjugador3[], int fichasjugador4[], int tablero[], int pozo[], int contadortableroderecha, int contadortableroizquierda, int contadorpozo, int final, int ganador);
```

Esta función guarda los valores de las variables de control de la partida en posiciones conocidas para que el codigo de la sección de arriba pueda leerlos y cargar una partida

```
void introducirfichero(int jugadores, int dificultad, int turno, int fichasjugador1[], int fichasjugador2[], int fichasjugador3[], int fichasjugador4[], int tablero[], int pozo[], int contadortableroderecha, int contadortableroizquierda, int contadorpozo, int final, int ganador)
{
	FILE *txt;
	int i;
	txt=fopen("partida.txt", "w");
	if(txt==NULL)
		printf("Error al abrir el archivo.\n");
	else
	{
		fprintf(txt, "%i\n", jugadores);
		fprintf(txt, "%i\n", dificultad);
		fprintf(txt, "%i\n", turno);
		for(i=0; i<28; i++)
			fprintf(txt, "%i ", fichasjugador1[i]);
		fprintf(txt, "\n");
		for(i=0; i<28; i++)
			fprintf(txt, "%i ", fichasjugador2[i]);
		fprintf(txt, "\n");
		for(i=0; i<28; i++)
			fprintf(txt, "%i ", fichasjugador3[i]);
		fprintf(txt, "\n");
		for(i=0; i<28; i++)
			fprintf(txt, "%i ", fichasjugador4[i]);
		fprintf(txt, "\n");
		for(i=0; i<55; i++)
			fprintf(txt, "%i ", tablero[i]);
		fprintf(txt, "\n");
		for(i=0; i<28; i++)
			fprintf(txt, "%i ", pozo[i]);
		fprintf(txt, "\n%i\n", contadortableroderecha);
		fprintf(txt, "%i\n", contadortableroizquierda);
		fprintf(txt, "%i\n", contadorpozo);
		fprintf(txt, "%i\n", final);
		fprintf(txt, "%i\n", ganador);
	}
	fclose(txt);
}
```