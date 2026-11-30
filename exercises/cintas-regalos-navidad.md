---
slug: cintas-regalos-navidad
difficulty: 1.0
tags: [operadores]
---
# Envolviendo regalos de Navidad

¡Se acerca la Navidad! Ya tenemos todos los regalos preparados, pero, para que queden más bonitos, hemos decidido decorarlos con cintas.

A cada caja de regalo le pondremos tres cintas cruzadas, de manera que cada una dé una vuelta completa alrededor de la caja en una dirección diferente.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 360" width="100%">
  <rect width="540" height="360" rx="8" fill="#123d32"/>
  <g fill="#ffffff" opacity="0.65">
    <circle cx="25" cy="30" r="3"/>
    <circle cx="80" cy="72" r="2"/>
    <circle cx="150" cy="20" r="3"/>
    <circle cx="235" cy="42" r="2"/>
    <circle cx="325" cy="22" r="3"/>
    <circle cx="405" cy="48" r="2"/>
    <circle cx="510" cy="25" r="3"/>
    <circle cx="490" cy="135" r="3"/>
    <circle cx="40" cy="190" r="2"/>
    <circle cx="505" cy="250" r="2"/>
    <circle cx="55" cy="300" r="3"/>
    <circle cx="470" cy="315" r="3"/>
  </g>
  <g stroke="#d1fae5" stroke-width="2" opacity="0.7" fill="none">
    <path d="M50 95 V125 M35 110 H65 M39 99 L61 121 M39 121 L61 99"/>
    <path d="M470 65 V95 M455 80 H485 M459 69 L481 91 M459 91 L481 69"/>
    <path d="M65 225 V249 M53 237 H77 M57 229 L73 245 M57 245 L73 229"/>
    <path d="M480 180 V210 M465 195 H495 M469 184 L491 206 M469 206 L491 184"/>
  </g>
  <path d="M90 289 L300 320 L460 240 L250 210 Z" fill="#082c23" opacity="0.7"/>
  <path d="M120 130 L330 130 L330 280 L120 280 Z" fill="#b91c1c" stroke="#7f1d1d" stroke-width="2"/>
  <path d="M330 130 L430 60 L430 210 L330 280 Z" fill="#991b1b" stroke="#7f1d1d" stroke-width="2"/>
  <path d="M120 130 L220 60 L430 60 L330 130 Z" fill="#ef4444" stroke="#7f1d1d" stroke-width="2"/>
  <g fill="#fecaca" opacity="0.5">
    <circle cx="145" cy="150" r="3"/>
    <circle cx="185" cy="150" r="3"/>
    <circle cx="265" cy="150" r="3"/>
    <circle cx="305" cy="150" r="3"/>
    <circle cx="165" cy="180" r="3"/>
    <circle cx="285" cy="180" r="3"/>
    <circle cx="145" cy="240" r="3"/>
    <circle cx="185" cy="240" r="3"/>
    <circle cx="265" cy="240" r="3"/>
    <circle cx="305" cy="240" r="3"/>
    <circle cx="165" cy="265" r="3"/>
    <circle cx="285" cy="265" r="3"/>
  </g>
  <path d="M211 130 L239 130 L239 280 L211 280 Z" fill="#facc15"/>
  <path d="M211 130 L311 60 L339 60 L239 130 Z" fill="#fde68a"/>
  <path d="M120 190 L330 190 L330 218 L120 218 Z" fill="#facc15"/>
  <path d="M330 190 L430 120 L430 148 L330 218 Z" fill="#d4a017"/>
  <path d="M162 101 L190 81 L400 81 L372 101 Z" fill="#fde68a"/>
  <path d="M372 101 L400 81 L400 231 L372 251 Z" fill="#d4a017"/>
  <path d="M215 130 V280 M235 130 V280 M120 194 H330 M120 214 H330" stroke="#fef3c7" stroke-width="1.5" fill="none"/>
  <path d="M215 130 L315 60 M235 130 L335 60 M167 97 L377 97 M185 85 L395 85" stroke="#fff7d6" stroke-width="1.5" fill="none"/>
  <path d="M330 194 L430 124 M330 214 L430 144 M377 97 V247 M395 85 V235" stroke="#fde68a" stroke-width="1.5" fill="none"/>
  <g stroke="#ffffff" stroke-width="1.5" fill="none">
    <path d="M120 292 V307 M330 292 V307 M120 300 H330"/>
    <path d="M100 130 H112 M100 280 H112 M106 130 V280"/>
    <path d="M345 291 L445 221 M339 285 L351 297 M439 215 L451 227"/>
  </g>
  <g font-family="sans-serif" font-size="16" font-weight="bold" fill="#ffffff" text-anchor="middle">
    <text x="225" y="325">Ancho (A)</text>
    <text x="86" y="205" transform="rotate(-90 86 205)">Altura (H)</text>
    <text x="413" y="278" transform="rotate(-35 413 278)">Profundidad (P)</text>
  </g>
  <text x="270" y="30" font-family="serif" font-size="20" font-weight="bold" text-anchor="middle" fill="#fde68a">Tres cintas para cada regalo</text>
