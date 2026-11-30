---
slug: cub-de-rubik
difficulty: 2.0
tags: [operators, arithmetic, math]
---
# Cub de Rubik

El cub de Rubik stàndard (de tamany 3) consisteix en 26 "cubies" o "cubelets" (a la part interior no hi ha cap cubelet).

![image](assets/cub-de-rubik-img0.png)

Hi ha moltes altres variants del cub, amb tamanys i formes diferents.

## Input

La entrada consisteix en un nombre $T$ indicant el tamany del cub.

## Output

S'imprimirà el nombre de "cubelets" que té el cub.

## Solutions

```java
void main() {
    Scanner sc = new Scanner(System.in);
    double n = sc.nextDouble();
    double ans = 6 * n * n - 12 * n + 8;
    IO.println("%.0f".formatted(ans));
}
```

## Tests

### Test
```input
3
```
```output
26
```

### Test
```input
3
```
```output
26
```

### Test
```input
4
```
```output
56
```

### Test
```input
5
```
```output
98
```

### Test
```input
6
```
```output
152
```

### Test
```input
10
```
```output
488
```

### Test
```input
1000
```
```output
5988008
```

### Test
```input
1000000
```
```output
5999988000008
```
