---
slug: intercambio-de-cromos
difficulty: 2.5
tags: [arrays, strings, loops, counter]
---
# Intercambio de cromos

En una feria te preguntan qué cromos tienes para cambiar. De cada código quieres conservar un ejemplar. Cada consulta pregunta cuántas copias podrías ofrecer en ese momento. Consultar un código no modifica el álbum.

## Entrada

La primera línea contiene el número de cromos `N` y la segunda sus `N` códigos, separados por espacios. Después aparece el número de consultas `Q`, seguido de un código por línea. Los códigos se comparan tal como están escritos.

## Salida

Por cada consulta, imprime en una línea el número de copias disponibles para intercambiar. Si el código falta o solo tienes un ejemplar, imprime `0`.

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
Tienes tres ejemplares de A7 y dos de B2. Tras reservar uno de cada, puedes ofrecer dos y uno, respectivamente.

### Test
```input
2
007 7
2
7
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
