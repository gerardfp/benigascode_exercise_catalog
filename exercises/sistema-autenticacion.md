---
slug: sistema-autenticacion
difficulty: 3.0
tags: [arrays, strings, loops, conditionals, sequential-search, scanner]
---
# Sistema de autenticación

Una aplicación informática necesita implementar un sistema de autenticación que permita identificar a sus usuarios.

El sistema dispone de una base de datos con los nombres de usuario registrados y sus correspondientes contraseñas.

Esta información se almacena en dos listas. Cada nombre de usuario ocupa la misma posición que su contraseña en la otra lista.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%">
  <rect width="560" height="310" rx="8" fill="#0d1117"/>
  <rect x="15" y="15" width="530" height="280" rx="6" fill="#161b22" stroke="#30363d"/>
  <rect x="15" y="15" width="530" height="32" rx="6" fill="#21262d"/>
  <circle cx="32" cy="31" r="5" fill="#f85149"/>
  <circle cx="49" cy="31" r="5" fill="#d29922"/>
  <circle cx="66" cy="31" r="5" fill="#3fb950"/>
  <text x="280" y="35" font-family="monospace" font-size="12" text-anchor="middle" fill="#8b949e">authentication.db</text>
  <g font-family="monospace">
    <text x="35" y="72" font-size="13" fill="#7ee787">BASE DE DATOS DE USUARIOS</text>
    <text x="35" y="109" font-size="13" fill="#8b949e">Índice</text>
    <text x="35" y="153" font-size="13" fill="#79c0ff">Usuario</text>
    <text x="35" y="211" font-size="13" fill="#d2a8ff">Password</text>
    <g font-size="12" text-anchor="middle" fill="#8b949e">
      <text x="170" y="109">0</text>
      <text x="270" y="109">1</text>
      <text x="370" y="109">2</text>
      <text x="470" y="109">3</text>
    </g>
    <g fill="#0d1117" stroke="#30363d">
      <rect x="123" y="125" width="94" height="42" rx="3"/>
      <rect x="223" y="125" width="94" height="42" rx="3"/>
      <rect x="323" y="125" width="94" height="42" rx="3"/>
      <rect x="423" y="125" width="94" height="42" rx="3"/>
      <rect x="123" y="183" width="94" height="42" rx="3"/>
      <rect x="223" y="183" width="94" height="42" rx="3"/>
      <rect x="323" y="183" width="94" height="42" rx="3"/>
      <rect x="423" y="183" width="94" height="42" rx="3"/>
    </g>
    <rect x="323" y="125" width="94" height="42" rx="3" fill="#122d42" stroke="#58a6ff" stroke-width="2"/>
    <rect x="323" y="183" width="94" height="42" rx="3" fill="#261b38" stroke="#d2a8ff" stroke-width="2"/>
    <g font-size="17" text-anchor="middle" fill="#79c0ff">
      <text x="170" y="152">admin</text>
      <text x="270" y="152">root</text>
      <text x="370" y="152">super</text>
      <text x="470" y="152">god</text>
    </g>
    <g font-size="17" text-anchor="middle" fill="#d2a8ff">
      <text x="170" y="210">12345</text>
      <text x="270" y="210">toor</text>
      <text x="370" y="210">qwert</text>
      <text x="470" y="210">abc</text>
    </g>
    <path d="M370 167 V182 M365 176 L370 182 L375 176" stroke="#7ee787" stroke-width="2" fill="none"/>
    <rect x="35" y="247" width="482" height="30" rx="3" fill="#0d1117"/>
    <text x="48" y="266" font-size="12" fill="#7ee787">El usuario y su contraseña comparten índice.</text>
  </g>
</svg>

Cuando una persona quiere acceder a la aplicación, introduce sus credenciales: un nombre de usuario y una contraseña.

El sistema debe comprobar estas credenciales y devolver uno de los siguientes mensajes:

- `usuario inexistente`: si el nombre de usuario no está registrado.
- `password incorrecto`: si el usuario está registrado, pero la contraseña no coincide con la suya.
- `ok`: si tanto el nombre de usuario como la contraseña son correctos.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 225" width="100%">
  <rect width="560" height="225" rx="8" fill="#0d1117"/>
  <g font-family="monospace">
    <text x="20" y="26" font-size="12" fill="#8b949e">AUTHENTICATION SERVICE / LOGIN ATTEMPTS</text>
    <path d="M20 39 H540" stroke="#30363d"/>
    <rect x="20" y="52" width="520" height="43" rx="4" fill="#161b22"/>
    <rect x="20" y="52" width="4" height="43" fill="#3fb950"/>
    <text x="35" y="78" font-size="13" fill="#8b949e">01</text>
    <text x="70" y="78" font-size="14" fill="#79c0ff">super</text>
    <text x="180" y="78" font-size="14" fill="#d2a8ff">qwert</text>
    <text x="300" y="78" font-size="16" fill="#8b949e">→</text>
    <rect x="330" y="61" width="195" height="25" rx="4" fill="#122b1c"/>
    <text x="427" y="78" font-size="13" text-anchor="middle" fill="#7ee787">ok</text>
    <rect x="20" y="105" width="520" height="43" rx="4" fill="#161b22"/>
    <rect x="20" y="105" width="4" height="43" fill="#d29922"/>
    <text x="35" y="131" font-size="13" fill="#8b949e">02</text>
    <text x="70" y="131" font-size="14" fill="#79c0ff">super</text>
    <text x="180" y="131" font-size="14" fill="#d2a8ff">12345</text>
    <text x="300" y="131" font-size="16" fill="#8b949e">→</text>
    <rect x="330" y="114" width="195" height="25" rx="4" fill="#332509"/>
    <text x="427" y="131" font-size="13" text-anchor="middle" fill="#e3b341">password incorrecto</text>
    <rect x="20" y="158" width="520" height="43" rx="4" fill="#161b22"/>
    <rect x="20" y="158" width="4" height="43" fill="#f85149"/>
    <text x="35" y="184" font-size="13" fill="#8b949e">03</text>
    <text x="70" y="184" font-size="14" fill="#79c0ff">student</text>
    <text x="180" y="184" font-size="14" fill="#d2a8ff">mypassword</text>
    <text x="300" y="184" font-size="16" fill="#8b949e">→</text>
    <rect x="330" y="167" width="195" height="25" rx="4" fill="#351619"/>
    <text x="427" y="184" font-size="13" text-anchor="middle" fill="#ff7b72">usuario inexistente</text>
  </g>
