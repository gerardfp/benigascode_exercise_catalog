---
slug: light-cycles
difficulty: 6.0
tags: [arrays, matrices, loops, simulation, scanner]
---
# Light Cycles

Light Cycles es un videojuego arcade de dos jugadores en el que cada jugador controla un coche.

El jugador 1 controla el coche **amarillo** y actúa como cazador. El jugador 2 controla el coche **azul** y debe intentar escapar de su rival.

A su paso, el coche amarillo va dejando una estela luminosa que desaparece después de un determinado número de turnos.

Si el coche azul toca al coche amarillo o su estela, pierde la partida. Si consigue sobrevivir hasta el final, gana.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 350" width="100%">
  <rect width="540" height="350" fill="#080d19"/>
  <text x="270" y="36" font-family="monospace" font-size="26" font-weight="bold" text-anchor="middle" fill="#f8fafc" letter-spacing="5">LIGHT CYCLES</text>
  <rect x="90" y="55" width="360" height="240" fill="#101827" stroke="#475569" stroke-width="2"/>
  <path d="M130 55 V295 M170 55 V295 M210 55 V295 M250 55 V295 M290 55 V295 M330 55 V295 M370 55 V295 M410 55 V295 M90 95 H450 M90 135 H450 M90 175 H450 M90 215 H450 M90 255 H450" fill="none" stroke="#263449"/>
  <path d="M150 235 H230 V155 H350" fill="none" stroke="#facc15" stroke-width="22" opacity="0.12"/>
  <path d="M150 235 H230 V155 H350" fill="none" stroke="#facc15" stroke-width="9" opacity="0.55"/>
  <path d="M150 235 H230 V155 H350" fill="none" stroke="#fef08a" stroke-width="3"/>
  <rect x="132" y="217" width="36" height="36" fill="#facc15" opacity="0.12"/>
  <rect x="172" y="217" width="36" height="36" fill="#facc15" opacity="0.18"/>
  <rect x="212" y="217" width="36" height="36" fill="#facc15" opacity="0.24"/>
  <rect x="212" y="177" width="36" height="36" fill="#facc15" opacity="0.30"/>
  <rect x="212" y="137" width="36" height="36" fill="#facc15" opacity="0.36"/>
  <rect x="252" y="137" width="36" height="36" fill="#facc15" opacity="0.42"/>
  <rect x="292" y="137" width="36" height="36" fill="#facc15" opacity="0.48"/>
  <rect x="332" y="143" width="36" height="24" rx="5" fill="#facc15"/>
  <rect x="341" y="148" width="14" height="14" fill="#713f12"/>
  <rect x="358" y="147" width="7" height="16" fill="#fefce8"/>
  <rect x="335" y="139" width="9" height="6" fill="#a16207"/>
  <rect x="335" y="165" width="9" height="6" fill="#a16207"/>
  <rect x="357" y="139" width="9" height="6" fill="#a16207"/>
  <rect x="357" y="165" width="9" height="6" fill="#a16207"/>
  <rect x="298" y="217" width="24" height="36" rx="5" fill="#38bdf8"/>
  <rect x="303" y="231" width="14" height="13" fill="#075985"/>
  <rect x="302" y="220" width="16" height="7" fill="#e0f2fe"/>
  <rect x="294" y="219" width="6" height="9" fill="#0369a1"/>
  <rect x="320" y="219" width="6" height="9" fill="#0369a1"/>
  <rect x="294" y="242" width="6" height="9" fill="#0369a1"/>
  <rect x="320" y="242" width="6" height="9" fill="#0369a1"/>
  <path d="M310 210 V174 M300 184 L310 174 L320 184" fill="none" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5 3"/>
  <rect x="80" y="316" width="12" height="12" fill="#facc15"/>
  <text x="100" y="327" font-family="monospace" font-size="13" fill="#facc15">CAZADOR</text>
  <rect x="215" y="316" width="12" height="12" fill="#38bdf8"/>
  <text x="235" y="327" font-family="monospace" font-size="13" fill="#38bdf8">FUGITIVO</text>
  <line x1="365" y1="322" x2="390" y2="322" stroke="#facc15" stroke-width="5" opacity="0.6"/>
  <text x="400" y="327" font-family="monospace" font-size="13" fill="#facc15">ESTELA</text>
