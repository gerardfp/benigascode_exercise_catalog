---
slug: calendari-cal
difficulty: 3.0
tags: [loops, conditionals, modulo, formatted-output, scanner]
---
# La comanda cal

En els sistemes Unix i Linux, la comanda `cal` permet mostrar un calendari en el terminal.

Escriu un programa que reproduïsca el funcionament d'aquesta comanda. Donats el nombre de dies d'un mes i el dia de la setmana en què comença, hauràs de generar el calendari corresponent.

A diferència dels calendaris que utilitzem habitualment, la primera columna correspon al diumenge i l'última al dissabte.

Per exemple, un mes de 31 dies que comença en dimarts tindria aquest aspecte:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 365" width="100%">
  <rect width="560" height="365" rx="8" fill="#eee9e0"/>
  <rect x="57" y="27" width="456" height="320" rx="8" fill="#c9c1b4"/>
  <rect x="50" y="20" width="456" height="320" rx="8" fill="#fffdf8" stroke="#d6cec1"/>
  <rect x="50" y="20" width="456" height="64" rx="8" fill="#b83d3d"/>
  <rect x="50" y="65" width="456" height="19" fill="#b83d3d"/>
  <g fill="#732929">
    <circle cx="125" cy="33" r="9"/>
    <circle cx="431" cy="33" r="9"/>
  </g>
  <g fill="#64748b" stroke="#475569">
    <rect x="120" y="6" width="10" height="33" rx="5"/>
    <rect x="426" y="6" width="10" height="33" rx="5"/>
  </g>
  <text x="278" y="64" font-family="sans-serif" font-size="24" font-weight="bold" text-anchor="middle" fill="#ffffff">CALENDARI</text>
  <rect x="68" y="96" width="60" height="222" fill="#fff0eb"/>
  <rect x="428" y="96" width="60" height="222" fill="#fff0eb"/>
  <g stroke="#e4ddd2" stroke-width="1">
    <path d="M68 126 H488 M68 164 H488 M68 202 H488 M68 240 H488 M68 278 H488 M68 316 H488"/>
    <path d="M128 96 V316 M188 96 V316 M248 96 V316 M308 96 V316 M368 96 V316 M428 96 V316"/>
  </g>
  <g font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle">
    <text x="98" y="116" fill="#b83d3d">Su</text>
    <text x="158" y="116" fill="#475569">Mo</text>
    <text x="218" y="116" fill="#475569">Tu</text>
    <text x="278" y="116" fill="#475569">We</text>
    <text x="338" y="116" fill="#475569">Th</text>
    <text x="398" y="116" fill="#475569">Fr</text>
    <text x="458" y="116" fill="#b83d3d">Sa</text>
  </g>
  <circle cx="218" cy="145" r="16" fill="#b83d3d"/>
  <g font-family="monospace" font-size="18" text-anchor="middle" fill="#334155">
    <text x="218" y="151" fill="#ffffff" font-weight="bold">1</text>
    <text x="278" y="151">2</text>
    <text x="338" y="151">3</text>
    <text x="398" y="151">4</text>
    <text x="458" y="151" fill="#b83d3d">5</text>
    <text x="98" y="189" fill="#b83d3d">6</text>
    <text x="158" y="189">7</text>
    <text x="218" y="189">8</text>
    <text x="278" y="189">9</text>
    <text x="338" y="189">10</text>
    <text x="398" y="189">11</text>
    <text x="458" y="189" fill="#b83d3d">12</text>
    <text x="98" y="227" fill="#b83d3d">13</text>
    <text x="158" y="227">14</text>
    <text x="218" y="227">15</text>
    <text x="278" y="227">16</text>
    <text x="338" y="227">17</text>
    <text x="398" y="227">18</text>
    <text x="458" y="227" fill="#b83d3d">19</text>
    <text x="98" y="265" fill="#b83d3d">20</text>
    <text x="158" y="265">21</text>
    <text x="218" y="265">22</text>
    <text x="278" y="265">23</text>
    <text x="338" y="265">24</text>
    <text x="398" y="265">25</text>
    <text x="458" y="265" fill="#b83d3d">26</text>
    <text x="98" y="303" fill="#b83d3d">27</text>
    <text x="158" y="303">28</text>
    <text x="218" y="303">29</text>
    <text x="278" y="303">30</text>
    <text x="338" y="303">31</text>
  </g>
</svg>

