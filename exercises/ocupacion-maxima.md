---
slug: ocupacion-maxima
difficulty: 2.0
tags: [loops, conditionals, scanner, accumulators, min-max]
---
# Control de aforo

En la entrada de un recinto se ha instalado un torniquete trípode conectado a un ordenador que registra las entradas y salidas de personas.

Cada vez que alguien atraviesa el torniquete, este envía una señal al ordenador:

- `1`: una persona ha entrado en el recinto.
- `-1`: una persona ha salido del recinto.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 260" width="100%">
  <rect width="560" height="260" rx="8" fill="#edf2f4"/>
  <rect x="18" y="18" width="524" height="224" rx="5" fill="#ffffff" stroke="#cbd5e1"/>
  <path d="M25 210 H535" stroke="#cbd5e1" stroke-width="2"/>
  <path d="M230 210 L285 180 L350 210 L295 240 Z" fill="#dbe4ea"/>
  <path d="M250 115 L280 100 L315 115 L285 130 Z" fill="#cbd5e1" stroke="#64748b"/>
  <path d="M250 115 L285 130 V210 L250 195 Z" fill="#94a3b8" stroke="#64748b"/>
  <path d="M285 130 L315 115 V195 L285 210 Z" fill="#64748b" stroke="#475569"/>
  <path d="M258 115 L280 105 L297 112 L275 122 Z" fill="#334155"/>
  <circle cx="278" cy="113" r="4" fill="#22c55e"/>
  <circle cx="315" cy="147" r="12" fill="#475569" stroke="#cbd5e1" stroke-width="3"/>
  <g stroke="#64748b" stroke-width="9" stroke-linecap="round">
    <path d="M315 147 L365 147"/>
    <path d="M315 147 L292 183"/>
    <path d="M315 147 L292 111"/>
  </g>
  <g stroke="#cbd5e1" stroke-width="3" stroke-linecap="round">
    <path d="M320 144 L362 144"/>
    <path d="M310 152 L292 179"/>
    <path d="M310 141 L293 114"/>
  </g>
  <g fill="#15803d" stroke="#15803d" stroke-width="12" stroke-linecap="round" stroke-linejoin="round">
    <circle cx="110" cy="97" r="14" stroke="none"/>
    <path d="M110 122 V164 M110 132 L88 151 M110 132 L137 141 M110 164 L89 202 M110 164 L133 202" fill="none"/>
  </g>
  <g fill="#b45309" stroke="#b45309" stroke-width="12" stroke-linecap="round" stroke-linejoin="round">
    <circle cx="450" cy="97" r="14" stroke="none"/>
    <path d="M450 122 V164 M450 132 L428 141 M450 132 L472 151 M450 164 L427 202 M450 164 L471 202" fill="none"/>
  </g>
  <path d="M155 155 H220 V144 L238 161 L220 178 V167 H155 Z" fill="#16a34a"/>
  <path d="M405 155 H355 V144 L337 161 L355 178 V167 H405 Z" fill="#d97706"/>
  <rect x="65" y="35" width="90" height="35" rx="5" fill="#dcfce7"/>
  <rect x="405" y="35" width="90" height="35" rx="5" fill="#ffedd5"/>
  <g font-family="sans-serif" text-anchor="middle" font-weight="bold">
    <text x="110" y="59" font-size="21" fill="#15803d">+1</text>
    <text x="450" y="59" font-size="21" fill="#b45309">-1</text>
    <text x="110" y="229" font-size="13" fill="#15803d">ENTRADA</text>
    <text x="450" y="229" font-size="13" fill="#b45309">SALIDA</text>
    <text x="280" y="48" font-size="14" fill="#334155">CONTROL DE AFORO</text>
  </g>
</svg>

El ordenador utiliza estas señales para conocer en todo momento cuántas personas hay dentro del recinto.

Al finalizar la jornada, queremos saber cuál ha sido la ocupación máxima, es decir, la mayor cantidad de personas que han estado dentro del recinto simultáneamente.

Por ejemplo, si el torniquete registra las siguientes ocho señales:

`1 1 1 1 -1 -1 1 1`

