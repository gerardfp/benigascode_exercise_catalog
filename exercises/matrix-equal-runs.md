---
slug: matrix-equal-runs
difficulty: 3.0
tags: [loops, matrices]
---
# Números iguales consecutivos

Dada una matriz de números enteros y una posición inicial, calcula cuántos números iguales al de esa posición hay consecutivamente hacia la derecha y hacia abajo.

Los dos recuentos incluyen la casilla inicial. Cada recorrido termina al encontrar un número diferente o al llegar al borde de la matriz.

Por ejemplo, partiendo de la posición `fila = 1, columna = 2`:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 256" width="260" role="img" aria-label="Matriz con recorridos resaltados">
<g font-family="monospace" font-size="15" text-anchor="middle">
<text x="59" y="22" fill="#64748b">0</text>
<text x="101" y="22" fill="#64748b">1</text>
<text x="143" y="22" fill="#64748b">2</text>
<text x="185" y="22" fill="#64748b">3</text>
<text x="227" y="22" fill="#64748b">4</text>
<text x="20" y="60" fill="#64748b">0</text>
<rect x="38" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="60" fill="#334155">1</text>
<rect x="80" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="60" fill="#334155">2</text>
<rect x="122" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="60" fill="#334155">3</text>
<rect x="164" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="60" fill="#334155">4</text>
<rect x="206" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="60" fill="#334155">5</text>
<text x="20" y="102" fill="#64748b">1</text>
<rect x="38" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="102" fill="#334155">2</text>
<rect x="80" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="102" fill="#334155">3</text>
<rect x="122" y="76" width="40" height="40" rx="4" fill="#7c3aed" stroke="#94a3b8"/><text x="142" y="102" fill="#ffffff">7</text>
<rect x="164" y="76" width="40" height="40" rx="4" fill="#bfdbfe" stroke="#94a3b8"/><text x="184" y="102" fill="#334155">7</text>
<rect x="206" y="76" width="40" height="40" rx="4" fill="#bfdbfe" stroke="#94a3b8"/><text x="226" y="102" fill="#334155">7</text>
<text x="20" y="144" fill="#64748b">2</text>
<rect x="38" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="144" fill="#334155">4</text>
<rect x="80" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="144" fill="#334155">1</text>
<rect x="122" y="118" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="144" fill="#334155">7</text>
<rect x="164" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="144" fill="#334155">2</text>
<rect x="206" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="144" fill="#334155">3</text>
<text x="20" y="186" fill="#64748b">3</text>
<rect x="38" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="186" fill="#334155">1</text>
<rect x="80" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="186" fill="#334155">2</text>
<rect x="122" y="160" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="186" fill="#334155">7</text>
<rect x="164" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="186" fill="#334155">4</text>
<rect x="206" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="186" fill="#334155">5</text>
<text x="20" y="228" fill="#64748b">4</text>
<rect x="38" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="228" fill="#334155">3</text>
<rect x="80" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="228" fill="#334155">4</text>
<rect x="122" y="202" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="228" fill="#334155">7</text>
<rect x="164" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="228" fill="#334155">1</text>
<rect x="206" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="228" fill="#334155">2</text>
</g>
</svg>

La casilla inicial (morada) contiene un 7. Hay 3 números iguales hacia la derecha (azul) y 4 hacia abajo (verde), contando la casilla inicial en ambos casos.

## Entrada

Los dos primeros números enteros $F$ y $C$ indican el número de filas y columnas de la matriz.

A continuación vienen los $F \cdot C$ números enteros de la matriz, ordenados por filas.

Por último, vienen dos enteros $f$ y $c$ que indican la posición inicial.

Las posiciones empiezan en 0. Todos los valores están separados por espacios o saltos de línea.

## Salida

Imprime dos números enteros, cada uno en una línea: el número de iguales consecutivos hacia la derecha y el número de iguales consecutivos hacia abajo, respectivamente.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int F = sc.nextInt();
        int C = sc.nextInt();
        int[][] matrix = new int[F][C];

        for (int i = 0; i < F; i++) {
            for (int j = 0; j < C; j++) {
                matrix[i][j] = sc.nextInt();
            }
        }

        int f = sc.nextInt();
        int c = sc.nextInt();
        int value = matrix[f][c];

        int right = 0;
        while (c + right < C && matrix[f][c + right] == value) {
            right++;
        }

        int down = 0;
        while (f + down < F && matrix[f + down][c] == value) {
            down++;
        }

        System.out.println(right);
        System.out.println(down);
    }
}
```

```python
import sys

def main():
    tokens = iter(map(int, sys.stdin.read().split()))
    F = next(tokens)
    C = next(tokens)
    matrix = [[next(tokens) for j in range(C)] for i in range(F)]
    f = next(tokens)
    c = next(tokens)
    value = matrix[f][c]

    right = 0
    while c + right < C and matrix[f][c + right] == value:
        right += 1

    down = 0
    while f + down < F and matrix[f + down][c] == value:
        down += 1

    print(right)
    print(down)