</svg>

## Reglas del juego

El escenario es una cuadrícula de $F$ filas y $C$ columnas de la que los coches no pueden salir.

El juego dura $T$ turnos. En cada turno, ambos coches pueden desplazarse a una casilla adyacente o permanecer en la misma posición.

En cada turno:

1. Se mueve el coche amarillo.
2. Se mueve el coche azul.
3. Se comprueba si el coche azul ha colisionado con el amarillo o con su estela.

La estela del coche amarillo permanece activa durante $D$ turnos después de haber visitado una casilla.

Es decir, si el coche amarillo visita una casilla en el turno $t$, dicha casilla será peligrosa para el coche azul durante los turnos:

$t,\ t+1,\ t+2,\ \ldots,\ t+D$

A partir del turno $t+D+1$, la casilla dejará de ser peligrosa, siempre que el coche amarillo no haya vuelto a visitarla.

Por ejemplo, si la duración de la estela es de 2 turnos y el coche amarillo visita una casilla en el turno 3:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 190" width="100%">
  <rect width="540" height="190" fill="#080d19"/>
  <text x="270" y="27" font-family="monospace" font-size="14" text-anchor="middle" fill="#94a3b8">DURACIÓN DE LA ESTELA: 2 TURNOS</text>
  <g font-family="monospace" text-anchor="middle">
    <g font-size="13" fill="#94a3b8">
      <text x="70" y="56">Turno 2</text>
      <text x="170" y="56">Turno 3</text>
      <text x="270" y="56">Turno 4</text>
      <text x="370" y="56">Turno 5</text>
      <text x="470" y="56">Turno 6</text>
    </g>
    <rect x="40" y="70" width="60" height="60" fill="#101827" stroke="#475569"/>
    <rect x="140" y="70" width="60" height="60" fill="#facc15" stroke="#fef08a" stroke-width="2"/>
    <rect x="240" y="70" width="60" height="60" fill="#713f12" stroke="#facc15" stroke-width="2"/>
    <rect x="340" y="70" width="60" height="60" fill="#422006" stroke="#ca8a04" stroke-width="2"/>
    <rect x="440" y="70" width="60" height="60" fill="#101827" stroke="#475569"/>
    <rect x="151" y="89" width="38" height="22" rx="4" fill="#fef08a"/>
    <rect x="162" y="93" width="13" height="14" fill="#713f12"/>
    <text x="270" y="108" font-size="27" font-weight="bold" fill="#facc15">2</text>
    <text x="370" y="108" font-size="27" font-weight="bold" fill="#ca8a04">1</text>
    <text x="70" y="151" font-size="11" fill="#4ade80">SEGURA</text>
    <text x="170" y="151" font-size="11" fill="#facc15">COCHE</text>
    <text x="270" y="151" font-size="11" fill="#facc15">ESTELA</text>
    <text x="370" y="151" font-size="11" fill="#facc15">ESTELA</text>
    <text x="470" y="151" font-size="11" fill="#4ade80">SEGURA</text>
    <path d="M140 162 V169 H400 V162" fill="none" stroke="#ef4444" stroke-width="2"/>
    <text x="270" y="184" font-size="11" font-weight="bold" fill="#ef4444">ZONA DE PELIGRO</text>
  </g>
</svg>

Si $D=0$, el coche amarillo no deja estela. En este caso, solo se produce una colisión cuando ambos coches terminan un turno en la misma casilla.

**Importante:** las colisiones únicamente se comprueban después de que ambos coches hayan realizado su movimiento. Por tanto, los coches pueden intercambiar sus posiciones sin colisionar si la duración de la estela es 0.

Conociendo las posiciones de los dos coches en cada turno y la duración de la estela, determina quién gana la partida.

<details>
<summary>🤫 Consejo</summary>

Puedes utilizar una matriz de enteros para representar la cuadrícula.

En lugar de almacenar si una casilla contiene o no una estela, almacena el número del último turno en el que el coche amarillo ha visitado dicha casilla.

