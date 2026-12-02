---
slug: intercambio-de-cromos
difficulty: 2.5
tags: [arrays, strings, loops, counter]
---
# Intercambio de cromos

En los mercadillos de intercambio de cromos te preguntan qué cromos tienes para cambiar.

Quieres conservar un ejemplar de cada cromo. Para cada cromo por el que te pregunten, responde cuántas copias tienes para cambiar.

## Entrada

La primera línea contiene el número de cromos `N` y la segunda sus `N` códigos, separados por espacios. Después aparece el número de cromos por los que te preguntan `Q`, seguido de un código por línea.

## Salida

Por cada cromo por el que te preguntan, imprime en una línea el número de copias disponibles para intercambiar. Si no tienes ese cromo o solo tienes un ejemplar, imprime `0`.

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
        int n = sc.nextInt();
        String[] album = new String[n];
        for (int i = 0; i < n; i++) {
            album[i] = sc.next();
        }
        int consultas = sc.nextInt();
        for (int i = 0; i < consultas; i++) {
            String pedido = sc.next();
            int copias = 0;
            for (String codigo : album) {
                if (codigo.equals(pedido)) copias++;
            }
            System.out.println(Math.max(0, copias - 1));
        }
    }
}
```

```python
def main():
    n = int(input())
    album = input().split()
    for _ in range(int(input())):
        pedido = input().strip()
        print(max(0, album.count(pedido) - 1))


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
6
A7 B2 A7 C1 A7 B2
4
A7
C1
X9
B2
```
```output
2
0
0
1
```
#### Explanation
``` 
2  <- Tienes tres ejemplares de A7, solo puedes cambiar 2
0  <- Solo tienes un ejemplar de C1, no puedes cambiar ninguno
0  <- No tienes ningun ejemplar de X9
1  <- Tienes dos ejemplares de B2, solo puedes cambiar 1
```

### Test
```input
8
007 007 007 007  008 008 008  009
2
009
007
```
```output
0
3
```
#### Explanation
``` 
0  <- Del 009 solo tienes 1
3  <- Del 007 tienes 4 ejemplares
```

### Test
```input
3
007 008 009
2
009
007
```
```output
0
0
```

### Test
```input
3
R R R
2
R
R
```
```output
2
2
```

### Test
```input
3
R R R
1
X
```
```output
0
```