En el terminal, el calendari es mostrarà de la manera següent:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="100%">
  <rect width="560" height="280" rx="8" fill="#e2e8f0"/>
  <rect x="20" y="15" width="520" height="250" rx="7" fill="#252525"/>
  <rect x="20" y="15" width="520" height="32" rx="7" fill="#404040"/>
  <circle cx="38" cy="31" r="5" fill="#e66b65"/>
  <circle cx="55" cy="31" r="5" fill="#e8bc54"/>
  <circle cx="72" cy="31" r="5" fill="#75b96b"/>
  <text x="280" y="35" font-family="monospace" font-size="12" text-anchor="middle" fill="#d4d4d4">Terminal</text>
  <text x="42" y="75" font-family="monospace" font-size="16" fill="#86efac">$ cal</text>
  <g font-family="monospace" font-size="19" text-anchor="middle" fill="#eeeeee">
    <text x="70" y="106">Su</text>
    <text x="140" y="106">Mo</text>
    <text x="210" y="106">Tu</text>
    <text x="280" y="106">We</text>
    <text x="350" y="106">Th</text>
    <text x="420" y="106">Fr</text>
    <text x="490" y="106">Sa</text>
    <text x="210" y="133">1</text>
    <text x="280" y="133">2</text>
    <text x="350" y="133">3</text>
    <text x="420" y="133">4</text>
    <text x="490" y="133">5</text>
    <text x="70" y="160">6</text>
    <text x="140" y="160">7</text>
    <text x="210" y="160">8</text>
    <text x="280" y="160">9</text>
    <text x="350" y="160">10</text>
    <text x="420" y="160">11</text>
    <text x="490" y="160">12</text>
    <text x="70" y="187">13</text>
    <text x="140" y="187">14</text>
    <text x="210" y="187">15</text>
    <text x="280" y="187">16</text>
    <text x="350" y="187">17</text>
    <text x="420" y="187">18</text>
    <text x="490" y="187">19</text>
    <text x="70" y="214">20</text>
    <text x="140" y="214">21</text>
    <text x="210" y="214">22</text>
    <text x="280" y="214">23</text>
    <text x="350" y="214">24</text>
    <text x="420" y="214">25</text>
    <text x="490" y="214">26</text>
    <text x="70" y="241">27</text>
    <text x="140" y="241">28</text>
    <text x="210" y="241">29</text>
    <text x="280" y="241">30</text>
    <text x="350" y="241">31</text>
  </g>
</svg>

## Entrada

L'entrada conté dos nombres enters:

- $N$: el nombre de dies del mes (28, 29, 30 o 31).
- $D$: el dia de la setmana en què comença el mes, segons la numeració següent:

| Valor | Dia de la setmana | Abreviatura |
|:---:|---|:---:|
| 0 | Diumenge | Su |
| 1 | Dilluns | Mo |
| 2 | Dimarts | Tu |
| 3 | Dimecres | We |
| 4 | Dijous | Th |
| 5 | Divendres | Fr |
| 6 | Dissabte | Sa |

## Eixida

Mostra el calendari del mes amb la capçalera següent:

```text
Su Mo Tu We Th Fr Sa
```

Cada dia ha d'ocupar dues posicions, alineat a la dreta, i ha d'estar separat del següent per un espai.

Els dies d'una sola xifra han de tindre un espai davant.

Cada setmana ha d'ocupar una línia diferent.

Les posicions buides de la primera setmana han d'ocupar el mateix espai que ocuparia un dia i el seu separador.

<details>
<summary>🤫 Consell: com alinear els nombres?</summary>

En Java pots utilitzar `printf()` per mostrar un nombre reservant un mínim de dues posicions:

```java
System.out.printf("%2d", dia);
```

En Python pots utilitzar una cadena amb format:

```python
print(f"{dia:2d}", end="")
```

D'aquesta manera, els nombres d'una xifra quedaran alineats amb els de dues xifres.

</details>

<details>
<summary>🤫 Consell: quan cal fer un salt de línia?</summary>

