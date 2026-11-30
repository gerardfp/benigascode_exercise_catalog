---
slug: recortar-imagen
difficulty: 3.0
tags: [arrays, matrices, loops, nested-loops, coordinates, scanner]
---
# Recortando imágenes

Una imagen digital se puede representar mediante una matriz de números, donde cada número identifica el color de un píxel.

Los programas de edición de imágenes permiten seleccionar una región rectangular de una imagen y eliminar todo lo que queda fuera de ella. Esta operación se conoce como recorte o *crop*.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%">
  <rect width="560" height="320" rx="8" fill="#20252d"/>
  <rect width="560" height="35" rx="8" fill="#343b46"/>
  <rect y="25" width="560" height="10" fill="#343b46"/>
  <g fill="#94a3b8">
    <circle cx="18" cy="17" r="4"/>
    <circle cx="32" cy="17" r="4"/>
    <circle cx="46" cy="17" r="4"/>
  </g>
  <text x="280" y="22" font-family="sans-serif" font-size="12" text-anchor="middle" fill="#e2e8f0">Editor de imágenes — paisaje.png</text>
  <rect x="10" y="45" width="40" height="265" rx="4" fill="#343b46"/>
  <rect x="15" y="87" width="30" height="30" rx="4" fill="#64748b"/>
  <g fill="none" stroke="#e2e8f0" stroke-width="2">
    <path d="M22 55 L22 76 L28 70 L34 79 L38 76 L32 67 L40 66 Z"/>
    <path d="M23 91 V109 H41 M19 97 H35 V115"/>
    <circle cx="28" cy="140" r="8"/>
    <path d="M34 146 L41 153"/>
    <path d="M20 180 L37 163 L41 167 L24 184 Z"/>
    <rect x="20" y="200" width="20" height="16"/>
    <circle cx="30" cy="241" r="10"/>
  </g>
  <rect x="70" y="55" width="288" height="240" fill="#93c5fd"/>
  <g fill="#fde68a">
    <rect x="310" y="55" width="48" height="48"/>
    <rect x="262" y="55" width="48" height="48"/>
    <rect x="310" y="103" width="48" height="48"/>
  </g>
  <g fill="#f8fafc">
    <rect x="70" y="103" width="48" height="48"/>
    <rect x="118" y="55" width="48" height="48"/>
    <rect x="118" y="103" width="48" height="48"/>
    <rect x="166" y="103" width="48" height="48"/>
  </g>
  <g fill="#64748b">
    <rect x="166" y="151" width="48" height="48"/>
    <rect x="118" y="199" width="48" height="48"/>
    <rect x="166" y="199" width="48" height="48"/>
    <rect x="214" y="199" width="48" height="48"/>
  </g>
  <g fill="#94a3b8">
    <rect x="262" y="151" width="48" height="48"/>
    <rect x="262" y="199" width="48" height="48"/>
    <rect x="310" y="199" width="48" height="48"/>
  </g>
  <rect x="70" y="247" width="288" height="48" fill="#65a30d"/>
  <rect x="70" y="199" width="48" height="48" fill="#84cc16"/>
  <path d="M70 55 H358 V295 H70 Z M118 55 V295 M166 55 V295 M214 55 V295 M262 55 V295 M310 55 V295 M70 103 H358 M70 151 H358 M70 199 H358 M70 247 H358" fill="none" stroke="#ffffff" stroke-opacity="0.35"/>
  <g fill="#000000" opacity="0.55">
    <rect x="70" y="55" width="288" height="48"/>
    <rect x="70" y="247" width="288" height="48"/>
    <rect x="70" y="103" width="48" height="144"/>
    <rect x="310" y="103" width="48" height="144"/>
  </g>
  <rect x="118" y="103" width="192" height="144" fill="none" stroke="#ffffff" stroke-width="2" stroke-dasharray="6 4"/>
  <g fill="#ffffff">
    <rect x="114" y="99" width="8" height="8"/>
    <rect x="306" y="99" width="8" height="8"/>
    <rect x="114" y="243" width="8" height="8"/>
    <rect x="306" y="243" width="8" height="8"/>
  </g>
  <path d="M365 165 H380 V156 L394 175 L380 194 V185 H365 Z" fill="#94a3b8"/>
  <text x="472" y="105" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#e2e8f0">Imagen recortada</text>
  <rect x="408" y="119" width="128" height="96" fill="#93c5fd"/>
  <g fill="#f8fafc">
    <rect x="408" y="119" width="64" height="32"/>
  </g>
  <g fill="#64748b">
    <rect x="440" y="151" width="32" height="32"/>
    <rect x="408" y="183" width="96" height="32"/>
  </g>
  <g fill="#94a3b8">
    <rect x="504" y="151" width="32" height="64"/>
  </g>
  <path d="M408 119 H536 V215 H408 Z M440 119 V215 M472 119 V215 M504 119 V215 M408 151 H536 M408 183 H536" fill="none" stroke="#ffffff" stroke-opacity="0.4"/>
  <text x="472" y="238" font-family="monospace" font-size="12" text-anchor="middle" fill="#94a3b8">4 × 3 píxeles</text>
