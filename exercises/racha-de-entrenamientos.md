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

Imprime cuatro líneas con este formato:

```text
Racha activa mas larga: X
Total dias activos: X
Media diaria: X.XX
Tres dias estrella: X X X
```

Si no hubo días activos, la racha vale cero. Escribe la media con punto y dos decimales, redondeando hacia arriba si queda justo a mitad. En la última línea, escribe los minutos de los tres días en orden cronológico.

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
        System.out.println("Racha activa mas larga: " + mejor);
        System.out.println("Total dias activos: " + activos);
        System.out.printf(Locale.US, "Media diaria: %.2f%n", (double) totalMinutos / n);
        System.out.printf("Tres dias estrella: %d %d %d%n", registro[inicioEstrella],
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
    print("Racha activa mas larga:", mejor)
    print("Total dias activos:", activos)
    print(f"Media diaria: {media:.2f}")
    inicio = max(range(n - 2), key=lambda i: sum(registro[i:i + 3]))
    print("Tres dias estrella:", *registro[inicio:inicio + 3])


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
Racha activa mas larga: 3
Total dias activos: 5
Media diaria: 29.00
Tres dias estrella: 50 30 31
```
#### Explanation
Los días cuarto, quinto y sexto forman la racha más larga. También fueron activos los dos primeros días. En total se entrenaron 203 minutos en 7 días, una media de 29,00. El trío de 50, 30 y 31 minutos suma 111, el mayor total de tres días consecutivos.

### Test
```input
3
29 0 15
```
```output
Racha activa mas larga: 0
Total dias activos: 0
Media diaria: 14.67
Tres dias estrella: 29 0 15
```

### Test
```input
4
10 30 30 30
```
```output
Racha activa mas larga: 3
Total dias activos: 3
Media diaria: 25.00
Tres dias estrella: 30 30 30
```

### Test
```input
8
0 0 0 0 0 0 0 1
```
```output
Racha activa mas larga: 0
Total dias activos: 0
Media diaria: 0.13
Tres dias estrella: 0 0 1
```

### Test
```input
4
10 20 30 10
```
```output
Racha activa mas larga: 1
Total dias activos: 1
Media diaria: 17.50
Tres dias estrella: 10 20 30
```
#### Explanation
Los dos tríos suman 60 minutos. Se muestra el primero.
