---
slug: censurar-una-seleccion
difficulty: 3.0
tags: [matrices, nested-loops, accumulator]
---
# Censurar una selección (efecto pixelado)

Una imagen en escala de grises guarda la intensidad de cada píxel como un entero entre 0 y 255. Para ocultar una zona, sustituye todos los píxeles de la selección por un mismo gris: la media entera de sus intensidades originales. Guarda la imagen en una matriz `int[][]` y modifica la selección en esa misma matriz.

El recuadro marca los píxeles seleccionados. Los números de los márgenes indican la fila y la columna.

<svg xmlns="http://www.w3.org/2000/svg" width="406" viewBox="0 0 406 212" style="max-width:100%;height:auto" role="img" aria-label="Selección de (1, 1) a (2, 2). La suma de sus 4 píxeles es 540. Cada uno pasa a valer 135." font-family="sans-serif" text-anchor="middle">
  <title>Selección de (1, 1) a (2, 2). La suma de sus 4 píxeles es 540. Cada uno pasa a valer 135.</title>
  <rect width="406" height="212" rx="10" fill="#f3f6fa"/>
  <text x="99.0" y="24" font-size="18" fill="#26394a" font-weight="700">Antes</text>
  <text x="48" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="82" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="116" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="150" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="19" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="31" y="63" width="34" height="34" fill="#181818" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="85" font-size="14" fill="#fff" font-weight="400">24</text>
  <rect x="65" y="63" width="34" height="34" fill="#373737" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="85" font-size="14" fill="#fff" font-weight="400">55</text>
  <rect x="99" y="63" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="85" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="133" y="63" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="85" font-size="14" fill="#000" font-weight="400">120</text>
  <text x="19" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="31" y="97" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="119" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="65" y="97" width="34" height="34" fill="#000000" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="119" font-size="14" fill="#fff" font-weight="400">0</text>
  <rect x="99" y="97" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="119" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="133" y="97" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="119" font-size="14" fill="#000" font-weight="400">150</text>
  <text x="19" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="31" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="65" y="131" width="34" height="34" fill="#c8c8c8" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="153" font-size="14" fill="#000" font-weight="400">200</text>
  <rect x="99" y="131" width="34" height="34" fill="#f0f0f0" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="153" font-size="14" fill="#000" font-weight="400">240</text>
  <rect x="133" y="131" width="34" height="34" fill="#b4b4b4" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="153" font-size="14" fill="#000" font-weight="400">180</text>
  <rect x="65" y="97" width="68" height="68" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="297.0" y="24" font-size="18" fill="#26394a" font-weight="700">Después</text>
  <text x="246" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="280" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="314" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="348" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="217" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="229" y="63" width="34" height="34" fill="#181818" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="85" font-size="14" fill="#fff" font-weight="400">24</text>
  <rect x="263" y="63" width="34" height="34" fill="#373737" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="85" font-size="14" fill="#fff" font-weight="400">55</text>
  <rect x="297" y="63" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="85" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="331" y="63" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="85" font-size="14" fill="#000" font-weight="400">120</text>
  <text x="217" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="229" y="97" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="119" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="263" y="97" width="34" height="34" fill="#878787" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="119" font-size="14" fill="#000" font-weight="400">135</text>
  <rect x="297" y="97" width="34" height="34" fill="#878787" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="119" font-size="14" fill="#000" font-weight="400">135</text>
  <rect x="331" y="97" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="119" font-size="14" fill="#000" font-weight="400">150</text>
  <text x="217" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="229" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="263" y="131" width="34" height="34" fill="#878787" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="153" font-size="14" fill="#000" font-weight="400">135</text>
  <rect x="297" y="131" width="34" height="34" fill="#878787" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="153" font-size="14" fill="#000" font-weight="400">135</text>
  <rect x="331" y="131" width="34" height="34" fill="#b4b4b4" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="153" font-size="14" fill="#000" font-weight="400">180</text>
  <rect x="263" y="97" width="68" height="68" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="203.0" y="195" font-size="16" fill="#26394a" font-weight="700">Media entera = ⌊540 / 4⌋ = 135</text>
