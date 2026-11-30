---
slug: tabla-html
difficulty: 2.0
tags: [loops, nested-loops, strings, html, formatted-output, scanner]
---
# Tabla HTML

Las páginas web utilizan el lenguaje HTML para estructurar su contenido. Entre otras cosas, HTML permite representar información en forma de tablas.

Para construir una tabla se utilizan las siguientes etiquetas:

- `<table>` y `</table>`: delimitan la tabla completa.
- `<tr>` y `</tr>`: delimitan cada fila de la tabla.
- `<td>` y `</td>`: delimitan cada celda de una fila.

Queremos desarrollar un programa que convierta automáticamente una tabla escrita en texto plano en su correspondiente código HTML.

Por ejemplo, dada la siguiente tabla:

```text
class     extends
interface implements
abstract  super
```

Nuestro programa deberá generar el código HTML que permita representarla en un navegador.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 380" width="100%">
  <rect width="600" height="380" rx="8" fill="#e2e8f0"/>
  <rect x="15" y="15" width="315" height="350" rx="6" fill="#1e1e1e"/>
  <rect x="15" y="15" width="315" height="32" rx="6" fill="#333333"/>
  <circle cx="30" cy="31" r="4" fill="#f87171"/>
  <circle cx="44" cy="31" r="4" fill="#fbbf24"/>
  <circle cx="58" cy="31" r="4" fill="#4ade80"/>
  <text x="172" y="35" font-family="monospace" font-size="12" text-anchor="middle" fill="#d4d4d4">tabla.html</text>
  <g font-family="monospace" font-size="11" text-anchor="end" fill="#737373">
    <text x="39" y="66">1</text>
    <text x="39" y="86">2</text>
    <text x="39" y="106">3</text>
    <text x="39" y="126">4</text>
    <text x="39" y="146">5</text>
    <text x="39" y="166">6</text>
    <text x="39" y="186">7</text>
    <text x="39" y="206">8</text>
    <text x="39" y="226">9</text>
    <text x="39" y="246">10</text>
    <text x="39" y="266">11</text>
    <text x="39" y="286">12</text>
    <text x="39" y="306">13</text>
    <text x="39" y="326">14</text>
  </g>
  <path d="M50 72 V312 M81 92 V132 M81 172 V212 M81 252 V292" stroke="#404040"/>
  <g font-family="monospace" font-size="13" fill="#569cd6">
    <text x="50" y="66">&lt;table&gt;</text>
    <text x="81" y="86">&lt;tr&gt;</text>
    <text x="81" y="146">&lt;/tr&gt;</text>
    <text x="81" y="166">&lt;tr&gt;</text>
    <text x="81" y="226">&lt;/tr&gt;</text>
    <text x="81" y="246">&lt;tr&gt;</text>
    <text x="81" y="306">&lt;/tr&gt;</text>
    <text x="50" y="326">&lt;/table&gt;</text>
  </g>
  <g font-family="monospace" font-size="13">
    <text x="112" y="106" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="106" fill="#ce9178">class</text>
    <text x="183" y="106" fill="#569cd6">&lt;/td&gt;</text>
    <text x="112" y="126" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="126" fill="#ce9178">extends</text>
    <text x="199" y="126" fill="#569cd6">&lt;/td&gt;</text>
    <text x="112" y="186" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="186" fill="#ce9178">interface</text>
    <text x="215" y="186" fill="#569cd6">&lt;/td&gt;</text>
    <text x="112" y="206" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="206" fill="#ce9178">implements</text>
    <text x="223" y="206" fill="#569cd6">&lt;/td&gt;</text>
    <text x="112" y="266" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="266" fill="#ce9178">abstract</text>
    <text x="207" y="266" fill="#569cd6">&lt;/td&gt;</text>
    <text x="112" y="286" fill="#569cd6">&lt;td&gt;</text>
    <text x="144" y="286" fill="#ce9178">super</text>
    <text x="183" y="286" fill="#569cd6">&lt;/td&gt;</text>
  </g>
  <path d="M338 178 H354 V169 L368 190 L354 211 V202 H338 Z" fill="#64748b"/>
  <rect x="375" y="85" width="210" height="210" rx="6" fill="#ffffff" stroke="#94a3b8"/>
  <rect x="375" y="85" width="210" height="28" rx="6" fill="#cbd5e1"/>
  <circle cx="387" cy="99" r="3" fill="#94a3b8"/>
  <circle cx="398" cy="99" r="3" fill="#94a3b8"/>
  <circle cx="409" cy="99" r="3" fill="#94a3b8"/>
  <rect x="387" y="121" width="186" height="20" rx="4" fill="#f1f5f9"/>
  <text x="396" y="135" font-family="monospace" font-size="10" fill="#64748b">localhost/tabla.html</text>
  <rect x="390" y="156" width="180" height="108" fill="#f8fafc"/>
  <rect x="390" y="192" width="180" height="36" fill="#e2e8f0"/>
  <path d="M390 156 H570 V264 H390 Z M480 156 V264 M390 192 H570 M390 228 H570" fill="none" stroke="#64748b"/>
  <g font-family="sans-serif" font-size="12" text-anchor="middle" fill="#334155">
    <text x="435" y="179">class</text>
    <text x="525" y="179">extends</text>
    <text x="435" y="215">interface</text>
    <text x="525" y="215">implements</text>
    <text x="435" y="251">abstract</text>
    <text x="525" y="251">super</text>
  </g>
  <text x="480" y="318" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#475569">Vista en el navegador</text>
