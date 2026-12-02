---
slug: consumo-electrico-por-franjas
difficulty: 4.5
tags: [matrices, arrays, nested-loops, accumulator, maximum, formatting]
---
# Consumo eléctrico por franjas

Un contador registra el consumo diario en tres franjas: VALLE, LLANO y PUNTA. Prepara un informe que permita ver cuánto aporta cada franja al consumo total y qué día se gastó más. Guarda las lecturas en una matriz y usa dos arrays paralelos para los kWh acumulados y los días ganados por cada franja. Una franja gana un día únicamente si supera a las otras dos ese día.

## Entrada

Lee el número de días `N` (al menos uno). Cada una de las `N` filas siguientes contiene tres consumos enteros no negativos en kWh, en orden VALLE, LLANO y PUNTA.

## Salida

Imprime `TOTAL X` con la suma de todos los consumos. Después imprime, en el orden de entrada de las franjas, una línea `franja kWh porcentaje% diasMax` por franja. Expresa el porcentaje sobre el total con punto decimal y dos decimales. Si el total es cero, escribe `0.00%` en las tres líneas. Termina con `DIA PICO X`, donde `X` es el día con la mayor suma de las tres franjas, numerado desde 1. Si varios días alcanzan ese máximo, escribe `DIA PICO EMPATE`.

## Solutions

```java
import java.util.Locale;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int dias = sc.nextInt();
        String[] nombres = {"VALLE", "LLANO", "PUNTA"};
        int[][] consumos = new int[dias][3];
        for (int[] fila : consumos) {
            for (int f = 0; f < nombres.length; f++) {
                fila[f] = sc.nextInt();
            }
        }
        long[] porFranja = new long[3];
        int[] diasGanados = new int[3];
        long total = 0;
        long maxDiario = -1;
        int diaPico = 0;
        boolean empate = false;
        for (int d = 0; d < dias; d++) {
            long sumaDia = 0;
            int[] fila = consumos[d];
            for (int f = 0; f < nombres.length; f++) {
                porFranja[f] += fila[f];
                sumaDia += fila[f];
            }
            int valle = fila[0], llano = fila[1], punta = fila[2];
            if (valle > llano && valle > punta) {
                diasGanados[0]++;
            } else if (llano > valle && llano > punta) {
                diasGanados[1]++;
            } else if (punta > valle && punta > llano) {
                diasGanados[2]++;
            }
            total += sumaDia;
            if (sumaDia > maxDiario) {
                maxDiario = sumaDia;
                diaPico = d + 1;
                empate = false;
            } else if (sumaDia == maxDiario) {
                empate = true;
            }
        }
        System.out.println("TOTAL " + total);
        for (int f = 0; f < nombres.length; f++) {
            double porcentaje = total == 0 ? 0 : 100.0 * porFranja[f] / total;
            System.out.printf(Locale.US, "%s %d %.2f%% %d%n",
                    nombres[f], porFranja[f], porcentaje, diasGanados[f]);
        }
        System.out.println("DIA PICO " + (empate ? "EMPATE" : diaPico));
    }
}
```

## Tests

### Test
```input
3
3 1 0
1 3 0
2 2 5
```
```output
TOTAL 17
VALLE 6 35.29% 1
LLANO 6 35.29% 1
PUNTA 5 29.41% 1
DIA PICO 3
```

### Test
```input
2
4 4 0
0 1 7
```
```output
TOTAL 16
VALLE 4 25.00% 0
LLANO 5 31.25% 0
PUNTA 7 43.75% 1
DIA PICO EMPATE
```

### Test
```input
1
0 0 0
```
```output
TOTAL 0
VALLE 0 0.00% 0
LLANO 0 0.00% 0
PUNTA 0 0.00% 0
DIA PICO 1
```
