---
slug: capitulos-de-un-video
difficulty: 2.5
tags: [loops, accumulator, arithmetic, formatting]
---
# Capítulos de un vídeo

Prepara el índice de capítulos de un vídeo. El primero empieza en 00:00 y cada capítulo posterior empieza justo donde termina el anterior.

## Entrada

Lee el número de capítulos `N` y, a continuación, una línea por capítulo con su duración en segundos y su título de una sola palabra.

## Salida

Por cada capítulo imprime `MM:SS titulo` con su instante de inicio. Termina con `TOTAL MM:SS` y la duración completa. Escribe los minutos acumulados con al menos dos cifras y los segundos con dos cifras, también en vídeos de más de una hora.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int capitulos = sc.nextInt();
        long tiempo = 0;
        for (int i = 0; i < capitulos; i++) {
            int duracion = sc.nextInt();
            String titulo = sc.next();
            System.out.printf("%02d:%02d %s%n", tiempo / 60, tiempo % 60, titulo);
            tiempo += duracion;
        }
        System.out.printf("TOTAL %02d:%02d%n", tiempo / 60, tiempo % 60);
    }
}
```

## Tests

### Test
```input
3
45 Intro
20 Demo
55 Cierre
```
```output
00:00 Intro
00:45 Demo
01:05 Cierre
TOTAL 02:00
```

### Test
```input
1
7 Creditos
```
```output
00:00 Creditos
TOTAL 00:07
```

### Test
```input
2
6000 Directo
3 Fin
```
```output
00:00 Directo
100:00 Fin
TOTAL 100:03
```
