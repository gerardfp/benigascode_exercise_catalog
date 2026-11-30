---
slug: natacio-cursa-200-metres
difficulty: 5.0
tags: [arrays, matrices, loops, simulation]
---
# Natació: la cursa dels 200 metres

![imatge.png](assets/natacio-cursa-200-metres-img0.png)


Hui se celebra una competició de natació! En una piscina de 50 metres, els nadadors han de completar quatre llargs per recórrer els 200 metres de la prova. També es poden organitzar proves amb altres longituds de piscina i altres nombres de llargs.

Cada nadador té el seu propi carril i nada a una velocitat constant. Tots comencen al mateix extrem de la piscina (posició 0). Quan arriben a l'altre extrem, completen un llarg, fan un viratge i continuen nadant en sentit contrari. Quan completen tots els llargs de la prova, s'aturen.

La posició d'un nadador indica la distància, en metres, respecte de l'extrem d'eixida: pot anar des de 0 fins a L, ambdós inclosos. Si durant un segon un nadador arriba a un extrem, continua en sentit contrari amb els metres que encara li queden per recórrer, sempre que no haja acabat la cursa.

Escriu un programa que mostre l'estat de la cursa després de T segons.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">50 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="232.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M242.0 64 H255.0 M250.0 60 L255.0 64 L250.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="232.0" y="84" text-anchor="middle">20 m</text><text x="510" y="69">0/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="392.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M402.0 116 H415.0 M410.0 112 L415.0 116 L410.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="392.0" y="136" text-anchor="middle">40 m</text><text x="510" y="121">0/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="392.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M382.0 168 H369.0 M374.0 164 L369.0 168 L374.0 172" fill="none" stroke="#075985" stroke-width="2"/>
<text x="392.0" y="188" text-anchor="middle">40 m</text><text x="510" y="173">1/4</text>
</g></svg>

## Input

La primera línia conté tres enters: `L` (longitud de la piscina en metres, entre 2 i 100), `K` (nombre de llargs de la prova, entre 1 i 20) i `N` (nombre de nadadors, entre 1 i 8).

La segona línia conté `N` enters, les velocitats dels nadadors en metres per segon (entre 1 i L).

La tercera línia conté un enter `T` (entre 0 i 1000), el temps transcorregut en segons.

## Output