</svg>

## Entrada

Lee la altura `H`, la anchura `W` y las `H` filas de `W` intensidades. A continuación lee dos pares de coordenadas: `fa ca` (esquina superior izquierda) y `fb cb` (esquina inferior derecha). Las filas y columnas se numeran desde 0 y ambas esquinas están incluidas.

## Salida

Imprime la imagen completa, con una fila por línea y un espacio entre valores. Descarta la parte decimal de la media y conserva las intensidades originales fuera de la selección.

## Plantillas

```java
void main() {
    Scanner sc = new Scanner(System.in);

}
```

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
#### Explanation
La selección contiene 10, 20, 15 y 30. Suman 75 y su media es 18,75, por lo que las cuatro posiciones pasan a valer 18.

<svg xmlns="http://www.w3.org/2000/svg" width="406" viewBox="0 0 406 212" style="max-width:100%;height:auto" role="img" aria-label="Selección de (1, 2) a (2, 3). La suma de sus 4 píxeles es 75. Cada uno pasa a valer 18." font-family="sans-serif" text-anchor="middle">
  <title>Selección de (1, 2) a (2, 3). La suma de sus 4 píxeles es 75. Cada uno pasa a valer 18.</title>
  <rect width="406" height="212" rx="10" fill="#f3f6fa"/>
  <text x="99.0" y="24" font-size="18" fill="#26394a" font-weight="700">Antes</text>
  <text x="48" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="82" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="116" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="150" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="19" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="31" y="63" width="34" height="34" fill="#010101" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="85" font-size="14" fill="#fff" font-weight="400">1</text>
  <rect x="65" y="63" width="34" height="34" fill="#020202" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="85" font-size="14" fill="#fff" font-weight="400">2</text>
  <rect x="99" y="63" width="34" height="34" fill="#030303" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="85" font-size="14" fill="#fff" font-weight="400">3</text>
  <rect x="133" y="63" width="34" height="34" fill="#040404" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="85" font-size="14" fill="#fff" font-weight="400">4</text>
  <text x="19" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="31" y="97" width="34" height="34" fill="#050505" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="119" font-size="14" fill="#fff" font-weight="400">5</text>
  <rect x="65" y="97" width="34" height="34" fill="#060606" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="119" font-size="14" fill="#fff" font-weight="400">6</text>
  <rect x="99" y="97" width="34" height="34" fill="#0a0a0a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="119" font-size="14" fill="#fff" font-weight="400">10</text>
  <rect x="133" y="97" width="34" height="34" fill="#141414" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="119" font-size="14" fill="#fff" font-weight="400">20</text>
  <text x="19" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="31" y="131" width="34" height="34" fill="#090909" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="153" font-size="14" fill="#fff" font-weight="400">9</text>
  <rect x="65" y="131" width="34" height="34" fill="#0b0b0b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="153" font-size="14" fill="#fff" font-weight="400">11</text>
  <rect x="99" y="131" width="34" height="34" fill="#0f0f0f" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="153" font-size="14" fill="#fff" font-weight="400">15</text>
  <rect x="133" y="131" width="34" height="34" fill="#1e1e1e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="153" font-size="14" fill="#fff" font-weight="400">30</text>
  <rect x="99" y="97" width="68" height="68" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="297.0" y="24" font-size="18" fill="#26394a" font-weight="700">Después</text>
  <text x="246" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="280" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="314" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="348" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="217" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="229" y="63" width="34" height="34" fill="#010101" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="85" font-size="14" fill="#fff" font-weight="400">1</text>
  <rect x="263" y="63" width="34" height="34" fill="#020202" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="85" font-size="14" fill="#fff" font-weight="400">2</text>
  <rect x="297" y="63" width="34" height="34" fill="#030303" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="85" font-size="14" fill="#fff" font-weight="400">3</text>
  <rect x="331" y="63" width="34" height="34" fill="#040404" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="85" font-size="14" fill="#fff" font-weight="400">4</text>
  <text x="217" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="229" y="97" width="34" height="34" fill="#050505" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="119" font-size="14" fill="#fff" font-weight="400">5</text>
  <rect x="263" y="97" width="34" height="34" fill="#060606" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="119" font-size="14" fill="#fff" font-weight="400">6</text>
  <rect x="297" y="97" width="34" height="34" fill="#121212" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="119" font-size="14" fill="#fff" font-weight="400">18</text>
  <rect x="331" y="97" width="34" height="34" fill="#121212" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="119" font-size="14" fill="#fff" font-weight="400">18</text>
  <text x="217" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="229" y="131" width="34" height="34" fill="#090909" stroke="#8795a1" stroke-width="0.7"/>
  <text x="246" y="153" font-size="14" fill="#fff" font-weight="400">9</text>
  <rect x="263" y="131" width="34" height="34" fill="#0b0b0b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="280" y="153" font-size="14" fill="#fff" font-weight="400">11</text>
  <rect x="297" y="131" width="34" height="34" fill="#121212" stroke="#8795a1" stroke-width="0.7"/>
  <text x="314" y="153" font-size="14" fill="#fff" font-weight="400">18</text>
  <rect x="331" y="131" width="34" height="34" fill="#121212" stroke="#8795a1" stroke-width="0.7"/>
  <text x="348" y="153" font-size="14" fill="#fff" font-weight="400">18</text>
  <rect x="297" y="97" width="68" height="68" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="203.0" y="195" font-size="16" fill="#26394a" font-weight="700">Media entera = ⌊75 / 4⌋ = 18</text>
