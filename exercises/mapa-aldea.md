---
slug: mapa-aldea
difficulty: 4.0
tags: [basico, matrices, i/o, juegos]
---
# El mapa de la aldea

![imatge.png](assets/mapa-aldea-img0.png)

En el juego **Clash of Clans**, tienes que organizar las defensas de tu aldea para protegerla de los ataques enemigos.

El mapa de tu aldea está representado por una matriz de $N \times M$. Cada casilla puede contener un edificio defensivo o estar vacía.

Para representar el mapa se utilizan los siguientes valores:

- `0`: casilla vacía.
- `1`: cañón.
- `2`: torre de arqueras.
- `3`: mortero.

Escribe un programa que lea el mapa de la aldea y muestre por pantalla cuántos edificios defensivos hay de cada tipo.

## Entrada

La primera línea contiene dos números enteros $N$ y $M$ ($1 \le N, M \le 100$), que representan el número de filas y columnas del mapa.

A continuación, aparecen $N$ líneas, cada una con $M$ números enteros separados por espacios. Cada número representa el contenido de una casilla y puede ser:

- `0`: casilla vacía.
- `1`: cañón.
- `2`: torre de arqueras.
- `3`: mortero.

## Salida

Imprime tres números enteros separados por espacios:

- El número de cañones.
- El número de torres de arqueras.
- El número de morteros.

Los tres números deben aparecer en ese orden.

## Tests

### Test
```input
3 4
0 1 0 2
3 0 1 0
2 1 0 3
```
```output
3 2 2
```
#### Explanation
En la aldea hay 3 cañones, 2 torres de arqueras y 2 morteros.

### Test
```input
2 3
0 0 0
0 0 0
```
```output
0 0 0
```
#### Explanation
La aldea está vacía y no tiene edificios defensivos.

### Test private 2
```input
2 2
1 1
1 1
```
```output
4 0 0
```

### Test private 2
```input
3 3
3 2 1
2 3 1
1 2 3
```
```output
3 3 3
```
#### Explanation
Hay tres edificios de cada tipo.

### Test private 3
```input
1 5
0 1 2 3 0
```
```output
1 1 1
```
#### Explanation
El mapa tiene una sola fila y contiene un edificio de cada tipo.
