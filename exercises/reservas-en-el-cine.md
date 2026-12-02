---
slug: reservas-en-el-cine
difficulty: 4.5
tags: [matrices, strings, nested-loops, sequential-search]
---
# Reservas en el cine

Un grupo quiere sentarse junto en una misma fila del cine. La taquilla revisa las filas desde la primera y las butacas de izquierda a derecha. Encuentra el primer bloque donde quepa todo el grupo.

## Entrada

La primera línea contiene el número de filas `F` y el número de butacas por fila `C`. A continuación vienen `F` filas de `C` símbolos separados por un espacio. Un punto (`.`) indica una butaca libre y una `X`, una ocupada. La última línea contiene el número de personas del grupo `G`.

## Salida

Imprime la fila y la primera butaca del bloque, separadas por un espacio. Ambas se numeran desde `1`. Si el grupo no cabe en ninguna fila, imprime `SIN SITIO`.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int filas = sc.nextInt();
        int columnas = sc.nextInt();
        String[][] plano = new String[filas][columnas];
        for (int f = 0; f < filas; f++) {
            for (int c = 0; c < columnas; c++) {
                plano[f][c] = sc.next();
            }
        }
        int grupo = sc.nextInt();
        for (int f = 0; f < filas; f++) {
            int libres = 0;
            for (int c = 0; c < columnas; c++) {
                libres = plano[f][c].equals(".") ? libres + 1 : 0;
                if (libres == grupo) {
                    System.out.println((f + 1) + " " + (c - grupo + 2));
                    return;
                }
            }
        }
        System.out.println("SIN SITIO");
    }
}
```

```python
def main():
    filas, columnas = map(int, input().split())
    plano = [input().split() for _ in range(filas)]
    grupo = int(input())
    for fila, butacas in enumerate(plano, start=1):
        libres = 0
        for columna, butaca in enumerate(butacas, start=1):
            libres = libres + 1 if butaca == '.' else 0
            if libres == grupo:
                print(fila, columna - grupo + 1)
                return
    print('SIN SITIO')


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
3 6
. . X . . X
X . . . . X
. . . . . .
3
```
```output
2 2
```
#### Explanation
La primera fila solo tiene parejas de butacas libres. En la segunda, el grupo puede ocupar las butacas 2, 3 y 4.

### Test
```input
2 4
X X . .
. . X X
3
```
```output
SIN SITIO
```

### Test
```input
1 6
. . X . . .
2
```
```output
1 1
```

### Test
```input
2 4
X X X X
X . . .
3
```
```output
2 2
```
