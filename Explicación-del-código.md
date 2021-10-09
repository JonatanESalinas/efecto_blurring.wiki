Este programa genera una imagen desenfocada en escala de grises (con efecto blurring) a partir de una imagen .bmp . Para ello, de define el tamaño de la mascara a utilizar. Además, se utiliza OpenMP para paralelizar el proceso de generar la nueva imagen.

Primero, se importan las librerías a utilizar:
```c
#include <stdio.h>
#include <stdlib.h>
#include "omp.h"
#include <math.h>
```
Luego, se definen dos datos que serán esenciales: el número de threads a usar para generar la nueva imagen con el efecto, y el tamaño de la máscara:
```c
#define NUM_THREADS 20
#define MASK_SIZE 5
```
Se define posteriormente la función `blurring`, la cuál realizará todo el procesamiento de la imagen para el desenfoque. Se comienza estableciendo el número de threads a utilizar, y se obtiene el tiempo ahora, que es el comienzo. Posteriormente, se abre la imagen a leer y de la cuál se va a generar la otra imagen ya procesada con el desenfoque. Se declaran también algunas variables a usar útiles:
```c
int blurring(){
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();

    printf("Comienzo...\n");
    FILE *image, *outputImage;
    image = fopen("yate.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("yate_blurring.bmp","wb");    //Imagen transformada
    long ancho;
    long alto;
    unsigned char rr, g, b;               //Pixel
```
Se copia la misma cabecera de la imagen de entrada a la imagen de salida. Además, se imprime el alto y ancho de la imagen para debuggeo:
```c
    unsigned char xx[54];
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("alto img %li\n",alto);
    printf("ancho img %li\n",ancho);
```
Ahora, se utiliza malloc para reservar memoria en la RAM. Ahí se guardará información temporal de las imágenes, tanto de la de entrada como la que se está procesando con el blurring:
```c
    unsigned char * ptr_imagen_temp = (unsigned char*)malloc(alto*ancho*sizeof(unsigned char));
    unsigned char * ptr_output_temp = (unsigned char*)malloc(alto*ancho*sizeof(unsigned char));
    unsigned char * ptr_out_copia = ptr_output_temp;

    printf("Cree los dos arrays bien.\n");
```
Luego, es necesario obtener los valores de cada canal de cada pixel de la imagen de entrada. Para ello se utilizan dos ciclos for anidados. Se leen los valores de cada canal, con una ponderación se calcula el valor del pixel en escala de grises, y tal resultado es almacenado en la reserva de memoria con ayuda de un apuntador:
```c
    long cont_imag_temp = 0;

    for(int rows=0; rows<alto; rows++){
        for(int cols=0; cols<ancho; cols++){
            b = fgetc(image);
            g = fgetc(image);
            rr = fgetc(image);

            unsigned char pixel = 0.21*rr+0.72*g+0.07*b;

            ptr_imagen_temp[cont_imag_temp] = pixel;
            cont_imag_temp++;
        }
    }

                                       //Grises
    printf("Ya llene el array imagen_temp\n");
```
Posteriormente, ya con los datos de la imagen de entrada guardados en escala de grises, se declaran varias variables que serán de mucha utilidad. Primero, se obtiene el valor de `borde`, que será la cantidad de pixeles que se dejarán en los bordes de la imagen (no se van a difuminar). Se declara `valor_pixel`, donde se almacenará el valor del pixel una vez calculado su nuevo valor "difuminado" con la máscara. También, se usa un nuevo apuntador `arriba_seguidor` que será útil para sumar los valores de los pixeles que rodean al pixel que está siendo procesado. Tal suma se guardará en `suma_temp`:
```c
    int borde = floor(MASK_SIZE/2.0);
    printf("Mi borde es de: %d\n", borde);
    unsigned char valor_pixel;

    unsigned char * arriba_seguidor = ptr_imagen_temp;

    long sumaTemp;
    int i,k,r,c;
```
Ahora, comienza el verdadero procesamiento. Hay dos ciclos for anidados que simulan recorrer la imagen pixel en pixel como una cuadrícula. Si el pixel está dentro de los límites (la máscara se puede aplicar a tal pixel sin salirse) se realizará el cálculo del valor de ese pixel para la imagen de salida, es decir, con el blurring. Esto se hace con varios ciclos for y el apuntador `arriba_seguidor`. El apuntador `ptr_imagen_temp` es el que va indicando en qué pixel se está actualmente. En otro espacio de la memoria (a donde apunta `ptr_output_temp`), se guardarán los valores de los pixeles ya procesados. Se usa `#pragma omp for schedule(dynamic)` para la paralelización:
```c
    printf("Voy a llenar output_temp\n");
    #pragma omp parallel
    {
        #pragma omp for schedule(dynamic)
        for(int row=0; row<alto; row++){
            for(int col=0; col<ancho; col++){
                if( (borde<=col) && (col<(ancho-borde)) && (borde<=row) && (row<(alto-borde)) ){   
                    
                    for(i=0; i<borde; i++){         //me paro en medio hasta arriba
                        arriba_seguidor = ptr_imagen_temp - ancho;
                    }

                    for(k=0; k<borde; k++){         //me paro en la esquina superior izquierda
                        arriba_seguidor--;
                    }

                    sumaTemp = 0;
                    for(r=0; r<MASK_SIZE; r++){         //sumo todos los valores de la ventana
                        for(c=0; c<MASK_SIZE; c++){
                            sumaTemp = sumaTemp + *arriba_seguidor;
                            arriba_seguidor++;
                        }
                        arriba_seguidor--;
                        arriba_seguidor = arriba_seguidor + ancho - (MASK_SIZE-1);
                    }

                    arriba_seguidor = ptr_imagen_temp;
                    valor_pixel = sumaTemp/(MASK_SIZE*MASK_SIZE);

                    *ptr_output_temp = valor_pixel;

                    ptr_imagen_temp++;
                    ptr_output_temp++;
                    arriba_seguidor++;

                }
                else{              
                    *ptr_output_temp = *ptr_imagen_temp;
                    ptr_imagen_temp++;
                    ptr_output_temp++;

                    arriba_seguidor++;
                }
            }
        }
    }
```
Cuando acaba el procesamiento, continúa la sección en donde, con ayuda de dos ciclos for anidados, se obtienen los valores de los pixeles procesados almacenados en memoria y se usan para generar la imagen de salida.
```c
    printf("Voy a generar outputImage ahora si\n");


        for(int rows = 0; rows<alto; rows++){
            for(int cols = 0; cols<ancho; cols++){
                fputc(*ptr_out_copia, outputImage);
                fputc(*ptr_out_copia, outputImage);
                fputc(*ptr_out_copia, outputImage);

                ptr_out_copia++;
            }
        }
```
Finalmente, se calcula el tiempo que tardó la función en ejecutar, y se cierra el archivo de la imagen de entrada y la de salida:
```c
    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n", (endTime -startTime));

    fclose(image);
    fclose(outputImage);
    printf("Termine bien!\n");
}
```
En el main, se coloca la línea `#pragma omp parallel`, y se ejecutará únicamente una sección (una imagen). Aquí, se invoca la función `blurring`:
```c
int main()
{
    #pragma omp parallel
    {
        #pragma omp sections
        {
            #pragma omp section
                (void) blurring();                                            
        }
    }  

    return 0;
}
```