</svg>

Escribe un programa que, dadas las dimensiones de una tabla y el contenido de sus celdas, genere su código HTML.

## Entrada

La primera línea contiene dos números enteros positivos $F$ y $C$, que indican el número de filas y columnas de la tabla, respectivamente.

A continuación vienen $F$ líneas, cada una con $C$ palabras separadas por espacios en blanco.

Cada palabra representa el contenido de una celda.

Las palabras no contienen caracteres especiales que necesiten ser escapados en HTML.

## Salida

Imprime el código HTML correspondiente a la tabla.

Cada etiqueta de apertura o cierre de la tabla y de sus filas debe aparecer en una línea independiente. El contenido de cada celda debe aparecer en la misma línea que sus etiquetas `<td>` y `</td>`.

El código debe estar indentado utilizando cuatro espacios por cada nivel de profundidad.

- Las etiquetas `<table>` y `</table>` no llevan espacios iniciales.
- Las etiquetas `<tr>` y `</tr>` llevan cuatro espacios iniciales.
- Las celdas llevan ocho espacios iniciales.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 285" width="100%">
  <rect width="560" height="285" rx="8" fill="#f8fafc"/>
  <rect x="20" y="20" width="520" height="245" rx="5" fill="#ffffff" stroke="#cbd5e1"/>
  <rect x="40" y="45" width="44" height="185" fill="#dbeafe"/>
  <rect x="84" y="45" width="44" height="185" fill="#dcfce7"/>
  <g stroke="#94a3b8" stroke-dasharray="3 4">
    <path d="M40 40 V235 M51 40 V235 M62 40 V235 M73 40 V235 M84 40 V235 M95 40 V235 M106 40 V235 M117 40 V235 M128 40 V235"/>
  </g>
  <g font-family="monospace" font-size="18">
    <text x="40" y="70" fill="#7c3aed">&lt;table&gt;</text>
    <text x="84" y="105" fill="#2563eb">&lt;tr&gt;</text>
    <text x="128" y="140" fill="#15803d">&lt;td&gt;Java&lt;/td&gt;</text>
    <text x="128" y="175" fill="#15803d">&lt;td&gt;Python&lt;/td&gt;</text>
    <text x="84" y="210" fill="#2563eb">&lt;/tr&gt;</text>
    <text x="40" y="245" fill="#7c3aed">&lt;/table&gt;</text>
  </g>
  <g font-family="sans-serif" font-size="14" font-weight="bold">
    <text x="410" y="70" fill="#7c3aed">0 espacios</text>
    <text x="410" y="105" fill="#2563eb">4 espacios</text>
    <text x="410" y="140" fill="#15803d">8 espacios</text>
    <text x="410" y="175" fill="#15803d">8 espacios</text>
    <text x="410" y="210" fill="#2563eb">4 espacios</text>
    <text x="410" y="245" fill="#7c3aed">0 espacios</text>
  </g>
  <g fill="none" stroke-width="1.5" stroke-dasharray="4 4">
    <path d="M140 65 H395 M145 100 H395 M150 205 H395 M150 240 H395" stroke="#94a3b8"/>
    <path d="M300 135 H395 M320 170 H395" stroke="#86efac"/>
  </g>
