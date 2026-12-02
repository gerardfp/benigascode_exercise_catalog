---
slug: noche-electoral
difficulty: 4.5
tags: [arrays, matrices, loops, nested-loops, scanner, accumulators, min-max]
---
# Noche electoral

En la República de Algoritmia se están celebrando elecciones. Los colegios electorales han cerrado y los resultados de los diferentes municipios empiezan a llegar al centro de procesamiento de datos.

En estas elecciones participan cuatro partidos políticos ficticios:

- Partido del Círculo (CIR).
- Partido del Triángulo (TRI).
- Partido del Cuadrado (CUA).
- Partido de la Estrella (EST).

La televisión de Algoritmia necesita un programa que procese los resultados electorales y genere un informe con los votos obtenidos por cada partido, su porcentaje de votos y el número de municipios en los que ha ganado.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 325" width="100%">
  <rect width="600" height="325" rx="8" fill="#101c30"/>
  <rect x="0" y="0" width="600" height="8" fill="#38bdf8"/>
  <text x="25" y="40" font-family="sans-serif" font-size="25" font-weight="bold" fill="#ffffff">NOCHE ELECTORAL</text>
  <text x="26" y="62" font-family="sans-serif" font-size="12" letter-spacing="2" fill="#94a3b8">REPÚBLICA DE ALGORITMIA</text>
  <rect x="490" y="23" width="85" height="27" rx="3" fill="#dc2626"/>
  <text x="532" y="41" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle" fill="#ffffff">DIRECTO</text>
  <path d="M25 79 H575" stroke="#334155"/>
  <g font-family="sans-serif" font-size="12" fill="#94a3b8">
    <text x="25" y="100">PARTIDO</text>
    <text x="442" y="100" text-anchor="end">VOTOS</text>
    <text x="575" y="100" text-anchor="end">PORCENTAJE</text>
  </g>
  <circle cx="40" cy="130" r="13" fill="#2dd4bf"/>
  <path d="M40 166 L54 192 H26 Z" fill="#fb923c"/>
  <rect x="27" y="219" width="26" height="26" rx="2" fill="#a78bfa"/>
  <path d="M40 266 L44 276 L55 277 L47 284 L50 295 L40 289 L30 295 L33 284 L25 277 L36 276 Z" fill="#facc15"/>
  <g font-family="sans-serif" font-size="15" font-weight="bold" fill="#ffffff">
    <text x="65" y="135">CIR</text>
    <text x="65" y="185">TRI</text>
    <text x="65" y="237">CUA</text>
    <text x="65" y="287">EST</text>
  </g>
  <g fill="#25364d">
    <rect x="120" y="118" width="240" height="24" rx="3"/>
    <rect x="120" y="168" width="240" height="24" rx="3"/>
    <rect x="120" y="220" width="240" height="24" rx="3"/>
    <rect x="120" y="270" width="240" height="24" rx="3"/>
  </g>
  <rect x="120" y="118" width="84" height="24" rx="3" fill="#2dd4bf"/>
  <rect x="120" y="168" width="96" height="24" rx="3" fill="#fb923c"/>
  <rect x="120" y="220" width="36" height="24" rx="3" fill="#a78bfa"/>
  <rect x="120" y="270" width="24" height="24" rx="3" fill="#facc15"/>
  <g font-family="monospace" font-size="19" text-anchor="end" fill="#ffffff">
    <text x="442" y="136">3500</text>
    <text x="442" y="186">4000</text>
    <text x="442" y="238">1500</text>
    <text x="442" y="288">1000</text>
    <text x="575" y="136">35.00%</text>
    <text x="575" y="186">40.00%</text>
    <text x="575" y="238">15.00%</text>
    <text x="575" y="288">10.00%</text>
  </g>
  <rect x="0" y="307" width="600" height="18" fill="#0369a1"/>
  <text x="300" y="320" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle" fill="#ffffff">ESCRUTINIO COMPLETADO — 10 000 VOTOS CONTABILIZADOS</text>
