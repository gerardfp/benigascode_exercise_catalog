---
slug: atajos-de-texto
difficulty: 3.0
tags: [arrays, strings, sequential-search, boolean, counter]
---
# Atajos de texto (Live Templates)

Un editor permite escribir `sout` para insertar `System.out.println()`. Implementa esta función con dos arrays paralelos de cadenas, uno de atajos y otro de expansiones. Busca cada palabra original de izquierda a derecha hasta encontrar su atajo o agotar la lista. La comparación distingue mayúsculas y minúsculas. Cada palabra se expande como máximo una vez.

## Entrada

Lee el número de atajos `K`, seguido de `K` pares `atajo expansion`. Cada elemento del par es una sola palabra y los atajos son distintos. Después lee el número de palabras del fragmento `N` y las `N` palabras.

## Salida

Imprime el fragmento resultante en una línea, con un espacio entre palabras. Conserva cada palabra que carezca de atajo. En la segunda línea imprime el número de sustituciones realizadas.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int k = sc.nextInt();
        String[] atajos = new String[k];
        String[] expansiones = new String[k];
        for (int i = 0; i < k; i++) {
            atajos[i] = sc.next();
            expansiones[i] = sc.next();
        }
        int palabras = sc.nextInt();
        int cambios = 0;
        for (int i = 0; i < palabras; i++) {
            String palabra = sc.next();
            boolean encontrado = false;
            for (int j = 0; j < k && !encontrado; j++) {
                if (atajos[j].equals(palabra)) {
                    palabra = expansiones[j];
                    cambios++;
                    encontrado = true;
                }
            }
            if (i > 0) {
                System.out.print(" ");
            }
            System.out.print(palabra);
        }
        System.out.println();
        System.out.println(cambios);
    }
}
```

## Tests

### Test
```input
2
sout System.out.println()
psvm main
5
psvm sout SOUT fin sout
```
```output
main System.out.println() SOUT fin System.out.println()
3
```

### Test
```input
2
a b
b c
3
a b a
```
```output
b c b
3
```

### Test
```input
0
2
hola mundo
```
```output
hola mundo
0
```
