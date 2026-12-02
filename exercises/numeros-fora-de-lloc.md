---
slug: numeros-fora-de-lloc
difficulty: 2.0
tags: [loops, nested-loops, conditionals, scanner, counters]
---
# Números fora de lloc

Tenim una taula que hauria de contindre nombres enters consecutius, començant pel 0 i seguint d'esquerra a dreta i de dalt a baix.

No obstant això, alguns dels nombres de la taula han sigut substituïts per altres valors incorrectes.

Per exemple, observa les diferències entre aquestes dues taules:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="100%">
  <rect width="560" height="280" rx="8" fill="#faf8f2"/>
  <g font-family="sans-serif" font-size="16" font-weight="bold" text-anchor="middle">
    <text x="140" y="35" fill="#475569">Taula correcta</text>
    <text x="420" y="35" fill="#475569">Taula rebuda</text>
  </g>
  <rect x="20" y="55" width="240" height="150" fill="#ffffff"/>
  <rect x="300" y="55" width="240" height="150" fill="#ffffff"/>
  <rect x="420" y="105" width="60" height="50" fill="#fee2e2"/>
  <rect x="300" y="155" width="60" height="50" fill="#fee2e2"/>
  <g fill="none" stroke="#94a3b8" stroke-width="1.5">
    <path d="M20 55 H260 V205 H20 Z M80 55 V205 M140 55 V205 M200 55 V205 M20 105 H260 M20 155 H260"/>
    <path d="M300 55 H540 V205 H300 Z M360 55 V205 M420 55 V205 M480 55 V205 M300 105 H540 M300 155 H540"/>
  </g>
  <g font-family="monospace" font-size="23" text-anchor="middle" fill="#334155">
    <text x="50" y="88">0</text>
    <text x="110" y="88">1</text>
    <text x="170" y="88">2</text>
    <text x="230" y="88">3</text>
    <text x="50" y="138">4</text>
    <text x="110" y="138">5</text>
    <text x="170" y="138">6</text>
    <text x="230" y="138">7</text>
    <text x="50" y="188">8</text>
    <text x="110" y="188">9</text>
    <text x="170" y="188">10</text>
    <text x="230" y="188">11</text>
    <text x="330" y="88">0</text>
    <text x="390" y="88">1</text>
    <text x="450" y="88">2</text>
    <text x="510" y="88">3</text>
    <text x="330" y="138">4</text>
    <text x="390" y="138">5</text>
    <text x="450" y="138" fill="#b91c1c" font-weight="bold">99</text>
    <text x="510" y="138">7</text>
    <text x="330" y="188" fill="#b91c1c" font-weight="bold">57</text>
    <text x="390" y="188">9</text>
    <text x="450" y="188">10</text>
    <text x="510" y="188">11</text>
  </g>
  <g fill="none" stroke="#dc2626" stroke-width="2.5">
    <ellipse cx="450" cy="130" rx="23" ry="17"/>
    <ellipse cx="330" cy="180" rx="23" ry="17"/>
    <path d="M469 144 L477 151 M350 194 L358 201"/>
  </g>
  <g font-family="serif" font-size="14" font-style="italic" fill="#dc2626">
    <text x="469" y="118">6</text>
    <text x="349" y="168">8</text>
  </g>
  <path d="M270 120 H283 V113 L294 130 L283 147 V140 H270 Z" fill="#94a3b8"/>
  <rect x="120" y="224" width="320" height="38" rx="5" fill="#fff1f2" stroke="#fca5a5"/>
  <text x="140" y="248" font-family="sans-serif" font-size="14" fill="#991b1b">Números fora de lloc:</text>
  <text x="370" y="249" font-family="monospace" font-size="22" font-weight="bold" text-anchor="middle" fill="#b91c1c">99 57</text>
</svg>

El número `99` ocupa la casella on hauria d'estar el `6`, mentre que el número `57` ocupa la casella on hauria d'estar el `8`.

Escriu un programa que detecte i mostre tots els números que no ocupen la posició que els correspon.

## Entrada

La primera línia conté dos nombres enters positius $F$ i $C$, que indiquen el nombre de files i columnes de la taula, respectivament.