</svg>

Los resultados electorales se almacenan en una tabla en la que cada fila representa un municipio y cada columna representa un partido político.

Por ejemplo, estos podrían ser los resultados de tres municipios:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 320" width="100%">
  <rect width="600" height="320" rx="8" fill="#f8fafc"/>
  <g font-family="sans-serif" font-size="13" font-weight="bold" text-anchor="middle">
    <rect x="150" y="20" width="100" height="35" rx="3" fill="#ccfbf1"/>
    <rect x="255" y="20" width="100" height="35" rx="3" fill="#ffedd5"/>
    <rect x="360" y="20" width="100" height="35" rx="3" fill="#ede9fe"/>
    <rect x="465" y="20" width="100" height="35" rx="3" fill="#fef9c3"/>
    <text x="200" y="42" fill="#0f766e">CIR</text>
    <text x="305" y="42" fill="#c2410c">TRI</text>
    <text x="410" y="42" fill="#6d28d9">CUA</text>
    <text x="515" y="42" fill="#a16207">EST</text>
  </g>
  <g fill="#ffffff" stroke="#cbd5e1">
    <rect x="150" y="65" width="415" height="135"/>
    <path d="M250 65 V200 M355 65 V200 M460 65 V200 M150 110 H565 M150 155 H565" fill="none"/>
  </g>
  <rect x="151" y="66" width="98" height="43" fill="#99f6e4"/>
  <rect x="151" y="111" width="98" height="43" fill="#99f6e4"/>
  <rect x="251" y="156" width="103" height="43" fill="#fed7aa"/>
  <g font-family="sans-serif" font-size="14" text-anchor="end" fill="#475569">
    <text x="135" y="92">Municipio 1</text>
    <text x="135" y="137">Municipio 2</text>
    <text x="135" y="182">Municipio 3</text>
  </g>
  <g font-family="monospace" font-size="18" text-anchor="middle" fill="#1e293b">
    <text x="200" y="93" font-weight="bold">1200</text>
    <text x="305" y="93">800</text>
    <text x="410" y="93">400</text>
    <text x="515" y="93">200</text>
    <text x="200" y="138" font-weight="bold">1500</text>
    <text x="305" y="138">1000</text>
    <text x="410" y="138">600</text>
    <text x="515" y="138">300</text>
    <text x="200" y="183">800</text>
    <text x="305" y="183" font-weight="bold">2200</text>
    <text x="410" y="183">500</text>
    <text x="515" y="183">500</text>
  </g>
  <g stroke="#64748b" stroke-width="1.5" fill="none">
    <path d="M200 205 V220 M194 214 L200 220 L206 214"/>
    <path d="M305 205 V220 M299 214 L305 220 L311 214"/>
    <path d="M410 205 V220 M404 214 L410 220 L416 214"/>
    <path d="M515 205 V220 M509 214 L515 220 L521 214"/>
  </g>
  <rect x="150" y="228" width="100" height="35" rx="3" fill="#ccfbf1"/>
  <rect x="255" y="228" width="100" height="35" rx="3" fill="#ffedd5"/>
  <rect x="360" y="228" width="100" height="35" rx="3" fill="#ede9fe"/>
  <rect x="465" y="228" width="100" height="35" rx="3" fill="#fef9c3"/>
  <g font-family="monospace" font-size="19" font-weight="bold" text-anchor="middle" fill="#1e293b">
    <text x="200" y="251">3500</text>
    <text x="305" y="251">4000</text>
    <text x="410" y="251">1500</text>
    <text x="515" y="251">1000</text>
  </g>
  <text x="135" y="250" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="end" fill="#334155">Votos totales</text>
  <g font-family="monospace" font-size="19" font-weight="bold" text-anchor="middle" fill="#334155">
    <text x="200" y="292">2</text>
    <text x="305" y="292">1</text>
    <text x="410" y="292">0</text>
    <text x="515" y="292">0</text>
  </g>
  <text x="135" y="282" font-family="sans-serif" font-size="13" text-anchor="end" fill="#475569">Municipios</text>
  <text x="135" y="298" font-family="sans-serif" font-size="13" text-anchor="end" fill="#475569">ganados</text>
