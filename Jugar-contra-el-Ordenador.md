Para jugar contra CPUs, al iniciar el programa se introduce la dificultad que se desea, sea Fácil (para que los jugadores hagan jugadas menos estratégicas) o Difícil (para que jueguen a un nivel más avanzado)

la jugada del CPU se hace mediante la función **desarrollo** con el argumento _dificultad_
```
void desarrollo(ficha fichas[], int jugador[], int tablero[], int *contadortableroderecha, int *contadortableroizquierda, int *repeticion, int *final, int dificultad);
```


### Modo Fácil
La variable _dificultad_ tiene valor 1

El CPU va a jugar la primera pieza que pueda, para ello compara los números de cada pieza del jugador con los números de las fichas en los extremos del tablero.

La comparación se repite porque para representar una ficha girada (cambiar _numero1_ y _numero2_) se cambia el signo al número de la pieza, o sea, la pieza 3 y la pieza -3 tienen los mismos números pero cambiados de atributo 

Se hace uso de la variable _repetición_ para asegurar de que solo se haga una jugada, siendo que el bucle **for** hace la jugada y vuelve a ordenar el vector de las fichas del jugador una vez colocada la pieza

```
for(i=0; i<27; i++)
		{
			if((tablero[*contadortableroizquierda]>0)&&(tablero[*contadortableroderecha]>0)) // si los numeros asociados a ambas fichas son positivos...
			{
				if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]].numero1==fichas[jugador[i]].numero2)&&(*repeticion==0)) // Aqui se ve como la jugada se da cuando se cumplen las condiciones y repeticion = 0, por lo que solo juega una vez
				{
					tablero[*contadortableroizquierda-1]=jugador[i];
					jugador[i]=0;
					*contadortableroizquierda-=1;
					*repeticion=1;       // al haber hecho la jugada se cambia el valor a repeticion
					for(j=0; j<27-i;j++)
						jugador[i+j]=jugador[i+1+j];
				}
				else if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]].numero2==fichas[jugador[i]].numero1)&&(*repeticion==0))
				{
					tablero[*contadortableroderecha+1]=jugador[i];
					jugador[i]=0;
					*contadortableroderecha+=1;
					*repeticion=1;
					for(j=0; j<27-i;j++)
						jugador[i+j]=jugador[i+1+j];
				}
				else if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]].numero2==fichas[jugador[i]].numero2)&&(*repeticion==0))
				{
					tablero[*contadortableroderecha+1]=jugador[i]*(-1);
					jugador[i]=0;
					*contadortableroderecha+=1;
					*repeticion=1;
					for(j=0; j<27-i;j++)
						jugador[i+j]=jugador[i+1+j];
				}
				else if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]].numero1==fichas[jugador[i]].numero1)&&(*repeticion==0))
				{
					tablero[*contadortableroizquierda-1]=jugador[i]*(-1);
					jugador[i]=0;
					*contadortableroizquierda-=1;
					*repeticion=1;
					for(j=0; j<27-i;j++)
						jugador[i+j]=jugador[i+1+j];
				}
			}
			if() // en el caso de que el primero sea positivo y el segundo negativo...
			{
				/* Lo que se cambia es cada numero de la pieza que se compara
				para jugarla en la orientación correcta
				*/
			}
			if() // en el caso de que el primero sea negativo y el segundo positivo...
			{
				/* Lo que se cambia son los numeros de las fichas del tablero que se comparan
				para jugarla con el numero que de verdad está en el exterior, dado que la ficha está girada
				*/
			}
			if() // si los numeros asociados a ambas fichas son negativos...
			{
				/* Se hace ambos cambios a la vez para comparar correctamente
				 si las piezas son jugables y permitir hacer la jugada de forma correcta
				*/
			}
		}
```
### Modo Difícil

La parte de la función **desarrollo** para dificultad Difícil tiene una estructura distinta debido a que es la integración de un programa hecho por separado
```
if(dificultad==2) // se ejecuta el modo dificil
	{
		jugada=mododificil(fichas, jugador, tablero, contadortableroderecha, contadortableroizquierda);
		if(jugada.numero2==-1)
			*repeticion=0;
		else
		{
			if(jugada.numero2==1)
				colocarizquierda(fichas, jugador, tablero, contadortableroizquierda, jugada.numero1);
			 else if(jugada.numero2==2)
			 	colocarderecha(fichas, jugador, tablero, contadortableroderecha, jugada.numero1);
			*repeticion=1;
		}
	}
	if(*repeticion==1) // en el caso de poner ficha
		*final=0; // la variable final vale 0
```
Se usa las funciones **colocarderecha** y **colocarizquierda** del jugador local debido a que el programa usa la funcion **mododificil** para determinar cual es la jugada más inteligente y devuelve un objeto de tipo ficha cuyos atributos _numero1_ y _numero2_ significan respectivamente la posicion (dentro de la mano del jugador) de la ficha que se va a jugar y el lado (1 o 2 para derecha o izquierda) del que se va a jugar la pieza

