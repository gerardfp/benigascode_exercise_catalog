---
slug: buscar-en-documento
difficulty: 4.5
tags: [arrays, strings, char, loops, nested-loops, pattern-search, counter, scanner]
---
# Buscar en un documento

Los editores de texto disponen de una herramienta de búsqueda, normalmente accesible mediante la combinación de teclas `Ctrl + F`.

Esta herramienta permite localizar una palabra o fragmento de texto dentro de un documento, resaltar todas sus apariciones e informar del número de coincidencias encontradas.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 285" width="100%">
  <rect width="600" height="285" rx="8" fill="#dbe3eb"/>
  <rect x="15" y="15" width="570" height="255" rx="8" fill="#ffffff" stroke="#94a3b8"/>
  <rect x="15" y="15" width="570" height="34" rx="8" fill="#334155"/>
  <rect x="15" y="40" width="570" height="9" fill="#334155"/>
  <circle cx="33" cy="32" r="5" fill="#f87171"/>
  <circle cx="50" cy="32" r="5" fill="#fbbf24"/>
  <circle cx="67" cy="32" r="5" fill="#4ade80"/>
  <text x="300" y="37" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#f8fafc">documento.txt</text>
  <rect x="16" y="49" width="568" height="35" fill="#f1f5f9"/>
  <g font-family="sans-serif" font-size="13" fill="#475569">
    <text x="30" y="71">Archivo</text>
    <text x="95" y="71">Editar</text>
    <text x="148" y="71">Ver</text>
    <text x="185" y="71" font-weight="bold" fill="#2563eb">Buscar</text>
  </g>
  <rect x="30" y="97" width="540" height="40" rx="5" fill="#f8fafc" stroke="#cbd5e1"/>
  <circle cx="49" cy="115" r="6" fill="none" stroke="#64748b" stroke-width="2"/>
  <path d="M53 119 L59 125" stroke="#64748b" stroke-width="2"/>
  <rect x="69" y="104" width="215" height="26" rx="4" fill="#ffffff" stroke="#94a3b8"/>
  <text x="80" y="122" font-family="monospace" font-size="15" fill="#1e293b">Java</text>
  <text x="305" y="121" font-family="sans-serif" font-size="12" fill="#64748b">3 coincidencias</text>
  <path d="M435 120 L442 113 L449 120 M465 113 L472 120 L479 113" fill="none" stroke="#475569" stroke-width="2"/>
  <rect x="490" y="104" width="70" height="26" rx="4" fill="#e2e8f0"/>
  <text x="525" y="121" font-family="sans-serif" font-size="11" text-anchor="middle" fill="#475569">Ctrl + F</text>
  <g fill="#fde047">
    <rect x="40" y="158" width="40" height="22" rx="2"/>
    <rect x="130" y="194" width="40" height="22" rx="2"/>
    <rect x="220" y="230" width="40" height="22" rx="2"/>
  </g>
  <g font-family="monospace" font-size="16" fill="#1e293b">
    <text x="40" y="175">Java is a programming language.</text>
    <text x="40" y="211">Learning Java takes practice.</text>
    <text x="40" y="247">Many developers use Java.</text>
  </g>
</svg>

Queremos implementar nuestra propia herramienta de búsqueda.

Dado un texto y una palabra que queremos buscar, muestra el texto original colocando unos corchetes `[` y `]` alrededor de cada coincidencia.

Por ejemplo, si buscamos la palabra `sol` en el texto:

```text
El sol ilumina los girasoles.
```

El resultado será:

```text
El [sol] ilumina los gira[sol]es.
2
```

La búsqueda debe cumplir las siguientes condiciones:

- Se distingue entre mayúsculas y minúsculas.
- Las coincidencias pueden aparecer dentro de otras palabras.
- Las coincidencias no pueden solaparse.
- Se deben conservar todos los caracteres del texto original.

Por ejemplo, si buscamos `ana` dentro de `banana`, únicamente se resaltará la primera coincidencia:

```text
b[ana]na
1
```

> ⚠️ **Restricción obligatoria**
>
> El objetivo de este ejercicio es implementar manualmente un algoritmo de búsqueda de patrones.
>
> Tanto el texto original como la palabra buscada deben almacenarse en arrays de caracteres (`char[]` en Java).
>
> **La búsqueda debe realizarse mediante bucles y comparaciones individuales de caracteres.**
>
> No está permitido utilizar métodos de búsqueda, extracción o sustitución de cadenas, como `indexOf()`, `contains()`, `substring()`, `replace()`, `replaceAll()` o similares. Tampoco se permite utilizar expresiones regulares.
>
> En Java, puedes utilizar `toCharArray()` para convertir las cadenas de texto en arrays de caracteres.