</svg>

Observa que el Partido del Círculo ha ganado en dos municipios, pero el Partido del Triángulo ha conseguido más votos en el conjunto del territorio.

Para generar el informe electoral, debes calcular:

- El número total de votos emitidos.
- El número de votos obtenidos por cada partido.
- El porcentaje de votos obtenido por cada partido.
- El número de municipios ganados por cada partido.
- El partido ganador de las elecciones, es decir, el que ha obtenido más votos en total.

El porcentaje de votos de un partido se calcula mediante la siguiente fórmula:

$$
Porcentaje = \frac{Votos\ del\ partido}{Votos\ totales} \times 100
$$

Si varios partidos empatan como los más votados de un municipio, ninguno de ellos se contabilizará como ganador de ese municipio.

Si varios partidos empatan como los más votados en el conjunto del territorio, el resultado de las elecciones será `EMPATE`.

## Entrada

La primera línea contiene un número entero positivo $N$, que indica el número de municipios.

A continuación vienen $N$ líneas, cada una con cuatro números enteros no negativos que representan los votos obtenidos por los cuatro partidos en un municipio, en el siguiente orden:

```text
CIR TRI CUA EST
```

Se garantiza que se ha emitido al menos un voto en el conjunto del territorio.

## Salida

En la primera línea, imprime el número total de votos emitidos con el siguiente formato:

```text
TOTAL votos
```

A continuación, imprime una línea por cada partido, respetando el orden de la entrada, con el siguiente formato:

```text
partido votos porcentaje municipios
```

El porcentaje debe mostrarse con dos cifras decimales, utilizando el punto como separador decimal y seguido del símbolo `%`.

Finalmente, imprime las siglas del partido ganador de las elecciones:

```text
GANADOR partido
```

Si hay un empate entre los partidos más votados, imprime:

```text
GANADOR EMPATE
```

<details>
<summary>🤫 Consejo: organizar los datos</summary>

Puedes utilizar una matriz de $N$ filas y 4 columnas para almacenar los resultados electorales.

Además, puedes utilizar dos arrays de cuatro posiciones:

- Un array para acumular los votos de cada partido.
- Otro array para contar los municipios ganados por cada partido.

