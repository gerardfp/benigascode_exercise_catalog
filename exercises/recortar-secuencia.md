---
slug: recortar-secuencia
difficulty: 2.0
tags: [arrays, loops, conditionals, scanner]
---
# Recortando una secuencia

Dada una secuencia de números enteros y dos posiciones, inicial y final, imprime los números comprendidos entre ambas posiciones.

La posición inicial está **incluida** en el recorrido, mientras que la posición final está **excluida**.

Las posiciones empiezan a contar desde 0.

Por ejemplo, dada la secuencia `123 234 345 456 567`, si la posición inicial es 1 y la posición final es 3, se imprimirán los números `234 345`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 250" width="100%">
  <rect width="560" height="250" fill="#fffef5"/>
  <path d="M0 20 H560 M0 40 H560 M0 60 H560 M0 80 H560 M0 100 H560 M0 120 H560 M0 140 H560 M0 160 H560 M0 180 H560 M0 200 H560 M0 220 H560 M0 240 H560" stroke="#c5d5e4" stroke-width="0.6"/>
  <path d="M20 0 V250 M40 0 V250 M60 0 V250 M80 0 V250 M100 0 V250 M120 0 V250 M140 0 V250 M160 0 V250 M180 0 V250 M200 0 V250 M220 0 V250 M240 0 V250 M260 0 V250 M280 0 V250 M300 0 V250 M320 0 V250 M340 0 V250 M360 0 V250 M380 0 V250 M400 0 V250 M420 0 V250 M440 0 V250 M460 0 V250 M480 0 V250 M500 0 V250 M520 0 V250 M540 0 V250" stroke="#c5d5e4" stroke-width="0.6"/>
  <line x1="25" y1="0" x2="25" y2="250" stroke="#e5a2a2" stroke-width="1.5"/>
  <g font-family="monospace" text-anchor="middle">
    <g font-size="14" fill="#64748b">
      <text x="100" y="65">0</text>
      <text x="190" y="65">1</text>
      <text x="280" y="65">2</text>
      <text x="370" y="65">3</text>
      <text x="460" y="65">4</text>
    </g>
    <path d="M148 78 L322 75 L325 123 L147 126 Z" fill="#fde047" opacity="0.65"/>
    <g font-size="28" font-weight="bold" fill="#243447">
      <text x="100" y="109">123</text>
      <text x="190" y="109">234</text>
      <text x="280" y="109">345</text>
      <text x="370" y="109">456</text>
      <text x="460" y="109">567</text>
    </g>
    <path d="M55 120 H505 M55 115 V125 M145 115 V125 M235 115 V125 M325 115 V125 M415 115 V125 M505 115 V125" stroke="#334155" stroke-width="1.5" fill="none"/>
    <path d="M145 45 V140 M325 45 V140" stroke="#b91c1c" stroke-width="2" stroke-dasharray="5 4" fill="none"/>
    <g font-size="14" font-weight="bold" fill="#b91c1c">
      <text x="145" y="23">inicio = 1</text>
      <text x="325" y="23">fin = 3</text>
    </g>
    <g font-size="11" fill="#b91c1c">
      <text x="145" y="39">(incluido)</text>
      <text x="325" y="39">(excluido)</text>
    </g>
    <path d="M145 143 Q145 153 157 153 H222 Q235 153 235 165 Q235 153 248 153 H313 Q325 153 325 143" fill="none" stroke="#1d4ed8" stroke-width="2"/>
    <text x="235" y="185" font-size="13" fill="#1d4ed8">Fragmento seleccionado</text>
    <rect x="145" y="199" width="180" height="38" fill="#fef08a" stroke="#a16207"/>
    <text x="235" y="225" font-size="24" font-weight="bold" fill="#243447">234 345</text>
  </g>
</svg>

Antes de imprimir los números, debes comprobar que las posiciones son válidas:

- Si alguna de las posiciones es menor que 0 o mayor que la cantidad de elementos de la secuencia, imprime `OutOfBounds`.
- Si ambas posiciones son válidas, pero la posición inicial es mayor o igual que la posición final, imprime `Empty`.
- En cualquier otro caso, imprime los números comprendidos entre ambas posiciones.

Ten en cuenta que la posición final puede ser igual a la longitud de la secuencia, ya que el elemento situado en dicha posición no se incluye en el recorrido.

<details>
<summary>🤫 Consejo</summary>

No es necesario recorrer todo el array.

Puedes utilizar las posiciones inicial y final directamente para establecer los límites del bucle `for`.

Antes de realizar el recorrido, comprueba que ambas posiciones son válidas.

</details>

## Entrada

El primer número entero $N$ indica la cantidad de números de la secuencia.

A continuación vienen los $N$ números enteros de la secuencia.

Por último, vienen dos números enteros $A$ y $B$ que indican, respectivamente, la posición inicial y la posición final del recorrido.

## Salida

Imprime los números de la secuencia comprendidos en el intervalo $[A, B)$, separados por espacios.

Si alguna de las posiciones está fuera del intervalo $[0, N]$, imprime `OutOfBounds`.