La ocupación del recinto evoluciona de la siguiente manera:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%">
  <rect width="560" height="320" rx="8" fill="#f8fafc"/>
  <text x="25" y="28" font-family="sans-serif" font-size="16" font-weight="bold" fill="#334155">Evolución de la ocupación</text>
  <g stroke="#e2e8f0" stroke-width="1">
    <path d="M55 65 H530 M55 105 H530 M55 145 H530 M55 185 H530 M55 225 H530"/>
    <path d="M55 65 V225 M110 65 V225 M165 65 V225 M220 65 V225 M275 65 V225 M330 65 V225 M385 65 V225 M440 65 V225 M495 65 V225"/>
  </g>
  <path d="M55 225 H110 V185 H165 V145 H220 V105 H275 V65 H330 V105 H385 V145 H440 V105 H495 V65 H530 V225 Z" fill="#dbeafe"/>
  <path d="M55 225 H110 V185 H165 V145 H220 V105 H275 V65 H330 V105 H385 V145 H440 V105 H495 V65 H530" fill="none" stroke="#2563eb" stroke-width="3" stroke-linejoin="round"/>
  <path d="M55 65 H530" stroke="#dc2626" stroke-width="2" stroke-dasharray="6 4"/>
  <path d="M55 48 V225 H530" stroke="#64748b" stroke-width="1.5" fill="none"/>
  <g font-family="sans-serif" font-size="12" fill="#64748b" text-anchor="end">
    <text x="43" y="229">0</text>
    <text x="43" y="189">1</text>
    <text x="43" y="149">2</text>
    <text x="43" y="109">3</text>
    <text x="43" y="69">4</text>
  </g>
  <g fill="#2563eb" stroke="#ffffff" stroke-width="2">
    <circle cx="55" cy="225" r="5"/>
    <circle cx="110" cy="185" r="5"/>
    <circle cx="165" cy="145" r="5"/>
    <circle cx="220" cy="105" r="5"/>
    <circle cx="330" cy="105" r="5"/>
    <circle cx="385" cy="145" r="5"/>
    <circle cx="440" cy="105" r="5"/>
  </g>
  <g fill="#dc2626" stroke="#ffffff" stroke-width="2">
    <circle cx="275" cy="65" r="6"/>
    <circle cx="495" cy="65" r="6"/>
  </g>
  <rect x="355" y="15" width="175" height="32" rx="5" fill="#fee2e2"/>
  <text x="442" y="36" font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle" fill="#b91c1c">Ocupación máxima: 4</text>
  <g fill="#dcfce7">
    <rect x="90" y="240" width="40" height="27" rx="4"/>
    <rect x="145" y="240" width="40" height="27" rx="4"/>
    <rect x="200" y="240" width="40" height="27" rx="4"/>
    <rect x="255" y="240" width="40" height="27" rx="4"/>
    <rect x="420" y="240" width="40" height="27" rx="4"/>
    <rect x="475" y="240" width="40" height="27" rx="4"/>
  </g>
  <g fill="#ffedd5">
    <rect x="310" y="240" width="40" height="27" rx="4"/>
    <rect x="365" y="240" width="40" height="27" rx="4"/>
  </g>
  <g font-family="monospace" font-size="14" font-weight="bold" text-anchor="middle" fill="#15803d">
    <text x="110" y="258">+1</text>
    <text x="165" y="258">+1</text>
    <text x="220" y="258">+1</text>
    <text x="275" y="258">+1</text>
    <text x="440" y="258">+1</text>
    <text x="495" y="258">+1</text>
  </g>
  <g font-family="monospace" font-size="14" font-weight="bold" text-anchor="middle" fill="#b45309">
    <text x="330" y="258">-1</text>
    <text x="385" y="258">-1</text>
  </g>
  <text x="25" y="257" font-family="sans-serif" font-size="11" fill="#64748b">Señal</text>
  <text x="280" y="298" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#475569">El máximo se alcanza en dos momentos diferentes.</text>
</svg>

En este caso, la ocupación máxima ha sido de 4 personas.

Escribe un programa que calcule la ocupación máxima a partir de la secuencia de señales registradas por el torniquete.

Inicialmente, el recinto está vacío. Nunca puede salir una persona si no hay nadie dentro.

<details>
<summary>🤫 Consejo</summary>

Utiliza dos variables:

- Una para almacenar la cantidad de personas que hay actualmente dentro del recinto.
- Otra para almacenar la mayor ocupación registrada hasta el momento.

Con cada señal, actualiza la ocupación actual y comprueba si has superado el máximo anterior.

Recuerda que la ocupación máxima no tiene por qué coincidir con la ocupación al finalizar la jornada.

</details>

## Entrada

La primera línea contiene un número entero $N$, que indica la cantidad de señales registradas por el torniquete.

La segunda línea contiene las $N$ señales, separadas por espacios. Cada señal es un `1` o un `-1`.

## Salida