Los índices de ambos arrays representan los mismos partidos.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 305" width="100%">
  <rect width="560" height="305" rx="8" fill="#1e293b"/>
  <g font-family="monospace" font-size="13" text-anchor="middle" fill="#cbd5e1">
    <text x="215" y="25">0</text>
    <text x="305" y="25">1</text>
    <text x="395" y="25">2</text>
    <text x="485" y="25">3</text>
    <text x="215" y="45" fill="#5eead4">CIR</text>
    <text x="305" y="45" fill="#fdba74">TRI</text>
    <text x="395" y="45" fill="#c4b5fd">CUA</text>
    <text x="485" y="45" fill="#fde047">EST</text>
  </g>
  <rect x="170" y="55" width="360" height="108" fill="#334155" stroke="#64748b"/>
  <rect x="170" y="55" width="90" height="108" fill="#134e4a"/>
  <path d="M260 55 V163 M350 55 V163 M440 55 V163 M170 91 H530 M170 127 H530" fill="none" stroke="#64748b"/>
  <g font-family="monospace" font-size="15" text-anchor="middle" fill="#f8fafc">
    <text x="215" y="78">1200</text>
    <text x="305" y="78">800</text>
    <text x="395" y="78">400</text>
    <text x="485" y="78">200</text>
    <text x="215" y="114">1500</text>
    <text x="305" y="114">1000</text>
    <text x="395" y="114">600</text>
    <text x="485" y="114">300</text>
    <text x="215" y="150">800</text>
    <text x="305" y="150">2200</text>
    <text x="395" y="150">500</text>
    <text x="485" y="150">500</text>
  </g>
  <text x="155" y="113" font-family="monospace" font-size="14" text-anchor="end" fill="#94a3b8">resultados</text>
  <path d="M215 170 V190 M208 182 L215 190 L222 182" fill="none" stroke="#5eead4" stroke-width="2.5"/>
  <rect x="170" y="198" width="360" height="35" rx="3" fill="#334155" stroke="#64748b"/>
  <rect x="170" y="198" width="90" height="35" fill="#134e4a" stroke="#5eead4"/>
  <path d="M260 198 V233 M350 198 V233 M440 198 V233" stroke="#64748b"/>
  <rect x="170" y="253" width="360" height="35" rx="3" fill="#334155" stroke="#64748b"/>
  <path d="M260 253 V288 M350 253 V288 M440 253 V288" stroke="#64748b"/>
  <g font-family="monospace" font-size="17" text-anchor="middle" fill="#f8fafc">
    <text x="215" y="221" fill="#5eead4">3500</text>
    <text x="305" y="221">4000</text>
    <text x="395" y="221">1500</text>
    <text x="485" y="221">1000</text>
    <text x="215" y="276">2</text>
    <text x="305" y="276">1</text>
    <text x="395" y="276">0</text>
    <text x="485" y="276">0</text>
  </g>
  <g font-family="monospace" font-size="14" text-anchor="end" fill="#94a3b8">
    <text x="155" y="220">votos</text>
    <text x="155" y="275">municipios</text>
  </g>
</svg>

Recuerda que puedes calcular los votos totales de un partido acumulando los valores de una columna de la matriz.

</details>

<details>
<summary>🤫 Consejo: detectar empates</summary>

Cuando busques el partido más votado de un municipio, además del máximo y de su posición, puedes utilizar una variable booleana que indique si existe un empate.

Si encuentras un valor superior al máximo actual, actualiza el máximo y desactiva el indicador de empate.

Si encuentras un valor igual al máximo actual, activa el indicador de empate.

Puedes aplicar el mismo procedimiento para determinar el ganador de las elecciones.

</details>

## Solutions

```java
import java.util.Scanner;
import java.util.Locale;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        String[] partidos = {"CIR", "TRI", "CUA", "EST"};

        int[][] resultados = new int[n][4];

        long[] votos = new long[4];
        int[] municipios = new int[4];

        long total = 0;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < 4; j++) {
                resultados[i][j] = sc.nextInt();
            }
        }

        for (int i = 0; i < n; i++) {

            int ganador = 0;
            boolean empate = false;

            for (int j = 0; j < 4; j++) {

                votos[j] += resultados[i][j];
                total += resultados[i][j];

                if (resultados[i][j] > resultados[i][ganador]) {
                    ganador = j;
                    empate = false;
                } else if (j != ganador &&
                           resultados[i][j] == resultados[i][ganador]) {
                    empate = true;
                }
            }

            if (!empate) {
                municipios[ganador]++;
            }
        }

        System.out.println("TOTAL " + total);

        int ganador = 0;
        boolean empate = false;

        for (int j = 0; j < 4; j++) {

            double porcentaje = votos[j] * 100.0 / total;

            System.out.printf(
                Locale.US,
                "%s %d %.2f%% %d%n",
                partidos[j],
                votos[j],
                porcentaje,
                municipios[j]
            );

            if (votos[j] > votos[ganador]) {
                ganador = j;
                empate = false;
            } else if (j != ganador && votos[j] == votos[ganador]) {
                empate = true;
            }
        }

        if (empate) {
            System.out.println("GANADOR EMPATE");
        } else {
            System.out.println("GANADOR " + partidos[ganador]);
        }
    }
}
```

