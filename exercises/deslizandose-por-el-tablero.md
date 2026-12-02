---
slug: deslizandose-por-el-tablero
difficulty: 5.0
tags: [arrays, matrices, loops, conditionals, scanner]
---
# Deslizándose por el tablero

En un videojuego, nuestro personaje se encuentra sobre un tablero de hielo. La superficie es tan resbaladiza que, una vez que empieza a desplazarse, no puede detenerse ni cambiar de dirección por sí mismo.

Sin embargo, algunas casillas del tablero contienen flechas mágicas que modifican la dirección de su movimiento.

Existen cuatro tipos de flechas:

- `N`: Norte (arriba).
- `S`: Sur (abajo).
- `E`: Este (derecha).
- `W`: Oeste (izquierda).

Las casillas vacías se representan mediante un punto (`.`).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 440" width="100%">
  <rect width="560" height="440" rx="12" fill="#122d46"/>
  <path d="M0 65 L95 0 H180 L0 140 Z M560 290 L410 440 H480 L560 360 Z" fill="#1c405c"/>
  <g fill="#b9e8ff" opacity="0.5">
    <circle cx="30" cy="40" r="3"/>
    <circle cx="510" cy="35" r="4"/>
    <circle cx="530" cy="170" r="3"/>
    <circle cx="35" cy="310" r="4"/>
    <circle cx="485" cy="395" r="3"/>
    <circle cx="90" cy="410" r="4"/>
  </g>
  <text x="280" y="31" font-family="sans-serif" font-size="17" font-weight="bold" letter-spacing="3" text-anchor="middle" fill="#bae6fd">ICE SLIDE</text>
  <rect x="94" y="55" width="372" height="310" rx="5" fill="#d9f3ff" stroke="#7dd3fc" stroke-width="3"/>
  <g fill="#c5e8f7">
    <rect x="156" y="55" width="62" height="62"/>
    <rect x="280" y="55" width="62" height="62"/>
    <rect x="404" y="55" width="62" height="62"/>
    <rect x="94" y="117" width="62" height="62"/>
    <rect x="218" y="117" width="62" height="62"/>
    <rect x="342" y="117" width="62" height="62"/>
    <rect x="156" y="179" width="62" height="62"/>
    <rect x="280" y="179" width="62" height="62"/>
    <rect x="404" y="179" width="62" height="62"/>
    <rect x="94" y="241" width="62" height="62"/>
    <rect x="218" y="241" width="62" height="62"/>
    <rect x="342" y="241" width="62" height="62"/>
    <rect x="156" y="303" width="62" height="62"/>
    <rect x="280" y="303" width="62" height="62"/>
    <rect x="404" y="303" width="62" height="62"/>
  </g>
  <path d="M156 55 V365 M218 55 V365 M280 55 V365 M342 55 V365 M404 55 V365 M94 117 H466 M94 179 H466 M94 241 H466 M94 303 H466" fill="none" stroke="#91c5de" stroke-width="1.5"/>
  <g stroke="#ffffff" stroke-width="2" opacity="0.6">
    <path d="M165 65 L180 80 M170 65 L190 85"/>
    <path d="M350 127 L365 142 M355 127 L375 147"/>
    <path d="M100 190 L115 205 M105 190 L125 210"/>
    <path d="M410 310 L425 325 M415 310 L435 330"/>
  </g>
  <path d="M125 86 H311 V210 H435 V272 H125 V334 H311 V403" fill="none" stroke="#f97316" stroke-width="10" stroke-opacity="0.16" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M125 86 H311 V210 H435 V272 H125 V334 H311 V403" fill="none" stroke="#ea580c" stroke-width="3" stroke-dasharray="6 5" stroke-linecap="round" stroke-linejoin="round"/>
  <g fill="#2563eb" stroke="#ffffff" stroke-width="1.5" stroke-linejoin="round">
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(125 86)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(311 86) rotate(90)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(187 148)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(435 148) rotate(180)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(249 210) rotate(-90)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(311 210)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(435 210) rotate(90)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(435 272) rotate(180)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(249 272) rotate(180)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(125 272) rotate(90)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(125 334)"/>
    <path d="M-17 -7 H0 V-16 L18 0 L0 16 V7 H-17 Z" transform="translate(311 334) rotate(90)"/>
  </g>
  <rect x="96" y="57" width="58" height="58" rx="4" fill="none" stroke="#16a34a" stroke-width="3"/>
  <rect x="282" y="305" width="58" height="58" rx="4" fill="none" stroke="#ea580c" stroke-width="3"/>
  <path d="M303 395 L311 406 L319 395" fill="none" stroke="#fb923c" stroke-width="3"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#bae6fd">
    <text x="125" y="49">0</text>
    <text x="187" y="49">1</text>
    <text x="249" y="49">2</text>
    <text x="311" y="49">3</text>
    <text x="373" y="49">4</text>
    <text x="435" y="49">5</text>
    <text x="82" y="90">0</text>
    <text x="82" y="152">1</text>
    <text x="82" y="214">2</text>
    <text x="82" y="276">3</text>
    <text x="82" y="338">4</text>
  </g>
  <rect x="105" y="380" width="105" height="32" rx="5" fill="#14532d"/>
  <text x="157" y="401" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#dcfce7">Inicio: (0,0)</text>
  <rect x="332" y="380" width="135" height="32" rx="5" fill="#9a3412"/>
  <text x="399" y="401" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#ffedd5">Salida: (3,4)</text>
