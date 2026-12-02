---
slug: racha-de-entrenamientos
difficulty: 5.0
tags: [loops, counter, maximum, accumulator, arrays, sliding-window]
---
# Racha de entrenamientos

Tu reloj registra cuántos minutos entrenas cada día. 

El reloj muestra tres métricas de **días activos** (son los días en que entrenas al menos 30 minutos): 

- tu racha más larga de días activos consecutivos
- el número total de días activos
- la media de minutos por día activo. *Para calcularla, suma los minutos de los días activos y divide entre el número de días activos*.

El reloj también destaca tus **tres días estrella**: son los tres días consecutivos que suman más minutos de entrenamiento en **todo el registro**, es decir, que pueden ser tanto días activos como inactivos. *Si varios tríos suman lo mismo que el mejor, elige el primero en orden cronológico*.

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

Si no hubo días activos, la racha vale cero y la media se muestra como `0.00`. Escribe la media con punto y dos decimales, redondeando hacia arriba si queda justo a mitad. En la última línea, escribe los minutos de los tres días en orden cronológico.

## Plantillas

```java
void main() {
    Scanner sc = new Scanner(System.in);


    // sustituye 'x' por las variables que haya que imprimir 
    IO.println("Racha activa mas larga: %d".formatted(x));
    IO.println("Total dias activos: %d".formatted(x));
    IO.println("Media diaria: %.2f".formatted(x));
    IO.println("Tres dias estrella: %d %d %d".formatted(x, x, x)); 
}
```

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
        long minutosActivos = 0;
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
            if (minutos >= 30) {
                minutosActivos += minutos;
                activos++;
                actual++;
                mejor = Math.max(mejor, actual);
            } else {
                actual = 0;
            }
        }
        System.out.println("Racha activa mas larga: " + mejor);
        System.out.println("Total dias activos: " + activos);
        System.out.printf(Locale.US, "Media diaria: %.2f%n", activos == 0 ? 0.0 : (double) minutosActivos / activos);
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
    activos = minutos_activos = 0
    registro = list(map(int, input().split()))
    for minutos in registro:
        if minutos >= 30:
            minutos_activos += minutos
            activos += 1
            actual += 1
            mejor = max(mejor, actual)
        else:
            actual = 0
    media = Decimal(minutos_activos) / activos if activos else Decimal(0)
    media = media.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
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
Media diaria: 37.20
Tres dias estrella: 50 30 31
```
#### Explanation
Los días cuarto, quinto y sexto forman la racha más larga (50 30 31). 

También fueron activos los dos primeros días (45 30). 

Los cinco días activos suman 186 minutos, por lo que su media es 37.20. 

El trío de 50, 30 y 31 minutos suma 111, el mayor total de tres días consecutivos.

### Test
```input
3
29 0 15
```
```output
Racha activa mas larga: 0
Total dias activos: 0
Media diaria: 0.00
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
Media diaria: 30.00
Tres dias estrella: 30 30 30
```

### Test
```input
8
30 30 30 30 30 30 30 31
```
```output
Racha activa mas larga: 8
Total dias activos: 8
Media diaria: 30.13
Tres dias estrella: 30 30 31
```

### Test
```input
4
10 20 30 10
```
```output
Racha activa mas larga: 1
Total dias activos: 1
Media diaria: 30.00
Tres dias estrella: 10 20 30
```
#### Explanation
Los dos tríos suman 60 minutos. Se muestra el primero.

### Test
```input
6
30 0 80 10 70 0
```
```output
Racha activa mas larga: 1
Total dias activos: 3
Media diaria: 60.00
Tres dias estrella: 80 10 70
```
#### Explanation
La media se calcula con los tres días activos: (30 + 80 + 70) / 3 = 60. El día de 10 minutos cuenta para el trío estrella porque está entre los de 80 y 70 minutos. Juntos suman 160.
