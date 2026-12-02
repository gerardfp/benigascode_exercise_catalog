---
slug: hansel-i-gretel
difficulty: 4.5
tags: [arrays, matrices, loops, nested-loops, simulation, coordinates, scanner]
---
# Hänsel i Gretel

Hänsel i Gretel són dos germans que viuen amb una família de llenyataires. Un dia, mentre passegen pel bosc, deixen un rastre d'engrunes de pa per poder trobar el camí de tornada a casa.

Quan arriba la nit, els germans es troben perduts enmig del bosc. Per sort, encara poden veure les engrunes que han deixat durant el camí.

Ajuda Hänsel i Gretel a tornar a casa seguint el rastre d'engrunes!

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" width="100%">
  <rect width="600" height="320" rx="8" fill="#e9e3c9"/>
  <circle cx="490" cy="65" r="37" fill="#fff5c2"/>
  <path d="M0 180 Q100 95 200 180 Q330 65 450 175 Q530 120 600 160 V320 H0 Z" fill="#a7b895"/>
  <path d="M0 225 Q140 150 280 220 Q440 140 600 210 V320 H0 Z" fill="#718e65"/>
  <g fill="#385e46">
    <path d="M25 35 L-15 145 H8 L-25 210 H75 L42 145 H65 Z"/>
    <path d="M100 20 L60 125 H83 L45 200 H155 L117 125 H140 Z"/>
    <path d="M220 40 L180 145 H200 L165 220 H275 L240 145 H260 Z"/>
    <path d="M380 15 L340 125 H360 L325 205 H435 L400 125 H420 Z"/>
    <path d="M570 30 L530 140 H550 L515 220 H625 L590 140 H610 Z"/>
  </g>
  <g fill="#70513c">
    <rect x="20" y="195" width="12" height="40"/>
    <rect x="94" y="185" width="12" height="40"/>
    <rect x="214" y="205" width="12" height="40"/>
    <rect x="374" y="190" width="12" height="40"/>
    <rect x="564" y="205" width="12" height="40"/>
  </g>
  <path d="M465 320 Q490 275 395 260 Q300 245 245 275 Q150 315 135 240 L130 220" fill="none" stroke="#c6ad7d" stroke-width="42" stroke-linecap="round"/>
  <rect x="72" y="142" width="120" height="85" fill="#e8c28c" stroke="#795548" stroke-width="2"/>
  <path d="M55 147 L132 83 L210 147 Z" fill="#a45b43" stroke="#795548" stroke-width="2"/>
  <rect x="163" y="92" width="17" height="40" fill="#795548"/>
  <rect x="120" y="179" width="27" height="48" rx="2" fill="#795548"/>
  <rect x="84" y="164" width="25" height="26" fill="#fff0a5" stroke="#795548" stroke-width="3"/>
  <rect x="157" y="164" width="25" height="26" fill="#fff0a5" stroke="#795548" stroke-width="3"/>
  <path d="M96 164 V190 M84 177 H109 M169 164 V190 M157 177 H182" stroke="#795548" stroke-width="2"/>
  <g fill="#ffe4a0" stroke="#967044" stroke-width="1">
    <ellipse cx="145" cy="245" rx="5" ry="3" transform="rotate(20 145 245)"/>
    <ellipse cx="165" cy="268" rx="5" ry="3"/>
    <ellipse cx="195" cy="282" rx="5" ry="3"/>
    <ellipse cx="228" cy="278" rx="5" ry="3"/>
    <ellipse cx="260" cy="265" rx="5" ry="3"/>
    <ellipse cx="295" cy="256" rx="5" ry="3"/>
    <ellipse cx="330" cy="254" rx="5" ry="3"/>
    <ellipse cx="365" cy="258" rx="5" ry="3"/>
    <ellipse cx="400" cy="270" rx="5" ry="3"/>
  </g>
  <g stroke="#493a30" stroke-width="5" stroke-linecap="round">
    <path d="M449 267 L445 289 M463 267 L469 289"/>
    <path d="M495 267 L490 289 M508 267 L513 289"/>
  </g>
  <rect x="440" y="230" width="30" height="39" rx="7" fill="#587caa"/>
  <path d="M488 231 H514 L523 272 H479 Z" fill="#b85d52"/>
  <circle cx="455" cy="216" r="16" fill="#e9bd91"/>
  <circle cx="501" cy="216" r="16" fill="#e9bd91"/>
  <path d="M439 214 Q436 192 455 194 Q477 195 471 214 L459 204 L449 211 Z" fill="#795548"/>
  <path d="M485 218 Q478 193 501 193 Q522 193 518 218 L507 205 L494 205 Z" fill="#c69a43"/>
  <circle cx="485" cy="224" r="7" fill="#c69a43"/>
  <circle cx="517" cy="224" r="7" fill="#c69a43"/>
  <g fill="#493a30">
    <circle cx="450" cy="217" r="1.8"/>
    <circle cx="460" cy="217" r="1.8"/>
    <circle cx="496" cy="217" r="1.8"/>
    <circle cx="506" cy="217" r="1.8"/>
  </g>
  <path d="M441 240 L430 253 M469 240 L481 250 M488 240 L481 250 M514 240 L525 253" fill="none" stroke="#e9bd91" stroke-width="6" stroke-linecap="round"/>
  <g fill="#f3e5b5">
    <circle cx="35" cy="275" r="3"/>
    <circle cx="55" cy="295" r="3"/>
    <circle cx="300" cy="210" r="3"/>
    <circle cx="550" cy="280" r="3"/>
  </g>
