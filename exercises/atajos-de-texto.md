---
slug: atajos-de-texto
difficulty: 3.0
tags: [arrays, strings, sequential-search, boolean, counter]
---
# Atajos de texto (Live Templates)

Un editor permite escribir `nxi` para insertar `scanner.nextInt()`. Cada atajo inserta el texto configurado, incluidos sus signos de puntuación. Si una llamada necesita argumentos, el usuario los completa después en el editor. Implementa esta función con dos arrays paralelos de cadenas, uno de atajos y otro de expansiones. Busca cada palabra original de izquierda a derecha hasta encontrar su atajo o agotar la lista. La comparación distingue mayúsculas y minúsculas. Cada palabra se expande como máximo una vez.

## Entrada

Lee el número de atajos `K`, seguido de `K` pares `atajo expansion`. Tanto el atajo como la expansión son una sola palabra. Los atajos son distintos entre sí. Después lee el número de palabras del fragmento `N` y las `N` palabras.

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
nxi scanner.nextInt()
nxd scanner.nextDouble()
15
int unidades = nxi ; double precio = nxd ; int descuento = nxi ;
```
```output
int unidades = scanner.nextInt() ; double precio = scanner.nextDouble() ; int descuento = scanner.nextInt() ;
3
```

### Test
```input
2
nx scanner.next()
nxl scanner.nextLine()
10
String nombre = nx ; String resto = nxl ;
```
```output
String nombre = scanner.next() ; String resto = scanner.nextLine() ;
2
```

### Test
```input
2
rnd Math.random()
max Math.max()
10
double muestra = rnd ; double mayor = max ;
```
```output
double muestra = Math.random() ; double mayor = Math.max() ;
2
```

### Test
```input
2
io IO.print()
iol IO.println()
4
io ; iol ;
```
```output
IO.print() ; IO.println() ;
2
```

### Test
```input
2
pd Double.parseDouble()
pi Integer.parseInt();
9
double precio = pd ; int cantidad = pi
```
```output
double precio = Double.parseDouble() ; int cantidad = Integer.parseInt();
2
```

### Test
```input
1
nx scanner.next()
4
String NX = "texto";
```
```output
String NX = "texto";
0
```
