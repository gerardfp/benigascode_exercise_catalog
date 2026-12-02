---
slug: racha-de-entrenamientos
difficulty: 2.0
tags: [loops, counter, maximum]
---
# Racha de entrenamientos

Tu reloj registra cuántos minutos entrenas cada día. Un día cuenta como activo si entrenas al menos 30 minutos. ¿Cuál es la mayor cantidad de días activos consecutivos del registro?

## Entrada

La primera línea contiene el número de días `N`. La segunda contiene los `N` minutos diarios, del día más antiguo al más reciente.

## Salida

Imprime la longitud de la racha más larga. Si ningún día fue activo, imprime `0`.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int actual = 0, mejor = 0;
        for (int dia = 0; dia < n; dia++) {
            if (sc.nextInt() >= 30) {
                actual++;
                mejor = Math.max(mejor, actual);
            } else {
                actual = 0;
            }
        }
        System.out.println(mejor);
    }
}
```

```python
def main():
    n = int(input())
    actual = mejor = 0
    for minutos in map(int, input().split()):
        if minutos >= 30:
            actual += 1
            mejor = max(mejor, actual)
        else:
            actual = 0
    print(mejor)


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
7
45 30 12 50 30 31 5
```
```output
3
```
#### Explanation
Los días cuarto, quinto y sexto forman la racha más larga.

### Test
```input
3
29 0 15
```
```output
0
```

### Test
```input
4
10 30 30 30
```
```output
3
```