Inicializa todas las casillas con un valor que indique que todavía no han sido visitadas, por ejemplo, `-1`.

Cada vez que el coche amarillo visite una casilla, actualiza su valor con el turno actual.

Cuando se mueva el coche azul, consulta el valor almacenado en su casilla y calcula cuántos turnos han transcurrido desde que pasó por allí el coche amarillo.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 275" width="100%">
  <rect width="540" height="275" fill="#080d19"/>
  <text x="270" y="26" font-family="monospace" font-size="16" font-weight="bold" text-anchor="middle" fill="#e2e8f0">REGISTRO DE VISITAS</text>
  <rect x="40" y="55" width="240" height="180" fill="#101827" stroke="#64748b"/>
  <rect x="101" y="56" width="58" height="58" fill="#422006"/>
  <rect x="101" y="116" width="58" height="58" fill="#713f12"/>
  <rect x="161" y="116" width="58" height="58" fill="#854d0e"/>
  <rect x="221" y="116" width="58" height="58" fill="#a16207"/>
  <rect x="221" y="176" width="58" height="58" fill="#facc15"/>
  <path d="M100 55 V235 M160 55 V235 M220 55 V235 M40 115 H280 M40 175 H280" fill="none" stroke="#475569"/>
  <g font-family="monospace" font-size="22" text-anchor="middle" fill="#64748b">
    <text x="70" y="92">-1</text>
    <text x="190" y="92">-1</text>
    <text x="250" y="92">-1</text>
    <text x="70" y="152">-1</text>
    <text x="70" y="212">-1</text>
    <text x="130" y="212">-1</text>
    <text x="190" y="212">-1</text>
  </g>
  <g font-family="monospace" font-size="22" text-anchor="middle" font-weight="bold" fill="#fef08a">
    <text x="130" y="92">0</text>
    <text x="130" y="152">1</text>
    <text x="190" y="152">2</text>
    <text x="250" y="152">3</text>
    <text x="250" y="212" fill="#422006">4</text>
  </g>
  <rect x="164" y="119" width="52" height="52" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <path d="M216 145 H305 L320 130" fill="none" stroke="#38bdf8" stroke-width="2"/>
  <g font-family="monospace" font-size="13">
    <text x="320" y="62" fill="#94a3b8">Turno actual: 4</text>
    <text x="320" y="84" fill="#94a3b8">Duración: 2</text>
    <text x="320" y="120" fill="#38bdf8">Última visita: 2</text>
    <text x="320" y="150" fill="#f8fafc" font-size="20">4 - 2 = 2</text>
    <text x="320" y="179" fill="#facc15" font-size="20">2 ≤ 2</text>
    <rect x="310" y="194" width="195" height="34" fill="#450a0a" stroke="#ef4444"/>
    <text x="407" y="216" text-anchor="middle" fill="#f87171" font-weight="bold">¡COLISIÓN!</text>
  </g>
  <text x="270" y="258" font-family="monospace" font-size="12" text-anchor="middle" fill="#94a3b8">Cada casilla almacena el turno de la última visita.</text>
</svg>

De esta manera, no necesitas recorrer toda la matriz para eliminar las estelas que han caducado.

</details>

## Entrada

La primera línea contiene un número entero $N$, que indica la cantidad de partidas que se deben analizar.

Para cada partida:

- La primera línea contiene dos números enteros $F$ y $C$, que indican el número de filas y columnas de la cuadrícula.
- La segunda línea contiene dos números enteros $T$ y $D$, que indican el número de turnos de la partida y la duración de la estela, respectivamente.
- A continuación vienen $T$ líneas, cada una con cuatro números enteros $f_a$, $c_a$, $f_b$ y $c_b$, que indican las posiciones de los coches después de realizar sus movimientos en cada turno.

Los dos primeros números representan la fila y la columna del coche amarillo, y los dos últimos representan la fila y la columna del coche azul.

Las filas y las columnas se numeran a partir de 0.

Se garantiza que todas las posiciones son válidas y que, entre dos turnos consecutivos, cada coche se desplaza a una casilla adyacente horizontal o verticalmente, o permanece en la misma posición.