## Entrada

La primera línea contiene el texto en el que se realizará la búsqueda.

La segunda línea contiene la palabra que se desea buscar.

La palabra que se busca no estará vacía ni contendrá espacios.

## Salida

En la primera línea, muestra el texto original con todas las coincidencias resaltadas mediante corchetes.

En la segunda línea, muestra un número entero que indique la cantidad de coincidencias encontradas.

Si no se encuentra ninguna coincidencia, muestra el texto sin modificar y el número `0`.

<details>
<summary>🤫 Consejo: buscar un patrón de caracteres</summary>

Convierte el texto y la palabra que quieres buscar en dos arrays de caracteres.

En Java puedes hacerlo mediante:

```java
char[] texto = sc.nextLine().toCharArray();
char[] palabra = sc.nextLine().toCharArray();
```

Recorre el texto comprobando, desde cada posición, si los caracteres siguientes coinciden con los de la palabra buscada.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 270" width="100%">
  <rect width="560" height="270" rx="8" fill="#fffbeb"/>
  <text x="30" y="29" font-family="sans-serif" font-size="14" font-weight="bold" fill="#92400e">Buscando «sol» dentro de «girasoles»</text>
  <g font-family="monospace" font-size="12" text-anchor="middle" fill="#78716c">
    <text x="80" y="57">0</text>
    <text x="130" y="57">1</text>
    <text x="180" y="57">2</text>
    <text x="230" y="57">3</text>
    <text x="280" y="57" fill="#15803d">4</text>
    <text x="330" y="57">5</text>
    <text x="380" y="57">6</text>
    <text x="430" y="57">7</text>
    <text x="480" y="57">8</text>
  </g>
  <rect x="55" y="68" width="450" height="48" fill="#ffffff" stroke="#a8a29e"/>
  <rect x="255" y="68" width="150" height="48" fill="#fde047"/>
  <path d="M105 68 V116 M155 68 V116 M205 68 V116 M255 68 V116 M305 68 V116 M355 68 V116 M405 68 V116 M455 68 V116" fill="none" stroke="#a8a29e"/>
  <g font-family="monospace" font-size="24" text-anchor="middle" fill="#292524">
    <text x="80" y="100">g</text>
    <text x="130" y="100">i</text>
    <text x="180" y="100">r</text>
    <text x="230" y="100">a</text>
    <text x="280" y="100">s</text>
    <text x="330" y="100">o</text>
    <text x="380" y="100">l</text>
    <text x="430" y="100">e</text>
    <text x="480" y="100">s</text>
  </g>
  <rect x="255" y="155" width="150" height="44" rx="3" fill="#dcfce7" stroke="#16a34a" stroke-width="2"/>
  <path d="M305 155 V199 M355 155 V199" stroke="#86efac"/>
  <g font-family="monospace" font-size="24" text-anchor="middle" fill="#166534">
    <text x="280" y="185">s</text>
    <text x="330" y="185">o</text>
    <text x="380" y="185">l</text>
  </g>
  <g stroke="#16a34a" stroke-width="2" stroke-dasharray="3 3">
    <path d="M280 117 V154"/>
    <path d="M330 117 V154"/>
    <path d="M380 117 V154"/>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="middle" fill="#15803d">
    <text x="280" y="140">=</text>
    <text x="330" y="140">=</text>
    <text x="380" y="140">=</text>
  </g>
  <text x="240" y="182" font-family="monospace" font-size="13" text-anchor="end" fill="#78716c">Patrón:</text>
  <rect x="55" y="220" width="450" height="34" rx="4" fill="#166534"/>
  <text x="280" y="242" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle" fill="#ffffff">Todos los caracteres coinciden</text>
</svg>

Antes de comparar los caracteres, comprueba que quedan suficientes caracteres en el texto para que pueda caber la palabra completa.

</details>

<details>
<summary>🤫 Consejo: avanzar por el texto</summary>

Si encuentras una coincidencia, imprime la palabra entre corchetes, incrementa el contador de coincidencias y avanza tantas posiciones como caracteres tenga la palabra.

