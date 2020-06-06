Para poder descargar el programa y ejecutarlo sin problemas, tenemos que seguir una serie de pasos:
* Primero, debemos instalar la aplicación Codeblocks. Sugiero emplear el siguiente link, pues permite descargar muchas versiones, según el sistema operativo de nuestro ordenador. http://www.codeblocks.org/downloads/binaries
* Segundo, para la instalación de la librería SDL, tenemos que seguir una serie de pasos.

En primer lugar, tenemos que descargar la librería SDL, la cuál tendremos disponible en http://libsdl.org/download-2.0.php, donde tendremos que seleccionar, en la sección de "Development libraries" la correspondiente a MinGW.
Tras descargar la librería, abrimos Codeblocks y creamos un proyecto de tipo "Empty proyect". Es muy importante no cambiar ninguna de las opciones iniciales del proyecto. Tras ello, debemos acceder, en la barra de Herramientas a:
* Proyect -> Properties -> Proyect Settings -> Proyect's build options -> Search directories

Una vez hemos accedido a esta ventana, en "Compiler" agregamos la carpeta "include", la cuál se encuentra en la carpeta SDL descargada anteriormente. Tras ello, en la parte de "Linker", añadimos la carpeta "lib", también incluida en SDL. Finalmente en "Linker settings", en la parte de derecha de la ventana (Other linker options), escribimos:

-lmingw32 -lSDL2main -lSDL2

Tras esto, hemos acabado con la configuración del proyecto. El último paso sería copiar el archivo "SDL2.dll" de la carpeta "bin" en SDL y pegarla en nuestra carpeta de proyecto. Tras esto, creamos varios códigos, donde copiaremos los códigos del repositorio, y, muy importante, copiaremos todas las imágenes .bmp del repositorio en la carpeta de nuestro proyecto. Si tras todo esto, sigue sin funcionar, sugiero seguir las instrucciones de este video:
https://www.youtube.com/watch?v=Gj3iXwvKmUY&t=1s