---
slug: let-it-snow
difficulty: 5.0
tags: [arrays, matrices, loops]
---
# Let It Snow

![imatge.png](assets/let-it-snow-img0.png)

Ha arribat Nadal i comença a nevar! ❄️

Un vent màgic ha deixat els flocs de neu suspesos a diferents altures. Quan el vent desapareix, **tots els flocs cauen verticalment i s’acumulen al fons de cada columna**.

Cada floc es mou només cap avall, sense canviar de columna. Dos flocs no poden ocupar la mateixa casella.

Escriu un programa que mostre com queda la neu després de caure.

Per exemple, la distribució inicial següent:

```text
0 1 0 0 1
1 0 0 1 0
0 1 1 0 0
1 0 0 0 1
0 0 1 0 0
```

Es transforma en:

```text
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
1 1 1 0 1
1 1 1 1 1
```

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 285" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="430" height="285" rx="12" fill="#f4faff"/>
<text x="107.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="323.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="215.0" y="152.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 84.0 H 82.86 M 73.0 74.14 V 93.86 M 66.098 77.098 L 79.902 90.902 M 66.098 90.902 L 79.902 77.098"/></g>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 84.0 H 184.86 M 175.0 74.14 V 93.86 M 168.098 77.098 L 181.902 90.902 M 168.098 90.902 L 181.902 77.098"/></g>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 118.0 H 48.86 M 39.0 108.14 V 127.86 M 32.098 111.098 L 45.902 124.902 M 32.098 124.902 L 45.902 111.098"/></g>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 118.0 H 150.86 M 141.0 108.14 V 127.86 M 134.098 111.098 L 147.902 124.902 M 134.098 124.902 L 147.902 111.098"/></g>
<rect x="158" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 152.0 H 82.86 M 73.0 142.14 V 161.86 M 66.098 145.098 L 79.902 158.902 M 66.098 158.902 L 79.902 145.098"/></g>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 152.0 H 116.86 M 107.0 142.14 V 161.86 M 100.098 145.098 L 113.902 158.902 M 100.098 158.902 L 113.902 145.098"/></g>
<rect x="124" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 186.0 H 48.86 M 39.0 176.14 V 195.86 M 32.098 179.098 L 45.902 192.902 M 32.098 192.902 L 45.902 179.098"/></g>
<rect x="56" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 186.0 H 184.86 M 175.0 176.14 V 195.86 M 168.098 179.098 L 181.902 192.902 M 168.098 192.902 L 181.902 179.098"/></g>
<rect x="22" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 220.0 H 116.86 M 107.0 210.14 V 229.86 M 100.098 213.098 L 113.902 226.902 M 100.098 226.902 L 113.902 213.098"/></g>
<rect x="124" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<path d="M 22 240 h 170" stroke="#608aa2" stroke-width="3"/>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="340" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="340" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="340" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 186.0 H 264.86 M 255.0 176.14 V 195.86 M 248.098 179.098 L 261.902 192.902 M 248.098 192.902 L 261.902 179.098"/></g>
<rect x="272" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 186.0 H 298.86 M 289.0 176.14 V 195.86 M 282.098 179.098 L 295.902 192.902 M 282.098 192.902 L 295.902 179.098"/></g>
<rect x="306" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 186.0 H 332.86 M 323.0 176.14 V 195.86 M 316.098 179.098 L 329.902 192.902 M 316.098 192.902 L 329.902 179.098"/></g>
<rect x="340" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 186.0 H 400.86 M 391.0 176.14 V 195.86 M 384.098 179.098 L 397.902 192.902 M 384.098 192.902 L 397.902 179.098"/></g>
<rect x="238" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 220.0 H 264.86 M 255.0 210.14 V 229.86 M 248.098 213.098 L 261.902 226.902 M 248.098 226.902 L 261.902 213.098"/></g>
<rect x="272" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 220.0 H 298.86 M 289.0 210.14 V 229.86 M 282.098 213.098 L 295.902 226.902 M 282.098 226.902 L 295.902 213.098"/></g>
<rect x="306" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 220.0 H 332.86 M 323.0 210.14 V 229.86 M 316.098 213.098 L 329.902 226.902 M 316.098 226.902 L 329.902 213.098"/></g>
<rect x="340" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 347.14 220.0 H 366.86 M 357.0 210.14 V 229.86 M 350.098 213.098 L 363.902 226.902 M 350.098 226.902 L 363.902 213.098"/></g>
<rect x="374" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 220.0 H 400.86 M 391.0 210.14 V 229.86 M 384.098 213.098 L 397.902 226.902 M 384.098 226.902 L 397.902 213.098"/></g>
<path d="M 238 240 h 170" stroke="#608aa2" stroke-width="3"/>
</svg>

