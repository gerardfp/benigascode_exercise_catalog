---
slug: suma-alrededor-del-pivote
difficulty: 4.0
tags: [arrays, loops, sequential-search, scanner]
---
# Suma alrededor del pivote

Dada una secuencia de números y un número de dicha secuencia, al que llamaremos **pivote**, debes calcular las sumas de los números situados a ambos lados del pivote, alejándote de él progresivamente.

Primero se sumarán los dos números inmediatamente anteriores y posteriores al pivote. Después, los situados a dos posiciones de distancia, luego a tres, y así sucesivamente hasta recorrer toda la secuencia.

Por ejemplo, si la secuencia es `1 3 5 4 2` y el pivote es el número `5`, se realizarán las siguientes sumas:

- A una posición de distancia: `3 + 4 = 7`.
- A dos posiciones de distancia: `1 + 2 = 3`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 230" width="100%" font-family="monospace">
  <rect x="1" y="1" width="458" height="228" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <g text-anchor="middle">
    <text x="230" y="25" font-size="13" font-weight="bold" fill="#7c3aed">PIVOTE</text>
    <path d="M230 30 V46" stroke="#7c3aed" stroke-width="2"/>
    <g stroke-width="2">
      <rect x="55" y="48" width="62" height="48" rx="5" fill="#dcfce7" stroke="#16a34a"/>
      <rect x="127" y="48" width="62" height="48" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="199" y="48" width="62" height="48" rx="5" fill="#ede9fe" stroke="#7c3aed"/>
      <rect x="271" y="48" width="62" height="48" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="343" y="48" width="62" height="48" rx="5" fill="#dcfce7" stroke="#16a34a"/>
    </g>
    <g font-size="23" font-weight="bold" fill="#1e293b">
      <text x="86" y="80">1</text>
      <text x="158" y="80">3</text>
      <text x="230" y="80">5</text>
      <text x="302" y="80">4</text>
      <text x="374" y="80">2</text>
    </g>
    <path d="M158 96 V115 Q158 130 173 130 H287 Q302 130 302 115 V96" fill="none" stroke="#2563eb" stroke-width="2"/>
    <rect x="184" y="115" width="92" height="30" rx="6" fill="#dbeafe" stroke="#2563eb"/>
    <text x="230" y="135" font-size="15" fill="#1d4ed8">3+4=7</text>
    <path d="M86 96 V160 Q86 175 101 175 H359 Q374 175 374 160 V96" fill="none" stroke="#16a34a" stroke-width="2"/>
    <rect x="184" y="160" width="92" height="30" rx="6" fill="#dcfce7" stroke="#16a34a"/>
    <text x="230" y="180" font-size="15" fill="#15803d">1+2=3</text>
    <text x="230" y="215" font-size="16" font-weight="bold" fill="#334155">Resultado: 7 3</text>
  </g>
</svg>

Si en algún momento solo queda un número a uno de los lados del pivote, se imprimirá directamente ese número, sin realizar ninguna suma.

El número pivote no se incluye en ninguna de las sumas.

<details>
<summary>🤫 Consejo</summary>

Primero, busca la posición `p` que ocupa el pivote dentro del array.

Después, utiliza un bucle en el que una variable `i` represente la distancia respecto al pivote.

En cada iteración, las posiciones que debes consultar son:

- `p - i`: posición situada a la izquierda del pivote.
- `p + i`: posición situada a la derecha del pivote.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 205" width="100%" font-family="monospace">
  <rect x="1" y="1" width="458" height="203" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <g text-anchor="middle">
    <g font-size="13" fill="#64748b">
      <text x="86" y="29">0</text>
      <text x="158" y="29">1</text>
      <text x="230" y="29">2</text>
      <text x="302" y="29">3</text>
      <text x="374" y="29">4</text>
    </g>
    <g stroke-width="2">
      <rect x="55" y="38" width="62" height="44" rx="5" fill="white" stroke="#94a3b8"/>
      <rect x="127" y="38" width="62" height="44" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="199" y="38" width="62" height="44" rx="5" fill="#ede9fe" stroke="#7c3aed"/>
      <rect x="271" y="38" width="62" height="44" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="343" y="38" width="62" height="44" rx="5" fill="white" stroke="#94a3b8"/>
    </g>
    <g font-size="22" font-weight="bold" fill="#1e293b">
      <text x="86" y="68">1</text>
      <text x="158" y="68">3</text>
      <text x="230" y="68">5</text>
      <text x="302" y="68">4</text>
      <text x="374" y="68">2</text>
    </g>
    <g font-size="14" font-weight="bold">
      <text x="158" y="104" fill="#2563eb">p-i</text>
      <text x="230" y="104" fill="#7c3aed">p</text>
      <text x="302" y="104" fill="#2563eb">p+i</text>
    </g>
    <g stroke="#2563eb" stroke-width="2" fill="none">
      <path d="M218 118 H158 l8 -5 M158 118 l8 5"/>
      <path d="M242 118 H302 l-8 -5 M302 118 l-8 5"/>
    </g>
    <text x="230" y="143" font-size="14" fill="#334155">i = 1</text>
    <g stroke="#16a34a" stroke-width="2" fill="none">
      <path d="M218 160 H86 l8 -5 M86 160 l8 5"/>
      <path d="M242 160 H374 l-8 -5 M374 160 l-8 5"/>
    </g>
    <text x="230" y="187" font-size="14" fill="#334155">i = 2</text>
  </g>
</svg>

**Ten en cuenta los límites del array.** Antes de acceder a cualquiera de las dos posiciones, comprueba que existe.

