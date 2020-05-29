### Desarrollo de la partida una vez terminado el primer turno

Como ya se ha jugado la primera ficha en el tablero, ahora los jugadores juegan por turnos colocando piezas con número igual al de uno de los márgenes del tablero o robando piezas del pozo (si no pueden jugar).
```
do //este bucle contiene el desarrollo de la partida
	{
		do
		{
			switch(turno)
			{
				case 0: // turno del jugador 1

					//AQUI VA LA PARTE DEL JUGADOR LOCAL, LA QUITO PARA FACILIDAD DE LECTURA Y EXPLICACIÓN


&contadortableroizquierda, contadorpozo, &repeticion, &final);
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

Como se puede observar en el programa de arriba, se hace uso de la funcion **siguienteturno** para pasar de jugador.

La verificación de la variable _repeticion_ se debe a la regla del dominó en la que si un jugador juega en su turno y todos los demás jugadores no pueden colocar ficha, de manera que se pasa el turno tres veces y nadie puede colocar en el tablero, entonces se atribuye victoria automática al ultimo jugador que ha colocado. Por tanto, si un jugador no ha puesto ficha, el final de la partida está mas cerca.

En el turno del jugador 1 se permite al utilizador del programa introducir su jugada o en caso de no poder hacerlo robar una pieza del pozo (si todavía queda alguna, caso contrario simplesmente se pasa el turno).

Siendo que la parte del jugador local (removida para fácil lectura) hace uso de una otra funcion **analiza** para saber si la jugada escogida por el jugador es permitida y de la variable del programa _contadorpozo_ que representa cuantas fichas quedan en el pozo (para saber si se puede robar ficha).

Una vez selecionada una jugada posible, se llama **colocarderecha** o **colocarizquierda** dependiendo del lado del que se vaya a jugar la pieza. (en esta siguiente parte se mantiene la parte de funciones gráficas para no romper demasiado la estructura del programa)
```
case 0: // turno del jugador 1
	eleccion=0;
	posibilidad=0;
	eleccionficha=0;
	eleccionlado=0;
	numerofichas=0;
	for(i=0; i<28; i++)
        	{
                	analiza(fichas, fichasjugador1, tablero, &contadortableroderecha, &contadortableroizquierda, &posibilidad, i);
                        if(fichasjugador1[i]!=0)
                            numerofichas+=1;
                    }
                    if(contadorpozo!=-1)
                        opcionlocal=SDL_LoadBMP("Poner-Robar.bmp");
                    if(contadorpozo==-1)
                        opcionlocal=SDL_LoadBMP("Poner-Pasar.bmp");
                    destlocal.x=750;
                    destlocal.y=0;
                    destlocal.w=opcionlocal->w;
                    destlocal.h=opcionlocal->h;
                    SDL_BlitSurface(opcionlocal,NULL,windowSurface,&destlocal);
                    do
                    {
                        running = true;
                        while(running)
                        {
                            SDL_UpdateWindowSurface(window);
                            start = SDL_GetTicks();
                            while(SDL_PollEvent(&windowEvent))
                            {
                                switch(windowEvent.type)
                                {
                                    case SDL_QUIT:
                                        running = false;
                                        break;
                                    case SDL_MOUSEBUTTONDOWN:
                                        x = windowEvent.button.x;
                                        y = windowEvent.button.y;
                                        if(x>=760&&x<=890&&y>=243&&y<=290)
                                            eleccion=1;
                                        if(x>=760&&x<=890&&y>=459&&y<=506)
                                            eleccion=2;
                                        running = false;
                                        break;
                                }
                            }
                        }
                    } while((posibilidad==0&&eleccion==1)||(eleccion==0));
                    posibilidad=0;
                    opcionlocal=SDL_LoadBMP("negro.bmp");
                    SDL_BlitSurface(opcionlocal,NULL,windowSurface,&destlocal);
                    switch(eleccion)
                    {
                        case 1: // en el caso de que se haya escojido poner ficha y se pueda poner
                            running = true;
                            while(running)
                            {
                                SDL_UpdateWindowSurface(window);
                                start = SDL_GetTicks();
                                while(SDL_PollEvent(&windowEvent))
                                {
                                    switch(windowEvent.type)
                                    {
                                        case SDL_QUIT:
                                            running = false;
                                            break;
                                        case SDL_MOUSEBUTTONDOWN:
                                            x = windowEvent.button.x;
                                            y = windowEvent.button.y;
                                            for(i=0; i<numerofichas; i++)
                                            {
                                                if(jugadores==4)
                                                {
                                                    if(x>=248+37*i&&x<=281+37*i&&y>=658&&y<=723)
                                                        eleccionficha=i+1;
                                                }
                                                if(jugadores==3)
                                                {
                                                    if(x>=220+36*i&&x<=253+36*i&&y>=658&&y<=723)
                                                        eleccionficha=i+1;
                                                }
                                                if(jugadores==2)
                                                {
                                                    if(x>=167+36*i&&x<=200+36*i&&y>=658&&y<=723)
                                                        eleccionficha=i+1;
                                                }
                                            }
                                            analiza(fichas, fichasjugador1, tablero, &contadortableroderecha, &contadortableroizquierda, &posibilidad, eleccionficha-1);
                                            if(posibilidad==0)
                                                posibilidad=0;
                                            else
                                                running = false;
                                            break;
                                    }
                                }
                            }
                            if(posibilidad==1)
                                colocarderecha(fichas, fichasjugador1, tablero, &contadortableroderecha, eleccionficha-1);
                            if(posibilidad==2)
                                colocarizquierda(fichas, fichasjugador1, tablero, &contadortableroizquierda, eleccionficha-1);
                            if(posibilidad==3)
                            {
                                opcionlocal=SDL_LoadBMP("Izq-Dcha.bmp");
                                SDL_BlitSurface(opcionlocal,NULL,windowSurface,&destlocal);
                                do
                                {
                                    running = true;
                                    while(running)
                                    {
                                        SDL_UpdateWindowSurface(window);
                                        start = SDL_GetTicks();
                                        while(SDL_PollEvent(&windowEvent))
                                        {
                                            switch(windowEvent.type)
                                            {
                                                case SDL_QUIT:
                                                    running = false;
                                                    break;
                                                case SDL_MOUSEBUTTONDOWN:
                                                    x = windowEvent.button.x;
                                                    y = windowEvent.button.y;
                                                    if(x>=760&&x<=890&&y>=243&&y<=290)
                                                        eleccionlado=2;
                                                    if(x>=760&&x<=890&&y>=459&&y<=506)
                                                        eleccionlado=1;
                                                    running = false;
                                                    break;
                                            }
                                        }
                                    }
                                } while(eleccionlado==0);
                                if(eleccionlado==1)
                                    colocarderecha(fichas, fichasjugador1, tablero, &contadortableroderecha, eleccionficha-1);
                                if(eleccionlado==2)
                                    colocarizquierda(fichas, fichasjugador1, tablero, &contadortableroizquierda, eleccionficha-1);
                            }
                            repeticion=1;
                            final=0;
                            break;
                        case 2:
                            repeticion=0;
                            break;
                    }
                    opcionlocal=SDL_LoadBMP("negro.bmp");
                    SDL_BlitSurface(opcionlocal,NULL,windowSurface,&destlocal);
					if(repeticion==0&&contadorpozo!=-1)
					{
						robarficha(fichasjugador1, pozo, &contadorpozo);
						imprimirfondo(fondo, turnoimagen, windowSurface, destturno, jugadores, turno);
						imprimirtablero(tablerografico, windowSurface, desttablero, tablero);
                        if(jugadores==2)
                            imprimirfichas2jugadores(ficha1, ficha2, ficha3, windowSurface, dest1, dest2, dest3, fichasjugador1, fichasjugador2, pozo);
                        if(jugadores==3)
                            imprimirfichas3jugadores(ficha1, ficha2, ficha3, ficha4, windowSurface, dest1, dest2, dest3, dest4, fichasjugador1, fichasjugador2, fichasjugador3, pozo);
                        if(jugadores==4)
                            imprimirfichas4jugadores(ficha1, ficha2, ficha3, ficha4, windowSurface, dest1, dest2, dest3, dest4, fichasjugador1, fichasjugador2, fichasjugador3, fichasjugador4);
                        while(true)
                        {
                            if(SDL_PollEvent(&windowEvent))
                            {
                                if(SDL_QUIT==windowEvent.type)
                                {
                                    break;
                                }
                            }
                            SDL_UpdateWindowSurface(window);
                        }
					}
					if(repeticion==1)
						ganador=1;

```
Aqui se ve como el jugador puede seleccionar su jugada o pasar turno dependiendo de si sus fichas permiten una jugada, y en el caso de que no se pueda jugar, y si se puede robar, las reglas obligan al jugador a hacerlo