```python
n = int(input())

partidos = ["CIR", "TRI", "CUA", "EST"]

resultados = []

for i in range(n):
    resultados.append(list(map(int, input().split())))

votos = [0] * 4
municipios = [0] * 4

total = 0

for i in range(n):

    ganador = 0
    empate = False

    for j in range(4):

        votos[j] += resultados[i][j]
        total += resultados[i][j]

        if resultados[i][j] > resultados[i][ganador]:
            ganador = j
            empate = False
        elif j != ganador and resultados[i][j] == resultados[i][ganador]:
            empate = True

    if not empate:
        municipios[ganador] += 1

print("TOTAL", total)

ganador = 0
empate = False

for j in range(4):

    porcentaje = votos[j] * 100 / total

    print(partidos[j], votos[j], f"{porcentaje:.2f}%", municipios[j])

    if votos[j] > votos[ganador]:
        ganador = j
        empate = False
    elif j != ganador and votos[j] == votos[ganador]:
        empate = True

if empate:
    print("GANADOR EMPATE")
else:
    print("GANADOR", partidos[ganador])
```

## Tests

### Test
```input
3
1200 800 400 200
1500 1000 600 300
800 2200 500 500
```
```output
TOTAL 10000
CIR 3500 35.00% 2
TRI 4000 40.00% 1
CUA 1500 15.00% 0
EST 1000 10.00% 0
GANADOR TRI
```
#### Explanation
Aunque CIR ha ganado en dos de los tres municipios, TRI ha conseguido más votos en el conjunto del territorio.

### Test
```input
4
100 200 300 400
400 100 200 300
300 400 100 200
200 300 400 100
```
```output
TOTAL 4000
CIR 1000 25.00% 1
TRI 1000 25.00% 1
CUA 1000 25.00% 1
EST 1000 25.00% 1
GANADOR EMPATE
```
#### Explanation
Cada partido gana en un municipio y todos obtienen el mismo número total de votos.

### Test
```input
2
500 500 200 100
300 100 200 100
```
```output
TOTAL 2000
CIR 800 40.00% 1
TRI 600 30.00% 0
CUA 400 20.00% 0
EST 200 10.00% 0
GANADOR CIR
```
#### Explanation
En el primer municipio hay un empate entre CIR y TRI. Por tanto, ninguno de ellos suma una victoria en ese municipio.

### Test
```input
1
0 0 0 100
```
```output
TOTAL 100
CIR 0 0.00% 0
TRI 0 0.00% 0
CUA 0 0.00% 0
EST 100 100.00% 1
GANADOR EST
```

### Test
```input
3
10 20 30 40
0 0 0 0
40 30 20 10
```
```output
TOTAL 200
CIR 50 25.00% 1
TRI 50 25.00% 0
CUA 50 25.00% 0
EST 50 25.00% 1
GANADOR EMPATE
```
#### Explanation
En el segundo municipio no se ha emitido ningún voto, por lo que ningún partido gana en él.

### Test
```input
1
1 1 1 0
```
```output
TOTAL 3
CIR 1 33.33% 0
TRI 1 33.33% 0
CUA 1 33.33% 0
EST 0 0.00% 0
GANADOR EMPATE
```
#### Explanation
Los porcentajes se redondean individualmente a dos cifras decimales. Por ello, su suma no siempre será exactamente del 100%.

### Test
```input
3
100 100 200 50
50 50 100 200
50 50 300 100
```
```output
TOTAL 1350
CIR 200 14.81% 0
TRI 200 14.81% 0
CUA 600 44.44% 2
EST 350 25.93% 1
GANADOR CUA
```

### Test
```input
2
300 200 0 0
200 300 0 0
```
```output
TOTAL 1000
CIR 500 50.00% 1
TRI 500 50.00% 1
CUA 0 0.00% 0
EST 0 0.00% 0
GANADOR EMPATE
```

### Test
```input
3
100 100 100 200
200 200 300 100
100 100 100 100
```
```output
TOTAL 1700
CIR 400 23.53% 0
TRI 400 23.53% 0
CUA 500 29.41% 1
EST 400 23.53% 1
GANADOR CUA
```
