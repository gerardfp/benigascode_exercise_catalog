---
slug: successio-de-fibonacci
difficulty: 7.0
tags: [recursion, math]
---
# Fibonacci: recursive

La sucesión de **Fibonacci** es una secuencia de números donde cada término se obtiene sumando los dos anteriores:
- $F(0) = 0$
- $F(1) = 1$
- $F(N) = F(N-1) + F(N-2)$ para $N >= 2$

Escribe un programa **RECURSIVO** en Java que lea un número entero `N` desde la entrada estándar y calcule el valor de $F(N)$.

- Si $N < 0$, el programa debe imprimir: `ERROR`
- Si $N >= 0$, el programa debe imprimir el número $F(N)$ correspondiente.

## Input

Un nombre $N$

## Output

El valor de $F(N)$ o la palabra `ERROR` en una única línea.

## Solutions

```java
int fib(int n) {
    if (n <= 0) return 0;
    if (n == 1) return 1;
    return fib(n - 1) + fib(n - 2);
}

void main() {
    Scanner sc = new Scanner(System.in);
    if (!sc.hasNextInt()) return;
    int n = sc.nextInt();
    if (n < 0) IO.println("ERROR");
    else IO.println(fib(n));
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
-3
```
```output
ERROR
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
7
```
```output
13
```

### Test
```input
8
```
```output
21
```

### Test
```input
15
```
```output
610
```

### Test private
```input
25
```
```output
75025
```
