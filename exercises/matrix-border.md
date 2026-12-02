---
slug: matrix-border
difficulty: 4.0
tags: [loops, matrices]
---
# Matrix border

Dada una matriz de letras, imprime las letras que están en su borde exterior, comenzando por la esquina superior izquierda y recorriéndolo en sentido horario.

Cada posición del borde debe imprimirse una sola vez, aunque pertenezca a dos lados de la matriz.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 252 208" width="252" role="img" aria-label="Recorrido horario del borde de la matriz">
<defs><marker id="arrow-cover" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 Z" fill="#2563eb"/></marker></defs>
<rect x="38" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">h</text>
<rect x="82" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="126" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">l</text>
<rect x="170" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="38" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">s</text>
<rect x="82" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="104.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">x</text>
<rect x="126" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="148.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">y</text>
<rect x="170" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">m</text>
<rect x="38" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="82" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">d</text>
<rect x="126" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">n</text>
<rect x="170" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">u</text>
<path d="M38 26 L214 26" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-cover)"/>
<path d="M226 38 L226 170" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-cover)"/>
<path d="M214 182 L38 182" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-cover)"/>
<path d="M26 170 L26 38" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-cover)"/>
</svg>

<details>
<summary>🤫 Consejo</summary>

Guarda las letras en una matriz de `String` y lee cada letra con `scanner.next()`.

Divide el recorrido en cuatro partes: fila superior, columna derecha, fila inferior y columna izquierda. Ten cuidado de no repetir las esquinas.
</details>

## Entrada

En primer lugar aparecen dos números enteros $N$ y $M$ ($1 \le N, M \le 100$), que indican el número de filas y columnas de la matriz.

A continuación aparecen las $N \times M$ letras de la matriz, separadas por espacios en blanco o saltos de línea.

## Salida

Imprime las letras del borde en sentido horario, separadas por un único espacio y sin espacio al final de la línea.

Si la matriz tiene una sola fila, recórrela de izquierda a derecha. Si tiene una sola columna, recórrela de arriba abajo.

## Solutions

```java
void main() {
    Scanner scanner = new Scanner(System.in);

    int n = scanner.nextInt();
    int m = scanner.nextInt();

    String[][] matrix = new String[n][m];

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            matrix[i][j] = scanner.next();
        }
    }

    String result = "";

    // 1. Fila superior: de izquierda a derecha
    for (int j = 0; j < m; j++) {
        result += matrix[0][j] + " ";
    }

    // 2. Columna derecha: de arriba abajo
    for (int i = 1; i < n; i++) {
        result += matrix[i][m - 1] + " ";
    }

    // 3. Fila inferior: de derecha a izquierda
    if (n > 1) {
        for (int j = m - 2; j >= 0; j--) {
            result += matrix[n - 1][j] + " ";
        }
    }

    // 4. Columna izquierda: de abajo arriba
    if (m > 1) {
        for (int i = n - 2; i > 0; i--) {
            result += matrix[i][0] + " ";
        }
    }

    System.out.println(result.trim());
}
```

## Tests

### Test
```input
3 4
h o l a
s x y m
o d n u
```
```output
h o l a m u n d o s
```
#### Explanation
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 252 208" width="252" role="img" aria-label="Recorrido horario del borde de la matriz">
<defs><marker id="arrow-test-0" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 Z" fill="#2563eb"/></marker></defs>
<rect x="38" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">h</text>
<rect x="82" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="126" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">l</text>
<rect x="170" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="38" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">s</text>
<rect x="82" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="104.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">x</text>
<rect x="126" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="148.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">y</text>
<rect x="170" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">m</text>
<rect x="38" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="82" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">d</text>
<rect x="126" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">n</text>
<rect x="170" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">u</text>
<path d="M38 26 L214 26" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-0)"/>
<path d="M226 38 L226 170" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-0)"/>
<path d="M214 182 L38 182" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-0)"/>
<path d="M26 170 L26 38" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-0)"/>
</svg>

