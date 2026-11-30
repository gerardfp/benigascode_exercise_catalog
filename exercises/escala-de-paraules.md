---
slug: escala-de-paraules
difficulty: 2.5
tags: [arrays, strings, loops, nested-loops, scanner]
---
# Una escala de paraules

Volem construir una escala de paraules a partir d'una frase.

En la primera línia escriurem únicament la primera paraula. En la segona línia escriurem les dues primeres paraules, en la tercera les tres primeres, i així successivament fins a mostrar la frase completa.

Per exemple, a partir de la frase `Java has 38 operators`, obtindríem el resultat següent:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%">
  <rect width="560" height="300" rx="8" fill="#f5f0e8"/>
  <text x="280" y="32" font-family="sans-serif" font-size="12" font-weight="bold" letter-spacing="3" text-anchor="middle" fill="#78716c">ESCALA DE PARAULES</text>
  <g fill="#e7dfd2">
    <rect x="65" y="55" width="85" height="45" rx="4"/>
    <rect x="65" y="110" width="85" height="45" rx="4"/>
    <rect x="65" y="165" width="85" height="45" rx="4"/>
    <rect x="155" y="165" width="75" height="45" rx="4"/>
    <rect x="65" y="220" width="85" height="45" rx="4"/>
    <rect x="155" y="220" width="75" height="45" rx="4"/>
    <rect x="235" y="220" width="65" height="45" rx="4"/>
  </g>
  <rect x="65" y="55" width="85" height="45" rx="4" fill="#c2410c"/>
  <rect x="155" y="110" width="75" height="45" rx="4" fill="#c2410c"/>
  <rect x="235" y="165" width="65" height="45" rx="4" fill="#c2410c"/>
  <rect x="305" y="220" width="155" height="45" rx="4" fill="#c2410c"/>
  <g font-family="monospace" font-size="20" text-anchor="middle" fill="#44403c">
    <text x="107" y="84" fill="#ffffff">Java</text>
    <text x="107" y="139">Java</text>
    <text x="192" y="139" fill="#ffffff">has</text>
    <text x="107" y="194">Java</text>
    <text x="192" y="194">has</text>
    <text x="267" y="194" fill="#ffffff">38</text>
    <text x="107" y="249">Java</text>
    <text x="192" y="249">has</text>
    <text x="267" y="249">38</text>
    <text x="382" y="249" fill="#ffffff">operators</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#a8a29e">
    <text x="35" y="83">01</text>
    <text x="35" y="138">02</text>
    <text x="35" y="193">03</text>
    <text x="35" y="248">04</text>
  </g>
  <g font-family="sans-serif" font-size="12" fill="#78716c">
    <text x="475" y="83">1 paraula</text>
    <text x="475" y="138">2 paraules</text>
    <text x="475" y="193">3 paraules</text>
    <text x="475" y="248">4 paraules</text>
  </g>
  <rect x="180" y="280" width="12" height="12" rx="2" fill="#c2410c"/>
  <text x="200" y="290" font-family="sans-serif" font-size="12" fill="#78716c">Nova paraula incorporada</text>
</svg>

Observa que en cada línia es tornen a mostrar totes les paraules de la línia anterior i se n'afig una de nova al final.

Escriu un programa que genere aquesta escala a partir d'una frase qualsevol.

## Entrada

El primer nombre enter $N$ indica la quantitat de paraules de la frase.

A continuació venen les $N$ paraules, separades per espais en blanc.

## Eixida

Mostra $N$ línies.

La primera línia ha de contindre la primera paraula, la segona les dues primeres paraules, la tercera les tres primeres, i així successivament.

Les paraules de cada línia han d'estar separades per espais i han de conservar l'ordre original.

<details>
<summary>🤫 Consell</summary>

Emmagatzema totes les paraules en un array de cadenes de text.

Utilitza un bucle exterior per recórrer les línies que has d'imprimir i un bucle interior per recórrer les paraules de cada línia.

