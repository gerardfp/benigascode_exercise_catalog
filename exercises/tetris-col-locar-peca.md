---
slug: tetris-col-locar-peca
difficulty: 6.0
tags: [arrays, matrices, loops]
---
# Tetris, col·locar una peça

![imatge.png](assets/tetris-col-locar-peca-img0.png)


Al Tetris, les peces estan formades per quatre blocs units. En aquesta versió simplificada, cada peça es representa amb una matriu de **2 files i C columnes**. Els quatre blocs de la peça estan marcats amb `1`.

Busca la posició més baixa on es puga superposar la peça al tauler **sense que cap `1` de la peça coincidisca amb un `1` del tauler**. Comença provant les dues últimes files i, si hi ha col·lisió, prova una fila més amunt. Repeteix fins a trobar una posició vàlida. No cal simular el moviment real de caiguda.

## Input

La primera línia conté `F` i `C`, les dimensions del tauler. 

A continuació, hi ha les `F` files i les `C` columnes del tauler (`0` o `1`). 

Finalment, hi ha **2** files de `C` valors que descriuen la peça, amb exactament quatre `1`.

## Output

Mostra les el tauler després de col·locar la peça. 

Si no hi ha cap posició vàlida, mostra `GAME OVER`.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);

    int f = sc.nextInt();
    int c = sc.nextInt();

    int[][] tablero = new int[f][c];
    int[][] pieza = new int[2][c];

    // Leer el tablero
    for (int i = 0; i < f; i++) {
        for (int j = 0; j < c; j++) {
            tablero[i][j] = sc.nextInt();
        }
    }

    // Leer la pieza
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < c; j++) {
            pieza[i][j] = sc.nextInt();
        }
    }

    // Buscar una posición válida desde abajo
    int posicion = -1;

    for (int fila = f - 2; fila >= 0; fila--) {
        boolean colision = false;

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < c; j++) {
                if (pieza[i][j] == 1 && tablero[fila + i][j] == 1) {
                    colision = true;
                }
            }
        }

        if (!colision) {
            posicion = fila;
            break;
        }
    }

    // Comprobar si la pieza cabe
    if (posicion == -1) {
        IO.println("GAME OVER");
        return;
    }

    // Colocar la pieza
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < c; j++) {
            if (pieza[i][j] == 1) {
                tablero[posicion + i][j] = 1;
            }
        }
    }

    // Mostrar el tablero resultante
    for (int i = 0; i < f; i++) {
        for (int j = 0; j < c; j++) {
            if (j > 0) IO.print(" ");
            IO.print(tablero[i][j]);
        }
        IO.println();
    }
}
```

## Tests

### Test
```input
5 6
0 0 0 0 0 0
0 0 0 0 0 1
0 0 1 1 1 1
0 0 1 1 0 1
0 0 1 1 1 1

0 1 1 0 0 0
0 0 1 1 0 0
```
```output
0 1 1 0 0 0
0 0 1 1 0 1
0 0 1 1 1 1
0 0 1 1 0 1
0 0 1 1 1 1
```
#### Explanation
La peça no encaixa en les posicions inferiors perquè coincideix amb blocs ocupats. La primera posició lliure és a les files 0 i 1.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 887 380" role="img" aria-label="La peça puja fins a trobar espai">
<rect width="887" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">La peça puja fins a trobar espai</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="192" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M401 199 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="426" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="224" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M401 231 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="426" y="224" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M433 231 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="458" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<text x="32" y="294" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 6):</text>
<rect x="32" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="294" font-family="Arial,sans-serif" font-size="13" fill="#be123c">Vermell: col·lisió</text>
<text x="660" y="294" font-family="Arial,sans-serif" font-size="13" fill="#047857">Posició final: files 0 i 1</text>
</svg>

### Test
```input
5 6
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 1
1 0 0 0 0 1

0 1 1 0 0 0
0 0 1 1 0 0
```
```output
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 1 1 0 0 1
1 0 1 1 0 1
```
#### Explanation
La peça es pot col·locar directament a les dues últimes files, sense cap col·lisió.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 887 380" role="img" aria-label="La peça encaixa al fons">
<rect width="887" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">La peça encaixa al fons</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="224" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="224" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="224" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="224" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<text x="32" y="294" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 6):</text>
<rect x="32" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="294" font-family="Arial,sans-serif" font-size="13" fill="#047857">Sense col·lisió</text>
<text x="660" y="294" font-family="Arial,sans-serif" font-size="13" fill="#047857">Posició final: files 3 i 4</text>
</svg>

### Test
```input
5 5
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 1 0
1 1 0 0 0

