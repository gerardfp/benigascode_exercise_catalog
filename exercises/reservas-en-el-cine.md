---
slug: reservas-en-el-cine
difficulty: 4.5
tags: [matrices, strings, nested-loops, sequential-search]
---
# Reservas en el cine

Un grupo quiere sentarse junto en una misma fila del cine. La taquilla revisa las filas desde la primera y las butacas de izquierda a derecha. Encuentra el primer bloque donde quepa todo el grupo.

Para un grupo de dos, el recuadro señala las primeras dos butacas libres consecutivas. Los números de la izquierda indican las filas y los de arriba, las butacas.

<svg xmlns="http://www.w3.org/2000/svg" width="330" viewBox="0 0 330 207" style="max-width:100%;height:auto" role="img" aria-label="Grupo de dos. Se eligen las butacas 2 y 3 de la primera fila." font-family="sans-serif" text-anchor="middle">
<title>Grupo de dos. Se eligen las butacas 2 y 3 de la primera fila.</title>
<rect width="330" height="207" rx="12" fill="#f3f6fa"/>
<text x="165.0" y="24" font-size="17" fill="#233448">Grupo de 2 personas</text>
<text x="86" y="48" font-size="14" fill="#233448">1</text>
<text x="134" y="48" font-size="14" fill="#233448">2</text>
<text x="182" y="48" font-size="14" fill="#233448">3</text>
<text x="230" y="48" font-size="14" fill="#233448">4</text>
<text x="278" y="48" font-size="14" fill="#233448">5</text>
<text x="45" y="77" font-size="14" fill="#233448">1</text>
<rect x="68" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M68 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="86" y="77" font-size="20" fill="#fff">X</text>
<rect x="116" y="57" width="36" height="29" rx="7" fill="#c2f0db" stroke="#516477"/><path d="M116 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="134" y="77" font-size="20" fill="#182d42">.</text>
<rect x="164" y="57" width="36" height="29" rx="7" fill="#c2f0db" stroke="#516477"/><path d="M164 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="182" y="77" font-size="20" fill="#182d42">.</text>
<rect x="212" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M212 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="230" y="77" font-size="20" fill="#182d42">.</text>
<rect x="260" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M260 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="278" y="77" font-size="20" fill="#fff">X</text>
<rect x="111" y="53" width="94" height="41" rx="8" fill="none" stroke="#00694e" stroke-width="2.5"/>
<text x="45" y="123" font-size="14" fill="#233448">2</text>
<rect x="68" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M68 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="86" y="123" font-size="20" fill="#182d42">.</text>
<rect x="116" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M116 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="134" y="123" font-size="20" fill="#182d42">.</text>
<rect x="164" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M164 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="182" y="123" font-size="20" fill="#182d42">.</text>
<rect x="212" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M212 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="230" y="123" font-size="20" fill="#182d42">.</text>
<rect x="260" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M260 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="278" y="123" font-size="20" fill="#182d42">.</text>
<text x="165.0" y="175" font-size="16" fill="#233448">Fila: 1<tspan x="165.0" dy="20">Butacas: 2 a 3</tspan></text>
</svg>

## Entrada

La primera línea contiene el número de filas `F` y el número de butacas por fila `C`. A continuación vienen `F` filas de `C` símbolos separados por un espacio. Un punto (`.`) indica una butaca libre y una `X`, una ocupada. La última línea contiene el número de personas del grupo `G`.

## Salida

Imprime `Fila: F` en la primera línea y `Butacas: A a B` en la segunda. `A` y `B` son la primera y la última butaca del bloque, ambas incluidas. La numeración de filas y butacas empieza en `1`. Si el grupo no cabe en ninguna fila, imprime `SIN SITIO`.

## Plantillas