Si no encuentras una coincidencia, imprime únicamente el carácter actual y avanza una posición.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 235" width="100%">
  <rect width="560" height="235" rx="8" fill="#172033"/>
  <text x="280" y="27" font-family="sans-serif" font-size="14" text-anchor="middle" fill="#cbd5e1">¿Cuánto debe avanzar el índice i?</text>
  <g fill="#334155" stroke="#64748b">
    <rect x="40" y="45" width="60" height="44" rx="3"/>
    <rect x="110" y="45" width="60" height="44" rx="3"/>
    <rect x="180" y="45" width="60" height="44" rx="3"/>
    <rect x="250" y="45" width="60" height="44" rx="3"/>
    <rect x="320" y="45" width="60" height="44" rx="3"/>
    <rect x="390" y="45" width="60" height="44" rx="3"/>
    <rect x="460" y="45" width="60" height="44" rx="3"/>
  </g>
  <rect x="110" y="45" width="200" height="44" rx="4" fill="#854d0e" stroke="#fbbf24" stroke-width="2"/>
  <g font-family="monospace" font-size="23" text-anchor="middle" fill="#f8fafc">
    <text x="70" y="75">x</text>
    <text x="140" y="75">s</text>
    <text x="210" y="75">o</text>
    <text x="280" y="75">l</text>
    <text x="350" y="75">x</text>
    <text x="420" y="75">y</text>
    <text x="490" y="75">z</text>
  </g>
  <path d="M140 96 V120 H350 V96 M343 105 L350 96 L357 105" fill="none" stroke="#fbbf24" stroke-width="2.5"/>
  <text x="245" y="140" font-family="monospace" font-size="14" text-anchor="middle" fill="#fbbf24">Coincidencia: i += 3</text>
  <path d="M350 151 V175 H420 V151 M413 160 L420 151 L427 160" fill="none" stroke="#5eead4" stroke-width="2.5"/>
  <text x="385" y="197" font-family="monospace" font-size="13" text-anchor="middle" fill="#5eead4">Sin coincidencia: i++</text>
  <text x="280" y="221" font-family="sans-serif" font-size="12" text-anchor="middle" fill="#94a3b8">Así evitamos resaltar coincidencias solapadas.</text>
</svg>

Un bucle `while` puede resultar especialmente útil, ya que el índice no siempre avanza la misma cantidad de posiciones.

</details>

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        char[] texto = sc.nextLine().toCharArray();
        char[] palabra = sc.nextLine().toCharArray();

        int contador = 0;
        int i = 0;

        while (i < texto.length) {

            boolean coincide = i + palabra.length <= texto.length;

            for (int j = 0; j < palabra.length && coincide; j++) {
                if (texto[i + j] != palabra[j]) {
                    coincide = false;
                }
            }

            if (coincide) {
                System.out.print("[");
                System.out.print(palabra);
                System.out.print("]");

                contador++;
                i += palabra.length;
            } else {
                System.out.print(texto[i]);
                i++;
            }
        }

        System.out.println();
        System.out.println(contador);
    }
}
```

```python
texto = list(input())
palabra = list(input())

contador = 0
i = 0

while i < len(texto):

    coincide = i + len(palabra) <= len(texto)

    j = 0
    while j < len(palabra) and coincide:
        if texto[i + j] != palabra[j]:
            coincide = False
        j += 1

    if coincide:
        print("[", end="")
        print(*palabra, sep="", end="")
        print("]", end="")

        contador += 1
        i += len(palabra)
    else:
        print(texto[i], end="")
        i += 1

print()
print(contador)
```

## Tests

### Test
```input
Java is a programming language. Learning Java takes practice. Many developers use Java.
Java
```
```output
[Java] is a programming language. Learning [Java] takes practice. Many developers use [Java].
3
```

### Test
```input
El sol ilumina los girasoles.
sol
```
```output
El [sol] ilumina los gira[sol]es.
2
```
#### Explanation
La segunda coincidencia se encuentra dentro de la palabra `girasoles`.

### Test
```input
El gato duerme sobre el sofa.
perro
```
```output
El gato duerme sobre el sofa.
0
```

### Test
```input
Java java JAVA JavaScript
Java
```
```output
[Java] java JAVA [Java]Script
2
```
#### Explanation
La búsqueda distingue entre mayúsculas y minúsculas.

### Test
```input
banana
ana
```
```output
b[ana]na
1
```
#### Explanation
Las coincidencias no pueden solaparse.

### Test
```input
abababab
ab
```
```output
[ab][ab][ab][ab]
4
```

### Test
```input
aaaaaaa
aa
```
```output
[aa][aa][aa]a
3
```

### Test
```input
Python
Python
```
```output
[Python]
1
```

### Test
```input
Java
JavaScript
```
```output
Java
0
```

### Test
```input
uno, dos, uno, tres, uno.
uno
```
```output
[uno], dos, [uno], tres, [uno].
3
```

### Test
```input
El cielo es azul.
a
```
```output
El cielo es [a]zul.
1
```

### Test
```input
abc ab a
abc
```
```output
[abc] ab a
1
```
#### Explanation
Los caracteres del final del texto no son suficientes para formar una segunda coincidencia.

### Test
```input
hola  hola   hola
hola
```
```output
[hola]  [hola]   [hola]
3
```
#### Explanation
Se deben conservar todos los espacios del texto original.
