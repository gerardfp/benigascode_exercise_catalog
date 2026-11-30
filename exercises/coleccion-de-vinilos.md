---
slug: coleccion-de-vinilos
difficulty: 2.5
tags: [arrays, strings, loops, sequential-search, boolean, scanner]
---
# La colección de vinilos

María es una apasionada de la música y tiene una gran colección de discos de vinilo. Para llevar un control de todos sus álbumes, los tiene registrados en una aplicación.

Cada dos por tres le gusta visitar mercadillos y tiendas de discos de segunda mano en busca de nuevas joyas musicales.

Sin embargo, su colección ha crecido tanto que a veces no recuerda si ya tiene un determinado álbum.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%">
  <rect width="560" height="310" rx="8" fill="#f3e5cb"/>
  <rect x="20" y="15" width="520" height="280" rx="4" fill="none" stroke="#b09a76" stroke-width="2"/>
  <text x="280" y="48" font-family="serif" font-size="27" font-weight="bold" text-anchor="middle" fill="#543b2b" letter-spacing="3">VINYL MARKET</text>
  <text x="280" y="68" font-family="monospace" font-size="10" text-anchor="middle" fill="#987354" letter-spacing="3">SECOND HAND RECORDS</text>
  <path d="M40 80 H520" stroke="#b09a76"/>
  <circle cx="162" cy="156" r="67" fill="#262626"/>
  <circle cx="162" cy="156" r="58" fill="none" stroke="#484848"/>
  <circle cx="162" cy="156" r="49" fill="none" stroke="#484848"/>
  <circle cx="162" cy="156" r="40" fill="none" stroke="#484848"/>
  <circle cx="162" cy="156" r="31" fill="none" stroke="#484848"/>
  <circle cx="162" cy="156" r="21" fill="#c96b36"/>
  <circle cx="162" cy="156" r="3" fill="#f3e5cb"/>
  <rect x="40" y="91" width="126" height="126" rx="2" fill="#c66b36" stroke="#543b2b"/>
  <circle cx="103" cy="151" r="39" fill="#edc780"/>
  <path d="M40 184 L79 140 L109 173 L139 130 L166 163 V217 H40 Z" fill="#744b36"/>
  <text x="103" y="112" font-family="serif" font-size="11" font-weight="bold" text-anchor="middle" fill="#fff3d4">DESERT SOUNDS</text>
  <rect x="216" y="91" width="126" height="126" rx="2" fill="#243c38" stroke="#543b2b"/>
  <circle cx="279" cy="151" r="38" fill="none" stroke="#e2bb70" stroke-width="3"/>
  <circle cx="279" cy="151" r="28" fill="none" stroke="#e2bb70" stroke-width="2"/>
  <circle cx="279" cy="151" r="17" fill="#e2bb70"/>
  <path d="M228 184 L330 118 M228 118 L330 184" stroke="#f3e5cb" stroke-width="1" opacity="0.5"/>
  <text x="279" y="203" font-family="monospace" font-size="11" text-anchor="middle" fill="#f3e5cb">ANALOG DREAMS</text>
  <rect x="392" y="91" width="126" height="126" rx="2" fill="#d9b78c" stroke="#543b2b"/>
  <path d="M392 91 H434 V217 H392 Z" fill="#ad4835"/>
  <path d="M434 91 H476 V217 H434 Z" fill="#d6a64c"/>
  <path d="M476 91 H518 V217 H476 Z" fill="#4b7165"/>
  <circle cx="455" cy="151" r="39" fill="#f3e5cb"/>
  <circle cx="455" cy="151" r="30" fill="#543b2b"/>
  <circle cx="455" cy="151" r="12" fill="#d6a64c"/>
  <circle cx="455" cy="151" r="3" fill="#543b2b"/>
  <rect x="404" y="193" width="102" height="15" fill="#f3e5cb"/>
  <text x="455" y="204" font-family="monospace" font-size="10" text-anchor="middle" fill="#543b2b">GOLDEN GROOVES</text>
  <rect x="30" y="221" width="500" height="15" rx="2" fill="#79563c"/>
  <rect x="40" y="236" width="480" height="9" fill="#543b2b"/>
  <g font-family="serif" font-size="14" font-style="italic" text-anchor="middle" fill="#79563c">
    <text x="103" y="265">Rock</text>
    <text x="279" y="265">Progressive</text>
    <text x="455" y="265">Classics</text>
  </g>
  <text x="280" y="284" font-family="monospace" font-size="10" text-anchor="middle" fill="#987354">33 RPM · 45 RPM · GOOD MUSIC</text>