</svg>

El bosc es representa mitjançant una matriu de caràcters:

| Caràcter | Significat |
|---|---|
| `A` | La casa dels germans. |
| `H` | La posició de Hänsel i Gretel. |
| `.` | Una engruna de pa. |
| `#` | El límit del mapa. |
| Espai en blanc | Una casella buida del bosc. |

Els germans només poden desplaçar-se a una casella adjacent que continga una engruna de pa, en una de les quatre direccions possibles: amunt, avall, esquerra o dreta.

Cada vegada que es desplacen:

- La casella que abandonen es converteix en un espai en blanc.
- Recullen l'engruna de la nova casella.
- La nova casella passa a estar ocupada per Hänsel i Gretel (`H`).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 230" width="100%">
  <rect width="560" height="230" rx="8" fill="#f5efdf"/>
  <g font-family="sans-serif" font-size="15" font-weight="bold" text-anchor="middle" fill="#52634a">
    <text x="125" y="28">Abans del moviment</text>
    <text x="435" y="28">Després del moviment</text>
  </g>
  <g fill="#dbe5ca" stroke="#819674">
    <rect x="25" y="45" width="200" height="150" rx="3"/>
    <rect x="335" y="45" width="200" height="150" rx="3"/>
  </g>
  <g stroke="#a3b597" fill="none">
    <path d="M75 45 V195 M125 45 V195 M175 45 V195 M25 95 H225 M25 145 H225"/>
    <path d="M385 45 V195 M435 45 V195 M485 45 V195 M335 95 H535 M335 145 H535"/>
  </g>
  <g fill="#eac17d" stroke="#ad854b">
    <ellipse cx="50" cy="120" rx="6" ry="4"/>
    <ellipse cx="100" cy="120" rx="6" ry="4"/>
    <ellipse cx="150" cy="120" rx="6" ry="4"/>
    <ellipse cx="360" cy="120" rx="6" ry="4"/>
    <ellipse cx="410" cy="120" rx="6" ry="4"/>
  </g>
  <rect x="175" y="95" width="50" height="50" fill="#f5d4a0" stroke="#ad854b" stroke-width="2"/>
  <rect x="435" y="95" width="50" height="50" fill="#f5d4a0" stroke="#ad854b" stroke-width="2"/>
  <g font-family="monospace" font-size="25" font-weight="bold" text-anchor="middle" fill="#795548">
    <text x="200" y="129">H</text>
    <text x="460" y="129">H</text>
  </g>
  <path d="M192 155 H151 V149 L137 160 L151 171 V165 H192 Z" fill="#b77936"/>
  <path d="M245 110 H292 V100 L315 120 L292 140 V130 H245 Z" fill="#819674"/>
  <g font-family="sans-serif" font-size="12" text-anchor="middle" fill="#52634a">
    <text x="460" y="213">Engruna recollida</text>
    <text x="510" y="82">Buit</text>
  </g>
  <path d="M510 85 V115" stroke="#52634a" stroke-dasharray="3 3"/>
</svg>

Els germans continuen avançant fins que han recollit totes les engrunes del camí i arriben a una casella adjacent a la casa.

No han d'entrar a la casella de la casa (`A`).

Escriu un programa que simule el recorregut i mostre com queda el mapa del bosc després de cada moviment.

## Entrada

La primera línia conté un nombre enter $F$, que indica el nombre de files del mapa.

A continuació venen $F$ línies que representen el mapa del bosc. Totes les files tenen la mateixa longitud.

El mapa està completament envoltat per un marc de coixinets (`#`).

Es garanteix que les engrunes formen un únic camí fins a la casa. En cada moment del recorregut, com a màxim hi haurà una engruna adjacent a Hänsel i Gretel.

## Eixida

Imprimeix el mapa inicial del bosc i, a continuació, el mapa resultant després de cadascun dels moviments dels germans.

El recorregut acaba quan ja no hi ha cap engruna adjacent a la seua posició.

No afegisques línies en blanc entre els diferents mapes.

