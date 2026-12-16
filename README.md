# Ecos del duelo

Ecos del duelo es un prototipo de puzles en tercera persona hecho con Blueprints en Unreal Engine 5.9. En el TFM estamos desarrollando un juego sobre las etapas del duelo en el que cada laberinto termina con un puzle. Aprovecho esta práctica para prototipar el de la negación. La espiral parece intacta a primera vista, aunque algunas losas estén giradas.

## Jugar desde Unreal

1. Clona o descarga este repositorio y abre `EcosDelDuelo.uproject` con Unreal Engine 5.9.
2. Abre `Content/Ecos/Lvl_Ecos` si el nivel no aparece al iniciar y pulsa **Play**.
3. Usa **WASD** y el ratón para moverte y mirar. Pulsa **1 a 9** para girar 90 grados la losa correspondiente.

## Cómo funciona

El Blueprint `BP_TableroEcos` parte de una espiral completa y aplica giros inversos a varias losas. Al reconstruirla, el marcador suma un puzle resuelto y se genera otra combinación automáticamente. La dificultad aumenta con el número de losas alteradas y con los giros por losa, hasta el límite del tablero de 3 × 3. A partir de ahí, la partida continúa con tableros del nivel máximo.

## Gameplay

![Tablero desordenado en tercera persona](docs/capturas/tablero-inicial.jpg)

*Tablero al inicio de la partida.*

![Tablero con la espiral reconstruida](docs/capturas/espiral-reconstruida.jpg)

*Espiral reconstruida antes de que aparezca el siguiente puzle.*

[Ver o descargar el vídeo de gameplay (MP4)](gameplay.mp4)

## Descarga para macOS

[Descargar EcosDelDuelo para macOS (ZIP)](https://github.com/oqubo/EcosDelDuelo/blob/main/EcosDelDuelo-macOS.zip)

Descomprime el ZIP y abre la aplicación. El ejecutable incluye versiones para Apple Silicon e Intel.