</svg>

Queremos implementar nuestra propia herramienta de recorte de imágenes.

Para ello, la región que deseamos conservar estará definida por dos puntos:

- **A:** la esquina superior izquierda.
- **B:** la esquina inferior derecha.

Ambos puntos se expresan mediante su fila y columna dentro de la matriz.

Los píxeles situados en los bordes del rectángulo, incluidos los puntos A y B, también forman parte de la imagen recortada.

Por ejemplo, dada una imagen de 5 filas y 6 columnas, queremos recortar la región comprendida entre los puntos $A=(2,1)$ y $B=(3,4)$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 340" width="100%">
  <rect width="600" height="340" rx="8" fill="#f1f5f9"/>
  <text x="188" y="26" font-family="sans-serif" font-size="16" font-weight="bold" text-anchor="middle" fill="#334155">Imagen original</text>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#64748b">
    <text x="68" y="53">0</text>
    <text x="116" y="53">1</text>
    <text x="164" y="53">2</text>
    <text x="212" y="53">3</text>
    <text x="260" y="53">4</text>
    <text x="308" y="53">5</text>
    <text x="29" y="92">0</text>
    <text x="29" y="140">1</text>
    <text x="29" y="188">2</text>
    <text x="29" y="236">3</text>
    <text x="29" y="284">4</text>
  </g>
  <rect x="44" y="64" width="288" height="240" fill="#e2e8f0"/>
  <rect x="92" y="160" width="192" height="96" fill="#bbf7d0"/>
  <path d="M44 64 H332 V304 H44 Z M92 64 V304 M140 64 V304 M188 64 V304 M236 64 V304 M284 64 V304 M44 112 H332 M44 160 H332 M44 208 H332 M44 256 H332" fill="none" stroke="#94a3b8"/>
  <g font-family="monospace" font-size="18" text-anchor="middle" fill="#64748b">
    <text x="68" y="94">11</text>
    <text x="116" y="94">12</text>
    <text x="164" y="94">13</text>
    <text x="212" y="94">14</text>
    <text x="260" y="94">15</text>
    <text x="308" y="94">16</text>
    <text x="68" y="142">17</text>
    <text x="116" y="142">18</text>
    <text x="164" y="142">19</text>
    <text x="212" y="142">20</text>
    <text x="260" y="142">21</text>
    <text x="308" y="142">22</text>
    <text x="68" y="190">23</text>
    <text x="308" y="190">28</text>
    <text x="68" y="238">29</text>
    <text x="308" y="238">34</text>
    <text x="68" y="286">35</text>
    <text x="116" y="286">36</text>
    <text x="164" y="286">37</text>
    <text x="212" y="286">38</text>
    <text x="260" y="286">39</text>
    <text x="308" y="286">40</text>
  </g>
  <g font-family="monospace" font-size="18" font-weight="bold" text-anchor="middle" fill="#166534">
    <text x="116" y="190">24</text>
    <text x="164" y="190">25</text>
    <text x="212" y="190">26</text>
    <text x="260" y="190">27</text>
    <text x="116" y="238">30</text>
    <text x="164" y="238">31</text>
    <text x="212" y="238">32</text>
    <text x="260" y="238">33</text>
  </g>
  <rect x="92" y="160" width="192" height="96" fill="none" stroke="#16a34a" stroke-width="3"/>
  <g fill="#16a34a" stroke="#ffffff" stroke-width="1.5">
    <rect x="87" y="155" width="10" height="10"/>
    <rect x="279" y="251" width="10" height="10"/>
  </g>
  <rect x="91" y="133" width="87" height="22" rx="4" fill="#166534"/>
  <text x="134" y="148" font-family="monospace" font-size="12" text-anchor="middle" fill="#ffffff">A (2,1)</text>
  <rect x="198" y="261" width="87" height="22" rx="4" fill="#166534"/>
  <text x="241" y="276" font-family="monospace" font-size="12" text-anchor="middle" fill="#ffffff">B (3,4)</text>
  <path d="M345 195 H365 V186 L380 208 L365 230 V221 H345 Z" fill="#16a34a"/>
  <text x="488" y="137" font-family="sans-serif" font-size="16" font-weight="bold" text-anchor="middle" fill="#166534">Imagen recortada</text>
  <rect x="392" y="160" width="192" height="96" fill="#bbf7d0"/>
  <path d="M392 160 H584 V256 H392 Z M440 160 V256 M488 160 V256 M536 160 V256 M392 208 H584" fill="none" stroke="#16a34a" stroke-width="1.5"/>
  <g font-family="monospace" font-size="18" font-weight="bold" text-anchor="middle" fill="#166534">
    <text x="416" y="190">24</text>
    <text x="464" y="190">25</text>
    <text x="512" y="190">26</text>
    <text x="560" y="190">27</text>
    <text x="416" y="238">30</text>
    <text x="464" y="238">31</text>
    <text x="512" y="238">32</text>
    <text x="560" y="238">33</text>
  </g>
  <text x="488" y="280" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#64748b">2 filas × 4 columnas</text>