</svg>

El personaje comienza en la casilla de coordenadas $(0,0)$, situada en la esquina superior izquierda del tablero.

Su movimiento sigue las siguientes reglas:

- Si se encuentra sobre una flecha, adopta la dirección que esta indica.
- Si se encuentra sobre una casilla vacía, mantiene su dirección actual.
- En cada movimiento avanza una casilla en la dirección correspondiente.
- El recorrido termina cuando el personaje sale del tablero.

Escribe un programa que simule el recorrido del personaje e indique las coordenadas de la última casilla que visita antes de salir del tablero.

## Entrada

La primera línea contiene dos números enteros positivos $W$ y $H$, que indican el ancho y el alto del tablero, respectivamente.

A continuación vienen $H$ líneas con $W$ caracteres separados por espacios, que representan las casillas del tablero.

Cada casilla contiene uno de los siguientes caracteres:

- `.`: casilla vacía.
- `N`: flecha hacia el norte.
- `S`: flecha hacia el sur.
- `E`: flecha hacia el este.
- `W`: flecha hacia el oeste.

La casilla inicial siempre contiene una flecha.

Se garantiza que el personaje acabará saliendo del tablero, es decir, que no quedará atrapado en un recorrido infinito.

## Salida

Imprime las coordenadas `x y` de la última casilla que visita el personaje antes de salir del tablero.

Las coordenadas comienzan en 0. La coordenada `x` representa la columna y la coordenada `y` representa la fila.

<details>
<summary>🤫 Consejo: coordenadas y direcciones</summary>

Puedes utilizar dos variables, `x` e `y`, para almacenar la posición actual del personaje, y una variable de tipo `char` para recordar su dirección.

Recuerda que en una matriz se indica primero la fila y después la columna:

```java
tablero[y][x]
```

Cada dirección modifica una de las dos coordenadas.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" width="100%">
  <rect width="560" height="300" rx="8" fill="#f0f9ff"/>
  <rect x="190" y="60" width="180" height="180" fill="#ffffff" stroke="#94a3b8"/>
  <rect x="250" y="120" width="60" height="60" fill="#bfdbfe"/>
  <path d="M250 60 V240 M310 60 V240 M190 120 H370 M190 180 H370" fill="none" stroke="#94a3b8"/>
  <circle cx="280" cy="150" r="12" fill="#1e3a8a" stroke="#ffffff" stroke-width="3"/>
  <g fill="#2563eb">
    <path d="M274 134 V92 H264 L280 74 L296 92 H286 V134 Z"/>
    <path d="M274 166 V208 H264 L280 226 L296 208 H286 V166 Z"/>
    <path d="M264 144 H222 V134 L204 150 L222 166 V156 H264 Z"/>
    <path d="M296 144 H338 V134 L356 150 L338 166 V156 H296 Z"/>
  </g>
  <g font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle" fill="#1e40af">
    <text x="280" y="50">N</text>
    <text x="280" y="260">S</text>
    <text x="173" y="155">W</text>
    <text x="387" y="155">E</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#334155">
    <text x="280" y="27">y--</text>
    <text x="280" y="282">y++</text>
    <text x="132" y="155">x--</text>
    <text x="428" y="155">x++</text>
  </g>
  <path d="M25 35 H90 M82 28 L90 35 L82 42 M25 35 V100 M18 92 L25 100 L32 92" fill="none" stroke="#64748b" stroke-width="2"/>
  <g font-family="monospace" font-size="12" fill="#64748b">
    <text x="96" y="39">x</text>
    <text x="21" y="115">y</text>
    <text x="8" y="25">0,0</text>
  </g>