Aunque se produzca una colisión antes de finalizar la partida, la entrada contiene las posiciones correspondientes a todos sus turnos.

## Salida

Por cada partida, imprime una línea con:

- `AMARILLO` si el coche azul colisiona con el coche amarillo o con su estela en algún turno.
- `AZUL` si el coche azul consigue sobrevivir durante todos los turnos.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int casos = sc.nextInt();

        for (int caso = 0; caso < casos; caso++) {
            int filas = sc.nextInt();
            int columnas = sc.nextInt();

            int turnos = sc.nextInt();
            int duracion = sc.nextInt();

            int[][] ultimaVisita = new int[filas][columnas];

            for (int f = 0; f < filas; f++) {
                for (int c = 0; c < columnas; c++) {
                    ultimaVisita[f][c] = -1;
                }
            }

            boolean colision = false;

            for (int t = 0; t < turnos; t++) {
                int fa = sc.nextInt();
                int ca = sc.nextInt();

                int fb = sc.nextInt();
                int cb = sc.nextInt();

                // Registrar el paso del coche amarillo
                ultimaVisita[fa][ca] = t;

                // Consultar la casilla del coche azul
                int visita = ultimaVisita[fb][cb];

                if (visita != -1 && t - visita <= duracion) {
                    colision = true;
                }
            }

            if (colision) {
                System.out.println("AMARILLO");
            } else {
                System.out.println("AZUL");
            }
        }
    }
}
```

```python
casos = int(input())

for caso in range(casos):
    filas, columnas = map(int, input().split())
    turnos, duracion = map(int, input().split())

    ultima_visita = [
        [-1] * columnas for _ in range(filas)
    ]

    colision = False

    for t in range(turnos):
        fa, ca, fb, cb = map(int, input().split())

        ultima_visita[fa][ca] = t

        visita = ultima_visita[fb][cb]

        if visita != -1 and t - visita <= duracion:
            colision = True

    if colision:
        print("AMARILLO")
    else:
        print("AZUL")