</svg>

Escribe un programa que lea una imagen y las coordenadas de los puntos A y B, y muestre únicamente los píxeles de la región seleccionada.

## Entrada

La primera línea contiene dos números enteros $H$ y $W$, que indican la altura y la anchura en píxeles de la imagen, respectivamente.

A continuación vienen $H$ líneas, cada una con $W$ números enteros que representan los colores de los píxeles.

La siguiente línea contiene dos números enteros $F_A$ y $C_A$, que indican la fila y la columna del punto A.

La última línea contiene dos números enteros $F_B$ y $C_B$, que indican la fila y la columna del punto B.

Las filas y las columnas se numeran comenzando por 0.

Los dos puntos pertenecen a la imagen y siempre definen una región rectangular válida.

## Salida

Muestra la matriz correspondiente a la imagen recortada.

Cada fila de la imagen debe ocupar una línea diferente y los valores de sus píxeles deben estar separados por espacios.

<details>
<summary>🤫 Consejo: almacenar la imagen</summary>

Como las coordenadas del recorte se proporcionan después de los píxeles, necesitarás almacenar la imagen completa en una matriz.

En Java puedes crear una matriz de enteros de la siguiente manera:

```java
int[][] imagen = new int[h][w];
```

Utiliza dos bucles anidados para leer y almacenar todos los píxeles.

</details>

<details>
<summary>🤫 Consejo: recorrer una región de la matriz</summary>

No es necesario recorrer toda la matriz y comprobar si cada píxel pertenece a la región seleccionada.

Puedes modificar los límites de los bucles para recorrer directamente las filas y columnas que te interesan.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%">
  <rect width="560" height="310" rx="8" fill="#f8fafc"/>
  <rect x="100" y="60" width="300" height="200" fill="#e2e8f0"/>
  <rect x="150" y="140" width="200" height="80" fill="#dbeafe"/>
  <path d="M100 60 H400 V260 H100 Z M150 60 V260 M200 60 V260 M250 60 V260 M300 60 V260 M350 60 V260 M100 100 H400 M100 140 H400 M100 180 H400 M100 220 H400" fill="none" stroke="#94a3b8"/>
  <rect x="150" y="140" width="200" height="80" fill="none" stroke="#2563eb" stroke-width="2"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#64748b">
    <text x="125" y="50">0</text>
    <text x="175" y="50">1</text>
    <text x="225" y="50">2</text>
    <text x="275" y="50">3</text>
    <text x="325" y="50">4</text>
    <text x="375" y="50">5</text>
    <text x="87" y="85">0</text>
    <text x="87" y="125">1</text>
    <text x="87" y="165">2</text>
    <text x="87" y="205">3</text>
    <text x="87" y="245">4</text>
  </g>
  <g fill="#2563eb">
    <circle cx="175" cy="160" r="5"/>
    <circle cx="225" cy="160" r="5"/>
    <circle cx="275" cy="160" r="5"/>
    <circle cx="325" cy="160" r="5"/>
    <circle cx="175" cy="200" r="5"/>
    <circle cx="225" cy="200" r="5"/>
    <circle cx="275" cy="200" r="5"/>
    <circle cx="325" cy="200" r="5"/>
  </g>
  <g stroke="#2563eb" stroke-width="2" fill="none">
    <path d="M175 160 H325 M317 154 L325 160 L317 166"/>
    <path d="M175 200 H325 M317 194 L325 200 L317 206"/>
    <path d="M325 160 Q375 180 325 180 H175 V200" stroke-dasharray="4 4"/>
    <path d="M169 192 L175 200 L181 192"/>
  </g>
  <g stroke="#ea580c" stroke-width="2" fill="none">
    <path d="M175 36 V26 H325 V36"/>
    <path d="M70 160 H60 V200 H70"/>
  </g>
  <text x="250" y="18" font-family="monospace" font-size="14" text-anchor="middle" fill="#c2410c">CA ... CB</text>
  <text x="43" y="180" transform="rotate(-90 43 180)" font-family="monospace" font-size="14" text-anchor="middle" fill="#c2410c">FA ... FB</text>
  <g font-family="sans-serif" font-size="13" fill="#334155">
    <text x="418" y="164">Primera fila</text>
    <text x="418" y="204">Segunda fila</text>
  </g>
  <text x="250" y="287" font-family="sans-serif" font-size="14" text-anchor="middle" fill="#2563eb">Solo se recorren los píxeles seleccionados</text>
