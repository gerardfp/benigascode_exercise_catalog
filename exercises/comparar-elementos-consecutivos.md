---
slug: comparar-elementos-consecutivos
difficulty: 2.0
tags: [arrays, loops, conditionals, scanner]
---
# Entre números

Dada una secuencia de números enteros, imprime la misma secuencia intercalando los operadores de comparación `>`, `<` e `=` entre cada pareja de números consecutivos.

Por ejemplo, dada la secuencia `4 2 5 5 3`, el resultado será:

`4 > 2 < 5 = 5 > 3`

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 185" width="100%" font-family="monospace">
  <rect x="1" y="1" width="478" height="183" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <text x="240" y="25" text-anchor="middle" font-size="13" font-weight="bold" fill="#64748b">SECUENCIA ORIGINAL</text>
  <g fill="#dbeafe" stroke="#2563eb">
    <rect x="32" y="40" width="56" height="42" rx="5"/>
    <rect x="122" y="40" width="56" height="42" rx="5"/>
    <rect x="212" y="40" width="56" height="42" rx="5"/>
    <rect x="302" y="40" width="56" height="42" rx="5"/>
    <rect x="392" y="40" width="56" height="42" rx="5"/>
  </g>
  <g text-anchor="middle" font-size="22" font-weight="bold" fill="#1e293b">
    <text x="60" y="69">4</text>
    <text x="150" y="69">2</text>
    <text x="240" y="69">5</text>
    <text x="330" y="69">5</text>
    <text x="420" y="69">3</text>
  </g>
  <g stroke="#94a3b8" stroke-width="1.5" fill="none">
    <path d="M60 84 V96 H150 V84 M105 96 V110"/>
    <path d="M150 84 V96 H240 V84 M195 96 V110"/>
    <path d="M240 84 V96 H330 V84 M285 96 V110"/>
    <path d="M330 84 V96 H420 V84 M375 96 V110"/>
  </g>
  <g fill="#ffedd5" stroke="#ea580c">
    <rect x="89" y="110" width="32" height="32" rx="5"/>
    <rect x="179" y="110" width="32" height="32" rx="5"/>
    <rect x="269" y="110" width="32" height="32" rx="5"/>
    <rect x="359" y="110" width="32" height="32" rx="5"/>
  </g>
  <g text-anchor="middle" font-size="22" font-weight="bold" fill="#c2410c">
    <text x="105" y="134">&gt;</text>
    <text x="195" y="134">&lt;</text>
    <text x="285" y="134">=</text>
    <text x="375" y="134">&gt;</text>
  </g>
  <text x="240" y="168" text-anchor="middle" font-size="18" font-weight="bold" fill="#1e293b">4 &gt; 2 &lt; 5 = 5 &gt; 3</text>
</svg>

Si la secuencia no contiene ningún número, imprime `empty`.

Si la secuencia contiene un único número, imprime únicamente dicho número.

<details>
<summary>🤫 Consejo</summary>

Guarda todos los números de la secuencia en un array.

Recorre el array comparando cada elemento `numeros[i]` con el siguiente elemento `numeros[i + 1]`.

Ten en cuenta que el último elemento del array no tiene ningún elemento posterior con el que compararse.

</details>

## Entrada

El primer número entero $N$ indica la cantidad de elementos de la secuencia. Su valor puede ser 0.

A continuación vienen los $N$ números enteros de la secuencia, separados por espacios en blanco o saltos de línea.

## Salida

Imprime los números de la secuencia en su orden original, intercalando entre cada pareja de números consecutivos el operador correspondiente:

- `>` si el primer número es mayor que el segundo.
- `<` si el primer número es menor que el segundo.
- `=` si ambos números son iguales.

Los números y los operadores deben estar separados por espacios.

Si la secuencia está vacía, imprime `empty`.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int n = scanner.nextInt();
        int[] numeros = new int[n];

        for (int i = 0; i < n; i++) {
            numeros[i] = scanner.nextInt();
        }

        if (n == 0) {
            System.out.println("empty");
        } else {
            for (int i = 0; i < n - 1; i++) {
                System.out.print(numeros[i]);

                if (numeros[i] > numeros[i + 1]) {
                    System.out.print(" > ");
                } else if (numeros[i] < numeros[i + 1]) {
                    System.out.print(" < ");
                } else {
                    System.out.print(" = ");
                }
            }

            System.out.println(numeros[n - 1]);
        }
    }
}
```

```python
import sys

datos = list(map(int, sys.stdin.read().split()))

n = datos[0]
numeros = datos[1:]

if n == 0:
    print("empty")
else:
    for i in range(n - 1):
        print(numeros[i], end="")

        if numeros[i] > numeros[i + 1]:
            print(" > ", end="")
        elif numeros[i] < numeros[i + 1]:
            print(" < ", end="")
        else:
            print(" = ", end="")

    print(numeros[n - 1])
```

## Tests

### Test
```input
5
4 2 5 5 3
```
```output
4 > 2 < 5 = 5 > 3
```

### Test
```input
3
1 2 3
```
```output
1 < 2 < 3
```

### Test
```input
3
3 2 1
```
```output
3 > 2 > 1
```

### Test
```input
1
4
```
```output
4
```
#### Explanation
La secuencia contiene un único elemento, por lo que no se imprime ningún operador.

### Test
```input
0
```
```output
empty
```

### Test
```input
7
2 2 3 4 1 1 5
```
```output
2 = 2 < 3 < 4 > 1 = 1 < 5
```

### Test
```input
5
-3 -1 0 -1 -5
```
```output
-3 < -1 < 0 > -1 > -5
```
#### Explanation
Los números negativos, incluido el -1, pueden formar parte de la secuencia.

### Test
```input
4
7 7 7 7
```
```output
7 = 7 = 7 = 7
```

### Test
```input
2
8 3
```
```output
8 > 3
```