Imprime un único número entero que indique la cantidad máxima de personas que han estado simultáneamente dentro del recinto.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        int ocupacion = 0;
        int maxima = 0;

        for (int i = 0; i < n; i++) {
            int senyal = sc.nextInt();

            ocupacion += senyal;

            if (ocupacion > maxima) {
                maxima = ocupacion;
            }
        }

        System.out.println(maxima);
    }
}
```

```python
import sys

datos = list(map(int, sys.stdin.read().split()))

n = datos[0]

ocupacion = 0
maxima = 0

for i in range(n):
    ocupacion += datos[i + 1]

    if ocupacion > maxima:
        maxima = ocupacion

print(maxima)
```

## Tests

### Test
```input
4
1 1 -1 1
```
```output
2
```
#### Explanation
La ocupación evoluciona de la siguiente manera:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 190" width="100%">
  <rect width="560" height="190" rx="8" fill="#f1f5f9"/>
  <g font-family="sans-serif" font-size="12" fill="#64748b" text-anchor="middle">
    <text x="64" y="25">Inicio</text>
    <text x="172" y="25">Señal 1</text>
    <text x="280" y="25">Señal 2</text>
    <text x="388" y="25">Señal 3</text>
    <text x="496" y="25">Señal 4</text>
  </g>
  <g fill="#ffffff" stroke="#cbd5e1">
    <rect x="18" y="37" width="92" height="95" rx="6"/>
    <rect x="126" y="37" width="92" height="95" rx="6"/>
    <rect x="342" y="37" width="92" height="95" rx="6"/>
  </g>
  <g fill="#eff6ff" stroke="#2563eb" stroke-width="2">
    <rect x="234" y="37" width="92" height="95" rx="6"/>
    <rect x="450" y="37" width="92" height="95" rx="6"/>
  </g>
  <g font-family="monospace" font-size="13" font-weight="bold" text-anchor="middle">
    <text x="172" y="55" fill="#15803d">+1</text>
    <text x="280" y="55" fill="#15803d">+1</text>
    <text x="388" y="55" fill="#b45309">-1</text>
    <text x="496" y="55" fill="#15803d">+1</text>
  </g>
  <g fill="#2563eb">
    <circle cx="172" cy="73" r="7"/>
    <rect x="165" y="82" width="14" height="23" rx="4"/>
    <circle cx="265" cy="73" r="7"/>
    <rect x="258" y="82" width="14" height="23" rx="4"/>
    <circle cx="295" cy="73" r="7"/>
    <rect x="288" y="82" width="14" height="23" rx="4"/>
    <circle cx="388" cy="73" r="7"/>
    <rect x="381" y="82" width="14" height="23" rx="4"/>
    <circle cx="481" cy="73" r="7"/>
    <rect x="474" y="82" width="14" height="23" rx="4"/>
    <circle cx="511" cy="73" r="7"/>
    <rect x="504" y="82" width="14" height="23" rx="4"/>
  </g>
  <g font-family="monospace" font-size="17" font-weight="bold" text-anchor="middle" fill="#334155">
    <text x="64" y="122">0</text>
    <text x="172" y="122">1</text>
    <text x="280" y="122">2</text>
    <text x="388" y="122">1</text>
    <text x="496" y="122">2</text>
  </g>
  <rect x="170" y="145" width="220" height="30" rx="5" fill="#2563eb"/>
  <text x="280" y="165" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle" fill="#ffffff">Ocupación máxima: 2</text>
</svg>

### Test
```input
5
1 1 1 -1 -1
```
```output
3
```
#### Explanation
Aunque al final solo queda una persona dentro, en un momento anterior ha habido tres personas simultáneamente.

### Test
```input
6
1 -1 1 -1 1 -1
```
```output
1
```
#### Explanation
Cada persona sale antes de que entre la siguiente.

### Test
```input
3
1 1 1
```
```output
3
```

### Test
```input
8
1 1 1 1 -1 -1 1 1
```
```output
4
```

### Test
```input
16
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 -1
```
```output
15
```

### Test
```input
20
1 1 -1 -1 1 1 1 1 -1 1 1 1 1 -1 -1 -1 -1 -1 -1 1
```
```output
7
```

### Test
```input
1
1
```
```output
1
```

### Test
```input
0
```
```output
0
```
#### Explanation
No se ha registrado ninguna entrada ni salida.

### Test
```input
10
1 1 1 1 1 -1 -1 -1 -1 -1
```
```output
5
```
#### Explanation
El recinto termina vacío, pero durante la jornada ha llegado a tener cinco personas simultáneamente.

### Test
```input
9
1 1 -1 -1 1 1 1 1 -1
```
```output
4
```
#### Explanation
Después de quedarse vacío, el recinto vuelve a llenarse y supera su máximo anterior.