</svg>

Por eso, antes de comprar un disco, consulta su aplicación para comprobar si ya forma parte de su colección.

Escribe un programa que, dada la lista de álbumes que tiene María y el título del álbum que desea comprar, determine si ya lo tiene.

Por ejemplo, María tiene registrados los siguientes discos:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 330" width="100%">
  <rect width="560" height="330" rx="8" fill="#eee2cc"/>
  <rect x="25" y="20" width="510" height="290" rx="5" fill="#fffaf0" stroke="#c9b394"/>
  <rect x="25" y="20" width="510" height="40" rx="5" fill="#4b7165"/>
  <circle cx="47" cy="40" r="11" fill="#263d36"/>
  <circle cx="47" cy="40" r="4" fill="#e2bb70"/>
  <text x="68" y="46" font-family="sans-serif" font-size="17" font-weight="bold" fill="#fffaf0">Mi colección</text>
  <text x="515" y="45" font-family="sans-serif" font-size="12" text-anchor="end" fill="#dce8df">4 álbumes</text>
  <rect x="40" y="74" width="480" height="35" rx="3" fill="#f1e7d6"/>
  <rect x="40" y="114" width="480" height="35" rx="3" fill="#dce8d5" stroke="#4b7165" stroke-width="2"/>
  <rect x="40" y="154" width="480" height="35" rx="3" fill="#f1e7d6"/>
  <rect x="40" y="194" width="480" height="35" rx="3" fill="#f1e7d6"/>
  <g fill="#543b2b">
    <circle cx="59" cy="91" r="12"/>
    <circle cx="59" cy="131" r="12"/>
    <circle cx="59" cy="171" r="12"/>
    <circle cx="59" cy="211" r="12"/>
  </g>
  <g fill="#d6a64c">
    <circle cx="59" cy="91" r="4"/>
    <circle cx="59" cy="131" r="4"/>
    <circle cx="59" cy="171" r="4"/>
    <circle cx="59" cy="211" r="4"/>
  </g>
  <g font-family="sans-serif" font-size="15" fill="#543b2b">
    <text x="82" y="97">Pink Floyd - Dark Side Of The Moon</text>
    <text x="82" y="137" font-weight="bold">Pink Floyd - The Wall</text>
    <text x="82" y="177">Led Zeppelin IV</text>
    <text x="82" y="217">Cream - Fresh Cream</text>
  </g>
  <circle cx="500" cy="131" r="11" fill="#4b7165"/>
  <path d="M494 131 L498 135 L506 127" fill="none" stroke="#ffffff" stroke-width="2.5"/>
  <rect x="40" y="246" width="350" height="35" rx="4" fill="#ffffff" stroke="#b09a76"/>
  <circle cx="57" cy="262" r="6" fill="none" stroke="#987354" stroke-width="2"/>
  <path d="M62 267 L67 272" stroke="#987354" stroke-width="2"/>
  <text x="78" y="269" font-family="sans-serif" font-size="14" fill="#543b2b">Pink Floyd - The Wall</text>
  <rect x="400" y="246" width="120" height="35" rx="4" fill="#4b7165"/>
  <text x="460" y="269" font-family="monospace" font-size="18" font-weight="bold" text-anchor="middle" fill="#ffffff">true</text>
  <text x="280" y="299" font-family="sans-serif" font-size="12" text-anchor="middle" fill="#4b7165">Este álbum ya está en tu colección.</text>
