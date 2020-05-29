### Uso de SDL
La versión inicial del programa ponia en la consola una representación del tablero y de las fichas de cada jugador con caracteres simulando una versión gráfica, pero una vez completado el funcionamiento interno del programa se ha usado la biblioteca de SDL para crear una ventana gráfica que representara el tablero, complementada después con el codigo de la prueba de concepto TestRatón

[TestRatón](https://github.com/aigora/twE105_1920-los_otros/blob/master/TestRat%C3%B3n.cpp)

Se empieza por inicializar todas las funcionalidades de SDL y se crea el objeto de la ventana de tipo SDL_Window , en el que de colocarán otros objetos del tipo SDL_Surface, superficies que permiten cargar y mover imagenes dentro de la ventana por medio de bases rectangulares definidas dentro de la ventana, de tipo SDL_Rect (con atributos de anchura, alto y coordenadas (x,y) en la pantalla)
```
    SDL_Surface *fondo=NULL;
    SDL_Surface *turnoimagen=NULL;
    SDL_Surface *opcionlocal=NULL;
    SDL_Surface *ficha1[28]={NULL};
    SDL_Surface *ficha2[28]={NULL};
    SDL_Surface *ficha3[28]={NULL};
    SDL_Surface *ficha4[28]={NULL};
    SDL_Surface *tablerografico[55]={NULL};
    SDL_Surface *windowSurface=NULL;
    SDL_Rect destturno;
    SDL_Rect destlocal;
    SDL_Rect dest1[28];
    SDL_Rect dest2[28];
    SDL_Rect dest3[28];
    SDL_Rect dest4[28];
    SDL_Rect desttablero[55];

if(SDL_Init(SDL_INIT_EVERYTHING)<0) // se ejecutará en el caso de que no se halla iniciado correctamente la libreria SDL
    {
        printf("No se pudo iniciar SDL: %s\n",SDL_GetError());
        exit(1);
    }
    SDL_Window *window=SDL_CreateWindow("Domino", SDL_WINDOWPOS_UNDEFINED, SDL_WINDOWPOS_UNDEFINED, 900, 800, SDL_WINDOW_ALLOW_HIGHDPI);
    windowSurface=SDL_GetWindowSurface(window);
    if(window==NULL) // si no se ha podido crear la ventana emergente
    {
        printf("No pude cargar ventana:", SDL_GetError());
        exit(1);
    }
    SDL_Event windowEvent;
```
Como ya se ha inicializado a ventana el programa cambia lo que se enseña en esta mediante las funciones
```
void imprimirfichas4jugadores(SDL_Surface *ficha1[], SDL_Surface *ficha2[], SDL_Surface *ficha3[], SDL_Surface *ficha4[], SDL_Surface *windowSurface, SDL_Rect dest1[], SDL_Rect dest2[], SDL_Rect dest3[], SDL_Rect dest4[], int jugador1[], int jugador2[], int jugador3[], int jugador4[]);
void imprimirfichas3jugadores(SDL_Surface *ficha1[], SDL_Surface *ficha2[], SDL_Surface *ficha3[], SDL_Surface *ficha4[], SDL_Surface *windowSurface, SDL_Rect dest1[], SDL_Rect dest2[], SDL_Rect dest3[], SDL_Rect dest4[], int jugador1[], int jugador2[], int jugador3[], int pozo[]);
void imprimirfichas2jugadores(SDL_Surface *ficha1[], SDL_Surface *ficha2[], SDL_Surface *ficha3[], SDL_Surface *windowSurface, SDL_Rect dest1[], SDL_Rect dest2[], SDL_Rect dest3[], int jugador1[], int jugador2[], int pozo[]);
void imprimirfondo(SDL_Surface *fondo, SDL_Surface *turnoimagen, SDL_Surface *windowSurface, SDL_Rect destturno, int jugadores, int turno);
void imprimirtablero(SDL_Surface *tablerografico[], SDL_Surface *windowSurface, SDL_Rect desttablero[], int tablero[]);
```

Estas sirven para representar los cambios del desarrollo de la partida, imprimiendo las piezas que van siendo colocadas en el tablero y representando las piezas en la mano de los jugadores

```
void imprimirfichas4jugadores(SDL_Surface *ficha1[], SDL_Surface *ficha2[], SDL_Surface *ficha3[], SDL_Surface *ficha4[], SDL_Surface *windowSurface, SDL_Rect dest1[], SDL_Rect dest2[], SDL_Rect dest3[], SDL_Rect dest4[], int jugador1[], int jugador2[], int jugador3[], int jugador4[])
{
    int i;
    for(i=0; i<28; i++)
    {
        // jugador 1
        if(jugador1[i]==0)
            ficha1[i]=SDL_LoadBMP("noficha.bmp");
        if(jugador1[i]==1)
            ficha1[i]=SDL_LoadBMP("ficha_01v1.bmp");
        if(jugador1[i]==2)
            ficha1[i]=SDL_LoadBMP("ficha_02v1.bmp");
        if(jugador1[i]==3)
            ficha1[i]=SDL_LoadBMP("ficha_03v1.bmp");
        if(jugador1[i]==4)
            ficha1[i]=SDL_LoadBMP("ficha_04v1.bmp");
        if(jugador1[i]==5)
            ficha1[i]=SDL_LoadBMP("ficha_05v1.bmp");
        if(jugador1[i]==6)
            ficha1[i]=SDL_LoadBMP("ficha_06v1.bmp");
        if(jugador1[i]==7)
            ficha1[i]=SDL_LoadBMP("ficha_12v1.bmp");
        if(jugador1[i]==8)
            ficha1[i]=SDL_LoadBMP("ficha_13v1.bmp");
        if(jugador1[i]==9)
            ficha1[i]=SDL_LoadBMP("ficha_14v1.bmp");
        if(jugador1[i]==10)
            ficha1[i]=SDL_LoadBMP("ficha_15v1.bmp");
        if(jugador1[i]==11)
            ficha1[i]=SDL_LoadBMP("ficha_16v1.bmp");
        if(jugador1[i]==12)
            ficha1[i]=SDL_LoadBMP("ficha_23v1.bmp");
        if(jugador1[i]==13)
            ficha1[i]=SDL_LoadBMP("ficha_24v1.bmp");
        if(jugador1[i]==14)
            ficha1[i]=SDL_LoadBMP("ficha_25v1.bmp");
        if(jugador1[i]==15)
            ficha1[i]=SDL_LoadBMP("ficha_26v1.bmp");
        if(jugador1[i]==16)
            ficha1[i]=SDL_LoadBMP("ficha_34v1.bmp");
        if(jugador1[i]==17)
            ficha1[i]=SDL_LoadBMP("ficha_35v1.bmp");
        if(jugador1[i]==18)
            ficha1[i]=SDL_LoadBMP("ficha_36v1.bmp");
        if(jugador1[i]==19)
            ficha1[i]=SDL_LoadBMP("ficha_45v1.bmp");
        if(jugador1[i]==20)
            ficha1[i]=SDL_LoadBMP("ficha_46v1.bmp");
        if(jugador1[i]==21)
            ficha1[i]=SDL_LoadBMP("ficha_56v1.bmp");
        if(jugador1[i]==22)
            ficha1[i]=SDL_LoadBMP("ficha_00v.bmp");
        if(jugador1[i]==23)
            ficha1[i]=SDL_LoadBMP("ficha_11v.bmp");
        if(jugador1[i]==24)
            ficha1[i]=SDL_LoadBMP("ficha_22v.bmp");
        if(jugador1[i]==25)
            ficha1[i]=SDL_LoadBMP("ficha_33v.bmp");
        if(jugador1[i]==26)
            ficha1[i]=SDL_LoadBMP("ficha_44v.bmp");
        if(jugador1[i]==27)
            ficha1[i]=SDL_LoadBMP("ficha_55v.bmp");
        if(jugador1[i]==28)
            ficha1[i]=SDL_LoadBMP("ficha_66v.bmp");
        dest1[i].x=248+37*i;
        dest1[i].y=658;
        dest1[i].w=ficha1[i]->w;
        dest1[i].h=ficha1[i]->h;
        SDL_BlitSurface(ficha1[i],NULL,windowSurface,&dest1[i]);

        // jugador 2
        if(jugador2[i]==0)
            ficha2[i]=SDL_LoadBMP("noficha.bmp");
        if(jugador2[i]!=0)
            ficha2[i]=SDL_LoadBMP("fichaocultavertical.bmp");
        dest2[i].x=470-37*i;
        dest2[i].y=27;
        dest2[i].w=ficha2[i]->w;
        dest2[i].h=ficha2[i]->h;
        SDL_BlitSurface(ficha2[i],NULL,windowSurface,&dest2[i]);

        // jugador 3
        if(jugador3[i]==0)
            ficha3[i]=SDL_LoadBMP("noficha.bmp");
        if(jugador3[i]!=0)
            ficha3[i]=SDL_LoadBMP("fichaocultahorizontal.bmp");
        dest3[i].x=27;
        dest3[i].y=248+37*i;
        dest3[i].w=ficha3[i]->w;
        dest3[i].h=ficha3[i]->h;
        SDL_BlitSurface(ficha3[i],NULL,windowSurface,&dest3[i]);

        // jugador 4
        if(jugador4[i]==0)
            ficha4[i]=SDL_LoadBMP("noficha.bmp");
        if(jugador4[i]!=0)
            ficha4[i]=SDL_LoadBMP("fichaocultahorizontal.bmp");
        dest4[i].x=658;
        dest4[i].y=470-37*i;
        dest4[i].w=ficha4[i]->w;
        dest4[i].h=ficha4[i]->h;
        SDL_BlitSurface(ficha4[i],NULL,windowSurface,&dest4[i]);
    }
}
```
Para las imagenes representadas en el tablero se cargan ficheros .bmp para cada imagen individual

Se pensó usar 7 ficheros de imagenes de las mitades de un dominó (numeros de 0-6) y a partir de estes construir todas las superficies de las fichas, juntando "mitades", para ahorrar ficheros. Debido a que esto necesitaba la creación de imagenes .bmp con transparencia y el uso de una biblioteca adicional SDL_Image se abandonó la idea

Como estas funciones cambian los valores de las superficies dentro de la ventana, llamamos a una función **SDL_UpdateWindowSurface** para que la ventana se actualice y los cambios sean visibles al jugador

```
SDL_UpdateWindowSurface(window);
```

Al final del programa se liberan las superficies, con la función **SDL_FreeSurface** y por fin se cierra la ventana liberando toda la memoria ocupada, mediante las funciones **SDL_DestroyWindow** y **SDL_Quit**

```
SDL_FreeSurface(fondo);
    for(i=0; i<28; i++)
    {
        SDL_FreeSurface(ficha1[i]);
        SDL_FreeSurface(ficha2[i]);
        SDL_FreeSurface(ficha3[i]);
        SDL_FreeSurface(ficha4[i]);
        SDL_FreeSurface(tablerografico[i]);
    }
    SDL_FreeSurface(windowSurface);
    fondo=NULL;
    for(i=0; i<28; i++)
    {
        ficha1[i]=NULL;
        ficha2[i]=NULL;
        ficha3[i]=NULL;
        ficha4[i]=NULL;
        tablerografico[i]=NULL;
    }
    windowSurface=NULL;
    SDL_DestroyWindow(window);
    SDL_Quit();
```