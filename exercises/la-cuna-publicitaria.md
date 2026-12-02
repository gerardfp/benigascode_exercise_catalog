---
slug: la-cuna-publicitaria
difficulty: 4.0
tags: [arrays, strings, nested-loops, pattern-matching]
---
# La cuña publicitaria

Una emisora busca las veces que se repitió un eslogan en una transcripción. Localiza cada aparición de sus palabras seguidas, en el mismo orden. Dos apariciones pueden compartir palabras.

## Entrada

La primera línea contiene las palabras de la transcripción y la segunda las del eslogan. Ambas líneas contienen al menos una palabra. Las palabras están en minúsculas, sin signos de puntuación y separadas por un espacio.

## Salida

Imprime las posiciones iniciales en orden creciente, separadas por espacios y contando desde `1`. Si el eslogan no aparece, imprime `0`.

## Solutions

```java
import java.util.Scanner;
import java.util.StringJoiner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String[] texto = sc.nextLine().split(" ");
        String[] lema = sc.nextLine().split(" ");
        StringJoiner posiciones = new StringJoiner(" ");
        for (int i = 0; i + lema.length <= texto.length; i++) {
            int j = 0;
            while (j < lema.length && texto[i + j].equals(lema[j])) j++;
            if (j == lema.length) posiciones.add(String.valueOf(i + 1));
        }
        System.out.println(posiciones.length() == 0 ? "0" : posiciones);
    }
}
```

```python
def main():
    texto = input().split()
    lema = input().split()
    posiciones = []
    for i in range(len(texto) - len(lema) + 1):
        if texto[i:i + len(lema)] == lema:
            posiciones.append(str(i + 1))
    print(' '.join(posiciones) or '0')


if __name__ == "__main__":
    main()
```

## Tests

### Test
```input
hoy vive la radio y vive la radio
vive la radio
```
```output
2 6
```
#### Explanation
El eslogan empieza en la segunda palabra y vuelve a aparecer en la sexta.

### Test
```input
ya ya ya
ya ya
```
```output
1 2
```

### Test
```input
vive hoy la radio
vive la radio
```
```output
0
```

### Test
```input
radio
la radio
```
```output
0
```