### Test
```input
3 3
j a v
e x a
l u r
```
```output
j a v a r u l e
```
#### Explanation
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 208 208" width="208" role="img" aria-label="Recorrido horario del borde de la matriz">
<defs><marker id="arrow-test-1" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 Z" fill="#2563eb"/></marker></defs>
<rect x="38" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">j</text>
<rect x="82" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="126" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">v</text>
<rect x="38" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">e</text>
<rect x="82" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="104.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">x</text>
<rect x="126" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="38" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">l</text>
<rect x="82" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">u</text>
<rect x="126" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">r</text>
<path d="M38 26 L170 26" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-1)"/>
<path d="M182 38 L182 170" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-1)"/>
<path d="M170 182 L38 182" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-1)"/>
<path d="M26 170 L26 38" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-1)"/>
</svg>

### Test
```input
2 2
j a
a v
```
```output
j a v a
```
#### Explanation
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 164 164" width="164" role="img" aria-label="Recorrido horario del borde de la matriz">
<defs><marker id="arrow-test-2" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 Z" fill="#2563eb"/></marker></defs>
<rect x="38" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">j</text>
<rect x="82" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="38" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">a</text>
<rect x="82" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">v</text>
<path d="M38 26 L126 26" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-2)"/>
<path d="M138 38 L138 126" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-2)"/>
<path d="M126 138 L38 138" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-2)"/>
<path d="M26 126 L26 38" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-2)"/>
</svg>

### Test
```input
4 8
n u l l p o i n
n a b c d e f t
o g h i j k l e
i t p e c x e r
```
```output
n u l l p o i n t e r e x c e p t i o n
```
#### Explanation
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 428 252" width="428" role="img" aria-label="Recorrido horario del borde de la matriz">
<defs><marker id="arrow-test-3" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6 Z" fill="#2563eb"/></marker></defs>
<rect x="38" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">n</text>
<rect x="82" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">u</text>
<rect x="126" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">l</text>
<rect x="170" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">l</text>
<rect x="214" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="236.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">p</text>
<rect x="258" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="280.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="302" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="324.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">i</text>
<rect x="346" y="38" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="368.0" y="60.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">n</text>
<rect x="38" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">n</text>
<rect x="82" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="104.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">a</text>
<rect x="126" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="148.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">b</text>
<rect x="170" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="192.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">c</text>
<rect x="214" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="236.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">d</text>
<rect x="258" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="280.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">e</text>
<rect x="302" y="82" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="324.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">f</text>
<rect x="346" y="82" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="368.0" y="104.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">t</text>
<rect x="38" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">o</text>
<rect x="82" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="104.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">g</text>
<rect x="126" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="148.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">h</text>
<rect x="170" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="192.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">i</text>
<rect x="214" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="236.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">j</text>
<rect x="258" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="280.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">k</text>
<rect x="302" y="126" width="44" height="44" rx="3" fill="#f1f5f9" stroke="#94a3b8"/><text x="324.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#64748b">l</text>
<rect x="346" y="126" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="368.0" y="148.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">e</text>
<rect x="38" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="60.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">i</text>
<rect x="82" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="104.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">t</text>
<rect x="126" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="148.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">p</text>
<rect x="170" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="192.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">e</text>
<rect x="214" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="236.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">c</text>
<rect x="258" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="280.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">x</text>
<rect x="302" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="324.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">e</text>
<rect x="346" y="170" width="44" height="44" rx="3" fill="#dbeafe" stroke="#94a3b8"/><text x="368.0" y="192.0" dominant-baseline="central" text-anchor="middle" font-family="monospace" font-size="22" fill="#1e40af">r</text>
<path d="M38 26 L390 26" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-3)"/>
<path d="M402 38 L402 214" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-3)"/>
<path d="M390 226 L38 226" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-3)"/>
<path d="M26 214 L26 38" stroke="#2563eb" stroke-width="2" fill="none" marker-end="url(#arrow-test-3)"/>
</svg>

### Test
```input
1 5
a b c d e
```
```output
a b c d e
```

### Test
```input
4 1
a
b
c
d
```
```output
a b c d
```

### Test
```input
1 1
z
```
```output
z
```