0 1 1 0 0
0 1 1 0 0
```
```output
0 0 0 0 0
0 0 0 0 0
0 1 1 0 0
0 1 1 1 0
1 1 0 0 0
```
#### Explanation
La primera prova, a les files 3 i 4, provoca una col·lisió amb un bloc de la fila 4. En pujar una fila, la peça encaixa.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 855 380" role="img" aria-label="Cal evitar una col·lisió">
<rect width="855" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">Cal evitar una col·lisió</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="224" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M369 231 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="394" y="224" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="224" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="224" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="32" y="294" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 5):</text>
<rect x="32" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="306" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="306" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="330" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="330" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="294" font-family="Arial,sans-serif" font-size="13" fill="#be123c">Vermell: col·lisió</text>
<text x="660" y="294" font-family="Arial,sans-serif" font-size="13" fill="#047857">Posició final: files 2 i 3</text>
</svg>

### Test
```input
4 6
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0

0 1 1 1 1 0
0 0 0 0 0 0
```
```output
0 0 0 0 0 0
0 0 0 0 0 0
0 1 1 1 1 0
0 0 0 0 0 0
```
#### Explanation
El tauler és buit i la peça es col·loca en la posició més baixa. La segona fila de la peça no conté blocs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 887 380" role="img" aria-label="Tauler buit">
<rect width="887" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">Tauler buit</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="32" y="262" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 6):</text>
<rect x="32" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="262" font-family="Arial,sans-serif" font-size="13" fill="#047857">Sense col·lisió</text>
<text x="660" y="262" font-family="Arial,sans-serif" font-size="13" fill="#047857">Posició final: files 2 i 3</text>
</svg>

### Test
```input
3 4
1 1 1 1
1 1 1 1
1 1 1 1

0 1 1 0
0 1 1 0
```
```output
GAME OVER
```
#### Explanation
Totes les posicions possibles produeixen una col·lisió. Per això, el resultat és `GAME OVER`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 823 380" role="img" aria-label="No hi ha cap posició lliure">
<rect width="823" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">No hi ha cap posició lliure</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M369 135 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="394" y="128" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M401 135 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="426" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M369 167 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="394" y="160" width="32" height="32" fill="#e85d42" stroke="#9ca3af" stroke-width="1.4"/><path d="M401 167 l18 18 m0 -18 l-18 18" stroke="white" stroke-width="3"/><rect x="426" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<text x="660" y="225" font-family="Arial,sans-serif" font-size="17" font-weight="bold" fill="#be123c">GAME OVER</text>
<text x="32" y="230" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 4):</text>
<rect x="32" y="242" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="242" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="242" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="242" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="266" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="266" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="266" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="266" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="230" font-family="Arial,sans-serif" font-size="13" fill="#be123c">Vermell: col·lisió</text>
</svg>

### Test
```input
4 6
0 0 0 0 0 0
0 0 0 0 0 0
1 0 0 0 0 1
1 0 0 0 0 1

0 1 1 0 0 0
0 0 1 1 0 0
```
```output
0 0 0 0 0 0
0 0 0 0 0 0
1 1 1 0 0 1
1 0 1 1 0 1
```
#### Explanation
La peça ocupa les caselles lliures entre els blocs laterals, sense cap col·lisió.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 887 380" role="img" aria-label="La peça encaixa entre blocs">
<rect width="887" height="380" fill="#f8fafc"/>
<text x="32" y="36" font-family="Arial,sans-serif" font-size="22" font-weight="bold" fill="#172033">La peça encaixa entre blocs</text>
<text x="32" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">TAULER INICIAL</text>
<text x="330" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">PROVA DE COL·LOCACIÓ</text>
<text x="660" y="78" font-family="Arial,sans-serif" font-size="13" font-weight="bold" fill="#334155">RESULTAT</text>
<rect x="32" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="64" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="96" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="160" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="192" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="330" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="330" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="362" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="394" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="426" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="458" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="490" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<rect x="660" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="96" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="128" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="160" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="160" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="160" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="660" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="692" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="724" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="756" y="192" width="32" height="32" fill="#35a8c8" stroke="#9ca3af" stroke-width="1.4"/><rect x="788" y="192" width="32" height="32" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="820" y="192" width="32" height="32" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/>
<text x="32" y="262" font-family="Arial,sans-serif" font-size="13" fill="#334155">Peça (2 × 6):</text>
<rect x="32" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="274" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="274" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="32" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="56" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="80" y="298" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="104" y="298" width="24" height="24" fill="#475569" stroke="#9ca3af" stroke-width="1.4"/><rect x="128" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/><rect x="152" y="298" width="24" height="24" fill="#ffffff" stroke="#9ca3af" stroke-width="1.4"/>
<text x="330" y="262" font-family="Arial,sans-serif" font-size="13" fill="#047857">Sense col·lisió</text>
<text x="660" y="262" font-family="Arial,sans-serif" font-size="13" fill="#047857">Posició final: files 2 i 3</text>
</svg>
