---
slug: racha-de-entrenamientos
difficulty: 2.0
tags: [loops, counter, maximum, accumulator, arrays, sliding-window]
---
# Racha de entrenamientos

Tu reloj registra cuántos minutos entrenas cada día. Un día cuenta como activo si entrenas al menos 30 minutos. El reloj muestra tres métricas: tu racha más larga de días activos consecutivos, el número total de días activos y la media de minutos de entrenamiento por día. Para calcular la media cuenta todos los días del registro, incluidos los de descanso.

El reloj también destaca tus **tres días estrella**: son los tres días consecutivos que suman más minutos de entrenamiento. Si varios tríos suman lo mismo que el mejor, elige el primero en orden cronológico.

## Entrada

La primera línea contiene el número de días registrados `N` (al menos tres). La segunda contiene los `N` minutos diarios, del día más antiguo al más reciente.

## Salida

Imprime una línea con la racha más larga, el total de días activos y la media diaria, en ese orden y separados por espacios. Si no hubo días activos, la racha vale cero. Escribe la media con punto decimal y dos decimales, redondeando hacia arriba si queda justo a mitad.

En una segunda línea, imprime los minutos entrenados en cada uno de los tres días estrella, en orden cronológico y separados por espacios.

## Solutions

```java
import java.util.Locale;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int actual = 0, mejor = 0;
        int activos = 0;
        long totalMinutos = 0;
        int[] registro = new int[n];
        int inicioEstrella = 0;
        long mejorSuma = -1;
        for (int dia = 0; dia < n; dia++) {
            int minutos = sc.nextInt();
            registro[dia] = minutos;
            if (dia >= 2) {
                long suma = (long) registro[dia - 2] + registro[dia - 1] + minutos;
                if (suma > mejorSuma) {
                    mejorSuma = suma;
                    inicioEstrella = dia - 2;
                }
            }
            totalMinutos += minutos;
            if (minutos >= 30) {
                activos++;
                actual++;
                mejor = Math.max(mejor, actual);
            } else {
                actual = 0;
            }
        }
        System.out.printf(Locale.US, "%d %d %.2f%n", mejor, activos, (double) totalMinutos / n);
        System.out.printf("%d %d %d%n", registro[inicioEstrella],
                registro[inicioEstrella + 1], registro[inicioEstrella + 2]);
    }
}
```

```python
from decimal import Decimal, ROUND_HALF_UP


def main():
    n = int(input())
    actual = mejor = 0
    activos = total_minutos = 0
    registro = list(map(int, input().split()))
    for minutos in registro:
        total_minutos += minutos
        if minutos >= 30:
            activos += 1
            actual += 1
            mejor = max(mejor, actual)
        else:
            actual = 0
    media = (Decimal(total_minutos) / n).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
    print(mejor, activos, media)
    inicio = max(range(n - 2), key=lambda i: sum(registro[i:i + 3]))
    print(*registro[inicio:inicio + 3])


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
3 5 29.00
50 30 31
```
#### Explanation
Los días cuarto, quinto y sexto forman la racha más larga. También fueron activos los dos primeros días. En total se entrenaron 203 minutos en 7 días, una media de 29,00. El trío de 50, 30 y 31 minutos suma 111, el mayor total de tres días consecutivos.

### Test
```input
3
29 0 15
```
```output
0 0 14.67
29 0 15
```

### Test
```input
4
10 30 30 30
```
```output
3 3 25.00
30 30 30
```

### Test
```input
8
0 0 0 0 0 0 0 1
```
```output
0 0 0.13
0 0 1
```

### Test
```input
4
10 20 30 10
```
```output
1 1 17.50
10 20 30
```
#### Explanation
Los dos tríos suman 60 minutos. Se muestra el primero.
