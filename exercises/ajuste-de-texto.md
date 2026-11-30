---
slug: ajuste-de-texto
difficulty: 2.5
tags: [arrays, strings, char, loops, modulo, scanner]
---
# Ajuste de texto

Los editores de texto, como Gedit, disponen de una opción denominada «Ajuste de texto» que permite mostrar una línea de texto larga en varias líneas cuando no cabe en la ventana.

Algunos editores permiten elegir entre dos modos de ajuste:

- **Sin dividir palabras:** si una palabra no cabe al final de una línea, se desplaza completa a la siguiente.
- **Dividiendo palabras:** el texto se corta al alcanzar el ancho máximo de la línea, independientemente de si el corte se produce en mitad de una palabra.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%">
  <rect width="560" height="310" rx="8" fill="#e7e5e4"/>
  <rect x="15" y="15" width="530" height="125" rx="7" fill="#ffffff" stroke="#a8a29e"/>
  <rect x="15" y="15" width="530" height="32" rx="7" fill="#dedbd6"/>
  <rect x="15" y="39" width="530" height="8" fill="#dedbd6"/>
  <text x="280" y="36" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#44403c">documento.txt — Editor de texto</text>
  <g fill="#78716c">
    <circle cx="33" cy="31" r="4"/>
    <circle cx="47" cy="31" r="4"/>
    <circle cx="61" cy="31" r="4"/>
  </g>
  <rect x="28" y="57" width="13" height="13" rx="2" fill="#ffffff" stroke="#a8a29e"/>
  <text x="49" y="68" font-family="sans-serif" font-size="12" fill="#57534e">Ajuste de texto</text>
  <rect x="28" y="84" width="504" height="43" rx="3" fill="#fafaf9"/>
  <text x="39" y="110" font-family="monospace" font-size="13" fill="#292524">Java is a general-purpose programming language.</text>
  <path d="M140 145 V159 H132 L145 173 L158 159 H150 V145 Z" fill="#78716c"/>
  <path d="M410 145 V159 H402 L415 173 L428 159 H420 V145 Z" fill="#78716c"/>
  <rect x="15" y="180" width="255" height="115" rx="6" fill="#ffffff" stroke="#a8a29e"/>
  <rect x="290" y="180" width="255" height="115" rx="6" fill="#ffffff" stroke="#a8a29e"/>
  <rect x="15" y="180" width="255" height="29" rx="6" fill="#dedbd6"/>
  <rect x="290" y="180" width="255" height="29" rx="6" fill="#dedbd6"/>
  <text x="142" y="199" font-family="sans-serif" font-size="12" text-anchor="middle" fill="#44403c">Sin dividir palabras</text>
  <text x="417" y="199" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle" fill="#166534">Dividiendo palabras</text>
  <g font-family="monospace" font-size="15" fill="#292524">
    <text x="28" y="233">Java is a</text>
    <text x="28" y="253">general-purpose</text>
    <text x="28" y="273">programming language.</text>
    <text x="303" y="233">Java is a general-pur</text>
    <text x="303" y="253">pose programming lang</text>
    <text x="303" y="273">uage.</text>
  </g>
  <path d="M493 217 V281" fill="none" stroke="#16a34a" stroke-dasharray="4 3"/>
  <rect x="290" y="180" width="255" height="115" rx="6" fill="none" stroke="#16a34a" stroke-width="2"/>
</svg>

Queremos implementar el segundo modo de ajuste de texto, en el que las palabras pueden dividirse.

Dada una línea de texto y un ancho máximo de $N$ caracteres, escribe un programa que distribuya el texto en varias líneas, de manera que cada línea contenga exactamente $N$ caracteres, excepto la última, que puede contener menos.