El bucle debe continuar mientras quede algún número por recorrer a cualquiera de los dos lados.

</details>

## Entrada

El primer número entero $N$ indica la cantidad de números que contiene la secuencia.

A continuación vienen los $N$ números enteros de la secuencia.

Por último, viene un número entero $P$ que representa el pivote.

Se garantiza que el pivote aparece exactamente una vez en la secuencia.

Todos los números están separados por espacios en blanco o saltos de línea.

## Salida

Imprime las sumas de los números situados a la misma distancia del pivote, comenzando por los más próximos y terminando por los más alejados.

Si a una determinada distancia solo existe un número, imprime directamente su valor.

Los resultados deben estar separados por espacios en blanco.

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

        int pivote = sc.nextInt();

        int p = 0;
        while (numeros[p] != pivote) {
            p++;
        }

        for (int i = 1; p - i >= 0 || p + i < n; i++) {
            int suma = 0;

            if (p - i >= 0) {
                suma += numeros[p - i];
            }

            if (p + i < n) {
                suma += numeros[p + i];
            }

            if (i > 1) {
                System.out.print(" ");
            }

            System.out.print(suma);
        }

        System.out.println();
    }
}
```

```python
import sys

def main():
    datos = list(map(int, sys.stdin.read().split()))

    n = datos[0]
    numeros = datos[1:n + 1]
    pivote = datos[n + 1]

    p = 0
    while numeros[p] != pivote:
        p += 1

    resultado = []
    i = 1

    while p - i >= 0 or p + i < n:
        suma = 0

        if p - i >= 0:
            suma += numeros[p - i]

        if p + i < n:
            suma += numeros[p + i]

        resultado.append(str(suma))
        i += 1

    print(" ".join(resultado))

if __name__ == '__main__':
    main()
```

## Tests

### Test
```input
5
1 3 5 4 2
5
```
```output
7 3
```
#### Explanation
El pivote es el número `5`.

- Distancia 1: `3 + 4 = 7`.
- Distancia 2: `1 + 2 = 3`.

### Test
```input
5
1 2 3 4 5
2
```
```output
4 4 5
```
#### Explanation
El pivote es el número `2`.

- Distancia 1: `1 + 3 = 4`.
- Distancia 2: `4`.
- Distancia 3: `5`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 220" width="100%" font-family="monospace">
  <rect x="1" y="1" width="458" height="218" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <g text-anchor="middle">
    <text x="158" y="25" font-size="13" font-weight="bold" fill="#7c3aed">PIVOTE</text>
    <g stroke-width="2">
      <rect x="55" y="38" width="62" height="44" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="127" y="38" width="62" height="44" rx="5" fill="#ede9fe" stroke="#7c3aed"/>
      <rect x="199" y="38" width="62" height="44" rx="5" fill="#dbeafe" stroke="#2563eb"/>
      <rect x="271" y="38" width="62" height="44" rx="5" fill="#dcfce7" stroke="#16a34a"/>
      <rect x="343" y="38" width="62" height="44" rx="5" fill="#ffedd5" stroke="#ea580c"/>
    </g>
    <g font-size="22" font-weight="bold" fill="#1e293b">
      <text x="86" y="68">1</text>
      <text x="158" y="68">2</text>
      <text x="230" y="68">3</text>
      <text x="302" y="68">4</text>
      <text x="374" y="68">5</text>
    </g>
    <path d="M86 82 V110 H230 V82 M158 110 V128" fill="none" stroke="#2563eb" stroke-width="2"/>
    <path d="M302 82 V128" stroke="#16a34a" stroke-width="2"/>
    <path d="M374 82 V128" stroke="#ea580c" stroke-width="2"/>
    <rect x="116" y="128" width="84" height="34" rx="5" fill="#dbeafe" stroke="#2563eb"/>
    <rect x="271" y="128" width="62" height="34" rx="5" fill="#dcfce7" stroke="#16a34a"/>
    <rect x="343" y="128" width="62" height="34" rx="5" fill="#ffedd5" stroke="#ea580c"/>
    <g font-size="16" font-weight="bold">
      <text x="158" y="150" fill="#1d4ed8">1+3=4</text>
      <text x="302" y="150" fill="#15803d">4</text>
      <text x="374" y="150" fill="#c2410c">5</text>
    </g>
    <text x="230" y="199" font-size="16" font-weight="bold" fill="#334155">Resultado: 4 4 5</text>
  </g>
</svg>

### Test
```input
5
1 2 3 4 5
4
```
```output
8 2 1
```
#### Explanation
- Distancia 1: `3 + 5 = 8`.
- Distancia 2: `2`.
- Distancia 3: `1`.

### Test
```input
6
3 1 4 5 2 7
4
```
```output
6 5 7
```
#### Explanation
- Distancia 1: `1 + 5 = 6`.
- Distancia 2: `3 + 2 = 5`.
- Distancia 3: `7`.

### Test
```input
2
1 3
3
```
```output
1
```

### Test
```input
5
1 2 3 4 5
1
```
```output
2 3 4 5
```
#### Explanation
El pivote está situado al principio de la secuencia, por lo que solo se recorre el lado derecho.

### Test
```input
5
9 3 8 2 1
1
```
```output
2 8 3 9
```
#### Explanation
El pivote está situado al final de la secuencia, por lo que solo se recorre el lado izquierdo.

### Test
```input
5
-3 -2 0 2 3
0
```
```output
0 0
```
#### Explanation
- Distancia 1: `-2 + 2 = 0`.
- Distancia 2: `-3 + 3 = 0`.

### Test
```input
7
2 2 2 5 2 2 2
5
```
```output
4 4 4
```
