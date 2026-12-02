---
slug: bateria-en-ruta
difficulty: 2.0
tags: [loops, conditionals, accumulator, counter]
---
# Batería en ruta

Durante una ruta, un dispositivo registra cuánto se carga o descarga en cada tramo. Al terminar cada tramo, el nivel de batería queda limitado al intervalo de 0 a 100. Si entonces está por debajo del 20 %, el dispositivo emite un aviso, incluso si ya avisó en el tramo anterior. Procesa los tramos según los lees, sin usar arrays.

## Entrada

Lee el porcentaje inicial de batería `B` (de 0 a 100), el número de tramos `N` y los `N` cambios en orden. Un cambio positivo indica carga y uno negativo, consumo.

## Salida

Imprime dos enteros separados por un espacio: el porcentaje final de batería y el número de avisos. El nivel inicial por sí solo no genera un aviso.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int bateria = sc.nextInt();
        int tramos = sc.nextInt();
        int avisos = 0;
        for (int i = 0; i < tramos; i++) {
            long nivel = (long) bateria + sc.nextInt();
            bateria = (int) Math.max(0, Math.min(100, nivel));
            if (bateria < 20) {
                avisos++;
            }
        }
        System.out.println(bateria + " " + avisos);
    }
}
```

## Tests

### Test
```input
90 6
30 -80 -1 -30 5 15
```
```output
20 3
```

### Test
```input
12 0
```
```output
12 0
```

### Test
```input
15 3
0 5 0
```
```output
20 1
```