</svg>

Tu misión consiste en calcular cuánta cinta necesitaremos para decorar una caja de regalo, conociendo su ancho, su altura y su profundidad.

No debes tener en cuenta la cinta adicional que pueda necesitarse para realizar nudos o lazos.

<details>
<summary>🤫 Consejo</summary>

Cada cinta rodea la caja formando un rectángulo.

Las tres cintas rodean la caja en direcciones diferentes:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 230" width="100%">
  <rect width="540" height="230" rx="8" fill="#fffaf0"/>
  <g font-family="sans-serif" text-anchor="middle">
    <g font-size="15" font-weight="bold" fill="#14532d">
      <text x="90" y="28">Cinta 1</text>
      <text x="270" y="28">Cinta 2</text>
      <text x="450" y="28">Cinta 3</text>
    </g>
    <rect x="30" y="65" width="120" height="85" fill="#fecaca" stroke="#b91c1c" stroke-width="2"/>
    <rect x="25" y="60" width="130" height="95" fill="none" stroke="#d4a017" stroke-width="7" rx="3"/>
    <rect x="200" y="75" width="140" height="65" fill="#bbf7d0" stroke="#15803d" stroke-width="2"/>
    <rect x="195" y="70" width="150" height="75" fill="none" stroke="#d4a017" stroke-width="7" rx="3"/>
    <rect x="390" y="50" width="120" height="115" fill="#fecaca" stroke="#b91c1c" stroke-width="2"/>
    <rect x="385" y="45" width="130" height="125" fill="none" stroke="#d4a017" stroke-width="7" rx="3"/>
    <g font-size="15" font-weight="bold" fill="#713f12">
      <text x="90" y="53">A</text>
      <text x="14" y="113">H</text>
      <text x="270" y="63">A</text>
      <text x="184" y="113">P</text>
      <text x="450" y="38">P</text>
      <text x="374" y="113">H</text>
    </g>
    <g font-size="13" fill="#475569">
      <text x="90" y="181">Ancho y altura</text>
      <text x="270" y="181">Ancho y profundidad</text>
      <text x="450" y="181">Profundidad y altura</text>
    </g>
    <g font-size="16" font-weight="bold" fill="#14532d">
      <text x="90" y="208">2A + 2H</text>
      <text x="270" y="208">2A + 2P</text>
      <text x="450" y="208">2P + 2H</text>
    </g>
  </g>
  <path d="M180 20 V215 M360 20 V215" stroke="#d6d3d1" stroke-dasharray="4 5"/>
</svg>

Calcula el perímetro de cada uno de estos tres rectángulos y suma sus longitudes.

</details>

## Entrada

La entrada consta de tres números enteros positivos, expresados en centímetros:

- $A$: el ancho de la caja.
- $H$: la altura de la caja.
- $P$: la profundidad de la caja.

## Salida

Imprime un único número entero que indique la longitud total de cinta necesaria, en centímetros.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int ancho = sc.nextInt();
        int altura = sc.nextInt();
        int profundidad = sc.nextInt();

        int cinta1 = 2 * ancho + 2 * altura;
        int cinta2 = 2 * ancho + 2 * profundidad;
        int cinta3 = 2 * altura + 2 * profundidad;

        System.out.println(cinta1 + cinta2 + cinta3);
    }
}
```

```python
import sys

ancho, altura, profundidad = map(int, sys.stdin.read().split())

cinta1 = 2 * ancho + 2 * altura
cinta2 = 2 * ancho + 2 * profundidad
cinta3 = 2 * altura + 2 * profundidad

print(cinta1 + cinta2 + cinta3)
```

## Tests

### Test
```input
2
3
5
```
```output
40
```
#### Explanation
Las longitudes de las tres cintas son:

- Cinta 1: $2 \cdot 2 + 2 \cdot 3 = 10$ cm.
- Cinta 2: $2 \cdot 2 + 2 \cdot 5 = 14$ cm.
- Cinta 3: $2 \cdot 3 + 2 \cdot 5 = 16$ cm.

En total, necesitaremos $10 + 14 + 16 = 40$ cm de cinta.

### Test
```input
3
2
4
```
```output
36
```
#### Explanation
$10 + 14 + 12 = 36$ cm.

### Test
```input
15
10
30
```
```output
220
```

### Test
```input
50
20
1
```
```output
284
```

### Test
```input
10
10
10
```
```output
120
```
#### Explanation
La caja es un cubo. Las tres cintas tienen la misma longitud: 40 cm cada una.

### Test
```input
1
1
1
```
```output
12
```

### Test
```input
20
30
40
```
```output
360
```