</svg>

Recuerda que tanto la fila y columna del punto A como las del punto B están incluidas en el recorte.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int h = sc.nextInt();
        int w = sc.nextInt();

        int[][] imagen = new int[h][w];

        for (int i = 0; i < h; i++) {
            for (int j = 0; j < w; j++) {
                imagen[i][j] = sc.nextInt();
            }
        }

        int fa = sc.nextInt();
        int ca = sc.nextInt();

        int fb = sc.nextInt();
        int cb = sc.nextInt();

        for (int i = fa; i <= fb; i++) {
            for (int j = ca; j <= cb; j++) {
                System.out.print(imagen[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

```python
h, w = map(int, input().split())

imagen = []

for i in range(h):
    fila = list(map(int, input().split()))
    imagen.append(fila)

fa, ca = map(int, input().split())
fb, cb = map(int, input().split())

for i in range(fa, fb + 1):
    for j in range(ca, cb + 1):
        print(imagen[i][j], end=" ")
    print()
```

## Tests

### Test
```input
5 6
11 12 13 14 15 16
17 18 19 20 21 22
23 24 25 26 27 28
29 30 31 32 33 34
35 36 37 38 39 40
2 1
3 4
```
```output
24 25 26 27
30 31 32 33
```

### Test
```input
3 3
10 20 30
40 50 60
70 80 90
0 0
2 1
```
```output
10 20
40 50
70 80
```

### Test
```input
5 5
10 20 30 20 10
20 30 40 30 20
30 40 50 40 30
20 30 40 30 20
10 20 30 20 10
1 1
3 3
```
```output
30 40 30
40 50 40
30 40 30
```
#### Explanation
En este ejemplo, los valores de los píxeles se han representado mediante diferentes tonalidades de azul para visualizar el efecto del recorte.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 260" width="100%">
  <rect width="560" height="260" rx="8" fill="#172033"/>
  <text x="150" y="30" font-family="sans-serif" font-size="15" text-anchor="middle" fill="#cbd5e1">Imagen original</text>
  <text x="420" y="30" font-family="sans-serif" font-size="15" text-anchor="middle" fill="#cbd5e1">Imagen recortada</text>
  <rect x="50" y="45" width="200" height="200" fill="#dbeafe"/>
  <g fill="#93c5fd">
    <rect x="90" y="45" width="120" height="200"/>
    <rect x="50" y="85" width="200" height="120"/>
  </g>
  <g fill="#60a5fa">
    <rect x="130" y="45" width="40" height="200"/>
    <rect x="90" y="85" width="120" height="120"/>
    <rect x="50" y="125" width="200" height="40"/>
  </g>
  <g fill="#2563eb">
    <rect x="130" y="85" width="40" height="120"/>
    <rect x="90" y="125" width="120" height="40"/>
  </g>
  <rect x="130" y="125" width="40" height="40" fill="#1e3a8a"/>
  <path d="M50 45 H250 V245 H50 Z M90 45 V245 M130 45 V245 M170 45 V245 M210 45 V245 M50 85 H250 M50 125 H250 M50 165 H250 M50 205 H250" fill="none" stroke="#ffffff" stroke-opacity="0.5"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#172033">
    <text x="70" y="70">10</text>
    <text x="110" y="70">20</text>
    <text x="150" y="70">30</text>
    <text x="190" y="70">20</text>
    <text x="230" y="70">10</text>
    <text x="70" y="110">20</text>
    <text x="110" y="110">30</text>
    <text x="150" y="110" fill="#ffffff">40</text>
    <text x="190" y="110">30</text>
    <text x="230" y="110">20</text>
    <text x="70" y="150">30</text>
    <text x="110" y="150" fill="#ffffff">40</text>
    <text x="150" y="150" fill="#ffffff">50</text>
    <text x="190" y="150" fill="#ffffff">40</text>
    <text x="230" y="150">30</text>
    <text x="70" y="190">20</text>
    <text x="110" y="190">30</text>
    <text x="150" y="190" fill="#ffffff">40</text>
    <text x="190" y="190">30</text>
    <text x="230" y="190">20</text>
    <text x="70" y="230">10</text>
    <text x="110" y="230">20</text>
    <text x="150" y="230">30</text>
    <text x="190" y="230">20</text>
    <text x="230" y="230">10</text>
  </g>
  <g fill="#000000" opacity="0.45">
    <rect x="50" y="45" width="200" height="40"/>
    <rect x="50" y="205" width="200" height="40"/>
    <rect x="50" y="85" width="40" height="120"/>
    <rect x="210" y="85" width="40" height="120"/>
  </g>
  <rect x="90" y="85" width="120" height="120" fill="none" stroke="#fbbf24" stroke-width="3"/>
  <g fill="#fbbf24">
    <rect x="86" y="81" width="8" height="8"/>
    <rect x="206" y="201" width="8" height="8"/>
    <path d="M275 135 H310 V125 L330 145 L310 165 V155 H275 Z"/>
  </g>
  <rect x="360" y="85" width="120" height="120" fill="#60a5fa"/>
  <rect x="400" y="85" width="40" height="120" fill="#2563eb"/>
  <rect x="360" y="125" width="120" height="40" fill="#2563eb"/>
  <rect x="400" y="125" width="40" height="40" fill="#1e3a8a"/>
  <path d="M360 85 H480 V205 H360 Z M400 85 V205 M440 85 V205 M360 125 H480 M360 165 H480" fill="none" stroke="#ffffff" stroke-opacity="0.5"/>
  <g font-family="monospace" font-size="15" text-anchor="middle" fill="#ffffff">
    <text x="380" y="110" fill="#172033">30</text>
    <text x="420" y="110">40</text>
    <text x="460" y="110" fill="#172033">30</text>
    <text x="380" y="150">40</text>
    <text x="420" y="150">50</text>
    <text x="460" y="150">40</text>
    <text x="380" y="190" fill="#172033">30</text>
    <text x="420" y="190">40</text>
    <text x="460" y="190" fill="#172033">30</text>
  </g>
  <text x="420" y="230" font-family="monospace" font-size="13" text-anchor="middle" fill="#94a3b8">3 × 3 píxeles</text>
</svg>

### Test
```input
2 3
1 2 3
4 5 6
0 0
1 2
```
```output
1 2 3
4 5 6
```
#### Explanation
La región seleccionada coincide con la imagen completa.

### Test
```input
1 1
1024
0 0
0 0
```
```output
1024
```

### Test
```input
3 4
10 20 30 40
50 60 70 80
90 100 110 120
1 1
1 3
```
```output
60 70 80
```
#### Explanation
Los puntos A y B pertenecen a la misma fila. El resultado es una imagen de una sola fila.

### Test
```input
4 3
1 2 3
4 5 6
7 8 9
10 11 12
0 1
3 1
```
```output
2
5
8
11
```
#### Explanation
Los puntos A y B pertenecen a la misma columna. El resultado es una imagen de una sola columna.

### Test
```input
3 3
10 20 30
40 50 60
70 80 90
1 1
1 1
```
```output
50
```
#### Explanation
Los puntos A y B coinciden. El resultado es una imagen de un único píxel.

### Test
```input
3 4
1 2 3 4
5 6 7 8
9 10 11 12
1 2
2 3
```
```output
7 8
11 12
```