Observa com varia el recorregut del bucle interior en cada iteració del bucle exterior:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="100%">
  <rect width="560" height="280" rx="8" fill="#1c2533"/>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#94a3b8">
    <text x="185" y="25">j = 0</text>
    <text x="285" y="25">j = 1</text>
    <text x="385" y="25">j = 2</text>
    <text x="485" y="25">j = 3</text>
  </g>
  <g fill="#293548" stroke="#475569">
    <rect x="137" y="40" width="96" height="40" rx="4"/>
    <rect x="237" y="40" width="96" height="40" rx="4"/>
    <rect x="337" y="40" width="96" height="40" rx="4"/>
    <rect x="437" y="40" width="96" height="40" rx="4"/>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#f8fafc">
    <text x="185" y="65">Java</text>
    <text x="285" y="65">has</text>
    <text x="385" y="65">38</text>
    <text x="485" y="65">operators</text>
  </g>
  <text x="75" y="65" font-family="monospace" font-size="14" text-anchor="middle" fill="#94a3b8">Array</text>
  <g fill="#293548" stroke="#475569" stroke-dasharray="3 4">
    <rect x="137" y="100" width="396" height="28" rx="4"/>
    <rect x="137" y="138" width="396" height="28" rx="4"/>
    <rect x="137" y="176" width="396" height="28" rx="4"/>
    <rect x="137" y="214" width="396" height="28" rx="4"/>
  </g>
  <g fill="#0d9488">
    <rect x="137" y="100" width="96" height="28" rx="4"/>
    <rect x="137" y="138" width="196" height="28" rx="4"/>
    <rect x="137" y="176" width="296" height="28" rx="4"/>
    <rect x="137" y="214" width="396" height="28" rx="4"/>
  </g>
  <g font-family="monospace" font-size="15" text-anchor="middle" fill="#cbd5e1">
    <text x="75" y="119">i = 0</text>
    <text x="75" y="157">i = 1</text>
    <text x="75" y="195">i = 2</text>
    <text x="75" y="233">i = 3</text>
  </g>
  <g fill="#ffffff" font-family="monospace" font-size="14" text-anchor="middle">
    <text x="185" y="119">0</text>
    <text x="185" y="157">0</text>
    <text x="285" y="157">1</text>
    <text x="185" y="195">0</text>
    <text x="285" y="195">1</text>
    <text x="385" y="195">2</text>
    <text x="185" y="233">0</text>
    <text x="285" y="233">1</text>
    <text x="385" y="233">2</text>
    <text x="485" y="233">3</text>
  </g>
  <text x="335" y="265" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#5eead4">Posicions recorregudes pel bucle interior</text>
</svg>

Quina relació hi ha entre el valor de `i` i l'últim valor que ha de prendre `j`?

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        String[] paraules = new String[n];

        for (int i = 0; i < n; i++) {
            paraules[i] = sc.next();
        }

        for (int i = 0; i < n; i++) {
            for (int j = 0; j <= i; j++) {
                System.out.print(paraules[j] + " ");
            }
            System.out.println();
        }
    }
}
```

```python
import sys

dades = sys.stdin.read().split()
n = int(dades[0])
paraules = dades[1:]

for i in range(n):
    for j in range(i + 1):
        print(paraules[j], end=" ")
    print()
```

## Tests

### Test
```input
6
Keywords cannot be used as identifiers
```
```output
Keywords
Keywords cannot
Keywords cannot be
Keywords cannot be used
Keywords cannot be used as
Keywords cannot be used as identifiers
```

### Test
```input
3
goto considered harmful
```
```output
goto
goto considered
goto considered harmful
```

### Test
```input
13
A string literal consists of zero or more characters enclosed in double quotes
```
```output
A
A string
A string literal
A string literal consists
A string literal consists of
A string literal consists of zero
A string literal consists of zero or
A string literal consists of zero or more
A string literal consists of zero or more characters
A string literal consists of zero or more characters enclosed
A string literal consists of zero or more characters enclosed in
A string literal consists of zero or more characters enclosed in double
A string literal consists of zero or more characters enclosed in double quotes
```

### Test
```input
1
Java
```
```output
Java
```

### Test
```input
4
Java has 38 operators
```
```output
Java
Java has
Java has 38
Java has 38 operators
```

### Test
```input
2
Hello World
```
```output
Hello
Hello World
```

### Test
```input
5
bla bla bla bla bla
```
```output
bla
bla bla
bla bla bla
bla bla bla bla
bla bla bla bla bla
```

### Test
```input
5
Do or do not try
```
```output
Do
Do or
Do or do
Do or do not
Do or do not try
```

### Test
```input
4
10 20 30 40
```
```output
10
10 20
10 20 30
10 20 30 40
```
