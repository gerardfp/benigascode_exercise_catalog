---
slug: hacker-control-de-acceso
difficulty: 3.0
tags: [conditionals, nested-conditionals, strings, logical-operators, scanner]
---
# Hacker: acceso al laboratorio

En un videojuego de infiltración, nuestro protagonista, el Hacker™, consigue una tarjeta de acceso a un laboratorio secreto.

Su objetivo es utilizar un terminal informático para desactivar alguno de los sistemas de seguridad del laboratorio.

Sin embargo, no todas las tarjetas tienen los mismos permisos. Cada tarjeta tiene asignado un nivel de acceso que determina qué operaciones puede realizar su propietario.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 310" width="100%">
  <rect width="560" height="310" rx="8" fill="#17212b"/>
  <rect x="12" y="12" width="536" height="286" rx="4" fill="#202e3b" stroke="#64748b" stroke-width="2"/>
  <path d="M25 25 H535 M25 285 H535" stroke="#475569" stroke-width="2"/>
  <circle cx="23" cy="23" r="4" fill="#94a3b8"/>
  <circle cx="537" cy="23" r="4" fill="#94a3b8"/>
  <circle cx="23" cy="287" r="4" fill="#94a3b8"/>
  <circle cx="537" cy="287" r="4" fill="#94a3b8"/>
  <rect x="32" y="35" width="330" height="180" rx="6" fill="#080f16" stroke="#64748b" stroke-width="3"/>
  <rect x="42" y="45" width="310" height="160" fill="#10251f"/>
  <g font-family="monospace" fill="#86efac">
    <text x="55" y="67" font-size="12">LABORATORY SECURITY SYSTEM</text>
    <path d="M55 77 H338" stroke="#166534"/>
    <text x="55" y="99" font-size="12">ACCESS CARD DETECTED</text>
    <text x="55" y="121" font-size="12">SECURITY LEVEL: 2</text>
    <text x="55" y="151" font-size="13">AWAITING COMMAND...</text>
    <text x="55" y="180" font-size="15">&gt;</text>
    <rect x="73" y="167" width="9" height="15" fill="#86efac"/>
  </g>
  <rect x="382" y="35" width="145" height="180" rx="5" fill="#334155" stroke="#64748b"/>
  <g font-family="monospace" text-anchor="middle">
    <text x="454" y="54" font-size="11" fill="#cbd5e1">SECURITY STATUS</text>
    <rect x="394" y="65" width="121" height="38" rx="3" fill="#1e293b"/>
    <circle cx="408" cy="84" r="5" fill="#4ade80"/>
    <text x="462" y="88" font-size="11" fill="#e2e8f0">DOOR LOCK</text>
    <rect x="394" y="111" width="121" height="38" rx="3" fill="#1e293b"/>
    <circle cx="408" cy="130" r="5" fill="#4ade80"/>
    <text x="462" y="134" font-size="11" fill="#e2e8f0">ALARMS</text>
    <rect x="394" y="157" width="121" height="38" rx="3" fill="#1e293b"/>
    <circle cx="408" cy="176" r="5" fill="#4ade80"/>
    <text x="462" y="180" font-size="11" fill="#e2e8f0">CAMERAS</text>
  </g>
  <rect x="32" y="230" width="330" height="45" rx="4" fill="#111827" stroke="#475569"/>
  <g fill="#64748b">
    <path d="M42 238 H352 V246 H42 Z M42 251 H352 V259 H42 Z M42 264 H352 V269 H42 Z"/>
  </g>
  <rect x="390" y="230" width="130" height="45" rx="4" fill="#0f172a" stroke="#64748b"/>
  <rect x="400" y="239" width="110" height="8" rx="2" fill="#020617"/>
  <rect x="420" y="242" width="70" height="45" rx="4" fill="#2563eb" stroke="#93c5fd"/>
  <rect x="428" y="250" width="15" height="12" rx="2" fill="#fde68a"/>
  <text x="465" y="264" font-family="monospace" font-size="18" font-weight="bold" text-anchor="middle" fill="#ffffff">02</text>
  <text x="455" y="279" font-family="monospace" font-size="8" text-anchor="middle" fill="#bfdbfe">ACCESS CARD</text>
</svg>

El terminal funciona de la siguiente manera:

En primer lugar, comprueba el nivel de acceso de la tarjeta introducida. Si el nivel es `0`, deniega el acceso al sistema.

En caso contrario, permite introducir un comando.

## Comandos disponibles

### Desbloquear una puerta

`disable door lock`

Este comando requiere un nivel de acceso igual o superior a `2`.

