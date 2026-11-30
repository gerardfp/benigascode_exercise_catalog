---
slug: frase-en-la-transcripcion
difficulty: 4.0
tags: [arrays, strings, loops, nested-loops, busqueda]
---
# Una frase en la transcripción

<svg xmlns="http://www.w3.org/2000/svg"  viewBox="0 0 1100 400" role="img" aria-labelledby="title desc">
<title id="title">Una frase en la transcripción</title>
<desc id="desc">La transcripción dice: hoy vamos a hablar sobre el futuro del cine. La frase sobre el futuro aparece en las posiciones 4, 5 y 6. La primera posición es 4.</desc>
<style>text{font-family:Arial,Helvetica,sans-serif}.heading{font-size:26px;font-weight:700;fill:#243650}.label{font-size:13px;font-weight:700;letter-spacing:1.5px;fill:#62748c}.word{font-size:20px;fill:#243650}.index{font-size:15px;fill:#62748c;font-family:monospace}</style>
<!-- Transparent canvas; all shapes are flat vector elements. -->
<rect x="34" y="25" width="22" height="36" rx="11" fill="#0e9488"/>
<path d="M27 48v3a18 18 0 0 0 36 0v-3M45 69v13m-12 0h24" fill="none" stroke="#0e9488" stroke-width="4" stroke-linecap="round"/>
<text x="82" y="51" class="heading">Una frase en la transcripción</text>
<text x="82" y="77" font-size="15" fill="#62748c">Las mismas palabras, en el mismo orden y sin interrupciones.</text>
<text x="38" y="124" class="label">TRANSCRIPCIÓN</text>

<rect x="38" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="90" y="181" text-anchor="middle" class="word">hoy</text>
<text x="90" y="225" text-anchor="middle" class="index">0</text>
<rect x="152" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="204" y="181" text-anchor="middle" class="word">vamos</text>
<text x="204" y="225" text-anchor="middle" class="index">1</text>
<rect x="266" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="318" y="181" text-anchor="middle" class="word">a</text>
<text x="318" y="225" text-anchor="middle" class="index">2</text>
<rect x="380" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="432" y="181" text-anchor="middle" class="word">hablar</text>
<text x="432" y="225" text-anchor="middle" class="index">3</text>
<rect x="494" y="145" width="104" height="57" rx="9" fill="#ccf4e8"/>
<text x="546" y="181" text-anchor="middle" class="word">sobre</text>
<text x="546" y="225" text-anchor="middle" class="index">4</text>
<rect x="608" y="145" width="104" height="57" rx="9" fill="#ccf4e8"/>
<text x="660" y="181" text-anchor="middle" class="word">el</text>
<text x="660" y="225" text-anchor="middle" class="index">5</text>
<rect x="722" y="145" width="104" height="57" rx="9" fill="#ccf4e8"/>
<text x="774" y="181" text-anchor="middle" class="word">futuro</text>
<text x="774" y="225" text-anchor="middle" class="index">6</text>
<rect x="836" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="888" y="181" text-anchor="middle" class="word">del</text>
<text x="888" y="225" text-anchor="middle" class="index">7</text>
<rect x="950" y="145" width="104" height="57" rx="9" fill="#edf1f6"/>
<text x="1002" y="181" text-anchor="middle" class="word">cine</text>
<text x="1002" y="225" text-anchor="middle" class="index">8</text>
<path d="M494 137v-9h332v9" fill="none" stroke="#0e9488" stroke-width="3"/>
<path d="M546 241v28M660 241v28M774 241v28" stroke="#0e9488" stroke-width="2" stroke-dasharray="4 5"/>
<text x="38" y="304" class="label">FRASE BUSCADA</text>
<rect x="494" y="279" width="104" height="48" rx="9" fill="#0e9488"/><text x="546" y="310" text-anchor="middle" font-size="20" fill="#ffffff">sobre</text>
<rect x="608" y="279" width="104" height="48" rx="9" fill="#0e9488"/><text x="660" y="310" text-anchor="middle" font-size="20" fill="#ffffff">el</text>
<rect x="722" y="279" width="104" height="48" rx="9" fill="#0e9488"/><text x="774" y="310" text-anchor="middle" font-size="20" fill="#ffffff">futuro</text>
<rect x="494" y="348" width="332" height="34" rx="17" fill="#ccf4e8"/><text x="660" y="371" text-anchor="middle" font-size="15" font-weight="700" fill="#096d62">Primera aparición: posición 4</text>
</svg>

Una periodista está revisando la transcripción de una entrevista y necesita localizar una frase concreta. Su editor permite buscar palabras sueltas, pero ella quiere encontrar **todas las palabras de la frase juntas, en el mismo orden y sin ninguna palabra intercalada**.

Escribe un programa que indique dónde comienza la primera aparición de la frase dentro de la transcripción.

Por ejemplo, la frase `vamos a comenzar` aparece en `ahora vamos a comenzar la entrevista`, pero no en `vamos todos a comenzar`.

## Entrada

La entrada contiene:

- Un entero $N$: el número de palabras de la transcripción.
- Una línea con las $N$ palabras de la transcripción.
- Un entero $M$: el número de palabras de la frase buscada.
- Una línea con las $M$ palabras de la frase.

Todas las palabras están formadas por letras minúsculas de la `a` a la `z`, sin tildes ni signos de puntuación, y están separadas por un único espacio.

## Salida

Imprime la posición de la primera palabra de la **primera aparición completa** de la frase. Las posiciones comienzan en **0**.

Si la frase no aparece, imprime `-1`.

## Tests

### Test
```input
9
hoy vamos a hablar sobre el futuro del cine
3
sobre el futuro
```
```output
4
```
#### Explanation
Las palabras `sobre`, `el` y `futuro` aparecen consecutivamente a partir de la posición 5.

### Test
```input
7
vamos todos a comenzar con la entrevista
3
vamos a comenzar
```
```output
-1
```
#### Explanation
Las palabras aparecen en el mismo orden, pero no son consecutivas: `todos` interrumpe la frase buscada.

### Test
```input
8
buenos dias a todos y buenos dias nuevamente
2
buenos dias
```
```output
0
```
#### Explanation
La frase aparece dos veces. Se muestra la posición de la primera aparición.

### Test
```input
7
el programa termina con hasta la proxima
3
hasta la proxima
```
```output
4
```
#### Explanation
La coincidencia termina en la última palabra de la transcripción.

### Test
```input
6
que que que bien estamos hoy
3
que que bien
```
```output
1
```
#### Explanation
El intento que comienza en la posición 0 falla. La búsqueda debe continuar desde la posición 1, donde sí aparece la frase completa.

### Test
```input
3
gracias por venir
3
gracias por venir
```
```output
0
```

### Test
```input
2
buenas tardes
3
muy buenas tardes
```
```output
-1
```

### Test
```input
5
esta entrevista termina justo aqui
1
aqui
```
```output
4
```

### Test
```input
4
hablamos sobre cine europeo
1
musica
```
```output
-1
```
