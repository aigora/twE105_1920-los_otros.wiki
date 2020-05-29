### Concepto y aplicación

Se creó un fichero de prueba de concepto (PoC) para analizar la posibilidad de incorporar el uso del ratón y que el usuario pudiera interactuar con el juego solamente mediante el uso del ratón en la ventana gráfica

```
#include <stdio.h>
#include <SDL2/SDL.h>

int main(int argv, char** args)
{
    SDL_Surface *windowSurface=NULL;
    SDL_Event windowEvent;

    if(SDL_Init(SDL_INIT_EVERYTHING)<0) // se ejecutará en el caso de que no se halla iniciado correctamente la libreria SDL
    {
        printf("No se pudo iniciar SDL: %s\n",SDL_GetError());
        exit(1);
    }
    SDL_Window *window=SDL_CreateWindow("Domino", SDL_WINDOWPOS_UNDEFINED, SDL_WINDOWPOS_UNDEFINED, 750, 750, SDL_WINDOW_ALLOW_HIGHDPI);
    windowSurface=SDL_GetWindowSurface(window);
    if(window==NULL) // si no se ha podido crear la ventana emergente
    {
        printf("No pude cargar ventana:", SDL_GetError());
        exit(1);
    };
    bool running = true;
    int x;
    int y;
    Uint32 start;

    while(running)
    {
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
                    printf("x: %i    y: %i\n", x, y);
                    break;
            }
        }
    }
return 0;
}
```
En esta prueba se puede observar que el programa espera a un evento detectado por la función **SDL_PollEvent**, que puede ser de tipo SDL_QUIT (cerrar la ventana) o de tipo SDL_MOUSEBUTTONDOWN (que se haga click del ratón). Para el evento de uso del ratón se puede detectar en que coordenadas dentro de la ventana se ha hecho el click, por lo que la creación de botones se ha podido simplificar a esperar un click que estuviera detro de un cierto área de la ventana, analizando el x e y