```
ficha mododificil(ficha fichas[], int jugador[], int tablero[], int *contadortableroderecha, int *contadortableroizquierda);
```
la función **mododificil** funciona de la siguiente forma: 

```
ficha mododificil(ficha fichas[], int jugador[], int tablero[], int *contadortableroderecha, int *contadortableroizquierda)
{
	int prioridades[14]; // en este vector me guardo las posiciones de las fichas por orden de prioridad para ser jugadas
	int lado_de_la_jugada[14]={0}; // en este me voy a guardar de que lado se juega esa pieza
	int lado, derecha=2, izquierda=1;
	int jugabilidad_derecha, jugabilidad_izquierda;
	int valor_alto, i=0;;
	int numero_pieza=7, numero_tablero=7;
	int posicion, mejorpieza=-1;
	ficha respuesta;

	for(i=0; i<14; i++) // relleno el vector de -1 como valor neutro (que no puede ser malinterpretado)
		prioridades[i]=-1;

	// Setup inicial
	// empiezo el bucle
	for(i=0; i<27; i++) // el bucle recorre toda la mano del jugador hasta su cantidad maxima posible
	{
		jugabilidad_derecha=0;
		jugabilidad_izquierda=0;
		lado=0;
		if(tablero[*contadortableroderecha]>0) // se compara los numeros de la ficha con el tablero
		{
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]].numero2==fichas[jugador[i]].numero1))
				jugabilidad_derecha+=1;
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]].numero2==fichas[jugador[i]].numero2))
				jugabilidad_derecha+=2;
		}
		if(tablero[*contadortableroderecha]<0)
		{
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]*(-1)].numero1==fichas[jugador[i]].numero1))
				jugabilidad_derecha+=1;
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroderecha]*(-1)].numero1==fichas[jugador[i]].numero2))
				jugabilidad_derecha+=2;
		}
		if(tablero[*contadortableroizquierda]>0)
		{
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]].numero1==fichas[jugador[i]].numero1))
				jugabilidad_izquierda+=1;
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]].numero1==fichas[jugador[i]].numero2))
				jugabilidad_izquierda+=2;
		}
		if(tablero[*contadortableroizquierda]<0)
		{
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]*(-1)].numero2==fichas[jugador[i]].numero1))
				jugabilidad_izquierda+=1;
			if((jugador[i]>0)&&(fichas[tablero[*contadortableroizquierda]*(-1)].numero2==fichas[jugador[i]].numero2))
				jugabilidad_izquierda+=2;
		}
		// termina la verificación de jugabilidad

		// La adición de valores a las variables de jugabilidad me permite saber si puedo jugar el
		// numero 1, 2 o ambos (tomando el valor 1+2 = 3)

		// paso a verificar prioridad
		if(jugabilidad_derecha!=0||jugabilidad_izquierda!=0) // si ambos son 0, no es jugable y no tenemos que mirar prioridades
		{
			if(jugabilidad_derecha==0) // solo se puede colocar por la izquierda
			{
    			lado=izquierda;
    			if(jugabilidad_izquierda==1 || jugabilidad_izquierda==3)
    			{
    				numero_pieza=fichas[jugador[i]].numero2;
    				numero_tablero=fichas[jugador[i]].numero1;
				}
    			if(jugabilidad_izquierda==2)
    			{
    				numero_pieza=fichas[jugador[i]].numero1;
    				numero_tablero=fichas[jugador[i]].numero2;
				}
			}
			if(jugabilidad_izquierda==0) // solo se puede colocar por la derecha
			{
    			lado=derecha;
    			if(jugabilidad_derecha==1 || jugabilidad_derecha==3)
    			{
    				numero_pieza=fichas[jugador[i]].numero2;
    				numero_tablero=fichas[jugador[i]].numero1;
				}
				if(jugabilidad_derecha==2)
				{
    				numero_pieza=fichas[jugador[i]].numero1;
    				numero_tablero=fichas[jugador[i]].numero2;
				}
			}
			if(jugabilidad_derecha==jugabilidad_izquierda) // si ambas jugabilidades son iguales, la coloco a la derecha
			{
				lado=derecha;
				if(jugabilidad_derecha==1 || jugabilidad_derecha==3)
    			{
    				numero_pieza=fichas[jugador[i]].numero2;
    				numero_tablero=fichas[jugador[i]].numero1;
				}
				if(jugabilidad_derecha==2)
				{
    				numero_pieza=fichas[jugador[i]].numero1;
    				numero_tablero=fichas[jugador[i]].numero2;
				}
			}
			if(jugabilidad_derecha==3 && (jugabilidad_izquierda==1 || jugabilidad_izquierda==2))
			{
				lado=derecha;
				numero_pieza=fichas[jugador[i]].numero1; // al ser doble miro el numero de la izquierda
				numero_tablero=fichas[jugador[i]].numero1;
			}
			if(jugabilidad_izquierda==3 && (jugabilidad_derecha==1 || jugabilidad_derecha==2))
			{
				lado=izquierda;
				numero_pieza=fichas[jugador[i]].numero1; // al ser doble miro el numero de la izquierda
				numero_tablero=fichas[jugador[i]].numero1;
			}
			if(jugabilidad_derecha==2 && jugabilidad_izquierda==1) // para la explicación de esta parte subiré un documento, para no llenar el codigo más
			{
				valor_alto=comparador(fichas[jugador[i]].numero1, fichas[jugador[i]].numero2, fichas, jugador, tablero);
				if(valor_alto==1)
				{
					lado=izquierda;
					numero_pieza=fichas[jugador[i]].numero2;
					numero_tablero=fichas[jugador[i]].numero1;
				}
				else
				{
					lado=derecha;
					numero_pieza=fichas[jugador[i]].numero1;
					numero_tablero=fichas[jugador[i]].numero2;
				}
			}
			if(jugabilidad_derecha==1 && jugabilidad_izquierda==2)
			{
				valor_alto=comparador(fichas[jugador[i]].numero1, fichas[jugador[i]].numero2, fichas, jugador, tablero);
				if(valor_alto==1)
				{
					lado=derecha;
					numero_pieza=fichas[jugador[i]].numero2;
					numero_tablero=fichas[jugador[i]].numero1;
				}
				else
				{
					lado=izquierda;
					numero_pieza=fichas[jugador[i]].numero1;
					numero_tablero=fichas[jugador[i]].numero2;
				}
			}
			posicion=(buscador_prioridad(numero_pieza, fichas, jugador, tablero)+buscador_prioridad(numero_tablero, fichas, jugador, tablero));
			prioridades[posicion]=i;
			lado_de_la_jugada[posicion]=lado;
		}
	}
	for(i=0; i<14; i++) // al final del bucle, voy a saber la posicion de la pieza que tenga más prioridad
		if(prioridades[i]!=-1)
			mejorpieza=i;
	if(mejorpieza!=-1)
	{
		respuesta.numero1=prioridades[mejorpieza];
		respuesta.numero2=lado_de_la_jugada[mejorpieza];
	}
	else
	{
		respuesta.numero1=-1;
		respuesta.numero2=-1;
	}
	return respuesta;
}
```
Esta funcion ordena las piezas en un vector por orden de prioridad para ser jugadas (escogiendo la más alta posible en el caso de que pueda jugar). La decision de como jugar cada ficha (para medir la prioridad de esa jugada) se hace mediante una comparación de los valores de _jugabilidad_derecha_ y _jugabilidad_izquierda_ (hay un documento explicando como se define la jugada dependiendo de los respectivos valores)