</svg>

Si intenta comprar `Pink Floyd - The Wall`, la aplicación devolverá `true`, puesto que ya tiene ese álbum.

La comparación de los títulos debe ser exacta, distinguiendo entre mayúsculas y minúsculas.

<details>
<summary>🤫 Consejo</summary>

Almacena los títulos de los álbumes en un array de cadenas de caracteres y recórrelo buscando el título deseado.

Puedes utilizar una variable booleana para indicar si has encontrado el álbum.

Ten en cuenta que los títulos pueden contener espacios. En Java, utiliza `nextLine()` en lugar de `next()` para leerlos completos.

Recuerda también utilizar `equals()` para comparar el contenido de dos cadenas.

</details>

## Entrada

La primera línea contiene un número entero $N$, que indica la cantidad de discos que tiene María en su colección.

A continuación vienen $N$ líneas, cada una con el título de un álbum de su colección.

La última línea contiene el título del álbum que María desea comprar.

## Salida

Imprime `true` si el álbum ya está en la colección de María o `false` en caso contrario.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        sc.nextLine();

        String[] discos = new String[n];

        for (int i = 0; i < n; i++) {
            discos[i] = sc.nextLine();
        }

        String titulo = sc.nextLine();

        boolean encontrado = false;

        for (int i = 0; i < n; i++) {
            if (discos[i].equals(titulo)) {
                encontrado = true;
                break;
            }
        }

        System.out.println(encontrado);
    }
}
```

```python
n = int(input())

discos = []

for i in range(n):
    discos.append(input())

titulo = input()

encontrado = False

for i in range(n):
    if discos[i] == titulo:
        encontrado = True
        break

print(str(encontrado).lower())
```

## Tests

### Test
```input
3
Beatles - Sgt Peppers Lonely Hearts Club Band
Beatles - Hey Jude
Metallica - Master of puppets
David Bowie - Ziggy Stardust
```
```output
false
```
#### Explanation
El álbum `David Bowie - Ziggy Stardust` no está en la colección de María. Puede comprarlo.

### Test
```input
2
Nirvana - Nevermind
Nirvana - Bleach
Nirvana - In Utero
```
```output
false
```
#### Explanation
Aunque María tiene dos álbumes de Nirvana, todavía no tiene `In Utero`.

### Test
```input
4
Pink Floyd - Dark Side Of The Moon
Pink Floyd - The Wall
Led Zeppelin IV
Cream - Fresh Cream
Pink Floyd - The Wall
```
```output
true
```
#### Explanation
María ya tiene el álbum `Pink Floyd - The Wall`.

### Test
```input
4
Radiohead - OK Computer
Radiohead - Kid A
Radiohead - The Bends
Radiohead - In Rainbows
Radiohead - OK Computer
```
```output
true
```

### Test
```input
4
The Clash - London Calling
Ramones - Rocket to Russia
Sex Pistols - Never Mind the Bollocks
The Strokes - Is This It
The Strokes - Is This It
```
```output
true
```

### Test
```input
3
Kings of Leon - Youth and Young Manhood
Kings of Leon - Aha Shake Heartbreak
Kings of Leon - Because of the Times
Kings of Leon
```
```output
false
```
#### Explanation
No basta con que coincida una parte del título. La coincidencia debe ser completa.

### Test
```input
2
AC/DC - Back in Black
AC/DC - Highway to Hell
AC/DC - BACK IN BLACK
```
```output
false
```
#### Explanation
La comparación distingue entre mayúsculas y minúsculas.

### Test
```input
1
Queen - A Night at the Opera
Queen - A Night at the Opera
```
```output
true
```

### Test
```input
0
Fleetwood Mac - Rumours
```
```output
false
```
#### Explanation
María todavía no tiene ningún disco en su colección.