Si el nivel es suficiente, el sistema solicita el número de la puerta que se desea desbloquear.

- Las puertas de la 1 a la 9 requieren un nivel de acceso igual o superior a `2`.
- Las puertas a partir de la 10 requieren un nivel de acceso igual o superior a `3`.

### Desactivar las alarmas

`disable alarms`

Este comando puede ejecutarse con cualquier nivel de acceso superior a `0`.

Sin embargo, el sistema solicita una contraseña adicional: `qwerty`.

### Desactivar la videovigilancia

`disable video surveillance`

Este comando requiere un nivel de acceso igual o superior a `3`.

Si el nivel es suficiente, el sistema solicita una contraseña adicional: `dvorak`.

## Niveles de acceso

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 165" width="100%">
  <rect width="560" height="165" rx="6" fill="#e2e8f0"/>
  <rect x="15" y="15" width="125" height="135" rx="8" fill="#475569" stroke="#334155" stroke-width="2"/>
  <rect x="150" y="15" width="125" height="135" rx="8" fill="#15803d" stroke="#14532d" stroke-width="2"/>
  <rect x="285" y="15" width="125" height="135" rx="8" fill="#1d4ed8" stroke="#1e3a8a" stroke-width="2"/>
  <rect x="420" y="15" width="125" height="135" rx="8" fill="#b45309" stroke="#78350f" stroke-width="2"/>
  <g fill="#0f172a">
    <rect x="60" y="23" width="35" height="7" rx="3"/>
    <rect x="195" y="23" width="35" height="7" rx="3"/>
    <rect x="330" y="23" width="35" height="7" rx="3"/>
    <rect x="465" y="23" width="35" height="7" rx="3"/>
  </g>
  <g fill="#fde68a" stroke="#a16207">
    <rect x="25" y="43" width="25" height="20" rx="3"/>
    <rect x="160" y="43" width="25" height="20" rx="3"/>
    <rect x="295" y="43" width="25" height="20" rx="3"/>
    <rect x="430" y="43" width="25" height="20" rx="3"/>
  </g>
  <g font-family="monospace" text-anchor="middle" fill="#ffffff">
    <g font-size="11">
      <text x="92" y="57">LEVEL</text>
      <text x="227" y="57">LEVEL</text>
      <text x="362" y="57">LEVEL</text>
      <text x="497" y="57">LEVEL</text>
    </g>
    <g font-size="48" font-weight="bold">
      <text x="77" y="111">0</text>
      <text x="212" y="111">1</text>
      <text x="347" y="111">2</text>
      <text x="482" y="111">3</text>
    </g>
    <g font-size="10">
      <text x="77" y="135">NO ACCESS</text>
      <text x="212" y="135">BASIC ACCESS</text>
      <text x="347" y="135">EXTENDED ACCESS</text>
      <text x="482" y="135">FULL ACCESS</text>
    </g>
  </g>
</svg>

La siguiente tabla resume los permisos de cada nivel:

| Operación | Nivel 0 | Nivel 1 | Nivel 2 | Nivel 3 o superior |
|---|:---:|:---:|:---:|:---:|
| Acceder al terminal | ❌ | ✅ | ✅ | ✅ |
| Desactivar alarmas | ❌ | 🔑 | 🔑 | 🔑 |
| Desbloquear puertas 1-9 | ❌ | ❌ | ✅ | ✅ |
| Desbloquear puertas 10 o superiores | ❌ | ❌ | ❌ | ✅ |
| Desactivar videovigilancia | ❌ | ❌ | ❌ | 🔑 |

🔑 La operación requiere, además, una contraseña correcta.

Escribe un programa que simule el funcionamiento del terminal de seguridad y determine si la operación solicitada está permitida.

Si el comando introducido no existe, el terminal mostrará el mensaje `command not found`.

<details>
<summary>🤫 Consejo</summary>

No todos los datos de entrada están presentes en todos los casos.

Por ejemplo, si el nivel de acceso es `0`, no debes intentar leer ningún comando.

Del mismo modo, si el nivel de acceso no permite ejecutar un comando, no debes intentar leer su contraseña o el número de puerta.

En Java, después de leer un número con `nextInt()`, puedes utilizar `nextLine()` para consumir el salto de línea pendiente antes de leer el comando completo.

</details>

## Entrada

La primera línea contiene un número entero no negativo que representa el nivel de acceso de la tarjeta.

Si el nivel es superior a `0`, la segunda línea contiene el comando introducido.

Dependiendo del comando y del nivel de acceso, puede existir una tercera línea:

- Si el comando es `disable door lock` y el nivel es igual o superior a `2`, contiene un número entero positivo que indica el número de puerta.
- Si el comando es `disable alarms`, contiene la contraseña introducida.
- Si el comando es `disable video surveillance` y el nivel es igual o superior a `3`, contiene la contraseña introducida.

Los comandos y las contraseñas distinguen entre mayúsculas y minúsculas.

## Salida

Imprime uno de los siguientes mensajes:

- `ok`: si la operación está permitida.
- `access denied`: si el nivel de acceso es insuficiente o la contraseña es incorrecta.
- `command not found`: si el usuario tiene acceso al terminal, pero el comando introducido no existe.

## Solutions

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int nivel = sc.nextInt();
        sc.nextLine();

        if (nivel == 0) {
            System.out.println("access denied");
        } else {
            String comando = sc.nextLine();

            if (comando.equals("disable door lock")) {
                if (nivel >= 2) {
                    int puerta = sc.nextInt();

                    if (puerta <= 9 || nivel >= 3) {
                        System.out.println("ok");
                    } else {
                        System.out.println("access denied");
                    }
                } else {
                    System.out.println("access denied");
                }
            } else if (comando.equals("disable alarms")) {
                String password = sc.next();

                if (password.equals("qwerty")) {
                    System.out.println("ok");
                } else {
                    System.out.println("access denied");
                }
            } else if (comando.equals("disable video surveillance")) {
                if (nivel >= 3) {
                    String password = sc.next();

                    if (password.equals("dvorak")) {
                        System.out.println("ok");
                    } else {
                        System.out.println("access denied");
                    }
                } else {
                    System.out.println("access denied");
                }
            } else {
                System.out.println("command not found");
            }
        }
    }
}
```

```python
nivel = int(input())

if nivel == 0:
    print("access denied")
else:
    comando = input()

    if comando == "disable door lock":
        if nivel >= 2:
            puerta = int(input())

            if puerta <= 9 or nivel >= 3:
                print("ok")
            else:
                print("access denied")
        else:
            print("access denied")

    elif comando == "disable alarms":
        password = input()

        if password == "qwerty":
            print("ok")
        else:
            print("access denied")

    elif comando == "disable video surveillance":
        if nivel >= 3:
            password = input()

            if password == "dvorak":
                print("ok")
            else:
                print("access denied")
        else:
            print("access denied")

    else:
        print("command not found")
```

## Tests

### Test
```input
0
```
```output
access denied
```
#### Explanation
Una tarjeta de nivel 0 no permite acceder al terminal.

### Test
```input
1
disable door lock
```
```output
access denied
```
#### Explanation
El nivel 1 no permite ejecutar el comando. Por tanto, el sistema no solicita el número de puerta.

### Test
```input
2
disable door lock
10
```
```output
access denied
```
#### Explanation
El nivel 2 solo permite desbloquear las puertas de la 1 a la 9.

### Test
```input
2
disable door lock
9
```
```output
ok
```
#### Explanation
La puerta 9 puede desbloquearse con una tarjeta de nivel 2.

### Test
```input
3
disable door lock
10
```
```output
ok
```

### Test
```input
3
disable door lock
7
```
```output
ok
```

### Test
```input
1
disable alarms
qwerty
```
```output
ok
```
#### Explanation
El nivel de acceso es suficiente y la contraseña es correcta.

### Test
```input
2
disable alarms
zxcvbn
```
```output
access denied
```
#### Explanation
Aunque el nivel de acceso es suficiente, la contraseña es incorrecta.

### Test
```input
1
disable video surveillance
```
```output
access denied
```

### Test
```input
2
disable video surveillance
```
```output
access denied
```

### Test
```input
3
disable video surveillance
dvorak
```
```output
ok
```
#### Explanation
El nivel de acceso es suficiente y la contraseña es correcta.

### Test
```input
3
disable video surveillance
qwerty
```
```output
access denied
```
#### Explanation
La contraseña introducida corresponde al comando de las alarmas, no al de videovigilancia.

### Test
```input
1
disable communications
```
```output
command not found
```

### Test
```input
2
disable communications
```
```output
command not found
```

### Test
```input
3
disable communications
```
```output
command not found
```

### Test
```input
5
disable door lock
100
```
```output
ok
```
#### Explanation
Los niveles superiores a 3 también permiten desbloquear cualquier puerta.

### Test
```input
3
disable alarms
QWERTY
```
```output
access denied
```
#### Explanation
Las contraseñas distinguen entre mayúsculas y minúsculas.

### Test
```input
3
DISABLE ALARMS
```
```output
command not found
```