</svg>

### Test
```input
6 8
0 10 20 30 40 50 60 70
20 30 40 50 60 70 80 90
40 50 60 70 80 90 100 110
60 70 80 90 100 110 120 130
80 90 100 110 120 130 140 150
100 110 120 130 140 150 160 170
1 2
3 5
```
```output
0 10 20 30 40 50 60 70
20 30 75 75 75 75 80 90
40 50 75 75 75 75 100 110
60 70 75 75 75 75 120 130
80 90 100 110 120 130 140 150
100 110 120 130 140 150 160 170
```
#### Explanation
En la imagen de 6 × 8 se seleccionan las filas 1 a 3 y las columnas 2 a 5. Las tres filas aportan 220, 300 y 380 a la suma. Al repartir los 900 entre los 12 píxeles, cada uno toma el valor 75.

<svg xmlns="http://www.w3.org/2000/svg" width="678" viewBox="0 0 678 314" style="max-width:100%;height:auto" role="img" aria-label="Selección de (1, 2) a (3, 5). La suma de sus 12 píxeles es 900. Cada uno pasa a valer 75." font-family="sans-serif" text-anchor="middle">
  <title>Selección de (1, 2) a (3, 5). La suma de sus 12 píxeles es 900. Cada uno pasa a valer 75.</title>
  <rect width="678" height="314" rx="10" fill="#f3f6fa"/>
  <text x="167.0" y="24" font-size="18" fill="#26394a" font-weight="700">Antes</text>
  <text x="48" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="82" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="116" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="150" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="184" y="55" font-size="12" fill="#26394a" font-weight="400">4</text>
  <text x="218" y="55" font-size="12" fill="#26394a" font-weight="400">5</text>
  <text x="252" y="55" font-size="12" fill="#26394a" font-weight="400">6</text>
  <text x="286" y="55" font-size="12" fill="#26394a" font-weight="400">7</text>
  <text x="19" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="31" y="63" width="34" height="34" fill="#000000" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="85" font-size="14" fill="#fff" font-weight="400">0</text>
  <rect x="65" y="63" width="34" height="34" fill="#0a0a0a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="85" font-size="14" fill="#fff" font-weight="400">10</text>
  <rect x="99" y="63" width="34" height="34" fill="#141414" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="85" font-size="14" fill="#fff" font-weight="400">20</text>
  <rect x="133" y="63" width="34" height="34" fill="#1e1e1e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="85" font-size="14" fill="#fff" font-weight="400">30</text>
  <rect x="167" y="63" width="34" height="34" fill="#282828" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="85" font-size="14" fill="#fff" font-weight="400">40</text>
  <rect x="201" y="63" width="34" height="34" fill="#323232" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="85" font-size="14" fill="#fff" font-weight="400">50</text>
  <rect x="235" y="63" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="85" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="269" y="63" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="85" font-size="14" fill="#fff" font-weight="400">70</text>
  <text x="19" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="31" y="97" width="34" height="34" fill="#141414" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="119" font-size="14" fill="#fff" font-weight="400">20</text>
  <rect x="65" y="97" width="34" height="34" fill="#1e1e1e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="119" font-size="14" fill="#fff" font-weight="400">30</text>
  <rect x="99" y="97" width="34" height="34" fill="#282828" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="119" font-size="14" fill="#fff" font-weight="400">40</text>
  <rect x="133" y="97" width="34" height="34" fill="#323232" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="119" font-size="14" fill="#fff" font-weight="400">50</text>
  <rect x="167" y="97" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="119" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="201" y="97" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="119" font-size="14" fill="#fff" font-weight="400">70</text>
  <rect x="235" y="97" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="119" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="269" y="97" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="119" font-size="14" fill="#fff" font-weight="400">90</text>
  <text x="19" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="31" y="131" width="34" height="34" fill="#282828" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="153" font-size="14" fill="#fff" font-weight="400">40</text>
  <rect x="65" y="131" width="34" height="34" fill="#323232" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="153" font-size="14" fill="#fff" font-weight="400">50</text>
  <rect x="99" y="131" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="153" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="133" y="131" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="153" font-size="14" fill="#fff" font-weight="400">70</text>
  <rect x="167" y="131" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="153" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="201" y="131" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="153" font-size="14" fill="#fff" font-weight="400">90</text>
  <rect x="235" y="131" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="153" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="269" y="131" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="153" font-size="14" fill="#fff" font-weight="400">110</text>
  <text x="19" y="187" font-size="12" fill="#26394a" font-weight="400">3</text>
  <rect x="31" y="165" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="187" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="65" y="165" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="187" font-size="14" fill="#fff" font-weight="400">70</text>
  <rect x="99" y="165" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="187" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="133" y="165" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="187" font-size="14" fill="#fff" font-weight="400">90</text>
  <rect x="167" y="165" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="187" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="201" y="165" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="187" font-size="14" fill="#fff" font-weight="400">110</text>
  <rect x="235" y="165" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="187" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="269" y="165" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="187" font-size="14" fill="#000" font-weight="400">130</text>
  <text x="19" y="221" font-size="12" fill="#26394a" font-weight="400">4</text>
  <rect x="31" y="199" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="221" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="65" y="199" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="221" font-size="14" fill="#fff" font-weight="400">90</text>
  <rect x="99" y="199" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="221" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="133" y="199" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="221" font-size="14" fill="#fff" font-weight="400">110</text>
  <rect x="167" y="199" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="221" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="201" y="199" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="221" font-size="14" fill="#000" font-weight="400">130</text>
  <rect x="235" y="199" width="34" height="34" fill="#8c8c8c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="221" font-size="14" fill="#000" font-weight="400">140</text>
  <rect x="269" y="199" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="221" font-size="14" fill="#000" font-weight="400">150</text>
  <text x="19" y="255" font-size="12" fill="#26394a" font-weight="400">5</text>
  <rect x="31" y="233" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="48" y="255" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="65" y="233" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="82" y="255" font-size="14" fill="#fff" font-weight="400">110</text>
  <rect x="99" y="233" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="116" y="255" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="133" y="233" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="150" y="255" font-size="14" fill="#000" font-weight="400">130</text>
  <rect x="167" y="233" width="34" height="34" fill="#8c8c8c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="184" y="255" font-size="14" fill="#000" font-weight="400">140</text>
  <rect x="201" y="233" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="218" y="255" font-size="14" fill="#000" font-weight="400">150</text>
  <rect x="235" y="233" width="34" height="34" fill="#a0a0a0" stroke="#8795a1" stroke-width="0.7"/>
  <text x="252" y="255" font-size="14" fill="#000" font-weight="400">160</text>
  <rect x="269" y="233" width="34" height="34" fill="#aaaaaa" stroke="#8795a1" stroke-width="0.7"/>
  <text x="286" y="255" font-size="14" fill="#000" font-weight="400">170</text>
  <rect x="99" y="97" width="136" height="102" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="501.0" y="24" font-size="18" fill="#26394a" font-weight="700">Después</text>
  <text x="382" y="55" font-size="12" fill="#26394a" font-weight="400">0</text>
  <text x="416" y="55" font-size="12" fill="#26394a" font-weight="400">1</text>
  <text x="450" y="55" font-size="12" fill="#26394a" font-weight="400">2</text>
  <text x="484" y="55" font-size="12" fill="#26394a" font-weight="400">3</text>
  <text x="518" y="55" font-size="12" fill="#26394a" font-weight="400">4</text>
  <text x="552" y="55" font-size="12" fill="#26394a" font-weight="400">5</text>
  <text x="586" y="55" font-size="12" fill="#26394a" font-weight="400">6</text>
  <text x="620" y="55" font-size="12" fill="#26394a" font-weight="400">7</text>
  <text x="353" y="85" font-size="12" fill="#26394a" font-weight="400">0</text>
  <rect x="365" y="63" width="34" height="34" fill="#000000" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="85" font-size="14" fill="#fff" font-weight="400">0</text>
  <rect x="399" y="63" width="34" height="34" fill="#0a0a0a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="85" font-size="14" fill="#fff" font-weight="400">10</text>
  <rect x="433" y="63" width="34" height="34" fill="#141414" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="85" font-size="14" fill="#fff" font-weight="400">20</text>
  <rect x="467" y="63" width="34" height="34" fill="#1e1e1e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="85" font-size="14" fill="#fff" font-weight="400">30</text>
  <rect x="501" y="63" width="34" height="34" fill="#282828" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="85" font-size="14" fill="#fff" font-weight="400">40</text>
  <rect x="535" y="63" width="34" height="34" fill="#323232" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="85" font-size="14" fill="#fff" font-weight="400">50</text>
  <rect x="569" y="63" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="85" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="603" y="63" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="85" font-size="14" fill="#fff" font-weight="400">70</text>
  <text x="353" y="119" font-size="12" fill="#26394a" font-weight="400">1</text>
  <rect x="365" y="97" width="34" height="34" fill="#141414" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="119" font-size="14" fill="#fff" font-weight="400">20</text>
  <rect x="399" y="97" width="34" height="34" fill="#1e1e1e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="119" font-size="14" fill="#fff" font-weight="400">30</text>
  <rect x="433" y="97" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="119" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="467" y="97" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="119" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="501" y="97" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="119" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="535" y="97" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="119" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="569" y="97" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="119" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="603" y="97" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="119" font-size="14" fill="#fff" font-weight="400">90</text>
  <text x="353" y="153" font-size="12" fill="#26394a" font-weight="400">2</text>
  <rect x="365" y="131" width="34" height="34" fill="#282828" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="153" font-size="14" fill="#fff" font-weight="400">40</text>
  <rect x="399" y="131" width="34" height="34" fill="#323232" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="153" font-size="14" fill="#fff" font-weight="400">50</text>
  <rect x="433" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="467" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="501" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="535" y="131" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="153" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="569" y="131" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="153" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="603" y="131" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="153" font-size="14" fill="#fff" font-weight="400">110</text>
  <text x="353" y="187" font-size="12" fill="#26394a" font-weight="400">3</text>
  <rect x="365" y="165" width="34" height="34" fill="#3c3c3c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="187" font-size="14" fill="#fff" font-weight="400">60</text>
  <rect x="399" y="165" width="34" height="34" fill="#464646" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="187" font-size="14" fill="#fff" font-weight="400">70</text>
  <rect x="433" y="165" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="187" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="467" y="165" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="187" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="501" y="165" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="187" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="535" y="165" width="34" height="34" fill="#4b4b4b" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="187" font-size="14" fill="#fff" font-weight="400">75</text>
  <rect x="569" y="165" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="187" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="603" y="165" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="187" font-size="14" fill="#000" font-weight="400">130</text>
  <text x="353" y="221" font-size="12" fill="#26394a" font-weight="400">4</text>
  <rect x="365" y="199" width="34" height="34" fill="#505050" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="221" font-size="14" fill="#fff" font-weight="400">80</text>
  <rect x="399" y="199" width="34" height="34" fill="#5a5a5a" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="221" font-size="14" fill="#fff" font-weight="400">90</text>
  <rect x="433" y="199" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="221" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="467" y="199" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="221" font-size="14" fill="#fff" font-weight="400">110</text>
  <rect x="501" y="199" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="221" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="535" y="199" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="221" font-size="14" fill="#000" font-weight="400">130</text>
  <rect x="569" y="199" width="34" height="34" fill="#8c8c8c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="221" font-size="14" fill="#000" font-weight="400">140</text>
  <rect x="603" y="199" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="221" font-size="14" fill="#000" font-weight="400">150</text>
  <text x="353" y="255" font-size="12" fill="#26394a" font-weight="400">5</text>
  <rect x="365" y="233" width="34" height="34" fill="#646464" stroke="#8795a1" stroke-width="0.7"/>
  <text x="382" y="255" font-size="14" fill="#fff" font-weight="400">100</text>
  <rect x="399" y="233" width="34" height="34" fill="#6e6e6e" stroke="#8795a1" stroke-width="0.7"/>
  <text x="416" y="255" font-size="14" fill="#fff" font-weight="400">110</text>
  <rect x="433" y="233" width="34" height="34" fill="#787878" stroke="#8795a1" stroke-width="0.7"/>
  <text x="450" y="255" font-size="14" fill="#000" font-weight="400">120</text>
  <rect x="467" y="233" width="34" height="34" fill="#828282" stroke="#8795a1" stroke-width="0.7"/>
  <text x="484" y="255" font-size="14" fill="#000" font-weight="400">130</text>
  <rect x="501" y="233" width="34" height="34" fill="#8c8c8c" stroke="#8795a1" stroke-width="0.7"/>
  <text x="518" y="255" font-size="14" fill="#000" font-weight="400">140</text>
  <rect x="535" y="233" width="34" height="34" fill="#969696" stroke="#8795a1" stroke-width="0.7"/>
  <text x="552" y="255" font-size="14" fill="#000" font-weight="400">150</text>
  <rect x="569" y="233" width="34" height="34" fill="#a0a0a0" stroke="#8795a1" stroke-width="0.7"/>
  <text x="586" y="255" font-size="14" fill="#000" font-weight="400">160</text>
  <rect x="603" y="233" width="34" height="34" fill="#aaaaaa" stroke="#8795a1" stroke-width="0.7"/>
  <text x="620" y="255" font-size="14" fill="#000" font-weight="400">170</text>
  <rect x="433" y="97" width="136" height="102" fill="none" stroke="#009c9c" stroke-width="4"/>
  <text x="339.0" y="297" font-size="16" fill="#26394a" font-weight="700">Media entera = ⌊900 / 12⌋ = 75</text>
</svg>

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
