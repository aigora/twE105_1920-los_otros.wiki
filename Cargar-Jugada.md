###Uso de ficheros
La función **modomultijugador** se inicializa con un conjunto de parametros (el numero de jugadores y la dificultad) que son introducidos en el menu para empezar una nueva partida. No obstante, si se quiere continuar donde se ha dejado la ultima partida se puede usar el fichero partida.txt para cargar los valores de una partida dejada a medio mediante el siguiente trozo de código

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
Aqui en lugar de usar las funciones documentadas en "Bases del Programa" y "Bases del Programa 2" el programa saca valores ordenados del fichero y los guarda como el estado de la partida en el momento de cierre, empezando directamente la fase de desarollo de la partida documentada en "Bases del Programa 3"