Imagina que totes les posicions del calendari estan numerades consecutivament, començant per 0, incloses les posicions buides de la primera setmana.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 265" width="100%">
  <rect width="560" height="265" rx="6" fill="#faf7ef"/>
  <g font-family="monospace" font-size="15" text-anchor="middle" font-weight="bold" fill="#64748b">
    <text x="70" y="28">Su</text>
    <text x="140" y="28">Mo</text>
    <text x="210" y="28">Tu</text>
    <text x="280" y="28">We</text>
    <text x="350" y="28">Th</text>
    <text x="420" y="28">Fr</text>
    <text x="490" y="28">Sa</text>
  </g>
  <g fill="#e7e5e4" stroke="#cbd5e1">
    <rect x="39" y="42" width="62" height="65" rx="4"/>
    <rect x="109" y="42" width="62" height="65" rx="4"/>
  </g>
  <g fill="#ffffff" stroke="#cbd5e1">
    <rect x="179" y="42" width="62" height="65" rx="4"/>
    <rect x="249" y="42" width="62" height="65" rx="4"/>
    <rect x="319" y="42" width="62" height="65" rx="4"/>
    <rect x="389" y="42" width="62" height="65" rx="4"/>
    <rect x="39" y="121" width="62" height="65" rx="4"/>
    <rect x="109" y="121" width="62" height="65" rx="4"/>
    <rect x="179" y="121" width="62" height="65" rx="4"/>
    <rect x="249" y="121" width="62" height="65" rx="4"/>
    <rect x="319" y="121" width="62" height="65" rx="4"/>
    <rect x="389" y="121" width="62" height="65" rx="4"/>
  </g>
  <g fill="#fee2e2" stroke="#b83d3d" stroke-width="2">
    <rect x="459" y="42" width="62" height="65" rx="4"/>
    <rect x="459" y="121" width="62" height="65" rx="4"/>
  </g>
  <g font-family="monospace" font-size="12" text-anchor="middle" fill="#64748b">
    <text x="70" y="58">0</text>
    <text x="140" y="58">1</text>
    <text x="210" y="58">2</text>
    <text x="280" y="58">3</text>
    <text x="350" y="58">4</text>
    <text x="420" y="58">5</text>
    <text x="490" y="58" fill="#b83d3d">6</text>
    <text x="70" y="137">7</text>
    <text x="140" y="137">8</text>
    <text x="210" y="137">9</text>
    <text x="280" y="137">10</text>
    <text x="350" y="137">11</text>
    <text x="420" y="137">12</text>
    <text x="490" y="137" fill="#b83d3d">13</text>
  </g>
  <g font-family="monospace" font-size="23" text-anchor="middle" fill="#334155">
    <text x="210" y="91">1</text>
    <text x="280" y="91">2</text>
    <text x="350" y="91">3</text>
    <text x="420" y="91">4</text>
    <text x="490" y="91">5</text>
    <text x="70" y="170">6</text>
    <text x="140" y="170">7</text>
    <text x="210" y="170">8</text>
    <text x="280" y="170">9</text>
    <text x="350" y="170">10</text>
    <text x="420" y="170">11</text>
    <text x="490" y="170">12</text>
  </g>
  <rect x="95" y="205" width="370" height="42" rx="5" fill="#b83d3d"/>
  <text x="280" y="231" font-family="monospace" font-size="17" text-anchor="middle" fill="#ffffff">posicio % 7 == 6</text>
</svg>

Observa les posicions que corresponen als dissabtes: 6, 13, 20, 27...

Què tenen en comú quan calculem el residu de dividir-les entre 7?

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int d = sc.nextInt();

        System.out.println("Su Mo Tu We Th Fr Sa");

        for (int i = 0; i < d; i++) {
            System.out.print("   ");
        }

        for (int dia = 1; dia <= n; dia++) {
            System.out.printf("%2d", dia);

            if ((d + dia) % 7 == 0 || dia == n) {
                System.out.println();
            } else {
                System.out.print(" ");
            }
        }
    }
}
```

```python
n, d = map(int, input().split())

print("Su Mo Tu We Th Fr Sa")

print("   " * d, end="")

for dia in range(1, n + 1):
    print(f"{dia:2d}", end="")

    if (d + dia) % 7 == 0 or dia == n:
        print()
    else:
        print(" ", end="")
```

## Tests

### Test
```input
31 0
```
```output
Su Mo Tu We Th Fr Sa
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29 30 31
```
#### Explanation
El mes té 31 dies i comença en diumenge. Per tant, no hi ha cap posició buida al principi de la primera setmana.

### Test
```input
31 1
```
```output
Su Mo Tu We Th Fr Sa
    1  2  3  4  5  6
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31
```
#### Explanation
El mes comença en dilluns. La primera posició del calendari queda buida.

### Test
```input
30 2
```
```output
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30
```

### Test
```input
29 2
```
```output
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29
```

### Test
```input
29 3
```
```output
Su Mo Tu We Th Fr Sa
          1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29
```

### Test
```input
28 4
```
```output
Su Mo Tu We Th Fr Sa
             1  2  3
 4  5  6  7  8  9 10
11 12 13 14 15 16 17
18 19 20 21 22 23 24
25 26 27 28
```

### Test
```input
30 5
```
```output
Su Mo Tu We Th Fr Sa
                1  2
 3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
```

### Test
```input
31 6
```
```output
Su Mo Tu We Th Fr Sa
                   1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28 29
30 31
```
#### Explanation
El mes comença en dissabte i necessita sis files per mostrar tots els dies.

### Test
```input
28 0
```
```output
Su Mo Tu We Th Fr Sa
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
```
#### Explanation
El calendari ocupa exactament quatre setmanes completes.

### Test
```input
29 0
```
```output
Su Mo Tu We Th Fr Sa
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29
```

### Test
```input
31 5
```
```output
Su Mo Tu We Th Fr Sa
                1  2
 3  4  5  6  7  8  9
10 11 12 13 14 15 16
17 18 19 20 21 22 23
24 25 26 27 28 29 30
31
```