Por ejemplo, si el texto es `Hello World!` y el ancho máximo es de 5 caracteres, el resultado será:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 280" width="100%">
  <rect width="560" height="280" rx="8" fill="#fffaf0"/>
  <text x="280" y="28" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle" fill="#78716c">TEXTO ORIGINAL</text>
  <rect x="40" y="45" width="480" height="44" rx="4" fill="#ffffff" stroke="#d6d3d1"/>
  <rect x="40" y="45" width="200" height="44" fill="#dbeafe"/>
  <rect x="240" y="45" width="200" height="44" fill="#fef3c7"/>
  <rect x="440" y="45" width="80" height="44" fill="#dcfce7"/>
  <path d="M80 45 V89 M120 45 V89 M160 45 V89 M200 45 V89 M240 45 V89 M280 45 V89 M320 45 V89 M360 45 V89 M400 45 V89 M440 45 V89 M480 45 V89" fill="none" stroke="#a8a29e"/>
  <g font-family="monospace" font-size="23" text-anchor="middle" fill="#292524">
    <text x="60" y="75">H</text>
    <text x="100" y="75">e</text>
    <text x="140" y="75">l</text>
    <text x="180" y="75">l</text>
    <text x="220" y="75">o</text>
    <text x="300" y="75">W</text>
    <text x="340" y="75">o</text>
    <text x="380" y="75">r</text>
    <text x="420" y="75">l</text>
    <text x="460" y="75">d</text>
    <text x="500" y="75">!</text>
  </g>
  <path d="M251 71 V77 H269 V71" fill="none" stroke="#a16207" stroke-width="2"/>
  <g stroke="#dc2626" stroke-width="2" stroke-dasharray="4 3">
    <path d="M240 36 V98"/>
    <path d="M440 36 V98"/>
  </g>
  <path d="M275 105 H285 V119 H294 L280 134 L266 119 H275 Z" fill="#78716c"/>
  <rect x="180" y="146" width="200" height="36" rx="3" fill="#dbeafe" stroke="#93c5fd"/>
  <rect x="180" y="186" width="200" height="36" rx="3" fill="#fef3c7" stroke="#fcd34d"/>
  <rect x="180" y="226" width="80" height="36" rx="3" fill="#dcfce7" stroke="#86efac"/>
  <g font-family="monospace" font-size="22" text-anchor="middle" fill="#292524">
    <text x="200" y="171">H</text>
    <text x="240" y="171">e</text>
    <text x="280" y="171">l</text>
    <text x="320" y="171">l</text>
    <text x="360" y="171">o</text>
    <text x="240" y="211">W</text>
    <text x="280" y="211">o</text>
    <text x="320" y="211">r</text>
    <text x="360" y="211">l</text>
    <text x="200" y="251">d</text>
    <text x="240" y="251">!</text>
  </g>
  <path d="M191 207 V213 H209 V207" fill="none" stroke="#a16207" stroke-width="2"/>
  <g font-family="sans-serif" font-size="12" fill="#78716c">
    <text x="393" y="169">5 caracteres</text>
    <text x="393" y="209">5 caracteres</text>
    <text x="273" y="249">2 caracteres</text>
  </g>
  <text x="165" y="208" font-family="sans-serif" font-size="12" text-anchor="end" fill="#a16207">Espacio</text>
  <path d="M170 204 H188" stroke="#a16207" stroke-width="1.5"/>
</svg>

Observa que los espacios también cuentan como caracteres. Si un espacio queda al principio o al final de una línea, debe conservarse como parte del texto.

No se deben eliminar, añadir ni modificar los caracteres originales. Únicamente se deben introducir los saltos de línea necesarios.

## Entrada

La primera línea contiene el texto que se desea ajustar.

La segunda línea contiene un número entero positivo $N$, que indica el ancho máximo de caracteres por línea.

## Salida

Muestra el texto distribuido en líneas de $N$ caracteres.

Si la cantidad total de caracteres no es múltiplo de $N$, la última línea contendrá los caracteres restantes.

Los espacios en blanco cuentan como cualquier otro carácter.

<details>
<summary>🤫 Consejo: leer el texto</summary>

En Java puedes leer una línea completa de texto y convertirla directamente en un array de caracteres:

```java
char[] texto = scanner.nextLine().toCharArray();
```

De esta manera podrás acceder individualmente a cada carácter del texto, incluidos los espacios y los signos de puntuación.

</details>

<details>
<summary>🤫 Consejo: cuándo hacer un salto de línea</summary>

Si el ancho máximo es de 5 caracteres, deberás introducir un salto de línea después de imprimir el quinto carácter, el décimo, el decimoquinto, etc.

