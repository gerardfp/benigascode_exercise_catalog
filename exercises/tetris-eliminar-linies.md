---
slug: tetris-eliminar-linies
difficulty: 5.0
tags: [arrays, matrices, loops]
---
# Tetris, eliminar línies

![image](assets/tetris-eliminar-linies-img0.png)

Al Tetris, quan una línia horitzontal es completa, aquesta línia desapareix i totes les peces que estan a sobre descendeixen una posició.

Donat un tauler de Tetris, imprimeix el tauler resultant d'eliminar les línies completades.

## Input

Primer s'indica el número de $FILES$ i $COLUMNES$ del tauler.

A continuació venen una sèrie de `1` i `0` que indiquen l'estat de cada casella. `1` significa ocupada i `0` significa lliure.

Per exemple, aquest tauler de Tetris es podria representar així:

![image](assets/tetris-eliminar-linies-img1.png)

## Output

S'imprimirà el tauler resultant amb el mateix format que a l'entrada.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    if (!sc.hasNextInt()) return;
    int r = sc.nextInt();
    int c = sc.nextInt();
    for (int i = 0; i < r; i++) {
        int[] row = new int[c];
        boolean allOnes = true;
        for (int j = 0; j < c; j++) {
            row[j] = sc.nextInt();
            if (row[j] != 1) {
                allOnes = false;
            }
        }
        if (!allOnes) {
            for (int j = 0; j < c; j++) {
                if (j > 0) IO.print(" ");
                IO.print(row[j]);
            }
            IO.println();
        }
    }
}
```

## Tests

### Test
```input
3 4
1 1 0 1
1 0 0 1
1 1 1 1
```
```output
1 1 0 1
1 0 0 1
```

### Test
```input
5 4
1 0 0 1
1 1 1 1
1 0 1 1
1 1 0 0
0 1 1 1
```
```output
1 0 0 1
1 0 1 1
1 1 0 0
0 1 1 1
```

### Test
```input
6 4
1 0 0 0
1 1 0 0
1 1 1 1
1 1 1 1
0 1 1 1
1 1 1 1
```
```output
1 0 0 0
1 1 0 0
0 1 1 1
```

### Test
```input
8 5
0 0 0 0 0
0 0 0 0 0
1 0 0 0 1
1 1 0 0 1
1 1 1 1 1
1 1 1 1 1
0 1 1 1 1
1 1 1 1 0
```
```output
0 0 0 0 0
0 0 0 0 0
1 0 0 0 1
1 1 0 0 1
0 1 1 1 1
1 1 1 1 0
```

### Test private
```input
3 4
1 1 1 1
1 1 1 1
1 1 1 1
```
```output
```