[Combinaciones](https://github.com/aigora/twE105_1920-los_otros/master/Distintas combinaciones.pdf)

Una vez definida la jugada (usando la función **comparador** para los casos documentados en el enlace) se hace uso de la función **buscador_prioridad** con los dos numeros que definen la prioridad de una jugada (el numero que se queda de fuera, intentando cerrar el tablero a los demás, y el numero del tablero al que se tapa, para que el jugador no se quede sin oportunidad de jugar)

```
int buscador_prioridad(int numero,ficha fichas[], int fichasjugador[], int tablero[]);
int comparador(int numero_1, int numero_2,ficha fichas[], int fichasjugador[], int tablero[]);
```

La prioridad de los numeros mencionados viene dada por el numero de veces que han aparecido en juego y en la mano del jugador, así que dado que queremos jugar fichas con numeros de los que queden poco, se considera la prioridad el numero de veces totales que aparece ese numero (hasta un maximo de 7 contando con la mano del jugador) sumado al otro (para que se analicen las prioridades de _numero_pieza_ y _numero_tablero_ y el máximo total sea 14 (7 repeticiones de un mismo numero más 7 del otro))

```
int buscador_prioridad(int numero, ficha fichas[], int jugador[], int tablero[]) // esta funcon busca las veces que un numero ha sido jugado, su prioridad
{
	int prioridad=0, i;
	for(i=0; i<27; i++) // este bucle sirve para comprobar cuantas veces un numero aparece en el tablero o en la mano del jugador
		if(fichas[tablero[i]].numero1==numero||fichas[tablero[i]].numero2==numero||fichas[jugador[i]].numero1==numero||fichas[jugador[i]].numero2==numero)
			prioridad+=1;
	return prioridad;
}
```
Después de que se analice la prioridad de cada jugada (en un bucle **for**), coloca el numero de la pieza en un vector _prioridades_ y su lado en que se juega en otro _lado_de_la_jugada_