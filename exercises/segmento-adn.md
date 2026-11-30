---
slug: segmento-adn
difficulty: 5.0
tags: [arrays, strings, loops, nested-loops, pattern-search, scanner]
---
# Buscando genes en el ADN

En biología, una secuencia de ADN puede contener segmentos más pequeños que representan genes o regiones funcionales específicas.

El ADN se puede representar mediante una secuencia de caracteres que corresponden a sus cuatro bases nitrogenadas: adenina (`A`), citosina (`C`), guanina (`G`) y timina (`T`).

Los investigadores necesitan localizar determinados segmentos dentro de secuencias de ADN para estudiar su información genética.

Desarrolla un programa que permita comprobar si una secuencia de ADN contiene un segmento determinado, **ignorando los espacios en blanco que puedan aparecer en ambas cadenas**.

Los caracteres del segmento deben aparecer consecutivamente y en el mismo orden dentro de la secuencia de ADN, una vez eliminados los espacios.

Por ejemplo, el segmento `ATAT` se encuentra dentro de la secuencia `ACATATGG`.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 235" width="100%" font-family="monospace">
  <rect x="1" y="1" width="478" height="233" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <text x="240" y="27" text-anchor="middle" font-size="14" font-weight="bold" fill="#334155">SECUENCIA DE ADN</text>
  <g text-anchor="middle" font-size="12" fill="#64748b">
    <text x="65" y="49">0</text>
    <text x="115" y="49">1</text>
    <text x="165" y="49">2</text>
    <text x="215" y="49">3</text>
    <text x="265" y="49">4</text>
    <text x="315" y="49">5</text>
    <text x="365" y="49">6</text>
    <text x="415" y="49">7</text>
  </g>
  <g stroke="#94a3b8">
    <rect x="42" y="56" width="46" height="42" rx="5" fill="white"/>
    <rect x="92" y="56" width="46" height="42" rx="5" fill="white"/>
    <rect x="142" y="56" width="46" height="42" rx="5" fill="#bbf7d0"/>
    <rect x="192" y="56" width="46" height="42" rx="5" fill="#bbf7d0"/>
    <rect x="242" y="56" width="46" height="42" rx="5" fill="#bbf7d0"/>
    <rect x="292" y="56" width="46" height="42" rx="5" fill="#bbf7d0"/>
    <rect x="342" y="56" width="46" height="42" rx="5" fill="white"/>
    <rect x="392" y="56" width="46" height="42" rx="5" fill="white"/>
  </g>
  <g text-anchor="middle" font-size="23" font-weight="bold" fill="#1e293b">
    <text x="65" y="84">A</text>
    <text x="115" y="84">C</text>
    <text x="165" y="84">A</text>
    <text x="215" y="84">T</text>
    <text x="265" y="84">A</text>
    <text x="315" y="84">T</text>
    <text x="365" y="84">G</text>
    <text x="415" y="84">G</text>
  </g>
  <g stroke="#16a34a" stroke-width="2" stroke-dasharray="4 3">
    <path d="M165 100 V139"/>
    <path d="M215 100 V139"/>
    <path d="M265 100 V139"/>
    <path d="M315 100 V139"/>
  </g>
  <g fill="#dcfce7" stroke="#16a34a" stroke-width="2">
    <rect x="142" y="140" width="46" height="42" rx="5"/>
    <rect x="192" y="140" width="46" height="42" rx="5"/>
    <rect x="242" y="140" width="46" height="42" rx="5"/>
    <rect x="292" y="140" width="46" height="42" rx="5"/>
  </g>
  <g text-anchor="middle" font-size="23" font-weight="bold" fill="#15803d">
    <text x="165" y="168">A</text>
    <text x="215" y="168">T</text>
    <text x="265" y="168">A</text>
    <text x="315" y="168">T</text>
  </g>
  <text x="240" y="203" text-anchor="middle" font-size="12" fill="#64748b">SEGMENTO BUSCADO</text>
  <text x="240" y="222" text-anchor="middle" font-size="14" font-weight="bold" fill="#15803d">Segmento encontrado: true</text>
</svg>

<details>
<summary>🤫 Consejo: eliminar los espacios en blanco</summary>

En Java, puedes leer una línea y convertirla directamente en un array de caracteres:

```java
char[] adn = scanner.nextLine().toCharArray();
```

Para eliminar los espacios en blanco de un array:

1. Recorre el array contando cuántos espacios contiene.
2. Crea un nuevo array cuyo tamaño sea el del array original menos la cantidad de espacios.
3. Recorre de nuevo el array original, copiando únicamente los caracteres que no sean espacios.
4. Utiliza una segunda variable para indicar la siguiente posición libre del nuevo array.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 230" width="100%" font-family="monospace">
  <rect x="1" y="1" width="478" height="228" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <text x="240" y="26" text-anchor="middle" font-size="14" font-weight="bold" fill="#334155">ARRAY ORIGINAL</text>
  <g text-anchor="middle" font-size="12" fill="#64748b">
    <text x="65" y="46">0</text>
    <text x="115" y="46">1</text>
    <text x="165" y="46">2</text>
    <text x="215" y="46">3</text>
    <text x="265" y="46">4</text>
    <text x="315" y="46">5</text>
    <text x="365" y="46">6</text>
    <text x="415" y="46">7</text>
  </g>
  <g stroke="#94a3b8">
    <rect x="42" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
    <rect x="92" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
    <rect x="142" y="53" width="46" height="40" rx="4" fill="#fee2e2"/>
    <rect x="192" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
    <rect x="242" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
    <rect x="292" y="53" width="46" height="40" rx="4" fill="#fee2e2"/>
    <rect x="342" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
    <rect x="392" y="53" width="46" height="40" rx="4" fill="#dbeafe"/>
  </g>
  <g text-anchor="middle" font-size="21" font-weight="bold" fill="#1e293b">
    <text x="65" y="80">A</text>
    <text x="115" y="80">C</text>
    <text x="215" y="80">C</text>
    <text x="265" y="80">G</text>
    <text x="365" y="80">T</text>
    <text x="415" y="80">A</text>
  </g>
  <g text-anchor="middle" font-size="18" fill="#dc2626">
    <text x="165" y="79">␣</text>
    <text x="315" y="79">␣</text>
  </g>
  <g stroke="#2563eb" stroke-width="1.7" fill="none">
    <path d="M65 94 L115 150 l-8 -4 M115 150 l-2 -9"/>
    <path d="M115 94 L165 150 l-8 -4 M165 150 l-2 -9"/>
    <path d="M215 94 V150 l-5 -8 M215 150 l5 -8"/>
    <path d="M265 94 V150 l-5 -8 M265 150 l5 -8"/>
    <path d="M365 94 L315 150 l2 -9 M315 150 l8 -4"/>
    <path d="M415 94 L365 150 l2 -9 M365 150 l8 -4"/>
  </g>
  <g stroke="#16a34a" fill="#dcfce7">
    <rect x="92" y="153" width="46" height="40" rx="4"/>
    <rect x="142" y="153" width="46" height="40" rx="4"/>
    <rect x="192" y="153" width="46" height="40" rx="4"/>
    <rect x="242" y="153" width="46" height="40" rx="4"/>
    <rect x="292" y="153" width="46" height="40" rx="4"/>
    <rect x="342" y="153" width="46" height="40" rx="4"/>
  </g>
  <g text-anchor="middle" font-size="21" font-weight="bold" fill="#15803d">
    <text x="115" y="180">A</text>
    <text x="165" y="180">C</text>
    <text x="215" y="180">C</text>
    <text x="265" y="180">G</text>
    <text x="315" y="180">T</text>
    <text x="365" y="180">A</text>
  </g>
  <text x="240" y="216" text-anchor="middle" font-size="13" font-weight="bold" fill="#334155">NUEVO ARRAY: 8 - 2 = 6 caracteres</text>
</svg>

Realiza este proceso tanto para la secuencia de ADN como para el segmento que deseas buscar.

</details>

<details>
<summary>🤫 Consejo: buscar el segmento</summary>

Una vez eliminados los espacios, debes comprobar si el segmento aparece dentro de la secuencia.

Puedes utilizar dos bucles anidados:

- El bucle exterior, con una variable `i`, recorre las posibles posiciones de inicio del segmento dentro de la secuencia.
- El bucle interior, con una variable `j`, recorre los caracteres del segmento y los compara con los correspondientes caracteres de la secuencia.

En cada comparación debes comprobar si:

```java
adn[i + j] == segmento[j]
```

Si algún carácter no coincide, puedes dejar de comprobar esa posición y continuar con la siguiente.

Ten en cuenta que no todas las posiciones de la secuencia son posibles posiciones de inicio: debe quedar espacio suficiente para que quepa el segmento completo.

</details>

## Entrada

La entrada consta de dos líneas:

- La primera contiene la secuencia de ADN.
- La segunda contiene el segmento de ADN que se desea buscar.

Ambas cadenas están formadas por los caracteres `A`, `C`, `G` y `T`, y pueden contener espacios en blanco.

Se garantiza que ambas contienen al menos una base nitrogenada.

**En Java, no se permite utilizar métodos de la clase `String`, excepto `toCharArray()`.**

## Salida

Imprime tres líneas:

- La secuencia de ADN sin espacios en blanco.
- El segmento de ADN sin espacios en blanco.
- `true` si el segmento aparece dentro de la secuencia, o `false` en caso contrario.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        char[] adn = scanner.nextLine().toCharArray();
        char[] segmento = scanner.nextLine().toCharArray();

        // Eliminar los espacios de la secuencia de ADN
        int espacios = 0;

        for (int i = 0; i < adn.length; i++) {
            if (adn[i] == ' ') {
                espacios++;
            }
        }

        char[] adnLimpio = new char[adn.length - espacios];

        int k = 0;

        for (int i = 0; i < adn.length; i++) {
            if (adn[i] != ' ') {
                adnLimpio[k] = adn[i];
                k++;
            }
        }

        // Eliminar los espacios del segmento
        espacios = 0;

        for (int i = 0; i < segmento.length; i++) {
            if (segmento[i] == ' ') {
                espacios++;
            }
        }

        char[] segmentoLimpio = new char[segmento.length - espacios];

        k = 0;

        for (int i = 0; i < segmento.length; i++) {
            if (segmento[i] != ' ') {
                segmentoLimpio[k] = segmento[i];
                k++;
            }
        }

        // Buscar el segmento dentro de la secuencia
        boolean encontrado = false;

        for (int i = 0; i <= adnLimpio.length - segmentoLimpio.length; i++) {
            encontrado = true;

            for (int j = 0; j < segmentoLimpio.length; j++) {
                if (adnLimpio[i + j] != segmentoLimpio[j]) {
                    encontrado = false;
                    break;
                }
            }

            if (encontrado) {
                break;
            }
        }

        System.out.println(adnLimpio);
        System.out.println(segmentoLimpio);
        System.out.println(encontrado);
    }
}
```

```python
adn = list(input())
segmento = list(input())

# Eliminar los espacios de la secuencia de ADN
espacios = 0

for caracter in adn:
    if caracter == ' ':
        espacios += 1

adn_limpio = [''] * (len(adn) - espacios)

k = 0

for caracter in adn:
    if caracter != ' ':
        adn_limpio[k] = caracter
        k += 1

# Eliminar los espacios del segmento
espacios = 0

for caracter in segmento:
    if caracter == ' ':
        espacios += 1

segmento_limpio = [''] * (len(segmento) - espacios)

k = 0

for caracter in segmento:
    if caracter != ' ':
        segmento_limpio[k] = caracter
        k += 1

# Buscar el segmento dentro de la secuencia
encontrado = False

for i in range(len(adn_limpio) - len(segmento_limpio) + 1):
    encontrado = True

    for j in range(len(segmento_limpio)):
        if adn_limpio[i + j] != segmento_limpio[j]:
            encontrado = False
            break

    if encontrado:
        break

print(*adn_limpio, sep='')
print(*segmento_limpio, sep='')
print("true" if encontrado else "false")
```

## Tests

### Test
```input
ACATATGG
ATAT
```
```output
ACATATGG
ATAT
true
```
#### Explanation
El segmento `ATAT` aparece en la secuencia a partir de la posición 2.

### Test
```input
AC GT AC
GTA
```
```output
ACGTAC
GTA
true
```
#### Explanation
Aunque el segmento está separado por un espacio en la secuencia original, aparece de forma consecutiva una vez eliminados los espacios.

### Test
```input
ACC TAC
AAG
```
```output
ACCTAC
AAG
false
```

### Test
```input
AC CG TA
AAG GC TT A A
```
```output
ACCGTA
AAGGCTTAA
false
```
#### Explanation
El segmento es más largo que la secuencia de ADN, por lo que es imposible encontrarlo.

### Test
```input
AC  CA  CA TA
C A C
```
```output
ACCACATA
CAC
true
```

### Test
```input
ATAAAT
CCG
```
```output
ATAAAT
CCG
false
```

### Test
```input
ATCGACGAT
CGATA
```
```output
ATCGACGAT
CGATA
false
```
#### Explanation
Aunque la secuencia termina en `CGAT`, no contiene el segmento completo `CGATA`.

### Test
```input
ATCGACGAT
GATC
```
```output
ATCGACGAT
GATC
false
```

### Test
```input
A  TC G  A
AT C  GA
```
```output
ATCGA
ATCGA
true
```
#### Explanation
Una vez eliminados los espacios, ambas secuencias son idénticas.

### Test
```input
AAAAT
AAT
```
```output
AAAAT
AAT
true
```
#### Explanation
Aunque las primeras posiciones coinciden parcialmente con el segmento, la búsqueda debe continuar hasta encontrar una coincidencia completa en la posición 2.

### Test
```input
A C G T
T
```
```output
ACGT
T
true
```
#### Explanation
El segmento contiene una única base nitrogenada y aparece en la última posición de la secuencia.

### Test
```input
ACGT
AGT
```
```output
ACGT
AGT
false
```
#### Explanation
Aunque todos los caracteres del segmento aparecen en la secuencia en el mismo orden, no aparecen consecutivamente.
