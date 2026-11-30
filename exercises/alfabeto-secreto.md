---
slug: alfabeto-secreto
difficulty: 4.0
tags: [arrays, strings, loops, nested-loops, sequential-search, scanner]
---
# El alfabeto secreto

Luis y Ana, dos compañeros del colegio, han inventado su propio sistema de cifrado para enviarse mensajes que nadie más pueda entender.

Cada día eligen un **alfabeto secreto**, que consiste en una versión desordenada del alfabeto normal.

Para cifrar un mensaje, sustituyen cada letra por la posición que ocupa en el alfabeto secreto, empezando a contar desde 0.

Para descifrar un mensaje, realizan la operación inversa: sustituyen cada número por la letra que ocupa esa posición en el alfabeto secreto.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 240" width="100%" font-family="monospace">
  <rect x="1" y="1" width="538" height="238" rx="12" fill="#f8fafc" stroke="#cbd5e1"/>
  <text x="270" y="25" text-anchor="middle" font-size="14" font-weight="bold" fill="#334155">ALFABETO SECRETO</text>
  <g font-size="12" text-anchor="middle" fill="#64748b">
    <text x="45" y="49">0</text>
    <text x="95" y="49">1</text>
    <text x="145" y="49">2</text>
    <text x="195" y="49">3</text>
    <text x="245" y="49">4</text>
    <text x="295" y="49">5</text>
    <text x="345" y="49">6</text>
    <text x="395" y="49">7</text>
    <text x="445" y="49">8</text>
  </g>
  <g stroke="#94a3b8">
    <rect x="23" y="56" width="44" height="36" rx="4" fill="#bfdbfe"/>
    <rect x="73" y="56" width="44" height="36" rx="4" fill="#bbf7d0"/>
    <rect x="123" y="56" width="44" height="36" rx="4" fill="#fde68a"/>
    <rect x="173" y="56" width="44" height="36" rx="4" fill="white"/>
    <rect x="223" y="56" width="44" height="36" rx="4" fill="white"/>
    <rect x="273" y="56" width="44" height="36" rx="4" fill="white"/>
    <rect x="323" y="56" width="44" height="36" rx="4" fill="white"/>
    <rect x="373" y="56" width="44" height="36" rx="4" fill="white"/>
    <rect x="423" y="56" width="44" height="36" rx="4" fill="white"/>
  </g>
  <g font-size="20" text-anchor="middle" fill="#1e293b">
    <text x="45" y="81">j</text>
    <text x="95" y="81">v</text>
    <text x="145" y="81">a</text>
    <text x="195" y="81">g</text>
    <text x="245" y="81">b</text>
    <text x="295" y="81">c</text>
    <text x="345" y="81">d</text>
    <text x="395" y="81">e</text>
    <text x="445" y="81">f</text>
    <text x="500" y="81">...</text>
  </g>
  <g text-anchor="middle" font-size="20">
    <text x="165" y="135" fill="#1d4ed8">j</text>
    <text x="235" y="135" fill="#a16207">a</text>
    <text x="305" y="135" fill="#15803d">v</text>
    <text x="375" y="135" fill="#a16207">a</text>
    <g fill="#64748b">
      <text x="165" y="164">↓</text>
      <text x="235" y="164">↓</text>
      <text x="305" y="164">↓</text>
      <text x="375" y="164">↓</text>
    </g>
    <rect x="140" y="177" width="50" height="38" rx="5" fill="#bfdbfe"/>
    <rect x="210" y="177" width="50" height="38" rx="5" fill="#fde68a"/>
    <rect x="280" y="177" width="50" height="38" rx="5" fill="#bbf7d0"/>
    <rect x="350" y="177" width="50" height="38" rx="5" fill="#fde68a"/>
    <g fill="#1e293b">
      <text x="165" y="203">0</text>
      <text x="235" y="203">2</text>
      <text x="305" y="203">1</text>
      <text x="375" y="203">2</text>
    </g>
  </g>
</svg>

Ahora quieren ir más allá y han decidido programar este sistema para enviarse mensajes con el ordenador.

Ayúdales a implementar su sistema de cifrado y descifrado de mensajes.

<details>
<summary>🤫 Consejo</summary>