A continuació venen $F$ línies, cadascuna amb $C$ nombres enters separats per espais.

## Eixida

Mostra els números que estan fora de lloc, separats per espais, en el mateix ordre en què apareixen en la taula, recorrent-la d'esquerra a dreta i de dalt a baix.

S'han de mostrar els valors incorrectes, no els valors que haurien d'ocupar les seues posicions.

Si tots els números estan en la posició correcta, mostra una línia buida.

<details>
<summary>🤫 Consell</summary>

No necessites generar la taula correcta ni emmagatzemar-la en una matriu.

Utilitza un comptador que indique quin número esperes trobar en cada casella.

Recorda incrementar aquest comptador independentment de si el número llegit és correcte o no.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int f = sc.nextInt();
        int c = sc.nextInt();

        int esperat = 0;

        for (int i = 0; i < f; i++) {
            for (int j = 0; j < c; j++) {
                int numero = sc.nextInt();

                if (numero != esperat) {
                    System.out.print(numero + " ");
                }

                esperat++;
            }
        }

        System.out.println();
    }
}
```

```python
f, c = map(int, input().split())

esperat = 0

for i in range(f):
    fila = list(map(int, input().split()))

    for j in range(c):
        numero = fila[j]

        if numero != esperat:
            print(numero, end=" ")

        esperat += 1

print()
```

## Tests

### Test
```input
3 4
0  1  2  3
4  5 99  7
57 9 10 11
```
```output
99 57
```
#### Explanation
El 99 està en la posició del 6 i el 57 està en la posició del 8.

### Test
```input
5 3
0  67  2
3   4 54
6   7  8
9  10 11
0  13 14
```
```output
67 54 0
```
#### Explanation
Els números incorrectes ocupen les posicions corresponents als valors 1, 5 i 12.

### Test
```input
4 1
0
1
22
3
```
```output
22
```

### Test
```input
1 5
0 111 2 3 4
```
```output
111
```

### Test
```input
2 3
0 1 2
3 4 5
```
```output
```
#### Explanation
Tots els números estan en la posició correcta.

### Test
```input
2 3
0 2 1
3 4 5
```
```output
2 1
```
#### Explanation
Encara que tots els números pertanyen a la seqüència original, el 2 i l'1 han intercanviat les seues posicions.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 220" width="100%">
  <rect width="560" height="220" rx="8" fill="#faf8f2"/>
  <rect x="130" y="65" width="300" height="120" fill="#ffffff"/>
  <rect x="230" y="65" width="200" height="60" fill="#fee2e2"/>
  <path d="M130 65 H430 V185 H130 Z M230 65 V185 M330 65 V185 M130 125 H430" fill="none" stroke="#94a3b8" stroke-width="1.5"/>
  <g font-family="monospace" font-size="28" text-anchor="middle" fill="#334155">
    <text x="180" y="105">0</text>
    <text x="280" y="105" fill="#b91c1c" font-weight="bold">2</text>
    <text x="380" y="105" fill="#b91c1c" font-weight="bold">1</text>
    <text x="180" y="165">3</text>
    <text x="280" y="165">4</text>
    <text x="380" y="165">5</text>
  </g>
  <path d="M280 60 Q330 5 380 60" fill="none" stroke="#dc2626" stroke-width="2.5"/>
  <path d="M370 55 L380 60 L381 48" fill="none" stroke="#dc2626" stroke-width="2.5"/>
  <path d="M380 62 Q330 27 280 62" fill="none" stroke="#dc2626" stroke-width="2.5"/>
  <path d="M290 57 L280 62 L280 50" fill="none" stroke="#dc2626" stroke-width="2.5"/>
  <text x="280" y="207" font-family="sans-serif" font-size="14" text-anchor="middle" fill="#b91c1c">Dues caselles incorrectes</text>
</svg>

### Test
```input
2 3
10 11 12
13 14 15
```
```output
10 11 12 13 14 15
```

### Test
```input
2 4
0 1 2 3
4 5 6 -1
```
```output
-1
```

### Test
```input
1 1
0
```
```output
```

### Test
```input
1 1
7
```
```output
7
```

### Test
```input
2 3
0 0 0
0 0 0
```
```output
0 0 0 0 0
```