</svg>

| Dirección | Desplazamiento |
|---|---|
| `N` | `y--` |
| `S` | `y++` |
| `E` | `x++` |
| `W` | `x--` |

</details>

<details>
<summary>🤫 Consejo: cuándo terminar la simulación</summary>

El personaje debe seguir desplazándose mientras sus coordenadas correspondan a una casilla del tablero.

Antes de realizar cada movimiento, guarda las coordenadas de la posición actual en otras dos variables.

De esta manera, cuando el personaje salga del tablero, tendrás guardadas las coordenadas de la última casilla válida.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int ancho = sc.nextInt();
        int alto = sc.nextInt();

        char[][] tablero = new char[alto][ancho];

        for (int i = 0; i < alto; i++) {
            for (int j = 0; j < ancho; j++) {
                tablero[i][j] = sc.next().charAt(0);
            }
        }

        int x = 0;
        int y = 0;

        int ultimaX = 0;
        int ultimaY = 0;

        char direccion = tablero[0][0];

        while (x >= 0 && x < ancho && y >= 0 && y < alto) {

            if (tablero[y][x] != '.') {
                direccion = tablero[y][x];
            }

            ultimaX = x;
            ultimaY = y;

            switch (direccion) {
                case 'N':
                    y--;
                    break;
                case 'S':
                    y++;
                    break;
                case 'E':
                    x++;
                    break;
                case 'W':
                    x--;
                    break;
            }
        }

        System.out.println(ultimaX + " " + ultimaY);
    }
}
```

```python
ancho, alto = map(int, input().split())

tablero = []

for i in range(alto):
    tablero.append(input().split())

x = 0
y = 0

ultima_x = 0
ultima_y = 0

direccion = tablero[0][0]

while 0 <= x < ancho and 0 <= y < alto:

    if tablero[y][x] != '.':
        direccion = tablero[y][x]

    ultima_x = x
    ultima_y = y

    if direccion == 'N':
        y -= 1
    elif direccion == 'S':
        y += 1
    elif direccion == 'E':
        x += 1
    elif direccion == 'W':
        x -= 1

