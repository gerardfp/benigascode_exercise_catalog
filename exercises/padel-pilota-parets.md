---
slug: padel-pilota-parets
difficulty: 5.0
tags: [arrays, matrices, loops, simulacion]
---
# Pàdel: la pilota i les parets

![imatge.png](assets/padel-pilota-parets-img0.png)


En una pista de pàdel, la pilota pot rebotar contra les parets. Imagina una pista sense xarxa ni jugadors, dividida en caselles, on la pilota pot desplaçar-se horitzontalment, verticalment o en diagonal.

La pilota es pot moure en huit direccions. En cada moviment avança una casella en la direcció que porta. Si rebota contra una paret lateral, canvia el sentit del moviment horitzontal. Si rebota contra una paret del fons, canvia el sentit del moviment vertical. Si el moviment en diagonal la faria eixir pels dos costats d'un cantó, canvia els dos sentits.

La **força del colp** determina quants moviments realitza la pilota abans d'aturar-se. Els rebots no fan que perda força.

Escriu un programa que simule els moviments de la pilota i mostre quantes vegades ha visitat cada casella. La posició inicial també compta com una visita.

## Input

La primera línia conté dos enters `F` i `C`, el nombre de files i columnes de la pista (entre 2 i 100).

La segona línia conté dos enters `f` i `c`, la fila i la columna inicials de la pilota, numerades a partir de 0.

La tercera línia conté dos enters `df` i `dc`, que indiquen la direcció del moviment de la pilota:

| Valor | `df` (vertical) | `dc` (horitzontal) |
|---|---|---|
| `-1` | Cap amunt | Cap a l'esquerra |
| `0` | Sense moviment vertical | Sense moviment horitzontal |
| `1` | Cap avall | Cap a la dreta |

Els dos valors no poden ser `0` alhora.

La quarta línia conté un enter `N` (entre 0 i 100000), que representa la **força del colp**: el nombre de moviments que realitzarà la pilota.

## Output

