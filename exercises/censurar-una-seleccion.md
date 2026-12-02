---
slug: censurar-una-seleccion
difficulty: 3.0
tags: [matrices, nested-loops, accumulator]
---
# Censurar una selección (efecto pixelado)

Una imagen en escala de grises guarda la intensidad de cada píxel como un entero entre 0 y 255. Para ocultar una zona, sustituye todos los píxeles de la selección por un mismo gris: la media entera de sus intensidades originales. Guarda la imagen en una matriz `int[][]` y modifica la selección en esa misma matriz.

## Entrada

Lee la altura `H`, la anchura `W` y las `H` filas de `W` intensidades. A continuación lee dos pares de coordenadas: `fa ca` (esquina superior izquierda) y `fb cb` (esquina inferior derecha). Las filas y columnas se numeran desde 0 y ambas esquinas están incluidas.

## Salida

Imprime la imagen completa, con una fila por línea y un espacio entre valores. Descarta la parte decimal de la media y conserva las intensidades originales fuera de la selección.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int h = sc.nextInt();
        int w = sc.nextInt();
        int[][] imagen = new int[h][w];
        for (int[] fila : imagen) {
            for (int c = 0; c < w; c++) {
                fila[c] = sc.nextInt();
            }
        }
        int fa = sc.nextInt();
        int ca = sc.nextInt();
        int fb = sc.nextInt();
        int cb = sc.nextInt();
        long suma = 0;
        for (int f = fa; f <= fb; f++) {
            for (int c = ca; c <= cb; c++) {
                suma += imagen[f][c];
            }
        }
        long cantidad = (long) (fb - fa + 1) * (cb - ca + 1);
        int media = (int) (suma / cantidad);
        for (int f = fa; f <= fb; f++) {
            for (int c = ca; c <= cb; c++) {
                imagen[f][c] = media;
            }
        }
        for (int[] fila : imagen) {
            for (int c = 0; c < w; c++) {
                if (c > 0) {
                    System.out.print(" ");
                }
                System.out.print(fila[c]);
            }
            System.out.println();
        }
    }
}
```

## Tests

### Test
```input
3 4
1 2 3 4
5 6 10 20
9 11 15 30
1 2
2 3
```
```output
1 2 3 4
5 6 18 18
9 11 18 18
```

### Test
```input
1 3
0 100 255
0 1
0 1
```
```output
0 100 255
```

### Test
```input
2 2
0 255
255 0
0 0
1 1
```
```output
127 127
127 127
```