if __name__ == '__main__':
    main()
```

## Tests

### Test
```input
4 5
1 2 3 4 2
4 5 5 3 1
7 5 9 2 4
2 5 0 0 4
1 1
```
```output
2
3
```
#### Explanation
Desde la posición (1, 1), hay 2 iguales hacia la derecha y 3 hacia abajo.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 214" width="260" role="img" aria-label="Matriz con recorridos resaltados">
<g font-family="monospace" font-size="15" text-anchor="middle">
<text x="59" y="22" fill="#64748b">0</text>
<text x="101" y="22" fill="#64748b">1</text>
<text x="143" y="22" fill="#64748b">2</text>
<text x="185" y="22" fill="#64748b">3</text>
<text x="227" y="22" fill="#64748b">4</text>
<text x="20" y="60" fill="#64748b">0</text>
<rect x="38" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="60" fill="#334155">1</text>
<rect x="80" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="60" fill="#334155">2</text>
<rect x="122" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="60" fill="#334155">3</text>
<rect x="164" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="60" fill="#334155">4</text>
<rect x="206" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="60" fill="#334155">2</text>
<text x="20" y="102" fill="#64748b">1</text>
<rect x="38" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="102" fill="#334155">4</text>
<rect x="80" y="76" width="40" height="40" rx="4" fill="#7c3aed" stroke="#94a3b8"/><text x="100" y="102" fill="#ffffff">5</text>
<rect x="122" y="76" width="40" height="40" rx="4" fill="#bfdbfe" stroke="#94a3b8"/><text x="142" y="102" fill="#334155">5</text>
<rect x="164" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="102" fill="#334155">3</text>
<rect x="206" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="102" fill="#334155">1</text>
<text x="20" y="144" fill="#64748b">2</text>
<rect x="38" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="144" fill="#334155">7</text>
<rect x="80" y="118" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="100" y="144" fill="#334155">5</text>
<rect x="122" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="144" fill="#334155">9</text>
<rect x="164" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="144" fill="#334155">2</text>
<rect x="206" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="144" fill="#334155">4</text>
<text x="20" y="186" fill="#64748b">3</text>
<rect x="38" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="186" fill="#334155">2</text>
<rect x="80" y="160" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="100" y="186" fill="#334155">5</text>
<rect x="122" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="186" fill="#334155">0</text>
<rect x="164" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="186" fill="#334155">0</text>
<rect x="206" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="186" fill="#334155">4</text>
</g>
</svg>

### Test
```input
7 5
0 0 0 0 0
0 0 0 0 0
0 0 5 5 0
0 0 5 0 0
0 0 5 0 0
0 0 5 0 0
0 0 5 0 0
2 2
```
```output
2
5
```
#### Explanation
Desde la posición (2, 2), hay 2 iguales hacia la derecha y 5 hacia abajo.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 340" width="260" role="img" aria-label="Matriz con recorridos resaltados">
<g font-family="monospace" font-size="15" text-anchor="middle">
<text x="59" y="22" fill="#64748b">0</text>
<text x="101" y="22" fill="#64748b">1</text>
<text x="143" y="22" fill="#64748b">2</text>
<text x="185" y="22" fill="#64748b">3</text>
<text x="227" y="22" fill="#64748b">4</text>
<text x="20" y="60" fill="#64748b">0</text>
<rect x="38" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="60" fill="#334155">0</text>
<rect x="80" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="60" fill="#334155">0</text>
<rect x="122" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="60" fill="#334155">0</text>
<rect x="164" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="60" fill="#334155">0</text>
<rect x="206" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="60" fill="#334155">0</text>
<text x="20" y="102" fill="#64748b">1</text>
<rect x="38" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="102" fill="#334155">0</text>
<rect x="80" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="102" fill="#334155">0</text>
<rect x="122" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="102" fill="#334155">0</text>
<rect x="164" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="102" fill="#334155">0</text>
<rect x="206" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="102" fill="#334155">0</text>
<text x="20" y="144" fill="#64748b">2</text>
<rect x="38" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="144" fill="#334155">0</text>
<rect x="80" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="144" fill="#334155">0</text>
<rect x="122" y="118" width="40" height="40" rx="4" fill="#7c3aed" stroke="#94a3b8"/><text x="142" y="144" fill="#ffffff">5</text>
<rect x="164" y="118" width="40" height="40" rx="4" fill="#bfdbfe" stroke="#94a3b8"/><text x="184" y="144" fill="#334155">5</text>
<rect x="206" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="144" fill="#334155">0</text>
<text x="20" y="186" fill="#64748b">3</text>
<rect x="38" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="186" fill="#334155">0</text>
<rect x="80" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="186" fill="#334155">0</text>
<rect x="122" y="160" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="186" fill="#334155">5</text>
<rect x="164" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="186" fill="#334155">0</text>
<rect x="206" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="186" fill="#334155">0</text>
<text x="20" y="228" fill="#64748b">4</text>
<rect x="38" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="228" fill="#334155">0</text>
<rect x="80" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="228" fill="#334155">0</text>
<rect x="122" y="202" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="228" fill="#334155">5</text>
<rect x="164" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="228" fill="#334155">0</text>
<rect x="206" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="228" fill="#334155">0</text>
<text x="20" y="270" fill="#64748b">5</text>
<rect x="38" y="244" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="270" fill="#334155">0</text>
<rect x="80" y="244" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="270" fill="#334155">0</text>
<rect x="122" y="244" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="270" fill="#334155">5</text>
<rect x="164" y="244" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="270" fill="#334155">0</text>
<rect x="206" y="244" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="270" fill="#334155">0</text>
<text x="20" y="312" fill="#64748b">6</text>
<rect x="38" y="286" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="312" fill="#334155">0</text>
<rect x="80" y="286" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="312" fill="#334155">0</text>
<rect x="122" y="286" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="142" y="312" fill="#334155">5</text>
<rect x="164" y="286" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="184" y="312" fill="#334155">0</text>
<rect x="206" y="286" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="226" y="312" fill="#334155">0</text>
</g>
</svg>

### Test
```input
5 3
0 0 0
7 0 0
7 0 0
7 0 0
0 0 0
1 0
```
```output
1
3
```
#### Explanation
Desde la posición (1, 0), hay 1 iguales hacia la derecha y 3 hacia abajo.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 176 256" width="176" role="img" aria-label="Matriz con recorridos resaltados">
<g font-family="monospace" font-size="15" text-anchor="middle">
<text x="59" y="22" fill="#64748b">0</text>
<text x="101" y="22" fill="#64748b">1</text>
<text x="143" y="22" fill="#64748b">2</text>
<text x="20" y="60" fill="#64748b">0</text>
<rect x="38" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="60" fill="#334155">0</text>
<rect x="80" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="60" fill="#334155">0</text>
<rect x="122" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="60" fill="#334155">0</text>
<text x="20" y="102" fill="#64748b">1</text>
<rect x="38" y="76" width="40" height="40" rx="4" fill="#7c3aed" stroke="#94a3b8"/><text x="58" y="102" fill="#ffffff">7</text>
<rect x="80" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="102" fill="#334155">0</text>
<rect x="122" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="102" fill="#334155">0</text>
<text x="20" y="144" fill="#64748b">2</text>
<rect x="38" y="118" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="58" y="144" fill="#334155">7</text>
<rect x="80" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="144" fill="#334155">0</text>
<rect x="122" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="144" fill="#334155">0</text>
<text x="20" y="186" fill="#64748b">3</text>
<rect x="38" y="160" width="40" height="40" rx="4" fill="#bbf7d0" stroke="#94a3b8"/><text x="58" y="186" fill="#334155">7</text>
<rect x="80" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="186" fill="#334155">0</text>
<rect x="122" y="160" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="186" fill="#334155">0</text>
<text x="20" y="228" fill="#64748b">4</text>
<rect x="38" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="228" fill="#334155">0</text>
<rect x="80" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="228" fill="#334155">0</text>
<rect x="122" y="202" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="228" fill="#334155">0</text>
</g>
</svg>

### Test
```input
3 3
1 2 3
4 5 6
7 8 9
1 1
```
```output
1
1
```
#### Explanation
Desde la posición (1, 1), hay 1 iguales hacia la derecha y 1 hacia abajo.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 176 172" width="176" role="img" aria-label="Matriz con recorridos resaltados">
<g font-family="monospace" font-size="15" text-anchor="middle">
<text x="59" y="22" fill="#64748b">0</text>
<text x="101" y="22" fill="#64748b">1</text>
<text x="143" y="22" fill="#64748b">2</text>
<text x="20" y="60" fill="#64748b">0</text>
<rect x="38" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="60" fill="#334155">1</text>
<rect x="80" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="60" fill="#334155">2</text>
<rect x="122" y="34" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="60" fill="#334155">3</text>
<text x="20" y="102" fill="#64748b">1</text>
<rect x="38" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="102" fill="#334155">4</text>
<rect x="80" y="76" width="40" height="40" rx="4" fill="#7c3aed" stroke="#94a3b8"/><text x="100" y="102" fill="#ffffff">5</text>
<rect x="122" y="76" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="102" fill="#334155">6</text>
<text x="20" y="144" fill="#64748b">2</text>
<rect x="38" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="58" y="144" fill="#334155">7</text>
<rect x="80" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="100" y="144" fill="#334155">8</text>
<rect x="122" y="118" width="40" height="40" rx="4" fill="#f1f5f9" stroke="#94a3b8"/><text x="142" y="144" fill="#334155">9</text>
</g>
</svg>

### Test
```input
1 1
8
0 0
```
```output
1
1
```

### Test
```input
1 5
2 2 9 2 2
0 0
```
```output
2
1
```

### Test
```input
4 1
3
3
4
3
0 0
```
```output
1
2
```

### Test
```input
2 2
1 2
3 4
1 1
```
```output
1
1
```
