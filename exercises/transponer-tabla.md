---
slug: transponer-tabla
difficulty: 3.0
tags: [arrays, loops, data-types, parallel-arrays, scanner]
---
# Transponer una tabla

Las hojas de cálculo disponen de una función denominada «Transponer», que permite intercambiar las filas y las columnas de una tabla.

Al transponer una tabla, la primera fila se convierte en la primera columna, la segunda fila en la segunda columna, y así sucesivamente.

Queremos implementar esta funcionalidad para una tabla que contiene cuatro filas de diferentes tipos de datos:

- Números enteros (`int`).
- Números decimales (`double`).
- Valores booleanos (`boolean`).
- Palabras (`String`).

Por ejemplo, una tabla de 4 filas y 3 columnas se transformará en una tabla de 3 filas y 4 columnas.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 385" width="100%">
  <rect width="600" height="385" rx="8" fill="#e8ede9"/>
  <rect x="15" y="15" width="570" height="355" rx="6" fill="#ffffff" stroke="#a3b8aa"/>
  <rect x="15" y="15" width="570" height="34" rx="6" fill="#217346"/>
  <rect x="15" y="40" width="570" height="9" fill="#217346"/>
  <text x="30" y="37" font-family="sans-serif" font-size="14" font-weight="bold" fill="#ffffff">Hoja de cálculo</text>
  <g font-family="sans-serif" font-size="12" fill="#475569">
    <text x="30" y="69">Archivo</text>
    <text x="90" y="69">Editar</text>
    <text x="145" y="69">Ver</text>
    <text x="185" y="69">Insertar</text>
    <text x="250" y="69">Datos</text>
  </g>
  <rect x="310" y="54" width="105" height="24" rx="4" fill="#dcfce7" stroke="#86efac"/>
  <text x="362" y="70" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle" fill="#166534">Transponer</text>
  <path d="M25 86 H575" stroke="#d1d5db"/>
  <text x="150" y="112" font-family="sans-serif" font-size="15" font-weight="bold" text-anchor="middle" fill="#334155">Tabla original</text>
  <text x="435" y="112" font-family="sans-serif" font-size="15" font-weight="bold" text-anchor="middle" fill="#334155">Tabla transpuesta</text>
  <rect x="45" y="125" width="210" height="25" fill="#e5e7eb"/>
  <rect x="25" y="150" width="20" height="144" fill="#e5e7eb"/>
  <rect x="45" y="150" width="210" height="36" fill="#dbeafe"/>
  <rect x="45" y="186" width="210" height="36" fill="#fef3c7"/>
  <rect x="45" y="222" width="210" height="36" fill="#dcfce7"/>
  <rect x="45" y="258" width="210" height="36" fill="#f3e8ff"/>
  <path d="M45 125 H255 V294 H25 V150 H255 M115 125 V294 M185 125 V294 M25 186 H255 M25 222 H255 M25 258 H255 M45 125 V294" fill="none" stroke="#a8b5ae"/>
  <g font-family="sans-serif" font-size="12" text-anchor="middle" fill="#64748b">
    <text x="80" y="142">A</text>
    <text x="150" y="142">B</text>
    <text x="220" y="142">C</text>
    <text x="35" y="172">1</text>
    <text x="35" y="208">2</text>
    <text x="35" y="244">3</text>
    <text x="35" y="280">4</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle">
    <g fill="#1d4ed8">
      <text x="80" y="173">1</text>
      <text x="150" y="173">2</text>
      <text x="220" y="173">3</text>
    </g>
    <g fill="#a16207">
      <text x="80" y="209">1.1</text>
      <text x="150" y="209">1.2</text>
      <text x="220" y="209">1.3</text>
    </g>
    <g fill="#15803d">
      <text x="80" y="245">true</text>
      <text x="150" y="245">false</text>
      <text x="220" y="245">true</text>
    </g>
    <g fill="#7e22ce">
      <text x="80" y="281">word1</text>
      <text x="150" y="281">word2</text>
      <text x="220" y="281">word3</text>
    </g>
  </g>
  <path d="M265 204 H285 V194 L303 222 L285 250 V240 H265 Z" fill="#217346"/>
  <rect x="315" y="125" width="260" height="25" fill="#e5e7eb"/>
  <rect x="315" y="150" width="65" height="108" fill="#dbeafe"/>
  <rect x="380" y="150" width="65" height="108" fill="#fef3c7"/>
  <rect x="445" y="150" width="65" height="108" fill="#dcfce7"/>
  <rect x="510" y="150" width="65" height="108" fill="#f3e8ff"/>
  <path d="M315 125 H575 V258 H315 Z M380 125 V258 M445 125 V258 M510 125 V258 M315 150 H575 M315 186 H575 M315 222 H575" fill="none" stroke="#a8b5ae"/>
  <g font-family="sans-serif" font-size="12" text-anchor="middle" fill="#64748b">
    <text x="347" y="142">A</text>
    <text x="412" y="142">B</text>
    <text x="477" y="142">C</text>
    <text x="542" y="142">D</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle">
    <g fill="#1d4ed8">
      <text x="347" y="173">1</text>
      <text x="347" y="209">2</text>
      <text x="347" y="245">3</text>
    </g>
    <g fill="#a16207">
      <text x="412" y="173">1.1</text>
      <text x="412" y="209">1.2</text>
      <text x="412" y="245">1.3</text>
    </g>
    <g fill="#15803d">
      <text x="477" y="173">true</text>
      <text x="477" y="209">false</text>
      <text x="477" y="245">true</text>
    </g>
    <g fill="#7e22ce">
      <text x="542" y="173">word1</text>
      <text x="542" y="209">word2</text>
      <text x="542" y="245">word3</text>
    </g>
  </g>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#64748b">
    <text x="150" y="316">4 filas × 3 columnas</text>
    <text x="445" y="280">3 filas × 4 columnas</text>
  </g>
  <rect x="55" y="337" width="14" height="14" rx="2" fill="#dbeafe" stroke="#93c5fd"/>
  <rect x="170" y="337" width="14" height="14" rx="2" fill="#fef3c7" stroke="#fcd34d"/>
  <rect x="300" y="337" width="14" height="14" rx="2" fill="#dcfce7" stroke="#86efac"/>
  <rect x="435" y="337" width="14" height="14" rx="2" fill="#f3e8ff" stroke="#d8b4fe"/>
  <g font-family="monospace" font-size="13" fill="#475569">
    <text x="77" y="349">int</text>
    <text x="192" y="349">double</text>
    <text x="322" y="349">boolean</text>
    <text x="457" y="349">String</text>
  </g>
