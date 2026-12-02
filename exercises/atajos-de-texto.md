---
slug: atajos-de-texto
difficulty: 3.0
tags: [arrays, strings, sequential-search, boolean]
---
# Atajos de texto (Live Templates)

Muchos editores de código tienen atajos que permiten insertar fragmentos de código escribiendo unas pocas letras. Por ejemplo, puedes escribir `fori` y el editor te escribe todo el bucle `for(int i=0; i<n; i++) { ... }`.

Cada atajo inserta un texto preconfigurado.

Dada una serie de atajos y un texto, cambia los atajos del texto por su código correspondiente.

<details>
<summary>Consejo</summary>

Guarda cada atajo y su expansión en la misma posición de dos arrays paralelos. Para cada palabra del fragmento, busca una coincidencia en el array de atajos con `.equals()`. Si la encuentras, escribe la expansión de esa posición y pasa a la siguiente palabra. Si llegas al final del array, escribe la palabra original.

</details>

## Entrada

Lee el número de atajos `K`, seguido de `K` pares `atajo expansion`. Tanto el atajo como la expansión son **una sola palabra**.

Después lee el número de palabras del fragmento `N` y las `N` palabras.

## Salida

Imprime el fragmento resultante en una línea, con un espacio entre palabras.

## Plantillas

```java
void main() {
    Scanner sc = new Scanner(System.in);

}
```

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
        for (int i = 0; i < palabras; i++) {
            String palabra = sc.next();
            boolean encontrado = false;
            for (int j = 0; j < k && !encontrado; j++) {
                if (atajos[j].equals(palabra)) {
                    palabra = expansiones[j];
                    encontrado = true;
                }
            }
            if (i > 0) {
                System.out.print(" ");
            }
            System.out.print(palabra);
        }
        System.out.println();
    }
}
```

## Tests

### Test
```input
1
nx scanner.next()
7
String palabra = nx ; nx ;
```
```output
String palabra = scanner.next() ; scanner.next() ;
```
#### Explanation
Cada vez que aparece `nx` se cambia por `scanner.next()`.

### Test
```input
3
nx scanner.next()
nxi scanner.nextInt()
nxd scanner.nextDouble()
15
String producto = nx ; int unidades = nxi ; double precio = nxd ;
```
```output
String producto = scanner.next() ; int unidades = scanner.nextInt() ; double precio = scanner.nextDouble() ;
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
```