```

## Tests

### Test
```input
3
3 2
2 1
0 0 2 1
0 1 1 1
6 6
6 2
3 1 5 1
3 2 5 2
3 3 4 2
3 4 3 2
2 4 2 2
1 4 1 2
2 2
2 0
0 0 0 1
0 1 0 0
```
```output
AZUL
AMARILLO
AZUL
```
#### Explanation
En la primera partida, el coche azul no colisiona con el coche amarillo ni con su estela.

En la segunda partida, el coche azul colisiona con la estela del amarillo durante el cuarto turno.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 225" width="100%">
  <rect width="560" height="225" fill="#080d19"/>
  <g font-family="monospace" text-anchor="middle" font-size="12" fill="#94a3b8">
    <text x="80" y="23">TURNO 1</text>
    <text x="210" y="23">TURNO 2</text>
    <text x="340" y="23">TURNO 3</text>
    <text x="470" y="23">TURNO 4</text>
  </g>
  <g fill="#101827" stroke="#475569">
    <rect x="20" y="35" width="120" height="120"/>
    <rect x="150" y="35" width="120" height="120"/>
    <rect x="280" y="35" width="120" height="120"/>
    <rect x="410" y="35" width="120" height="120"/>
  </g>
  <g stroke="#263449" fill="none">
    <path d="M40 35 V155 M60 35 V155 M80 35 V155 M100 35 V155 M120 35 V155 M20 55 H140 M20 75 H140 M20 95 H140 M20 115 H140 M20 135 H140"/>
    <path d="M170 35 V155 M190 35 V155 M210 35 V155 M230 35 V155 M250 35 V155 M150 55 H270 M150 75 H270 M150 95 H270 M150 115 H270 M150 135 H270"/>
    <path d="M300 35 V155 M320 35 V155 M340 35 V155 M360 35 V155 M380 35 V155 M280 55 H400 M280 75 H400 M280 95 H400 M280 115 H400 M280 135 H400"/>
    <path d="M430 35 V155 M450 35 V155 M470 35 V155 M490 35 V155 M510 35 V155 M410 55 H530 M410 75 H530 M410 95 H530 M410 115 H530 M410 135 H530"/>
  </g>
  <g fill="#facc15" opacity="0.30">
    <rect x="171" y="96" width="18" height="18"/>
    <rect x="301" y="96" width="18" height="18"/>
    <rect x="321" y="96" width="18" height="18"/>
    <rect x="451" y="96" width="18" height="18"/>
    <rect x="471" y="96" width="18" height="18"/>
  </g>
  <g fill="#facc15" stroke="#fef08a">
    <rect x="43" y="98" width="14" height="14" rx="2"/>
    <rect x="193" y="98" width="14" height="14" rx="2"/>
    <rect x="343" y="98" width="14" height="14" rx="2"/>
    <rect x="493" y="98" width="14" height="14" rx="2"/>
  </g>
  <g fill="#38bdf8" stroke="#e0f2fe">
    <rect x="43" y="138" width="14" height="14" rx="2"/>
    <rect x="193" y="138" width="14" height="14" rx="2"/>
    <rect x="323" y="118" width="14" height="14" rx="2"/>
    <rect x="453" y="98" width="14" height="14" rx="2"/>
  </g>
  <circle cx="460" cy="105" r="13" fill="none" stroke="#ef4444" stroke-width="3"/>
  <path d="M450 95 L470 115 M470 95 L450 115" stroke="#ef4444" stroke-width="2"/>
  <g font-family="monospace" font-size="11" text-anchor="middle">
    <text x="80" y="176" fill="#4ade80">A SALVO</text>
    <text x="210" y="176" fill="#4ade80">A SALVO</text>
    <text x="340" y="176" fill="#4ade80">A SALVO</text>
    <text x="470" y="176" fill="#f87171">COLISIÓN</text>
  </g>
  <rect x="150" y="191" width="260" height="25" fill="#422006" stroke="#facc15"/>
  <text x="280" y="208" font-family="monospace" font-size="14" font-weight="bold" text-anchor="middle" fill="#facc15">GANADOR: AMARILLO</text>
</svg>

En la tercera partida, los coches intercambian sus posiciones, pero no colisionan porque la duración de la estela es 0.

### Test
```input
1
3 3
1 0
1 1 1 1
```
```output
AMARILLO
```
#### Explanation
Ambos coches terminan el primer turno en la misma casilla.

### Test
```input
1
2 2
2 1
0 0 0 1
0 1 0 0
```
```output
AMARILLO
```
#### Explanation
Los coches intercambian sus posiciones, pero esta vez la estela permanece activa durante un turno adicional.

### Test
```input
1
3 3
3 1
0 0 2 0
0 1 1 0
0 2 0 0
```
```output
AZUL
```
#### Explanation
El coche azul llega a la casilla `(0, 0)` dos turnos después de que el amarillo haya pasado por ella. La estela ya ha desaparecido.

### Test
```input
1
3 3
3 2
0 0 2 0
0 1 1 0
0 2 0 0
```
```output
AMARILLO
```
#### Explanation
El coche azul llega a la casilla `(0, 0)` exactamente dos turnos después del amarillo. La estela todavía está activa.

### Test
```input
1
3 3
4 1
0 0 2 1
0 1 2 0
0 0 1 0
0 1 0 0
```
```output
AMARILLO
```
#### Explanation
El coche amarillo vuelve a visitar la casilla `(0, 0)` durante el tercer turno, renovando la duración de su estela.

El coche azul llega a dicha casilla durante el cuarto turno y colisiona.

### Test
```input
1
2 2
3 0
0 0 0 1
0 0 0 0
0 0 1 0
```
```output
AMARILLO
```
#### Explanation
El coche amarillo permanece inmóvil. Aunque el azul termina la partida en otra casilla, ya había colisionado durante el segundo turno.

### Test
```input
1
3 3
3 10
0 0 2 0
0 1 2 1
0 2 2 2
```
```output
AZUL
```
#### Explanation
Aunque la estela permanece activa durante toda la partida, el coche azul nunca visita ninguna casilla recorrida por el amarillo.
