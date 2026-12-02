---
slug: taula-numeros-consecutius
difficulty: 1.5
tags: [loops, nested-loops, scanner, counters]
---
# Una taula de números consecutius

Donats dos nombres enters $F$ i $C$, que representen el nombre de files i columnes d'una taula, mostra els nombres enters consecutius començant pel 0.

Els nombres es distribueixen d'esquerra a dreta i de dalt a baix, continuant la numeració en cada nova fila.

Per exemple, una taula de 3 files i 4 columnes tindria aquest aspecte:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 290" width="100%">
  <rect width="560" height="290" rx="8" fill="#f0fdfa"/>
  <rect x="100" y="65" width="360" height="180" rx="4" fill="#ffffff"/>
  <rect x="100" y="65" width="360" height="60" fill="#ccfbf1"/>
  <rect x="100" y="185" width="360" height="60" fill="#ccfbf1"/>
  <path d="M100 65 H460 V245 H100 Z M190 65 V245 M280 65 V245 M370 65 V245 M100 125 H460 M100 185 H460" fill="none" stroke="#0f766e" stroke-width="2"/>
  <g font-family="monospace" font-size="27" text-anchor="middle" fill="#134e4a">
    <text x="145" y="104">0</text>
    <text x="235" y="104">1</text>
    <text x="325" y="104">2</text>
    <text x="415" y="104">3</text>
    <text x="145" y="164">4</text>
    <text x="235" y="164">5</text>
    <text x="325" y="164">6</text>
    <text x="415" y="164">7</text>
    <text x="145" y="224">8</text>
    <text x="235" y="224">9</text>
    <text x="325" y="224">10</text>
    <text x="415" y="224">11</text>
  </g>
  <path d="M100 50 V40 H460 V50" fill="none" stroke="#0f766e" stroke-width="2"/>
  <text x="280" y="28" font-family="sans-serif" font-size="17" font-weight="bold" text-anchor="middle" fill="#0f766e">4 columnes</text>
  <path d="M85 65 H75 V245 H85" fill="none" stroke="#0f766e" stroke-width="2"/>
  <text x="53" y="155" transform="rotate(-90 53 155)" font-family="sans-serif" font-size="17" font-weight="bold" text-anchor="middle" fill="#0f766e">3 files</text>
  <g fill="#f59e0b">
    <path d="M475 90 H500 V83 L512 95 L500 107 V100 H475 Z"/>
    <path d="M475 150 H500 V143 L512 155 L500 167 V160 H475 Z"/>
    <path d="M475 210 H500 V203 L512 215 L500 227 V220 H475 Z"/>
  </g>
  <text x="280" y="273" font-family="sans-serif" font-size="14" text-anchor="middle" fill="#0f766e">12 caselles numerades del 0 a l'11</text>
</svg>

## Entrada

L'entrada conté dos nombres enters positius $F$ i $C$, que indiquen el nombre de files i columnes de la taula, respectivament.

## Eixida

Mostra una taula de $F$ files i $C$ columnes amb els nombres consecutius des de 0 fins a $F \cdot C - 1$.

Cada fila ha d'ocupar una línia diferent i els nombres han d'estar separats per espais.

<details>
<summary>🤫 Consell</summary>

Utilitza dos bucles imbricats: un per recórrer les files i un altre per recórrer les columnes.

Pots utilitzar una variable que comence en 0 i que s'incremente cada vegada que mostres un nombre.

Aquesta variable no s'ha de reiniciar quan comença una nova fila.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int f = sc.nextInt();
        int c = sc.nextInt();

        int numero = 0;

        for (int i = 0; i < f; i++) {
            for (int j = 0; j < c; j++) {
                System.out.print(numero + " ");
                numero++;
            }
            System.out.println();
        }
    }
}
```

```python
f, c = map(int, input().split())

numero = 0

for i in range(f):
    for j in range(c):
        print(numero, end=" ")
        numero += 1
    print()
```

## Tests

### Test
```input
3 4
```
```output
0 1 2 3
4 5 6 7
8 9 10 11
```

### Test
```input
2 5
```
```output
0 1 2 3 4
5 6 7 8 9
```

### Test
```input
5 3
```
```output
0 1 2
3 4 5
6 7 8
9 10 11
12 13 14
```

### Test
```input
1 1
```
```output
0
```

### Test
```input
1 7
```
```output
0 1 2 3 4 5 6
```

### Test
```input
7 1
```
```output
0
1
2
3
4
5
6
```

### Test
```input
4 4
```
```output
0 1 2 3
4 5 6 7
8 9 10 11
12 13 14 15
```