En Java, puedes convertir una línea de texto en un array de caracteres utilizando el método `toCharArray()`:

```java
char[] texto = scanner.nextLine().toCharArray();
```

Para cifrar una letra, busca su posición en el array que contiene el alfabeto secreto.

Para descifrarla, puedes acceder directamente a la posición indicada.

</details>

## Entrada

La entrada consta de tres líneas:

- La primera contiene el alfabeto secreto, formado por las 26 letras minúsculas del alfabeto inglés, desordenadas y sin repetir.
- La segunda contiene la operación que se desea realizar: `CIFRAR` o `DESCIFRAR`.
- La tercera depende de la operación:
  - Si la operación es `CIFRAR`, contiene el mensaje que se desea cifrar, formado únicamente por letras minúsculas del alfabeto secreto.
  - Si la operación es `DESCIFRAR`, contiene una secuencia de números enteros separados por espacios, que termina con el valor `-1`.

Los números de la secuencia cifrada estarán comprendidos entre 0 y 25, excepto el valor `-1`, que indica el final de la secuencia.

Los mensajes tendrán entre 1 y 1000 caracteres.

## Salida

- Si la operación es `CIFRAR`, imprime la secuencia de posiciones correspondientes a las letras del mensaje, separadas por espacios. No imprimas el valor `-1`.
- Si la operación es `DESCIFRAR`, imprime el mensaje descifrado, sin espacios entre sus letras.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        char[] alfabeto = scanner.nextLine().toCharArray();
        String operacion = scanner.nextLine();

        if (operacion.equals("CIFRAR")) {
            char[] texto = scanner.nextLine().toCharArray();

            for (int i = 0; i < texto.length; i++) {
                int j = 0;

                while (alfabeto[j] != texto[i]) {
                    j++;
                }

                if (i > 0) {
                    System.out.print(" ");
                }

                System.out.print(j);
            }

            System.out.println();

        } else {
            int posicion = scanner.nextInt();

            while (posicion != -1) {
                System.out.print(alfabeto[posicion]);
                posicion = scanner.nextInt();
            }

            System.out.println();
        }
    }
}
```

```python
alfabeto = input()
operacion = input()

if operacion == "CIFRAR":
    texto = input()
    resultado = []

    for letra in texto:
        j = 0

        while alfabeto[j] != letra:
            j += 1

        resultado.append(str(j))

    print(" ".join(resultado))

else:
    numeros = list(map(int, input().split()))
    resultado = ""

    for posicion in numeros:
        if posicion == -1:
            break

        resultado += alfabeto[posicion]

    print(resultado)
```

## Tests

### Test
```input
jvagbcdefhixyzklmntuwqrsop
CIFRAR
java
```
```output
0 2 1 2
```
#### Explanation
La letra `j` ocupa la posición 0, la letra `a` la posición 2 y la letra `v` la posición 1.

### Test
```input
jvagbcdefhixyzklmntuwqrsop
DESCIFRAR
0 2 1 2 -1
```
```output
java
```
#### Explanation
Se recupera la letra que ocupa cada una de las posiciones indicadas. El valor `-1` señala el final del mensaje.

### Test
```input
yfntzkrdesoplvagbcjhiuwqxm
DESCIFRAR
12 21 20 9 20 14 2 14 -1
```
```output
luisiana
```

### Test
```input
yfntzkrdesoplvagbcjhiuwqxm
CIFRAR
luisiana
```
```output
12 21 20 9 20 14 2 14
```

### Test
```input
budyjhfzkrqxelvgcatpiwsmno
DESCIFRAR
17 9 9 17 3 20 24 2 12 11 25 1 18 25 6 0 25 1 24 2 22 12 11 16 12 19 18 20 25 24 -1
```
```output
arrayindexoutofboundsexception
```

### Test
```input
zyxwvutsrqponmlkjihgfedcba
CIFRAR
azaza
```
```output
25 0 25 0 25
```
#### Explanation
Se utilizan las letras situadas en los dos extremos del alfabeto secreto.

### Test
```input
abcdefghijklmnopqrstuvwxyz
DESCIFRAR
7 -1
```
```output
h
```

### Test
```input
abcdefghijklmnopqrstuvwxyz
CIFRAR
aaaaa
```
```output
0 0 0 0 0
```