Ten en cuenta que los índices del array comienzan en 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 230" width="100%">
  <rect width="560" height="230" rx="8" fill="#1e293b"/>
  <text x="280" y="25" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#94a3b8">ANCHO MÁXIMO: 5 CARACTERES</text>
  <g font-family="monospace" font-size="12" text-anchor="middle" fill="#94a3b8">
    <text x="55" y="57">0</text>
    <text x="105" y="57">1</text>
    <text x="155" y="57">2</text>
    <text x="205" y="57">3</text>
    <text x="255" y="57" fill="#fbbf24">4</text>
    <text x="305" y="57">5</text>
    <text x="355" y="57">6</text>
    <text x="405" y="57">7</text>
    <text x="455" y="57">8</text>
    <text x="505" y="57" fill="#fbbf24">9</text>
  </g>
  <rect x="30" y="68" width="250" height="50" fill="#164e63"/>
  <rect x="280" y="68" width="250" height="50" fill="#134e4a"/>
  <rect x="230" y="68" width="50" height="50" fill="#b45309"/>
  <rect x="480" y="68" width="50" height="50" fill="#b45309"/>
  <path d="M30 68 H530 V118 H30 Z M80 68 V118 M130 68 V118 M180 68 V118 M230 68 V118 M280 68 V118 M330 68 V118 M380 68 V118 M430 68 V118 M480 68 V118" fill="none" stroke="#64748b"/>
  <g font-family="monospace" font-size="23" text-anchor="middle" fill="#ffffff">
    <text x="55" y="101">A</text>
    <text x="105" y="101">B</text>
    <text x="155" y="101">C</text>
    <text x="205" y="101">D</text>
    <text x="255" y="101">E</text>
    <text x="305" y="101">F</text>
    <text x="355" y="101">G</text>
    <text x="405" y="101">H</text>
    <text x="455" y="101">I</text>
    <text x="505" y="101">J</text>
  </g>
  <g fill="none" stroke="#fbbf24" stroke-width="2">
    <path d="M255 123 V145 H220"/>
    <path d="M227 139 L220 145 L227 151"/>
    <path d="M505 123 V145 H470"/>
    <path d="M477 139 L470 145 L477 151"/>
  </g>
  <g font-family="sans-serif" font-size="12" text-anchor="middle" fill="#fbbf24">
    <text x="230" y="166">Salto de línea</text>
    <text x="480" y="166">Salto de línea</text>
  </g>
  <rect x="130" y="183" width="300" height="32" rx="4" fill="#334155"/>
  <text x="280" y="204" font-family="monospace" font-size="16" text-anchor="middle" fill="#f8fafc">(i + 1) % N == 0</text>
</svg>

Puedes utilizar el operador módulo `%` para determinar si ya has impreso todos los caracteres que corresponden a una línea.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        char[] texto = sc.nextLine().toCharArray();
        int n = sc.nextInt();

        for (int i = 0; i < texto.length; i++) {
            System.out.print(texto[i]);

            if ((i + 1) % n == 0 || i == texto.length - 1) {
                System.out.println();
            }
        }
    }
}
```

```python
texto = list(input())
n = int(input())

for i in range(len(texto)):
    print(texto[i], end="")

    if (i + 1) % n == 0 or i == len(texto) - 1:
        print()
```

## Tests

### Test
```input
In the Java programming language, arrays are objects, are dynamically created, and may be assigned to variables of type Object). All methods of class Object may be invoked on an array.
20
```
```output
In the Java programm
ing language, arrays
 are objects, are dy
namically created, a
nd may be assigned t
o variables of type 
Object). All methods
 of class Object may
 be invoked on an ar
ray.
```

### Test
```input
In the Java programming language, arrays are objects, are dynamically created, and may be assigned to variables of type Object). All methods of class Object may be invoked on an array.
40
```
```output
In the Java programming language, arrays
 are objects, are dynamically created, a
nd may be assigned to variables of type 
Object). All methods of class Object may
 be invoked on an array.
```

### Test
```input
In the Java programming language, arrays are objects, are dynamically created, and may be assigned to variables of type Object). All methods of class Object may be invoked on an array.
10
```
```output
In the Jav
a programm
ing langua
ge, arrays
 are objec
ts, are dy
namically 
created, a
nd may be 
assigned t
o variable
s of type 
Object). A
ll methods
 of class 
Object may
 be invoke
d on an ar
ray.
```

### Test
```input
The boolean type represents a logical quantity with two possible values, indicated by the literals true and false
12
```
```output
The boolean 
type represe
nts a logica
l quantity w
ith two poss
ible values,
 indicated b
y the litera
ls true and 
false
```

### Test
```input
Java is a general-purpose, concurrent, class-based, object-oriented language.
21
```
```output
Java is a general-pur
pose, concurrent, cla
ss-based, object-orie
nted language.
```

### Test
```input
Hello World!
5
```
```output
Hello
 Worl
d!
```
#### Explanation
El espacio que separa las dos palabras es el primer carácter de la segunda línea.

### Test
```input
ABCDEFGHIJKL
4
```
```output
ABCD
EFGH
IJKL
```
#### Explanation
La longitud del texto es múltiplo del ancho máximo. Todas las líneas están completas.

### Test
```input
Java
20
```
```output
Java
```
#### Explanation
El texto completo cabe en una única línea.

### Test
```input
Java
1
```
```output
J
a
v
a
```

### Test
```input
0123456789
3
```
```output
012
345
678
9
```

### Test
```input
One two three four
4
```
```output
One 
two 
thre
e fo
ur
```
#### Explanation
Las dos primeras líneas contienen tres letras y un espacio. Los espacios también forman parte del texto original.