```java
void main() {
    Scanner sc = new Scanner(System.in);

}
```

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int filas = sc.nextInt();
        int columnas = sc.nextInt();
        String[][] plano = new String[filas][columnas];
        for (int f = 0; f < filas; f++) {
            for (int c = 0; c < columnas; c++) {
                plano[f][c] = sc.next();
            }
        }
        int grupo = sc.nextInt();
        for (int f = 0; f < filas; f++) {
            int libres = 0;
            for (int c = 0; c < columnas; c++) {
                libres = plano[f][c].equals(".") ? libres + 1 : 0;
                if (libres == grupo) {
                    System.out.println("Fila: " + (f + 1));
                    System.out.println("Butacas: " + (c - grupo + 2) + " a " + (c + 1));
                    return;
                }
            }
        }
        System.out.println("SIN SITIO");
    }
}
```

```python
def main():
    filas, columnas = map(int, input().split())
    plano = [input().split() for _ in range(filas)]
    grupo = int(input())
    for fila, butacas in enumerate(plano, start=1):
        libres = 0
        for columna, butaca in enumerate(butacas, start=1):
            libres = libres + 1 if butaca == '.' else 0
            if libres == grupo:
                print(f"Fila: {fila}")
                print(f"Butacas: {columna - grupo + 1} a {columna}")
                return
    print('SIN SITIO')


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
3 6
. . X . . X
X . . . . X
. . . . . .
3
```
```output
Fila: 2
Butacas: 2 a 4
```
#### Explanation
La primera fila solo tiene parejas de butacas libres. En la segunda, el grupo puede ocupar las butacas 2, 3 y 4. La butaca 5 también está libre, pero el primer bloque empieza en la 2.

<svg xmlns="http://www.w3.org/2000/svg" width="364" viewBox="0 0 364 253" style="max-width:100%;height:auto" role="img" aria-label="Grupo de tres. El primer bloque válido está en la segunda fila, en las butacas 2 a 4." font-family="sans-serif" text-anchor="middle">
<title>Grupo de tres. El primer bloque válido está en la segunda fila, en las butacas 2 a 4.</title>
<rect width="364" height="253" rx="12" fill="#f3f6fa"/>
<text x="182.0" y="24" font-size="17" fill="#233448">Grupo de 3 personas</text>
<text x="79" y="48" font-size="14" fill="#233448">1</text>
<text x="127" y="48" font-size="14" fill="#233448">2</text>
<text x="175" y="48" font-size="14" fill="#233448">3</text>
<text x="223" y="48" font-size="14" fill="#233448">4</text>
<text x="271" y="48" font-size="14" fill="#233448">5</text>
<text x="319" y="48" font-size="14" fill="#233448">6</text>
<text x="38" y="77" font-size="14" fill="#233448">1</text>
<rect x="61" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M61 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="79" y="77" font-size="20" fill="#182d42">.</text>
<rect x="109" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M109 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="127" y="77" font-size="20" fill="#182d42">.</text>
<rect x="157" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M157 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="175" y="77" font-size="20" fill="#fff">X</text>
<rect x="205" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M205 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="223" y="77" font-size="20" fill="#182d42">.</text>
<rect x="253" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M253 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="271" y="77" font-size="20" fill="#182d42">.</text>
<rect x="301" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M301 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="319" y="77" font-size="20" fill="#fff">X</text>
<text x="38" y="123" font-size="14" fill="#233448">2</text>
<rect x="61" y="103" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M61 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="79" y="123" font-size="20" fill="#fff">X</text>
<rect x="109" y="103" width="36" height="29" rx="7" fill="#c2f0db" stroke="#516477"/><path d="M109 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="127" y="123" font-size="20" fill="#182d42">.</text>
<rect x="157" y="103" width="36" height="29" rx="7" fill="#c2f0db" stroke="#516477"/><path d="M157 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="175" y="123" font-size="20" fill="#182d42">.</text>
<rect x="205" y="103" width="36" height="29" rx="7" fill="#c2f0db" stroke="#516477"/><path d="M205 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="223" y="123" font-size="20" fill="#182d42">.</text>
<rect x="253" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M253 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="271" y="123" font-size="20" fill="#182d42">.</text>
<rect x="301" y="103" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M301 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="319" y="123" font-size="20" fill="#fff">X</text>
<rect x="104" y="99" width="142" height="41" rx="8" fill="none" stroke="#00694e" stroke-width="2.5"/>
<text x="38" y="169" font-size="14" fill="#233448">3</text>
<rect x="61" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M61 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="79" y="169" font-size="20" fill="#182d42">.</text>
<rect x="109" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M109 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="127" y="169" font-size="20" fill="#182d42">.</text>
<rect x="157" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M157 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="175" y="169" font-size="20" fill="#182d42">.</text>
<rect x="205" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M205 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="223" y="169" font-size="20" fill="#182d42">.</text>
<rect x="253" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M253 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="271" y="169" font-size="20" fill="#182d42">.</text>
<rect x="301" y="149" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M301 172v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="319" y="169" font-size="20" fill="#182d42">.</text>
<text x="182.0" y="221" font-size="16" fill="#233448">Fila: 2<tspan x="182.0" dy="20">Butacas: 2 a 4</tspan></text>
</svg>

### Test
```input
6 8
. . . X . . . X
X . . X . . . X
. X . . . X . .
. . . X . . X .
X . . X . . . .
. . . . . . . .
4
```
```output
Fila: 5
Butacas: 5 a 8
```
#### Explanation
En las cuatro primeras filas hay como máximo tres butacas libres seguidas. El primer bloque de cuatro ocupa las butacas 5 a 8 de la fila 5.

### Test
```input
2 4
X X . .
. . X X
3
```
```output
SIN SITIO
```
#### Explanation
Hay cuatro butacas libres, dos al final de la primera fila y dos al principio de la segunda. El grupo necesita tres seguidas en una misma fila.

<svg xmlns="http://www.w3.org/2000/svg" width="330" viewBox="0 0 330 187" style="max-width:100%;height:auto" role="img" aria-label="Grupo de tres. Cada fila tiene solo dos butacas libres consecutivas." font-family="sans-serif" text-anchor="middle">
<title>Grupo de tres. Cada fila tiene solo dos butacas libres consecutivas.</title>
<rect width="330" height="187" rx="12" fill="#f3f6fa"/>
<text x="165.0" y="24" font-size="17" fill="#233448">Grupo de 3 personas</text>
<text x="110" y="48" font-size="14" fill="#233448">1</text>
<text x="158" y="48" font-size="14" fill="#233448">2</text>
<text x="206" y="48" font-size="14" fill="#233448">3</text>
<text x="254" y="48" font-size="14" fill="#233448">4</text>
<text x="69" y="77" font-size="14" fill="#233448">1</text>
<rect x="92" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M92 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="110" y="77" font-size="20" fill="#fff">X</text>
<rect x="140" y="57" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M140 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="158" y="77" font-size="20" fill="#fff">X</text>
<rect x="188" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M188 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="206" y="77" font-size="20" fill="#182d42">.</text>
<rect x="236" y="57" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M236 80v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="254" y="77" font-size="20" fill="#182d42">.</text>
<text x="69" y="123" font-size="14" fill="#233448">2</text>
<rect x="92" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M92 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="110" y="123" font-size="20" fill="#182d42">.</text>
<rect x="140" y="103" width="36" height="29" rx="7" fill="#fff" stroke="#516477"/><path d="M140 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="158" y="123" font-size="20" fill="#182d42">.</text>
<rect x="188" y="103" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M188 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="206" y="123" font-size="20" fill="#fff">X</text>
<rect x="236" y="103" width="36" height="29" rx="7" fill="#45596f" stroke="#516477"/><path d="M236 126v5q0 5 5 5h26q5 0 5 -5v-5" fill="none" stroke="#516477" stroke-width="2"/>
<text x="254" y="123" font-size="20" fill="#fff">X</text>
<text x="165.0" y="175" font-size="16" fill="#233448">Salida: SIN SITIO</text>
</svg>

### Test
```input
1 6
. . X . . .
2
```
```output
Fila: 1
Butacas: 1 a 2
```

### Test
```input
2 4
X X X X
X . . .
3
```
```output
Fila: 2
Butacas: 2 a 4
```