Imprimeix una matriu de `F` files i `C` columnes. Cada casella contindrà el nombre de visites de la pilota, inclosa la posició inicial. Separa els nombres d'una mateixa fila amb un espai.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    int F = sc.nextInt();
    int C = sc.nextInt();
    int f = sc.nextInt();
    int c = sc.nextInt();
    int df = sc.nextInt();
    int dc = sc.nextInt();
    int forca = sc.nextInt();

    int[][] visites = new int[F][C];
    visites[f][c]++;

    for (int i = 0; i < forca; i++) {
        if (f + df < 0 || f + df >= F) {
            df = -df;
        }
        if (c + dc < 0 || c + dc >= C) {
            dc = -dc;
        }
        f += df;
        c += dc;
        visites[f][c]++;
    }

    for (int i = 0; i < F; i++) {
        for (int j = 0; j < C; j++) {
            if (j > 0) IO.print(" ");
            IO.print(visites[i][j]);
        }
        IO.println();
    }
}
```

## Tests

### Test
```input
5 8
2 1
1 1
6
```
```output
0 0 0 0 0 0 0 1
0 0 0 0 0 0 1 0
0 1 0 0 0 1 0 0
0 0 1 0 1 0 0 0
0 0 0 1 0 0 0 0
```
#### Explanation
La pilota comença a la casella (2, 1), rebota en la paret inferior i arriba a la columna de la dreta.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 612 238" width="612" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="612" height="238" rx="12" fill="#edf5fa"/>
<text x="146.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="178" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="210" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="242" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="178" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="210" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="242" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="178" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="210" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="242" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="178" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="210" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="242" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="178" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="210" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="242" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="256" height="160" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="462.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="334" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="398" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="414.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="430" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="446.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="462" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="478.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="494" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="510.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="526" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="542.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="558" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="574.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="334" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="398" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="414.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="430" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="446.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="462" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="478.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="494" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="510.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="526" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="542.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="558" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="574.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="382.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="398" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="414.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="430" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="446.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="462" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="478.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="494" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="510.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="526" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="542.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="558" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="574.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="398" y="138" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="414.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="430" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="446.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="462" y="138" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="478.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="494" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="510.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="526" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="542.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="558" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="574.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="398" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="414.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="430" y="170" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="446.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="462" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="478.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="494" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="510.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="526" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="542.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="558" y="170" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="574.0" y="191" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="42" width="256" height="160" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="66.0,122.0 98.0,154.0 130.0,186.0 162.0,154.0 194.0,122.0 226.0,90.0 258.0,58.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="66.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0</text>
<circle cx="98.0" cy="154.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="98.0" y="146.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">1</text>
<circle cx="130.0" cy="186.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="178.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">2</text>
<circle cx="162.0" cy="154.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="162.0" y="146.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">3</text>
<circle cx="194.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="194.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">4</text>
<circle cx="226.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="226.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">5</text>
<circle cx="258.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="258.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">6</text>
<text x="306.0" y="226" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>

### Test
```input
4 5
0 0
-1 -1
5
```
```output
1 0 0 0 0
0 1 0 1 0
0 0 1 0 1
0 0 0 1 0
```
#### Explanation
La pilota comença en un cantó i apunta cap a fora. Abans del primer moviment, les dues direccions s’inverteixen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 206" width="420" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="420" height="206" rx="12" fill="#edf5fa"/>
<text x="98.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="160" height="128" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="318.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="238" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="254.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="270" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="286.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="302" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="350.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="366" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="318.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="334" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="382.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="238" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="138" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="350.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="366" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="42" width="160" height="128" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="34.0,58.0 66.0,90.0 98.0,122.0 130.0,154.0 162.0,122.0 130.0,90.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="34.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="34.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0</text>
<circle cx="66.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">1</text>
<circle cx="98.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="98.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">2</text>
<circle cx="130.0" cy="154.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="146.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">3</text>
<circle cx="162.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="162.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">4</text>
<circle cx="130.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">5</text>
<text x="210.0" y="194" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>

### Test
```input
4 4
1 1
1 1
8
```
```output
1 0 0 0
0 3 0 0
0 0 3 0
0 0 0 2
```
#### Explanation
La pilota rebota als cantons i torna a passar per les mateixes caselles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 356 206" width="356" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="356" height="206" rx="12" fill="#edf5fa"/>
<text x="82.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="128" height="128" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="270.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="206" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="222.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="238" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="254.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">3</text>
<rect x="270" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="286.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">3</text>
<rect x="302" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="138" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="138" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="318.0" y="159" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">2</text>
<rect x="206" y="42" width="128" height="128" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="66.0,90.0 98.0,122.0 130.0,154.0 98.0,122.0 66.0,90.0 34.0,58.0 66.0,90.0 98.0,122.0 130.0,154.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="66.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0,4,6</text>
<circle cx="98.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="98.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">1,3,7</text>
<circle cx="130.0" cy="154.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="146.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">2,8</text>
<circle cx="34.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="34.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">5</text>
<text x="178.0" y="194" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>

### Test
```input
3 5
1 2
-1 1
10
```
```output
0 1 0 2 0
1 0 3 0 2
0 1 0 1 0
```
#### Explanation
La pilota rebota diverses vegades en parets horitzontals i verticals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 174" width="420" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="420" height="174" rx="12" fill="#edf5fa"/>
<text x="98.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="160" height="96" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="318.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="238" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="286.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="302" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="350.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">2</text>
<rect x="366" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="254.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="270" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="318.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">3</text>
<rect x="334" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="350.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="366" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="382.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">2</text>
<rect x="238" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="286.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="302" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="334" y="106" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="350.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="366" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="382.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="42" width="160" height="96" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="98.0,90.0 130.0,58.0 162.0,90.0 130.0,122.0 98.0,90.0 66.0,58.0 34.0,90.0 66.0,122.0 98.0,90.0 130.0,58.0 162.0,90.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="98.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="98.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0,4,8</text>
<circle cx="130.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">1,9</text>
<circle cx="162.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="162.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">2,10</text>
<circle cx="130.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="130.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">3</text>
<circle cx="66.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">5</text>
<circle cx="34.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="34.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">6</text>
<circle cx="66.0" cy="122.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="114.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">7</text>
<text x="210.0" y="162" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>

### Test
```input
3 4
0 2
1 -1
0
```
```output
0 0 1 0
0 0 0 0
0 0 0 0
```
#### Explanation
No es realitza cap moviment. Només es comptabilitza la casella inicial.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 356 174" width="356" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="356" height="174" rx="12" fill="#edf5fa"/>
<text x="82.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="128" height="96" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="270.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="206" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="286.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">1</text>
<rect x="302" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="222.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="238" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="254.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="270" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="286.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="302" y="106" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="318.0" y="127" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="206" y="42" width="128" height="96" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="98.0,58.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="98.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="98.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0</text>
<text x="178.0" y="162" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>

### Test
```input
4 5
1 1
0 1
6
```
```output
0 0 0 0 0
0 2 2 2 1
0 0 0 0 0
0 0 0 0 0
```
#### Explanation
La pilota es mou horitzontalment cap a la dreta, rebota en la paret lateral i continua cap a l'esquerra. No canvia de fila.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 392 206" width="392" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="392" height="206" rx="12" fill="#edf5fa"/>
<text x="98.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="146" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<text x="294.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Visites</text>
<rect x="214" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="262" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="278" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="310" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="326" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="342" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="358" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="74" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="74" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="278" y="74" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="294" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="310" y="74" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="326" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="342" y="74" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="358" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">1</text>
<rect x="214" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="262" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="278" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="310" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="326" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="342" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="358" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="262" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="278" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="310" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="326" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="342" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="358" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<polyline points="66,90 98,90 130,90 162,90 130,90 98,90 66,90" fill="none" stroke="#f8ee6d" stroke-width="2.5" stroke-dasharray="5 3"/>
<circle cx="66" cy="90" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="66" y="93" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">0,6</text>
<circle cx="98" cy="90" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="93" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">1,5</text>
<circle cx="130" cy="90" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="130" y="93" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">2,4</text>
<circle cx="162" cy="90" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="162" y="93" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">3</text>
</svg>

### Test
```input
5 4
3 2
-1 0
7
```
```output
0 0 1 0
0 0 2 0
0 0 2 0
0 0 2 0
0 0 1 0
```
#### Explanation
La pilota es mou verticalment cap amunt, rebota en la paret del fons i continua cap avall. No canvia de columna.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 328 238" width="328" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="328" height="238" rx="12" fill="#edf5fa"/>
<text x="82.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="106" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="138" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="82" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="114" y="170" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<text x="246.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Visites</text>
<rect x="182" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="198" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="42" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">1</text>
<rect x="278" y="42" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="63" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="182" y="74" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="198" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="74" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="74" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="278" y="74" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="95" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="182" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="198" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="106" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="278" y="106" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="127" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="182" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="198" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="138" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">2</text>
<rect x="278" y="138" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="159" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="182" y="170" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="198" y="191" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="214" y="170" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="230" y="191" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<rect x="246" y="170" width="32" height="32" fill="#b7dfed" stroke="#68b2d6"/>
<text x="262" y="191" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">1</text>
<rect x="278" y="170" width="32" height="32" fill="#ffffff" stroke="#68b2d6"/>
<text x="294" y="191" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#16394e">0</text>
<polyline points="98,154 98,122 98,90 98,58 98,90 98,122 98,154 98,186" fill="none" stroke="#f8ee6d" stroke-width="2.5" stroke-dasharray="5 3"/>
<circle cx="98" cy="154" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="157" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">0,6</text>
<circle cx="98" cy="122" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="125" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">1,5</text>
<circle cx="98" cy="90" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="93" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">2,4</text>
<circle cx="98" cy="58" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="61" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">3</text>
<circle cx="98" cy="186" r="10" fill="#eaf65a" stroke="#375027"/>
<text x="98" y="189" font-family="sans-serif" font-size="9" text-anchor="middle" fill="#16394e">7</text>
</svg>

### Test private
```input
2 2
0 1
-1 1
9
```
```output
0 5
5 0
```
#### Explanation
En una pista de 2 × 2, la pilota alterna entre dues caselles.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 228 142" width="228" role="img" aria-label="Trajectòria de la pilota i matriu de visites">
<rect width="228" height="142" rx="12" fill="#edf5fa"/>
<text x="50.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Trajectòria</text>
<rect x="18" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="42" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="50" y="74" width="32" height="32" fill="#2381b2" stroke="#68b2d6"/>
<rect x="18" y="42" width="64" height="64" fill="none" stroke="#17465e" stroke-width="3"/>
<text x="174.0" y="25" text-anchor="middle" font-family="sans-serif" font-size="14" font-weight="bold" fill="#16394e">Resultat</text>
<rect x="142" y="42" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="158.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="174" y="42" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="190.0" y="63" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">5</text>
<rect x="142" y="74" width="32" height="32" fill="#c6e7f5" stroke="#9fc5d8"/>
<text x="158.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">5</text>
<rect x="174" y="74" width="32" height="32" fill="#f8fcff" stroke="#9fc5d8"/>
<text x="190.0" y="95" text-anchor="middle" font-family="monospace" font-size="15" fill="#16394e">0</text>
<rect x="142" y="42" width="64" height="64" fill="none" stroke="#17465e" stroke-width="3"/>
<polyline points="66.0,58.0 34.0,90.0 66.0,58.0 34.0,90.0 66.0,58.0 34.0,90.0 66.0,58.0 34.0,90.0 66.0,58.0 34.0,90.0" stroke="#fff" stroke-width="2.5" stroke-dasharray="5 3" fill="none"/>
<circle cx="66.0" cy="58.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="66.0" y="50.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">0,2,4,6,8</text>
<circle cx="34.0" cy="90.0" r="5" fill="#e5ef70" stroke="#36550b"/>
<text x="34.0" y="82.0" text-anchor="middle" font-size="9" font-family="sans-serif" fill="white">1,3,5,7,9</text>
<text x="114.0" y="130" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#31566b">0 = inici · Nombres = passos de la pilota</text></svg>
