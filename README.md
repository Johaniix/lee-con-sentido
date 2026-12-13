# Lee con Sentido

Página web para practicar la lectura en voz alta y comprobar, parte por parte, si se entiende lo que se lee.
Proyecto Final de Lenguajes y Autómatas II, grupo 7BVS.

Equipo: Gabriela Yudit Cruz Ba, Johana Cristel Ku Torres, Natalia Anahi Magaña Martinez (líder) y Josmar Burgos Pacheco.

## Archivos

- `index.html`: toda la página (HTML, CSS y JavaScript).
- `README.md`: este archivo.

## Cómo se usa

1. Abrir `index.html` en Google Chrome o Microsoft Edge. No hay que instalar nada.
2. Elegir una lectura de la lista o «Mi propio texto» para pegar un texto o subir un archivo .txt, .pdf o .docx.
3. Marcar «Leer por partes» y elegir cuántas preguntas por parte (1, 2 o 3).
4. Leer la parte, pulsar «Ya leí esta parte» y contestar las preguntas.

Para leer PDF o Word se necesita internet, porque las librerías pdf.js y Mammoth se descargan en ese momento.

Para tener preguntas de inferencia hechas por la IA, abrir «Preguntas con IA (configurar)», pegar una clave de la API de Gemini y pulsar Guardar. Sin clave, la página arma preguntas con el mismo texto.

## Casos de prueba

| ID | Qué se hace | Qué debe pasar |
|---|---|---|
| CP-01 | Lectura «Respirar al leer» con «Leer por partes» y 2 preguntas | Se divide en 2 partes y aparecen 2 preguntas por parte |
| CP-02 | Subir un .docx de 8 párrafos | Se carga el texto y se activa la lectura por partes |
| CP-03 | Subir un .pdf con texto | Se unen los renglones de cada oración |
| CP-04 | Subir un .png | Aviso «Ese tipo de archivo no se puede usar…» y el texto no cambia |
| CP-05 | Guardar una clave de IA falsa y pedir preguntas | Aviso de clave inválida y preguntas de respaldo |
| CP-06 | La IA manda una pregunta incompleta | La incompleta no se muestra |
| CP-07 | Pedir varias veces las preguntas de la misma parte | Solo la primera vez se consulta a la IA |
| CP-08 | Texto propio vacío y «Escuchar ejemplo» | Mensaje «Primero escribe un texto…» |
| CP-09 | Subir un .txt de más de 20,000 letras | Aviso de recorte y la página sigue funcionando |

## Librerías de terceros

- pdf.js 3.11.174 (licencia Apache 2.0): https://github.com/mozilla/pdf.js
- Mammoth 1.8.0 (licencia BSD de 2 cláusulas): https://github.com/mwilliamson/mammoth.js