</svg>

Observa que cada columna de la tabla original se convierte en una fila de la nueva tabla, manteniendo el orden de sus elementos.

Escribe un programa que lea los datos de la tabla original y muestre su versión transpuesta.

## Entrada

La primera línea contiene un número entero positivo $N$, que indica el número de columnas de la tabla original.

A continuación vienen cuatro líneas:

1. Una línea con $N$ números enteros.
2. Una línea con $N$ números decimales.
3. Una línea con $N$ valores booleanos (`true` o `false`).
4. Una línea con $N$ palabras.

Los valores de cada línea están separados por espacios en blanco.

Los números decimales utilizan el punto como separador decimal.

## Salida

Muestra la tabla transpuesta, formada por $N$ filas y 4 columnas.

Cada línea debe contener un valor de cada tipo, en el siguiente orden:

```text
entero decimal booleano palabra
```

Los valores deben estar separados por espacios.

Los números decimales se mostrarán sin ceros decimales innecesarios, pero conservando al menos una cifra decimal. Por ejemplo, `1.10` se mostrará como `1.1`, mientras que `10.0` se mostrará como `10.0`.

<details>
<summary>🤫 Consejo: almacenar los datos</summary>

Como cada fila contiene un tipo de dato diferente, puedes utilizar cuatro arrays independientes en lugar de una única matriz.

En Java:

```java
int[] enteros = new int[n];
double[] decimales = new double[n];
boolean[] booleanos = new boolean[n];
String[] palabras = new String[n];
```

Utiliza un bucle para rellenar cada array con los datos correspondientes.

Para leer los diferentes tipos de datos con `Scanner` puedes utilizar los métodos `nextInt()`, `nextDouble()`, `nextBoolean()` y `next()`.

Para garantizar que `Scanner` utilice el punto como separador decimal, puedes configurarlo de la siguiente manera:

```java
sc.useLocale(Locale.US);
```

Recuerda importar `java.util.Locale`.

</details>

<details>
<summary>🤫 Consejo: recorrer arrays paralelos</summary>

Una vez almacenados todos los datos, utiliza un único bucle para recorrer simultáneamente los cuatro arrays.

