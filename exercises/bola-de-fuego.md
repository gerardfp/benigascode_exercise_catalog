---
slug: bola-de-fuego
difficulty: 7.0
tags: [basico, matrices, simulacion, juegos]
---
# ¡Lanza la bola de fuego!

![imatge.png](assets/bola-de-fuego-img0.png)

En **Clash Royale**, la Bola de Fuego es un hechizo que causa daño a todas las tropas y edificios que se encuentran cerca del punto donde impacta.

Vamos a simular este hechizo utilizando una matriz que representa el campo de batalla.

El campo de batalla está formado por una matriz de $N \times M$. Cada casilla contiene un número entero que representa los puntos de vida de la tropa o edificio que ocupa esa posición:

- `0`: casilla vacía.
- Un número positivo: puntos de vida de la unidad o edificio.

Cuando lanzamos una Bola de Fuego, elegimos una casilla como punto de impacto. El hechizo causa daño a todas las casillas que se encuentran alrededor del impacto, incluyendo la propia casilla.

En concreto, afecta a las casillas situadas como máximo a una fila y una columna de distancia del punto de impacto (una zona de hasta $3 \times 3$ casillas).

Todas las unidades y edificios afectados pierden $D$ puntos de vida. Si sus puntos de vida llegan a cero o menos, desaparecen del campo de batalla y su casilla pasa a valer `0`.

**¡Cuidado!** El hechizo puede impactar cerca de los bordes del mapa, por lo que algunas de las casillas afectadas podrían quedar fuera de la matriz. Simplemente debemos ignorarlas.

Escribe un programa que simule el impacto de la Bola de Fuego y muestre el campo de batalla resultante.

## Entrada

La primera línea contiene dos números enteros $N$ y $M$ ($1 \le N, M \le 50$), que representan el número de filas y columnas del campo de batalla.

A continuación, aparecen $N$ líneas, cada una con $M$ números enteros entre $0$ y $1000$, que representan los puntos de vida de cada casilla.

La siguiente línea contiene tres números enteros $F$, $C$ y $D$:

- $F$: fila donde impacta la Bola de Fuego ($1 \le F \le N$).
- $C$: columna donde impacta la Bola de Fuego ($1 \le C \le M$).
- $D$: puntos de daño que causa el hechizo ($1 \le D \le 1000$).

Las filas y columnas se numeran empezando por 1.

## Salida

Imprime la matriz resultante después del impacto de la Bola de Fuego.

Cada fila debe contener $M$ números enteros separados por espacios.

## Tests

### Test
```input
4 5
0   100 200 0   50
150 300 250 100 0
0   200 500 150 100
50  0   100 0   200
2 3 100
```
```output
0 0 100 0 50
150 200 150 0 0
0 100 400 50 100
50 0 100 0 200
```
#### Explanation
La Bola de Fuego impacta en la fila 2, columna 3 y causa 100 puntos de daño.

Se ven afectadas las filas 1, 2 y 3, y las columnas 2, 3 y 4.

Por ejemplo:
- La casilla (1, 2) pasa de 100 a 0.
- La casilla (2, 3) pasa de 250 a 150.
- La casilla (3, 3) pasa de 500 a 400.
- La casilla (2, 4) pasa de 100 a 0.


El resto de las casillas permanece igual.

### Test
```input
3 3
100 100 100
100 100 100
100 100 100
2 2 100
```
```output
0 0 0
0 0 0
0 0 0
```
#### Explanation
El hechizo impacta en el centro y afecta a las nueve casillas. Todas las unidades desaparecen.

### Test
```input
3 4
100 200 300 400
500 600 700 800
100 200 300 400
1 1 150
```
```output
0 50 300 400
350 450 700 800
100 200 300 400
```
#### Explanation
El impacto se produce en una esquina. Solo se ven afectadas las casillas de las dos primeras filas y las dos primeras columnas.

### Test
```input
2 2
50 100
150 200
2 2 100
```
```output
0 0
50 100
```
#### Explanation
El hechizo impacta en una esquina del mapa y afecta a las cuatro casillas. Las unidades que se quedan sin puntos de vida desaparecen.

### Test
```input
1 5
100 200 300 400 500
1 3 250
```
```output
100 0 50 150 500
```
#### Explanation
El campo de batalla tiene una sola fila. El hechizo afecta a las tres casillas centrales.