</svg>

Escribe un programa que simule el funcionamiento de este sistema de autenticación.

Los nombres de usuario y las contraseñas distinguen entre mayúsculas y minúsculas.

<details>
<summary>🤫 Consejo</summary>

Utiliza dos arrays de cadenas de caracteres: uno para los nombres de usuario y otro para las contraseñas.

Primero, busca el nombre de usuario en el array de usuarios.

Si lo encuentras, utiliza su posición para acceder a la contraseña correspondiente en el otro array.

En Java, recuerda que para comparar el contenido de dos cadenas debes utilizar el método `equals()`.

</details>

## Entrada

El primer número entero $N$ indica la cantidad de usuarios registrados en la base de datos.

A continuación vienen:

- Los $N$ nombres de usuario registrados.
- Las $N$ contraseñas correspondientes, en el mismo orden.

Por último, vienen dos palabras que representan el nombre de usuario y la contraseña introducidos por la persona que intenta acceder al sistema.

Todos los nombres de usuario registrados son diferentes.

Los nombres de usuario y las contraseñas pueden contener letras, números y símbolos, pero no espacios.

## Salida

Imprime uno de los siguientes mensajes, según el resultado de la autenticación:

- `usuario inexistente`
- `password incorrecto`
- `ok`

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        String[] usuarios = new String[n];
        String[] passwords = new String[n];

        for (int i = 0; i < n; i++) {
            usuarios[i] = sc.next();
        }

        for (int i = 0; i < n; i++) {
            passwords[i] = sc.next();
        }

        String usuario = sc.next();
        String password = sc.next();

        int posicion = -1;

        for (int i = 0; i < n; i++) {
            if (usuarios[i].equals(usuario)) {
                posicion = i;
                break;
            }
        }

        if (posicion == -1) {
            System.out.println("usuario inexistente");
        } else if (passwords[posicion].equals(password)) {
            System.out.println("ok");
        } else {
            System.out.println("password incorrecto");
        }
    }
}
```

```python
import sys

datos = sys.stdin.read().split()

n = int(datos[0])

usuarios = datos[1:n + 1]
passwords = datos[n + 1:2 * n + 1]

usuario = datos[2 * n + 1]
password = datos[2 * n + 2]

posicion = -1

for i in range(n):
    if usuarios[i] == usuario:
        posicion = i
        break

if posicion == -1:
    print("usuario inexistente")
elif passwords[posicion] == password:
    print("ok")
else:
    print("password incorrecto")
```

## Tests

### Test
```input
4
admin root super god
12345 toor qwert abc
super
qwert
```
```output
ok
```
#### Explanation
El usuario `super` se encuentra en la posición 2 del array de usuarios.

La contraseña almacenada en la posición 2 del array de contraseñas es `qwert`, que coincide con la introducida.

### Test
```input
4
admin root super god
12345 toor qwert abc
super
$6#%&
```
```output
password incorrecto
```

### Test
```input
4
admin root super god
12345 toor qwert abc
student
mypassword
```
```output
usuario inexistente
```

### Test
```input
5
nicole ada maria anna henrietta
halley fcp comet astr cepheid
nicole
123456
```
```output
password incorrecto
```

### Test
```input
5
nicole ada maria anna henrietta
halley fcp comet astr cepheid
henrietta
cepheid
```
```output
ok
```

### Test
```input
5
nicole ada maria anna henrietta
halley fcp comet astr cepheid
john
astr
```
```output
usuario inexistente
```

### Test
```input
4
admin root super god
12345 toor qwert abc
super
12345
```
```output
password incorrecto
```
#### Explanation
Aunque la contraseña `12345` existe en la base de datos, pertenece al usuario `admin`, no al usuario `super`.

### Test
```input
3
admin student teacher
Admin123 Student123 Teacher123
admin
admin123
```
```output
password incorrecto
```
#### Explanation
Las contraseñas distinguen entre mayúsculas y minúsculas.

### Test
```input
3
admin student teacher
12345 abcde qwert
Admin
12345
```
```output
usuario inexistente
```

### Test
```input
1
admin
$6#%&
admin
$6#%&
```
```output
ok
```

### Test
```input
0
admin
12345
```
```output
usuario inexistente
```