Per a cada nadador, en el mateix ordre de l'entrada, imprimeix dos enters separats per un espai: la seua posició en la piscina i el nombre de llargs completats.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    int l = sc.nextInt();
    int k = sc.nextInt();
    int n = sc.nextInt();

    int[] velocitat = new int[n];
    int[] posicio = new int[n];
    int[] llargs = new int[n];
    int[] direccio = new int[n];

    for (int i = 0; i < n; i++) {
        velocitat[i] = sc.nextInt();
        direccio[i] = 1;
    }
    int t = sc.nextInt();

    for (int segon = 0; segon < t; segon++) {
        for (int i = 0; i < n; i++) {
            for (int m = 0; m < velocitat[i] && llargs[i] < k; m++) {
                posicio[i] += direccio[i];
                if (posicio[i] == 0 || posicio[i] == l) {
                    llargs[i]++;
                    direccio[i] = -direccio[i];
                }
            }
        }
    }

    for (int i = 0; i < n; i++) {
        IO.println(posicio[i] + " " + llargs[i]);
    }
}
```

## Tests

### Test
```input
50 4 3
1 2 3
20
```
```output
20 0
40 0
40 1
```
#### Explanation
El nadador 1 ha recorregut 20 metres: ha completat 0 llargs i es troba a la posició 20. El nadador 2 ha recorregut 40 metres: ha completat 0 llargs i es troba a la posició 40. El nadador 3 ha recorregut 60 metres: ha completat 1 llargs i es troba a la posició 40.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">50 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="232.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M242.0 64 H255.0 M250.0 60 L255.0 64 L250.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="232.0" y="84" text-anchor="middle">20 m</text><text x="510" y="69">0/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="392.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M402.0 116 H415.0 M410.0 112 L415.0 116 L410.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="392.0" y="136" text-anchor="middle">40 m</text><text x="510" y="121">0/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="392.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M382.0 168 H369.0 M374.0 164 L369.0 168 L374.0 172" fill="none" stroke="#075985" stroke-width="2"/>
<text x="392.0" y="188" text-anchor="middle">40 m</text><text x="510" y="173">1/4</text>
</g></svg>

### Test
```input
50 4 3
1 2 3
50
```
```output
50 1
0 2
50 3
```
#### Explanation
El nadador 1 ha recorregut 50 metres: ha completat 1 llargs i es troba a la posició 50. El nadador 2 ha recorregut 100 metres: ha completat 2 llargs i es troba a la posició 0. El nadador 3 ha recorregut 150 metres: ha completat 3 llargs i es troba a la posició 50.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">50 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="472.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M462.0 64 H449.0 M454.0 60 L449.0 64 L454.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="472.0" y="84" text-anchor="middle">50 m</text><text x="510" y="69">1/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="72.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M82.0 116 H95.0 M90.0 112 L95.0 116 L90.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="72.0" y="136" text-anchor="middle">0 m</text><text x="510" y="121">2/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="472.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M462.0 168 H449.0 M454.0 164 L449.0 168 L454.0 172" fill="none" stroke="#075985" stroke-width="2"/>
<text x="472.0" y="188" text-anchor="middle">50 m</text><text x="510" y="173">3/4</text>
</g></svg>

### Test
```input
50 4 4
1 2 3 4
100
```
```output
0 2
0 4
0 4
0 4
```
#### Explanation
El nadador 1 ha recorregut 100 metres: ha completat 2 llargs i es troba a la posició 0. El nadador 2 ha recorregut 200 metres: ha completat 4 llargs i es troba a la posició 0. El nadador 3 ha recorregut 200 metres: ha completat 4 llargs i es troba a la posició 0. El nadador 4 ha recorregut 200 metres: ha completat 4 llargs i es troba a la posició 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 282" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="208" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">50 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="72.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M82.0 64 H95.0 M90.0 60 L95.0 64 L90.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="72.0" y="84" text-anchor="middle">0 m</text><text x="510" y="69">2/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="72.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="72.0" y="136" text-anchor="middle">0 m</text><text x="510" y="121">4/4 · Meta</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="72.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="72.0" y="188" text-anchor="middle">0 m</text><text x="510" y="173">4/4 · Meta</text>
<path d="M72 194 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="225">N4</text><circle cx="72.0" cy="220" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="72.0" y="240" text-anchor="middle">0 m</text><text x="510" y="225">4/4 · Meta</text>
</g></svg>

### Test
```input
25 4 3
2 3 7
17
```
```output
16 1
1 2
0 4
```
#### Explanation
El nadador 1 ha recorregut 34 metres: ha completat 1 llargs i es troba a la posició 16. El nadador 2 ha recorregut 51 metres: ha completat 2 llargs i es troba a la posició 1. El nadador 3 ha recorregut 100 metres: ha completat 4 llargs i es troba a la posició 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">25 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="328.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M318.0 64 H305.0 M310.0 60 L305.0 64 L310.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="328.0" y="84" text-anchor="middle">16 m</text><text x="510" y="69">1/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="88.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M98.0 116 H111.0 M106.0 112 L111.0 116 L106.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="88.0" y="136" text-anchor="middle">1 m</text><text x="510" y="121">2/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="72.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="72.0" y="188" text-anchor="middle">0 m</text><text x="510" y="173">4/4 · Meta</text>
</g></svg>

### Test
```input
50 4 3
1 2 3
0
```
```output
0 0
0 0
0 0
```
#### Explanation
El nadador 1 ha recorregut 0 metres: ha completat 0 llargs i es troba a la posició 0. El nadador 2 ha recorregut 0 metres: ha completat 0 llargs i es troba a la posició 0. El nadador 3 ha recorregut 0 metres: ha completat 0 llargs i es troba a la posició 0.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">50 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="72.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M82.0 64 H95.0 M90.0 60 L95.0 64 L90.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="72.0" y="84" text-anchor="middle">0 m</text><text x="510" y="69">0/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="72.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M82.0 116 H95.0 M90.0 112 L95.0 116 L90.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="72.0" y="136" text-anchor="middle">0 m</text><text x="510" y="121">0/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="72.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M82.0 168 H95.0 M90.0 164 L95.0 168 L90.0 172" fill="none" stroke="#075985" stroke-width="2"/>
<text x="72.0" y="188" text-anchor="middle">0 m</text><text x="510" y="173">0/4</text>
</g></svg>

### Test
```input
25 3 3
1 2 5
40
```
```output
10 1
25 3
25 3
```
#### Explanation
El nadador 1 ha recorregut 40 metres: ha completat 1 llargs i es troba a la posició 10. El nadador 2 ha recorregut 75 metres: ha completat 3 llargs i es troba a la posició 25. El nadador 3 ha recorregut 75 metres: ha completat 3 llargs i es troba a la posició 25.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">25 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="232.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M222.0 64 H209.0 M214.0 60 L209.0 64 L214.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="232.0" y="84" text-anchor="middle">10 m</text><text x="510" y="69">1/3</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="472.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="472.0" y="136" text-anchor="middle">25 m</text><text x="510" y="121">3/3 · Meta</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="472.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<text x="472.0" y="188" text-anchor="middle">25 m</text><text x="510" y="173">3/3 · Meta</text>
</g></svg>

### Test private
```input
10 4 3
10 7 1
3
```
```output
10 3
1 2
3 0
```
#### Explanation
El nadador 1 ha recorregut 30 metres: ha completat 3 llargs i es troba a la posició 10. El nadador 2 ha recorregut 21 metres: ha completat 2 llargs i es troba a la posició 1. El nadador 3 ha recorregut 3 metres: ha completat 0 llargs i es troba a la posició 3.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 230" role="img" aria-label="Estat final dels nadadors">
<rect x="72" y="38" width="400" height="156" rx="4" fill="#c8edfa" stroke="#2385b6" stroke-width="2"/>
<g font-family="sans-serif" font-size="13" fill="#164e63">
<text x="72" y="24">0 m</text><text x="472" y="24" text-anchor="end">10 m</text><text x="510" y="24">Llargs completats</text>
<text x="10" y="69">N1</text><circle cx="472.0" cy="64" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M462.0 64 H449.0 M454.0 60 L449.0 64 L454.0 68" fill="none" stroke="#075985" stroke-width="2"/>
<text x="472.0" y="84" text-anchor="middle">10 m</text><text x="510" y="69">3/4</text>
<path d="M72 90 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="121">N2</text><circle cx="112.0" cy="116" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M122.0 116 H135.0 M130.0 112 L135.0 116 L130.0 120" fill="none" stroke="#075985" stroke-width="2"/>
<text x="112.0" y="136" text-anchor="middle">1 m</text><text x="510" y="121">2/4</text>
<path d="M72 142 H472" stroke="#fff" stroke-width="3" stroke-dasharray="7 5"/>
<text x="10" y="173">N3</text><circle cx="192.0" cy="168" r="9" fill="#075985" stroke="white" stroke-width="2"/>
<path d="M202.0 168 H215.0 M210.0 164 L215.0 168 L210.0 172" fill="none" stroke="#075985" stroke-width="2"/>
<text x="192.0" y="188" text-anchor="middle">3 m</text><text x="510" y="173">0/4</text>
</g></svg>