## Input

La primera línia conté dos enters, `F` i `C`, que indiquen el nombre de files i columnes del paisatge.

A continuació hi ha `F` files de `C` nombres cadascuna:

- `1`: hi ha un floc de neu.
- `0`: casella buida.

## Output

Imprimeix la distribució final de la neu després de caure, amb `F` files de `C` nombres separats per espais. No repetisques les dimensions.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    int f = sc.nextInt();
    int c = sc.nextInt();
    int[][] neu = new int[f][c];

    for (int i = 0; i < f; i++) {
        for (int j = 0; j < c; j++) {
            neu[i][j] = sc.nextInt();
        }
    }

    for (int j = 0; j < c; j++) {
        int baix = f - 1;
        for (int i = f - 1; i >= 0; i--) {
            if (neu[i][j] == 1) {
                neu[baix][j] = 1;
                if (baix != i) neu[i][j] = 0;
                baix--;
            }
        }
    }

    for (int i = 0; i < f; i++) {
        for (int j = 0; j < c; j++) {
            if (j > 0) IO.print(" ");
            IO.print(neu[i][j]);
        }
        IO.println();
    }
}
```

## Tests

### Test
```input
3 4
1 0 0 1
0 1 0 0
0 0 1 0
```
```output
0 0 0 0
0 0 0 0
1 1 1 1
```
#### Explanation
Hi ha un floc en cada columna. Tots cauen fins a l’última fila.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 362 217" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="362" height="217" rx="12" fill="#f4faff"/>
<text x="90.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="272.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="181.0" y="118.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 84.0 H 48.86 M 39.0 74.14 V 93.86 M 32.098 77.098 L 45.902 90.902 M 32.098 90.902 L 45.902 77.098"/></g>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 84.0 H 150.86 M 141.0 74.14 V 93.86 M 134.098 77.098 L 147.902 90.902 M 134.098 90.902 L 147.902 77.098"/></g>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 118.0 H 82.86 M 73.0 108.14 V 127.86 M 66.098 111.098 L 79.902 124.902 M 66.098 124.902 L 79.902 111.098"/></g>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 152.0 H 116.86 M 107.0 142.14 V 161.86 M 100.098 145.098 L 113.902 158.902 M 100.098 158.902 L 113.902 145.098"/></g>
<rect x="124" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<path d="M 22 172 h 136" stroke="#608aa2" stroke-width="3"/>
<rect x="204" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 152.0 H 230.86 M 221.0 142.14 V 161.86 M 214.098 145.098 L 227.902 158.902 M 214.098 158.902 L 227.902 145.098"/></g>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 152.0 H 264.86 M 255.0 142.14 V 161.86 M 248.098 145.098 L 261.902 158.902 M 248.098 158.902 L 261.902 145.098"/></g>
<rect x="272" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 152.0 H 298.86 M 289.0 142.14 V 161.86 M 282.098 145.098 L 295.902 158.902 M 282.098 158.902 L 295.902 145.098"/></g>
<rect x="306" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 152.0 H 332.86 M 323.0 142.14 V 161.86 M 316.098 145.098 L 329.902 158.902 M 316.098 158.902 L 329.902 145.098"/></g>
<path d="M 204 172 h 136" stroke="#608aa2" stroke-width="3"/>
</svg>

### Test
```input
5 4
1 0 0 1
0 1 0 0
1 0 1 0
0 0 0 1
0 1 0 0
```
```output
0 0 0 0
0 0 0 0
0 0 0 0
1 1 0 1
1 1 1 1
```
#### Explanation
Els flocs s’acumulen al fons de cada columna, sense moure’s cap als costats.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 362 285" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="362" height="285" rx="12" fill="#f4faff"/>
<text x="90.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="272.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="181.0" y="152.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 84.0 H 48.86 M 39.0 74.14 V 93.86 M 32.098 77.098 L 45.902 90.902 M 32.098 90.902 L 45.902 77.098"/></g>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 84.0 H 150.86 M 141.0 74.14 V 93.86 M 134.098 77.098 L 147.902 90.902 M 134.098 90.902 L 147.902 77.098"/></g>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 118.0 H 82.86 M 73.0 108.14 V 127.86 M 66.098 111.098 L 79.902 124.902 M 66.098 124.902 L 79.902 111.098"/></g>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 152.0 H 48.86 M 39.0 142.14 V 161.86 M 32.098 145.098 L 45.902 158.902 M 32.098 158.902 L 45.902 145.098"/></g>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 152.0 H 116.86 M 107.0 142.14 V 161.86 M 100.098 145.098 L 113.902 158.902 M 100.098 158.902 L 113.902 145.098"/></g>
<rect x="124" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 186.0 H 150.86 M 141.0 176.14 V 195.86 M 134.098 179.098 L 147.902 192.902 M 134.098 192.902 L 147.902 179.098"/></g>
<rect x="22" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 220.0 H 82.86 M 73.0 210.14 V 229.86 M 66.098 213.098 L 79.902 226.902 M 66.098 226.902 L 79.902 213.098"/></g>
<rect x="90" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<path d="M 22 240 h 136" stroke="#608aa2" stroke-width="3"/>
<rect x="204" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="272" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 186.0 H 230.86 M 221.0 176.14 V 195.86 M 214.098 179.098 L 227.902 192.902 M 214.098 192.902 L 227.902 179.098"/></g>
<rect x="238" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 186.0 H 264.86 M 255.0 176.14 V 195.86 M 248.098 179.098 L 261.902 192.902 M 248.098 192.902 L 261.902 179.098"/></g>
<rect x="272" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 186.0 H 332.86 M 323.0 176.14 V 195.86 M 316.098 179.098 L 329.902 192.902 M 316.098 192.902 L 329.902 179.098"/></g>
<rect x="204" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 220.0 H 230.86 M 221.0 210.14 V 229.86 M 214.098 213.098 L 227.902 226.902 M 214.098 226.902 L 227.902 213.098"/></g>
<rect x="238" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 220.0 H 264.86 M 255.0 210.14 V 229.86 M 248.098 213.098 L 261.902 226.902 M 248.098 226.902 L 261.902 213.098"/></g>
<rect x="272" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 220.0 H 298.86 M 289.0 210.14 V 229.86 M 282.098 213.098 L 295.902 226.902 M 282.098 226.902 L 295.902 213.098"/></g>
<rect x="306" y="203" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 220.0 H 332.86 M 323.0 210.14 V 229.86 M 316.098 213.098 L 329.902 226.902 M 316.098 226.902 L 329.902 213.098"/></g>
<path d="M 204 240 h 136" stroke="#608aa2" stroke-width="3"/>
</svg>

### Test
```input
4 5
1 1 1 1 1
1 0 0 0 1
1 0 1 0 1
1 1 1 1 1
```
```output
1 0 0 0 1
1 0 1 0 1
1 1 1 1 1
1 1 1 1 1
```
#### Explanation
Les columnes dels extrems ja són plenes; la neu de les columnes interiors baixa.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 430 251" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="430" height="251" rx="12" fill="#f4faff"/>
<text x="107.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="323.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="215.0" y="135.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 84.0 H 48.86 M 39.0 74.14 V 93.86 M 32.098 77.098 L 45.902 90.902 M 32.098 90.902 L 45.902 77.098"/></g>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 84.0 H 82.86 M 73.0 74.14 V 93.86 M 66.098 77.098 L 79.902 90.902 M 66.098 90.902 L 79.902 77.098"/></g>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 84.0 H 116.86 M 107.0 74.14 V 93.86 M 100.098 77.098 L 113.902 90.902 M 100.098 90.902 L 113.902 77.098"/></g>
<rect x="124" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 84.0 H 150.86 M 141.0 74.14 V 93.86 M 134.098 77.098 L 147.902 90.902 M 134.098 90.902 L 147.902 77.098"/></g>
<rect x="158" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 84.0 H 184.86 M 175.0 74.14 V 93.86 M 168.098 77.098 L 181.902 90.902 M 168.098 90.902 L 181.902 77.098"/></g>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 118.0 H 48.86 M 39.0 108.14 V 127.86 M 32.098 111.098 L 45.902 124.902 M 32.098 124.902 L 45.902 111.098"/></g>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="124" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 118.0 H 184.86 M 175.0 108.14 V 127.86 M 168.098 111.098 L 181.902 124.902 M 168.098 124.902 L 181.902 111.098"/></g>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 152.0 H 48.86 M 39.0 142.14 V 161.86 M 32.098 145.098 L 45.902 158.902 M 32.098 158.902 L 45.902 145.098"/></g>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 152.0 H 116.86 M 107.0 142.14 V 161.86 M 100.098 145.098 L 113.902 158.902 M 100.098 158.902 L 113.902 145.098"/></g>
<rect x="124" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="158" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 152.0 H 184.86 M 175.0 142.14 V 161.86 M 168.098 145.098 L 181.902 158.902 M 168.098 158.902 L 181.902 145.098"/></g>
<rect x="22" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 186.0 H 48.86 M 39.0 176.14 V 195.86 M 32.098 179.098 L 45.902 192.902 M 32.098 192.902 L 45.902 179.098"/></g>
<rect x="56" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 186.0 H 82.86 M 73.0 176.14 V 195.86 M 66.098 179.098 L 79.902 192.902 M 66.098 192.902 L 79.902 179.098"/></g>
<rect x="90" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 186.0 H 116.86 M 107.0 176.14 V 195.86 M 100.098 179.098 L 113.902 192.902 M 100.098 192.902 L 113.902 179.098"/></g>
<rect x="124" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 186.0 H 150.86 M 141.0 176.14 V 195.86 M 134.098 179.098 L 147.902 192.902 M 134.098 192.902 L 147.902 179.098"/></g>
<rect x="158" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 165.14 186.0 H 184.86 M 175.0 176.14 V 195.86 M 168.098 179.098 L 181.902 192.902 M 168.098 192.902 L 181.902 179.098"/></g>
<path d="M 22 206 h 170" stroke="#608aa2" stroke-width="3"/>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 84.0 H 264.86 M 255.0 74.14 V 93.86 M 248.098 77.098 L 261.902 90.902 M 248.098 90.902 L 261.902 77.098"/></g>
<rect x="272" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="340" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 84.0 H 400.86 M 391.0 74.14 V 93.86 M 384.098 77.098 L 397.902 90.902 M 384.098 90.902 L 397.902 77.098"/></g>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 118.0 H 264.86 M 255.0 108.14 V 127.86 M 248.098 111.098 L 261.902 124.902 M 248.098 124.902 L 261.902 111.098"/></g>
<rect x="272" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="306" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 118.0 H 332.86 M 323.0 108.14 V 127.86 M 316.098 111.098 L 329.902 124.902 M 316.098 124.902 L 329.902 111.098"/></g>
<rect x="340" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="374" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 118.0 H 400.86 M 391.0 108.14 V 127.86 M 384.098 111.098 L 397.902 124.902 M 384.098 124.902 L 397.902 111.098"/></g>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 152.0 H 264.86 M 255.0 142.14 V 161.86 M 248.098 145.098 L 261.902 158.902 M 248.098 158.902 L 261.902 145.098"/></g>
<rect x="272" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 152.0 H 298.86 M 289.0 142.14 V 161.86 M 282.098 145.098 L 295.902 158.902 M 282.098 158.902 L 295.902 145.098"/></g>
<rect x="306" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 152.0 H 332.86 M 323.0 142.14 V 161.86 M 316.098 145.098 L 329.902 158.902 M 316.098 158.902 L 329.902 145.098"/></g>
<rect x="340" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 347.14 152.0 H 366.86 M 357.0 142.14 V 161.86 M 350.098 145.098 L 363.902 158.902 M 350.098 158.902 L 363.902 145.098"/></g>
<rect x="374" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 152.0 H 400.86 M 391.0 142.14 V 161.86 M 384.098 145.098 L 397.902 158.902 M 384.098 158.902 L 397.902 145.098"/></g>
<rect x="238" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 186.0 H 264.86 M 255.0 176.14 V 195.86 M 248.098 179.098 L 261.902 192.902 M 248.098 192.902 L 261.902 179.098"/></g>
<rect x="272" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 186.0 H 298.86 M 289.0 176.14 V 195.86 M 282.098 179.098 L 295.902 192.902 M 282.098 192.902 L 295.902 179.098"/></g>
<rect x="306" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 186.0 H 332.86 M 323.0 176.14 V 195.86 M 316.098 179.098 L 329.902 192.902 M 316.098 192.902 L 329.902 179.098"/></g>
<rect x="340" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 347.14 186.0 H 366.86 M 357.0 176.14 V 195.86 M 350.098 179.098 L 363.902 192.902 M 350.098 192.902 L 363.902 179.098"/></g>
<rect x="374" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 381.14 186.0 H 400.86 M 391.0 176.14 V 195.86 M 384.098 179.098 L 397.902 192.902 M 384.098 192.902 L 397.902 179.098"/></g>
<path d="M 238 206 h 170" stroke="#608aa2" stroke-width="3"/>
</svg>

### Test
```input
4 3
0 0 0
0 0 0
0 0 0
0 0 0
```
```output
0 0 0
0 0 0
0 0 0
0 0 0
```
#### Explanation
Com que no hi ha neu, el paisatge no canvia.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 294 251" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="294" height="251" rx="12" fill="#f4faff"/>
<text x="73.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="221.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="147.0" y="135.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="22" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="56" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="90" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<path d="M 22 206 h 102" stroke="#608aa2" stroke-width="3"/>
<rect x="170" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="170" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="170" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="170" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="204" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<rect x="238" y="169" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<path d="M 170 206 h 102" stroke="#608aa2" stroke-width="3"/>
</svg>

### Test private
```input
3 4
1 1 1 1
1 1 1 1
1 1 1 1
```
```output
1 1 1 1
1 1 1 1
1 1 1 1
```
#### Explanation
Totes les caselles estan ocupades: la neu ja no pot baixar.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 362 217" role="img" aria-label="Comparació de la neu abans i després de caure">
<rect width="362" height="217" rx="12" fill="#f4faff"/>
<text x="90.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">ABANS</text>
<text x="272.0" y="27" font-family="sans-serif" font-size="15" text-anchor="middle" font-weight="bold" fill="#24465d">DESPRÉS</text>
<text x="181.0" y="118.0" font-family="sans-serif" font-size="24" text-anchor="middle" fill="#356b91">→</text>
<rect x="22" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 84.0 H 48.86 M 39.0 74.14 V 93.86 M 32.098 77.098 L 45.902 90.902 M 32.098 90.902 L 45.902 77.098"/></g>
<rect x="56" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 84.0 H 82.86 M 73.0 74.14 V 93.86 M 66.098 77.098 L 79.902 90.902 M 66.098 90.902 L 79.902 77.098"/></g>
<rect x="90" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 84.0 H 116.86 M 107.0 74.14 V 93.86 M 100.098 77.098 L 113.902 90.902 M 100.098 90.902 L 113.902 77.098"/></g>
<rect x="124" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 84.0 H 150.86 M 141.0 74.14 V 93.86 M 134.098 77.098 L 147.902 90.902 M 134.098 90.902 L 147.902 77.098"/></g>
<rect x="22" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 118.0 H 48.86 M 39.0 108.14 V 127.86 M 32.098 111.098 L 45.902 124.902 M 32.098 124.902 L 45.902 111.098"/></g>
<rect x="56" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 118.0 H 82.86 M 73.0 108.14 V 127.86 M 66.098 111.098 L 79.902 124.902 M 66.098 124.902 L 79.902 111.098"/></g>
<rect x="90" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 118.0 H 116.86 M 107.0 108.14 V 127.86 M 100.098 111.098 L 113.902 124.902 M 100.098 124.902 L 113.902 111.098"/></g>
<rect x="124" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 118.0 H 150.86 M 141.0 108.14 V 127.86 M 134.098 111.098 L 147.902 124.902 M 134.098 124.902 L 147.902 111.098"/></g>
<rect x="22" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 29.14 152.0 H 48.86 M 39.0 142.14 V 161.86 M 32.098 145.098 L 45.902 158.902 M 32.098 158.902 L 45.902 145.098"/></g>
<rect x="56" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 63.14 152.0 H 82.86 M 73.0 142.14 V 161.86 M 66.098 145.098 L 79.902 158.902 M 66.098 158.902 L 79.902 145.098"/></g>
<rect x="90" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 97.14 152.0 H 116.86 M 107.0 142.14 V 161.86 M 100.098 145.098 L 113.902 158.902 M 100.098 158.902 L 113.902 145.098"/></g>
<rect x="124" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 131.14 152.0 H 150.86 M 141.0 142.14 V 161.86 M 134.098 145.098 L 147.902 158.902 M 134.098 158.902 L 147.902 145.098"/></g>
<path d="M 22 172 h 136" stroke="#608aa2" stroke-width="3"/>
<rect x="204" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 84.0 H 230.86 M 221.0 74.14 V 93.86 M 214.098 77.098 L 227.902 90.902 M 214.098 90.902 L 227.902 77.098"/></g>
<rect x="238" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 84.0 H 264.86 M 255.0 74.14 V 93.86 M 248.098 77.098 L 261.902 90.902 M 248.098 90.902 L 261.902 77.098"/></g>
<rect x="272" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 84.0 H 298.86 M 289.0 74.14 V 93.86 M 282.098 77.098 L 295.902 90.902 M 282.098 90.902 L 295.902 77.098"/></g>
<rect x="306" y="67" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 84.0 H 332.86 M 323.0 74.14 V 93.86 M 316.098 77.098 L 329.902 90.902 M 316.098 90.902 L 329.902 77.098"/></g>
<rect x="204" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 118.0 H 230.86 M 221.0 108.14 V 127.86 M 214.098 111.098 L 227.902 124.902 M 214.098 124.902 L 227.902 111.098"/></g>
<rect x="238" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 118.0 H 264.86 M 255.0 108.14 V 127.86 M 248.098 111.098 L 261.902 124.902 M 248.098 124.902 L 261.902 111.098"/></g>
<rect x="272" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 118.0 H 298.86 M 289.0 108.14 V 127.86 M 282.098 111.098 L 295.902 124.902 M 282.098 124.902 L 295.902 111.098"/></g>
<rect x="306" y="101" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 118.0 H 332.86 M 323.0 108.14 V 127.86 M 316.098 111.098 L 329.902 124.902 M 316.098 124.902 L 329.902 111.098"/></g>
<rect x="204" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 211.14 152.0 H 230.86 M 221.0 142.14 V 161.86 M 214.098 145.098 L 227.902 158.902 M 214.098 158.902 L 227.902 145.098"/></g>
<rect x="238" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 245.14 152.0 H 264.86 M 255.0 142.14 V 161.86 M 248.098 145.098 L 261.902 158.902 M 248.098 158.902 L 261.902 145.098"/></g>
<rect x="272" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 279.14 152.0 H 298.86 M 289.0 142.14 V 161.86 M 282.098 145.098 L 295.902 158.902 M 282.098 158.902 L 295.902 145.098"/></g>
<rect x="306" y="135" width="34" height="34" fill="white" stroke="#a9c6d8" stroke-width="1"/>
<g stroke="#2875aa" stroke-width="1.7" stroke-linecap="round"><path d="M 313.14 152.0 H 332.86 M 323.0 142.14 V 161.86 M 316.098 145.098 L 329.902 158.902 M 316.098 158.902 L 329.902 145.098"/></g>
<path d="M 204 172 h 136" stroke="#608aa2" stroke-width="3"/>
</svg>