</svg>

Los espacios al final de las líneas son irrelevantes, pero los espacios iniciales deben respetar la indentación indicada.

<details>
<summary>🤫 Consejo</summary>

Utiliza dos bucles anidados: uno para recorrer las filas y otro para recorrer las celdas de cada fila.

Piensa qué etiquetas debes imprimir:

- Antes de recorrer todas las filas.
- Al comenzar cada fila.
- Al procesar cada celda.
- Al terminar cada fila.
- Después de recorrer todas las filas.

No es necesario almacenar los datos en una matriz. Puedes generar el código HTML conforme lees las palabras.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int f = sc.nextInt();
        int c = sc.nextInt();

        System.out.println("<table>");

        for (int i = 0; i < f; i++) {
            System.out.println("    <tr>");

            for (int j = 0; j < c; j++) {
                String palabra = sc.next();
                System.out.println("        <td>" + palabra + "</td>");
            }

            System.out.println("    </tr>");
        }

        System.out.println("</table>");
    }
}
```

```python
f, c = map(int, input().split())

print("<table>")

for i in range(f):
    fila = input().split()

    print("    <tr>")

    for j in range(c):
        print("        <td>" + fila[j] + "</td>")

    print("    </tr>")

print("</table>")
```

## Tests

### Test
```input
3 2
class extends
interface implements
abstract super
```
```output
<table>
    <tr>
        <td>class</td>
        <td>extends</td>
    </tr>
    <tr>
        <td>interface</td>
        <td>implements</td>
    </tr>
    <tr>
        <td>abstract</td>
        <td>super</td>
    </tr>
</table>
```

### Test
```input
4 3
for new switch
do if this
else try catch
static void while
```
```output
<table>
    <tr>
        <td>for</td>
        <td>new</td>
        <td>switch</td>
    </tr>
    <tr>
        <td>do</td>
        <td>if</td>
        <td>this</td>
    </tr>
    <tr>
        <td>else</td>
        <td>try</td>
        <td>catch</td>
    </tr>
    <tr>
        <td>static</td>
        <td>void</td>
        <td>while</td>
    </tr>
</table>
```

### Test
```input
3 3
float long short
boolean int char
byte double String
```
```output
<table>
    <tr>
        <td>float</td>
        <td>long</td>
        <td>short</td>
    </tr>
    <tr>
        <td>boolean</td>
        <td>int</td>
        <td>char</td>
    </tr>
    <tr>
        <td>byte</td>
        <td>double</td>
        <td>String</td>
    </tr>
</table>
```

### Test
```input
1 1
java
```
```output
<table>
    <tr>
        <td>java</td>
    </tr>
</table>
```

### Test
```input
2 3
assert synchronized transient
strictfp volatile native
```
```output
<table>
    <tr>
        <td>assert</td>
        <td>synchronized</td>
        <td>transient</td>
    </tr>
    <tr>
        <td>strictfp</td>
        <td>volatile</td>
        <td>native</td>
    </tr>
</table>
```

### Test
```input
1 4
HTML CSS JavaScript TypeScript
```
```output
<table>
    <tr>
        <td>HTML</td>
        <td>CSS</td>
        <td>JavaScript</td>
        <td>TypeScript</td>
    </tr>
</table>
```

### Test
```input
4 1
Java
Python
Kotlin
Rust
```
```output
<table>
    <tr>
        <td>Java</td>
    </tr>
    <tr>
        <td>Python</td>
    </tr>
    <tr>
        <td>Kotlin</td>
    </tr>
    <tr>
        <td>Rust</td>
    </tr>
</table>
```

### Test
```input
2 3
1     2  3
4  5     6
```
```output
<table>
    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
    </tr>
    <tr>
        <td>4</td>
        <td>5</td>
        <td>6</td>
    </tr>
</table>
```