En cada iteración debes acceder a la misma posición de todos ellos.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 325" width="100%">
  <rect width="560" height="325" rx="8" fill="#172033"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#94a3b8">
    <text x="210" y="30">0</text>
    <text x="330" y="30" fill="#fbbf24">1</text>
    <text x="450" y="30">2</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="end">
    <text x="140" y="73" fill="#93c5fd">enteros</text>
    <text x="140" y="123" fill="#fde68a">decimales</text>
    <text x="140" y="173" fill="#86efac">booleanos</text>
    <text x="140" y="223" fill="#d8b4fe">palabras</text>
  </g>
  <g stroke-width="1">
    <rect x="150" y="45" width="360" height="40" rx="4" fill="#1e3a5f" stroke="#60a5fa"/>
    <rect x="150" y="95" width="360" height="40" rx="4" fill="#594719" stroke="#fbbf24"/>
    <rect x="150" y="145" width="360" height="40" rx="4" fill="#174c36" stroke="#4ade80"/>
    <rect x="150" y="195" width="360" height="40" rx="4" fill="#493063" stroke="#c084fc"/>
  </g>
  <g stroke="#94a3b8" stroke-opacity="0.5">
    <path d="M270 45 V85 M390 45 V85 M270 95 V135 M390 95 V135 M270 145 V185 M390 145 V185 M270 195 V235 M390 195 V235"/>
  </g>
  <g font-family="monospace" font-size="18" text-anchor="middle" fill="#f8fafc">
    <text x="210" y="72">1</text>
    <text x="330" y="72">2</text>
    <text x="450" y="72">3</text>
    <text x="210" y="122">1.1</text>
    <text x="330" y="122">1.2</text>
    <text x="450" y="122">1.3</text>
    <text x="210" y="172">true</text>
    <text x="330" y="172">false</text>
    <text x="450" y="172">true</text>
    <text x="210" y="222">word1</text>
    <text x="330" y="222">word2</text>
    <text x="450" y="222">word3</text>
  </g>
  <rect x="270" y="39" width="120" height="202" rx="5" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="2.5"/>
  <text x="105" y="30" font-family="monospace" font-size="14" text-anchor="middle" fill="#fbbf24">i = 1</text>
  <path d="M330 244 V256 H337 L330 267 L323 256 H330" fill="#fbbf24"/>
  <rect x="130" y="275" width="380" height="35" rx="5" fill="#0f172a" stroke="#64748b"/>
  <g font-family="monospace" font-size="18" text-anchor="middle">
    <text x="190" y="298" fill="#93c5fd">2</text>
    <text x="260" y="298" fill="#fde68a">1.2</text>
    <text x="350" y="298" fill="#86efac">false</text>
    <text x="450" y="298" fill="#d8b4fe">word2</text>
  </g>
  <text x="115" y="298" font-family="sans-serif" font-size="12" text-anchor="end" fill="#94a3b8">Salida:</text>
</svg>

Cada iteración del bucle genera una fila de la tabla transpuesta.

</details>

## Solutions

```java
import java.util.Scanner;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        sc.useLocale(Locale.US);

        int n = sc.nextInt();

        int[] enteros = new int[n];
        double[] decimales = new double[n];
        boolean[] booleanos = new boolean[n];
        String[] palabras = new String[n];

        for (int i = 0; i < n; i++) {
            enteros[i] = sc.nextInt();
        }

        for (int i = 0; i < n; i++) {
            decimales[i] = sc.nextDouble();
        }

        for (int i = 0; i < n; i++) {
            booleanos[i] = sc.nextBoolean();
        }

        for (int i = 0; i < n; i++) {
            palabras[i] = sc.next();
        }

        for (int i = 0; i < n; i++) {
            System.out.println(
                enteros[i] + " " +
                decimales[i] + " " +
                booleanos[i] + " " +
                palabras[i]
            );
        }
    }
}
```

```python
n = int(input())

enteros = list(map(int, input().split()))
decimales = list(map(float, input().split()))
booleanos = [valor == "true" for valor in input().split()]
palabras = input().split()

for i in range(n):
    print(
        enteros[i],
        decimales[i],
        str(booleanos[i]).lower(),
        palabras[i]
    )
```

## Tests

### Test
```input
5
1 2 3 4 5
1.1 1.2 1.3 1.4 1.5
true false true false true
word1 word2 word3 word4 word5
```
```output
1 1.1 true word1
2 1.2 false word2
3 1.3 true word3
4 1.4 false word4
5 1.5 true word5
```

### Test
```input
10
1 2 3 4 5 6 7 8 9 10
1.1 1.2 1.3 1.4 1.5 1.6 1.7 1.8 1.9 1.10
true false true false true false true false true false
word1 word2 word3 word4 word5 word6 word7 word8 word9 word10
```
```output
1 1.1 true word1
2 1.2 false word2
3 1.3 true word3
4 1.4 false word4
5 1.5 true word5
6 1.6 false word6
7 1.7 true word7
8 1.8 false word8
9 1.9 true word9
10 1.1 false word10
```
#### Explanation
El valor decimal `1.10` se muestra como `1.1`, ya que ambos representan el mismo número.

### Test
```input
2
1 2
1.1 1.2
true false
word1 word2
```
```output
1 1.1 true word1
2 1.2 false word2
```

### Test
```input
1
1
1.1
true
word1
```
```output
1 1.1 true word1
```

### Test
```input
9
23      4       785     54      999     32001   12      564     43
1.01    33.5    678.0   4.4     9.99    0.1     10.0    3.2     6.66
true    true    true    false   false   true    false   false   false
catch   char    double  do      goto    final   try     null    new
```
```output
23 1.01 true catch
4 33.5 true char
785 678.0 true double
54 4.4 false do
999 9.99 false goto
32001 0.1 true final
12 10.0 false try
564 3.2 false null
43 6.66 false new
```

### Test
```input
4
-10 0 25 -50
-1.5 0.0 2.75 -3.25
false true true false
north south east west
```
```output
-10 -1.5 false north
0 0.0 true south
25 2.75 true east
-50 -3.25 false west
```

### Test
```input
3
10 20 30
2.500 4.00 0.1250
true true false
Java Python Kotlin
```
```output
10 2.5 true Java
20 4.0 true Python
30 0.125 false Kotlin
```

### Test
```input
4
7 7 7 7
1.5 1.5 1.5 1.5
true true true true
same same same same
```
```output
7 1.5 true same
7 1.5 true same
7 1.5 true same
7 1.5 true same
```