Si ambas posiciones son válidas y $A \ge B$, imprime `Empty`.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] numeros = new int[n];

        for (int i = 0; i < n; i++) {
            numeros[i] = sc.nextInt();
        }

        int inicio = sc.nextInt();
        int fin = sc.nextInt();

        if (inicio < 0 || inicio > n || fin < 0 || fin > n) {
            System.out.println("OutOfBounds");
        } else if (inicio >= fin) {
            System.out.println("Empty");
        } else {
            for (int i = inicio; i < fin; i++) {
                if (i > inicio) {
                    System.out.print(" ");
                }

                System.out.print(numeros[i]);
            }

            System.out.println();
        }
    }
}
```

```python
import sys

datos = list(map(int, sys.stdin.read().split()))

n = datos[0]
numeros = datos[1:n + 1]

inicio = datos[n + 1]
fin = datos[n + 2]

if inicio < 0 or inicio > n or fin < 0 or fin > n:
    print("OutOfBounds")
elif inicio >= fin:
    print("Empty")
else:
    for i in range(inicio, fin):
        if i > inicio:
            print(" ", end="")

        print(numeros[i], end="")

    print()
```

## Tests

### Test
```input
5
123 234 345 456 567
1 3
```
```output
234 345
```
#### Explanation
Se imprimen los elementos situados en las posiciones 1 y 2. El elemento de la posición 3 queda excluido.

### Test
```input
5
123 234 345 456 567
0 5
```
```output
123 234 345 456 567
```
#### Explanation
La posición final coincide con la longitud del array, lo que permite seleccionar todos sus elementos.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 155" width="100%">
  <rect width="560" height="155" fill="#fffef5"/>
  <path d="M0 20 H560 M0 40 H560 M0 60 H560 M0 80 H560 M0 100 H560 M0 120 H560 M0 140 H560" stroke="#c5d5e4" stroke-width="0.6"/>
  <path d="M20 0 V155 M40 0 V155 M60 0 V155 M80 0 V155 M100 0 V155 M120 0 V155 M140 0 V155 M160 0 V155 M180 0 V155 M200 0 V155 M220 0 V155 M240 0 V155 M260 0 V155 M280 0 V155 M300 0 V155 M320 0 V155 M340 0 V155 M360 0 V155 M380 0 V155 M400 0 V155 M420 0 V155 M440 0 V155 M460 0 V155 M480 0 V155 M500 0 V155 M520 0 V155 M540 0 V155" stroke="#c5d5e4" stroke-width="0.6"/>
  <line x1="25" y1="0" x2="25" y2="155" stroke="#e5a2a2" stroke-width="1.5"/>
  <path d="M57 59 L503 56 L506 96 L54 98 Z" fill="#fde047" opacity="0.65"/>
  <g font-family="monospace" text-anchor="middle">
    <g font-size="13" fill="#64748b">
      <text x="100" y="49">0</text>
      <text x="190" y="49">1</text>
      <text x="280" y="49">2</text>
      <text x="370" y="49">3</text>
      <text x="460" y="49">4</text>
    </g>
    <g font-size="26" font-weight="bold" fill="#243447">
      <text x="100" y="86">123</text>
      <text x="190" y="86">234</text>
      <text x="280" y="86">345</text>
      <text x="370" y="86">456</text>
      <text x="460" y="86">567</text>
    </g>
    <path d="M55 33 V105 M505 33 V105" stroke="#b91c1c" stroke-width="2" stroke-dasharray="5 4" fill="none"/>
    <g fill="#b91c1c" font-size="12" font-weight="bold">
      <text x="75" y="23">inicio = 0</text>
      <text x="485" y="23">fin = 5</text>
    </g>
    <path d="M55 108 Q55 118 67 118 H268 Q280 118 280 130 Q280 118 292 118 H493 Q505 118 505 108" fill="none" stroke="#1d4ed8" stroke-width="2"/>
    <text x="280" y="146" font-size="13" fill="#1d4ed8">Secuencia completa</text>
  </g>
</svg>

### Test
```input
3
13 98 67
-1 3
```
```output
OutOfBounds
```
#### Explanation
La posición inicial es negativa.

### Test
```input
4
9 8 3 5
2 2
```
```output
Empty
```
#### Explanation
Las posiciones inicial y final coinciden, por lo que el intervalo no contiene ningún elemento.

### Test
```input
5
10 20 30 40 50
1 6
```
```output
OutOfBounds
```

### Test
```input
5
10 20 30 40 50
4 1
```
```output
Empty
```
#### Explanation
Ambas posiciones son válidas, pero la posición inicial es mayor que la final.

### Test
```input
5
10 20 30 40 50
4 5
```
```output
50
```

### Test
```input
3
10 20 30
3 3
```
```output
Empty
```

### Test
```input
3
10 20 30
4 4
```
```output
OutOfBounds
```
#### Explanation
Aunque las posiciones coinciden, ambas están fuera de los límites. La comprobación de los límites tiene prioridad.

### Test
```input
0
0 0
```
```output
Empty
```
