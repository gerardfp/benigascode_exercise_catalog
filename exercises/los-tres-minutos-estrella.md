---
slug: los-tres-minutos-estrella
difficulty: 3.0
tags: [arrays, loops, sliding-window]
---
# Los tres minutos estrella

Una emisora registra cuántas escuchas se inician cada minuto. Quiere destacar el tramo de tres minutos consecutivos en el que comenzaron más escuchas. Calcula la suma del primer tramo y actualízala al avanzar un minuto: resta el dato que sale y añade el que entra.

## Entrada

La primera línea contiene el número de minutos `N` (al menos tres). La segunda contiene los `N` recuentos en orden cronológico.

## Salida

Imprime el minuto inicial del tramo con mayor suma, contando desde `1`. Si empatan varios tramos, imprime el primero.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] escuchas = new int[n];
        for (int i = 0; i < n; i++) escuchas[i] = sc.nextInt();
        long suma = (long) escuchas[0] + escuchas[1] + escuchas[2];
        long maxima = suma;
        int inicio = 1;
        for (int i = 3; i < n; i++) {
            suma -= escuchas[i - 3];
            suma += escuchas[i];
            if (suma > maxima) {
                maxima = suma;
                inicio = i - 1;
            }
        }
        System.out.println(inicio);
    }
}
```

```python
def main():
    n = int(input())
    escuchas = list(map(int, input().split()))
    suma = maxima = sum(escuchas[:3])
    inicio = 1
    for i in range(3, n):
        suma += escuchas[i] - escuchas[i - 3]
        if suma > maxima:
            maxima = suma
            inicio = i - 1
    print(inicio)


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
6
2 8 3 9 4 1
```
```output
2
```
#### Explanation
Los minutos 2, 3 y 4 suman 20 escuchas (8 + 3 + 9), el mayor total.

### Test
```input
5
4 1 4 1 4
```
```output
1
```

### Test
```input
4
0 1 1 8
```
```output
2
```

### Test
```input
3
0 0 0
```
```output
1
```