<details>
<summary>🤫 Consell: llegir el mapa</summary>

Com que els espais en blanc formen part del mapa, cal llegir cada fila completa.

En Java pots llegir el mapa de la manera següent:

```java
int f = sc.nextInt();
sc.nextLine();

char[][] mapa = new char[f][];

for (int i = 0; i < f; i++) {
    mapa[i] = sc.nextLine().toCharArray();
}
```

</details>

<details>
<summary>🤫 Consell: buscar les engrunes adjacents</summary>

Una vegada localitzada la posició dels germans, només cal comprovar les quatre caselles que els envolten.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 290" width="100%">
  <rect width="560" height="290" rx="8" fill="#f5efdf"/>
  <rect x="190" y="55" width="180" height="180" fill="#e4e9d8" stroke="#819674"/>
  <g fill="#b9cda6">
    <rect x="250" y="55" width="60" height="60"/>
    <rect x="190" y="115" width="60" height="60"/>
    <rect x="310" y="115" width="60" height="60"/>
    <rect x="250" y="175" width="60" height="60"/>
  </g>
  <rect x="250" y="115" width="60" height="60" fill="#eac17d"/>
  <path d="M250 55 V235 M310 55 V235 M190 115 H370 M190 175 H370" fill="none" stroke="#819674"/>
  <text x="280" y="155" font-family="monospace" font-size="28" font-weight="bold" text-anchor="middle" fill="#795548">H</text>
  <g fill="#526b48">
    <path d="M275 108 V85 H267 L280 70 L293 85 H285 V108 Z"/>
    <path d="M275 182 V205 H267 L280 220 L293 205 H285 V182 Z"/>
    <path d="M243 140 H220 V132 L205 145 L220 158 V150 H243 Z"/>
    <path d="M317 140 H340 V132 L355 145 L340 158 V150 H317 Z"/>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#52634a">
    <text x="280" y="36">mapa[f-1][c]</text>
    <text x="280" y="260">mapa[f+1][c]</text>
    <text x="105" y="150">mapa[f][c-1]</text>
    <text x="455" y="150">mapa[f][c+1]</text>
  </g>
  <path d="M190 145 H172 M370 145 H388" stroke="#819674" stroke-dasharray="3 3"/>
  <text x="280" y="280" font-family="sans-serif" font-size="12" text-anchor="middle" fill="#795548">Les caselles diagonals no es comproven.</text>
</svg>

El marc de coixinets que envolta el mapa garanteix que els germans mai estaran situats en una casella del límit. Per tant, pots consultar les quatre caselles adjacents sense eixir dels límits de la matriu.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int files = sc.nextInt();
        sc.nextLine();

        char[][] mapa = new char[files][];

        for (int i = 0; i < files; i++) {
            mapa[i] = sc.nextLine().toCharArray();
        }

        int f = 0;
        int c = 0;

        for (int i = 0; i < mapa.length; i++) {
            for (int j = 0; j < mapa[i].length; j++) {
                if (mapa[i][j] == 'H') {
                    f = i;
                    c = j;
                }
            }
        }

        boolean continuar = true;

        while (continuar) {

            for (int i = 0; i < mapa.length; i++) {
                for (int j = 0; j < mapa[i].length; j++) {
                    System.out.print(mapa[i][j]);
                }
                System.out.println();
            }

            mapa[f][c] = ' ';

            if (mapa[f - 1][c] == '.') {
                f--;
            } else if (mapa[f + 1][c] == '.') {
                f++;
            } else if (mapa[f][c - 1] == '.') {
                c--;
            } else if (mapa[f][c + 1] == '.') {
                c++;
            } else {
                continuar = false;
            }

            mapa[f][c] = 'H';
        }
    }
}
```

```python
files = int(input())

mapa = []

for i in range(files):
    mapa.append(list(input()))

f = 0
c = 0

for i in range(len(mapa)):
    for j in range(len(mapa[i])):
        if mapa[i][j] == 'H':
            f = i
            c = j

continuar = True

while continuar:

    for i in range(len(mapa)):
        print(*mapa[i], sep="")

    mapa[f][c] = ' '

    if mapa[f - 1][c] == '.':
        f -= 1
    elif mapa[f + 1][c] == '.':
        f += 1
    elif mapa[f][c - 1] == '.':
        c -= 1
    elif mapa[f][c + 1] == '.':
        c += 1
    else:
        continuar = False

    mapa[f][c] = 'H'
