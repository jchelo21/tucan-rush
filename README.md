# Tucán Rush · Santa Cruz de la Sierra

Juego 3D para el navegador, hecho con Three.js. Los árboles de copa ancha usan ez-tree (MIT, © 2024 Daniel Greenheck). Un tucán toco vuela sin parar sobre los anillos de Santa Cruz de la Sierra, esquiva obstáculos, recoge frutas y pasa junto a monumentos de la ciudad.

**Juega aquí:** [https://jchelo21.github.io/tucan-rush/](https://jchelo21.github.io/tucan-rush/)

![Tucán de Tucán Rush volando hacia el Cristo Redentor en Santa Cruz de la Sierra](og-preview.jpg)

## Cómo jugar

Sirve la carpeta con cualquier servidor estático (los módulos no cargan abriendo el archivo directamente):

```bash
cd tucan-rush
python3 -m http.server 8000
```

Luego abre `http://localhost:8000/`.

## Controles

- **Computadora:** flechas o `W` `A` `S` `D` para mover al tucán arriba, abajo, a la izquierda y a la derecha. `Enter` o `Espacio` empieza, reanuda o vuelve a jugar. `P` o `Escape` pausa.
- **Celular:** arrastra el dedo por la pantalla para guiar al tucán.
- **Introducción:** cada vuelo empieza con una escena de 2,8 segundos en la que el tucán se ve de frente en vista de tres cuartos; luego la cámara pasa detrás mientras gira hacia la avenida. Durante esta escena no hay controles ni colisiones. Se puede saltar con cualquier tecla, un clic o un toque en la pantalla.
- El botón **Controles** (en el celular, **Guía**) abre un panel con las instrucciones y la lista de monumentos.
- **Ocultar UI** esconde la interfaz; **Mostrar UI** la vuelve a mostrar.
- El botón ♪ silencia o activa el sonido.

## Reglas

- El tucán avanza solo, mirando hacia adelante a lo largo de la avenida, y la velocidad sube poco a poco. Alterna aleteos suaves con planeos cortos y se inclina al moverse a los lados.
- Obstáculos: palmeras, postes, cables eléctricos, micros y otras aves. También se puede chocar con el Cristo Redentor.
- Vidas: cada vuelo empieza con 3 corazones. Cada choque quita un corazón y da 2 segundos de invulnerabilidad, durante los cuales el tucán parpadea. El vuelo termina al perder el último corazón. Al reiniciar se recuperan los 3.
- Rara vez aparece un corazón cerca de un monumento que recupera una vida, hasta un máximo de 3.
- Frutas: motacú, mango y otras frutas. Cada fruta suma 25 puntos.
- Pasar junto a un monumento suma 50 puntos y muestra su nombre en pantalla.
- El puntaje también crece con la distancia. El mejor puntaje se guarda en el navegador (`localStorage`).

## Monumentos

Modelos low-poly hechos con primitivas de Three.js, a partir de fotos de referencia:

- **Cristo Redentor** (segundo anillo): figura con los brazos abiertos en V, sobre una plataforma circular sostenida por dos columnas blancas, en una rotonda con banderas.
- **Monumento al Chiriguano**: guerrero guaraní de pie con el arco, sobre un pedestal de piedra, a la derecha de la avenida.
- **Monumento a la Madre India**: madre sentada con su hijo, sobre una base redonda, a la izquierda.
- **Catedral de San Lorenzo** (Plaza 24 de Septiembre): fachada de ladrillo, dos torres con cúpulas rojas y reloj.
- **La Cruz** (Parque Urbano Central): el Monumento a la Cruceñidad, una gran cruz rústica de madera sobre un pedestal bajo de piedra gris con una placa oscura. Está a la derecha de la avenida, en un parque con árboles, plaza de ladrillo rojizo, bancos y faroles.

Los cinco se repiten a lo largo del recorrido, cada 1300 m.

## Sonido

Los efectos y los cantos ocasionales de aves se generan con [ZzFX](https://github.com/KilledByAPixel/ZzFX), sin archivos de audio externos. El audio comienza con la primera interacción. El botón ♪ silencia el juego y guarda la preferencia en el navegador.

## Parámetros de depuración

- `?monumento=cristo`, `?monumento=chiriguano`, `?monumento=madre`, `?monumento=catedral` o `?monumento=cruz` empieza cerca de ese monumento.
- `?libre=1` desactiva las colisiones.

## Archivos

- `index.html`: el juego completo (escena, interfaz y lógica).
- `vendor/three.module.js`: Three.js r170, incluido localmente. No usa CDN.
- `vendor/ez-tree.es.js`: ez-tree 1.1.0 de Daniel Greenheck (licencia MIT), incluido localmente y reducido a las texturas que usa el juego. Genera los árboles de hoja ancha, los tajibo amarillo y rosado y los toborochis. Las palmeras siguen siendo low-poly propias.
- `vendor/ez-tree.LICENSE.txt`: aviso de licencia MIT de ez-tree.
- `vendor/zzfx.js`: ZzFX 1.4.1 de Frank Force (licencia MIT), genera los efectos de sonido y el ambiente. Se modificó solo para crear el contexto de audio después de la primera interacción.
- `vendor/zzfx.LICENSE.txt`: aviso de licencia MIT de ZzFX.
- `og-preview.jpg`: imagen de vista previa para compartir el juego.
- `README.md`: este archivo.

Si el navegador no puede usar WebGL, aparece un aviso en español.

## Limitaciones

- Los monumentos son interpretaciones low-poly simplificadas, no réplicas exactas.
- El fondo mezcla casas bajas con techos de teja y algunos edificios más altos y grises.
- Las hojas de las palmeras son planos low-poly.

Este es un proyecto no oficial, inspirado en Santa Cruz de la Sierra y sus monumentos.
