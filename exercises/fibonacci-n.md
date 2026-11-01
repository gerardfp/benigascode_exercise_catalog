---
slug: fibonacci-n
difficulty: 7.0
tags: [loops, for-loop, math]
---
# Fibonacci: termino N

Escriu un algoritme que trobi el nombre en la posició N de la Successió de Fibonacci.

$0,1,1,2,3,5,8,13,21,34,55,89,...$

## Input
Un número entero `N`.

## OUtput
El número de la successió de Fibonacci que ocupa la posició $N$

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    if (!sc.hasNextInt()) return;
    int n = sc.nextInt();
    if (n < 0) {
        IO.println("ERROR");
    } else if (n == 0) {
        IO.println(0);
    } else if (n == 1) {
        IO.println(1);
    } else {
        int a = 0;
        int b = 1;
        for (int i = 2; i <= n; i++) {
            int c = a + b;
            a = b;
            b = c;
        }
        IO.println(b);
    }
}
```

## Tests

### Test
```input
0
```
```output
0
```

### Test
```input
1
```
```output
1
```

### Test
```input
2
```
```output
1
```

### Test
```input
3
```
```output
2
```

### Test
```input
4
```
```output
3
```

### Test
```input
5
```
```output
5
```

### Test
```input
6
```
```output
8
```

### Test
```input
15
```
```output
610
```