```

## Tests

### Test
```input
7
#########
#       #
# A..   #
#   .   #
#   ..H #
#       #
#########
```
```output
#########
#       #
# A..   #
#   .   #
#   ..H #
#       #
#########
#########
#       #
# A..   #
#   .   #
#   .H  #
#       #
#########
#########
#       #
# A..   #
#   .   #
#   H   #
#       #
#########
#########
#       #
# A..   #
#   H   #
#       #
#       #
#########
#########
#       #
# A.H   #
#       #
#       #
#       #
#########
#########
#       #
# AH    #
#       #
#       #
#       #
#########
```
#### Explanation
Els germans recullen cinc engrunes de pa abans d'arribar al costat de casa.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 245" width="100%">
  <rect width="560" height="245" rx="8" fill="#f5efdf"/>
  <g font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle" fill="#52634a">
    <text x="145" y="26">Mapa inicial</text>
    <text x="415" y="26">Mapa final</text>
  </g>
  <rect x="19" y="40" width="252" height="196" rx="4" fill="#526b48"/>
  <rect x="47" y="68" width="196" height="140" fill="#dbe5ca"/>
  <rect x="289" y="40" width="252" height="196" rx="4" fill="#526b48"/>
  <rect x="317" y="68" width="196" height="140" fill="#dbe5ca"/>
  <g stroke="#b8c8a9" stroke-width="0.7" fill="none">
    <path d="M75 68 V208 M103 68 V208 M131 68 V208 M159 68 V208 M187 68 V208 M215 68 V208 M47 96 H243 M47 124 H243 M47 152 H243 M47 180 H243"/>
    <path d="M345 68 V208 M373 68 V208 M401 68 V208 M429 68 V208 M457 68 V208 M485 68 V208 M317 96 H513 M317 124 H513 M317 152 H513 M317 180 H513"/>
  </g>
  <g fill="#b77936">
    <circle cx="117" cy="110" r="4"/>
    <circle cx="145" cy="110" r="4"/>
    <circle cx="145" cy="138" r="4"/>
    <circle cx="145" cy="166" r="4"/>
    <circle cx="173" cy="166" r="4"/>
  </g>
  <path d="M201 166 H145 V110 H117" fill="none" stroke="#b77936" stroke-width="2" stroke-dasharray="4 4"/>
  <g fill="#b85d52">
    <path d="M77 106 L89 96 L101 106 Z"/>
    <path d="M347 106 L359 96 L371 106 Z"/>
  </g>
  <g fill="#eac17d" stroke="#ad854b">
    <rect x="80" y="106" width="18" height="16"/>
    <rect x="350" y="106" width="18" height="16"/>
  </g>
  <g fill="#795548">
    <rect x="86" y="113" width="6" height="9"/>
    <rect x="356" y="113" width="6" height="9"/>
  </g>
  <g fill="#f5d4a0" stroke="#ad854b" stroke-width="2">
    <circle cx="201" cy="166" r="12"/>
    <circle cx="387" cy="110" r="12"/>
  </g>
  <g font-family="monospace" font-size="17" font-weight="bold" text-anchor="middle" fill="#795548">
    <text x="201" y="172">H</text>
    <text x="387" y="116">H</text>
  </g>
</svg>

### Test
```input
5
######
#A.. #
#  . #
#H.. #
######
```
```output
######
#A.. #
#  . #
#H.. #
######
######
#A.. #
#  . #
# H. #
######
######
#A.. #
#  . #
#  H #
######
######
#A.. #
#  H #
#    #
######
######
#A.H #
#    #
#    #
######
######
#AH  #
#    #
#    #
######
```

### Test
```input
7
#########
# A     #
# ...   #
#   .   #
#   ... #
#     H #
#########
```
```output
#########
# A     #
# ...   #
#   .   #
#   ... #
#     H #
#########
#########
# A     #
# ...   #
#   .   #
#   ..H #
#       #
#########
#########
# A     #
# ...   #
#   .   #
#   .H  #
#       #
#########
#########
# A     #
# ...   #
#   .   #
#   H   #
#       #
#########
#########
# A     #
# ...   #
#   H   #
#       #
#       #
#########
#########
# A     #
# ..H   #
#       #
#       #
#       #
#########
#########
# A     #
# .H    #
#       #
#       #
#       #
#########
#########
# A     #
# H     #
#       #
#       #
#       #
#########
```

### Test
```input
3
########
#A....H#
########
```
```output
########
#A....H#
########
########
#A...H #
########
########
#A..H  #
########
########
#A.H   #
########
########
#AH    #
########
```

### Test
```input
6
#####
# A #
# . #
# . #
# H #
#####
```
```output
#####
# A #
# . #
# . #
# H #
#####
#####
# A #
# . #
# H #
#   #
#####
#####
# A #
# H #
#   #
#   #
#####
```

### Test
```input
3
#####
#H.A#
#####
```
```output
#####
#H.A#
#####
#####
# HA#
#####
```

### Test
```input
3
####
#AH#
####
```
```output
####
#AH#
####
```
#### Explanation
Els germans ja es troben al costat de casa. No han de fer cap moviment i només s'imprimeix el mapa inicial.