print(ultima_x, ultima_y)
```

## Tests

### Test
```input
4 4
E . . S
. . . .
. . S W
. . E .
```
```output
3 3
```
#### Explanation
El personaje comienza desplazándose hacia el este. Al encontrar una flecha cambia su dirección y continúa avanzando hasta salir por el lado derecho del tablero.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 345" width="100%">
  <rect width="560" height="345" rx="8" fill="#122d46"/>
  <rect x="55" y="45" width="240" height="240" fill="#d9f3ff" stroke="#7dd3fc" stroke-width="2"/>
  <path d="M115 45 V285 M175 45 V285 M235 45 V285 M55 105 H295 M55 165 H295 M55 225 H295" fill="none" stroke="#91c5de"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#bae6fd">
    <text x="85" y="34">0</text>
    <text x="145" y="34">1</text>
    <text x="205" y="34">2</text>
    <text x="265" y="34">3</text>
    <text x="40" y="79">0</text>
    <text x="40" y="139">1</text>
    <text x="40" y="199">2</text>
    <text x="40" y="259">3</text>
  </g>
  <path d="M85 75 H265 V195 H205 V255 H322" fill="none" stroke="#f97316" stroke-width="10" stroke-opacity="0.2" stroke-linejoin="round"/>
  <path d="M85 75 H265 V195 H205 V255 H322" fill="none" stroke="#ea580c" stroke-width="3" stroke-dasharray="6 4" stroke-linejoin="round"/>
  <g fill="#2563eb" stroke="#ffffff" stroke-width="1.5">
    <path d="M-16 -7 H0 V-15 L17 0 L0 15 V7 H-16 Z" transform="translate(85 75)"/>
    <path d="M-16 -7 H0 V-15 L17 0 L0 15 V7 H-16 Z" transform="translate(265 75) rotate(90)"/>
    <path d="M-16 -7 H0 V-15 L17 0 L0 15 V7 H-16 Z" transform="translate(265 195) rotate(180)"/>
    <path d="M-16 -7 H0 V-15 L17 0 L0 15 V7 H-16 Z" transform="translate(205 195) rotate(90)"/>
    <path d="M-16 -7 H0 V-15 L17 0 L0 15 V7 H-16 Z" transform="translate(205 255)"/>
  </g>
  <g fill="#ea580c" stroke="#ffffff" stroke-width="1.5">
    <circle cx="145" cy="75" r="5"/>
    <circle cx="205" cy="75" r="5"/>
    <circle cx="265" cy="135" r="5"/>
    <circle cx="265" cy="255" r="5"/>
  </g>
  <rect x="237" y="227" width="56" height="56" rx="4" fill="none" stroke="#ea580c" stroke-width="3"/>
  <path d="M313 247 L325 255 L313 263" fill="none" stroke="#fb923c" stroke-width="3"/>
  <rect x="350" y="45" width="180" height="240" rx="6" fill="#1e405a"/>
  <text x="440" y="70" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#bae6fd">CAMBIOS DE DIRECCIÓN</text>
  <g font-family="monospace" font-size="15" fill="#e0f2fe">
    <text x="372" y="105">(0,0) → E</text>
    <text x="372" y="137">(3,0) → S</text>
    <text x="372" y="169">(3,2) → W</text>
    <text x="372" y="201">(2,2) → S</text>
    <text x="372" y="233">(2,3) → E</text>
  </g>
  <rect x="360" y="248" width="160" height="28" rx="4" fill="#9a3412"/>
  <text x="440" y="267" font-family="monospace" font-size="14" font-weight="bold" text-anchor="middle" fill="#ffedd5">Salida: (3,3)</text>
  <text x="280" y="320" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#bae6fd">La posición (4,3) ya se encuentra fuera del tablero.</text>
</svg>

### Test
```input
5 4
S . . N .
. E . . .
S N W . S
E . N . W
```
```output
4 1
```

### Test
```input
4 6
E . E S
. N . .
. S . .
. S . W
. . W E
. W . .
```
```output
0 5
```

### Test
```input
6 5
E . . S . .
. E . . . W
. . N E . S
S . W . . W
E . . S . .
```
```output
3 4
```
#### Explanation
Este tablero corresponde a la ilustración del enunciado.

### Test
```input
5 1
E . . . .
```
```output
4 0
```
#### Explanation
El personaje mantiene la dirección inicial durante todo el recorrido.

### Test
```input
1 5
S
.
.
.
.
```
```output
0 4
```

### Test
```input
3 3
N . .
. . .
. . .
```
```output
0 0
```
#### Explanation
El personaje sale del tablero en su primer movimiento.

### Test
```input
1 1
W
```
```output
0 0
```

### Test
```input
3 3
E . S
. . .
. N W
```
```output
1 0
```
#### Explanation
El personaje se desplaza hacia el este, después hacia el sur, hacia el oeste y, finalmente, hacia el norte.

### Test
```input
4 3
S . . .
E . . N
. . . .
```
```output
3 0
```

### Test
```input
4 3
E . . S
. . . W
. . . .
```
```output
0 1
```

### Test
```input
4 3
E E E S
. . . S
. . . S
```
```output
3 2
```
#### Explanation
Encontrar una flecha que apunta en la misma dirección no modifica el recorrido.
