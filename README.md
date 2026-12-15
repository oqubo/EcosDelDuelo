# Ecos del duelo

Prototipo de puzles en tercera persona hecho con Blueprints en Unreal Engine 5.9. La espiral parece casi intacta a primera vista, una idea visual inspirada en la negación dentro del duelo.

## Jugar desde Unreal

1. Clona o descarga este repositorio y abre `EcosDelDuelo.uproject` con Unreal Engine 5.9.
2. Abre `Content/Ecos/Lvl_Ecos` si el nivel no aparece al iniciar y pulsa **Play**.
3. Usa **WASD** y el ratón para moverte y mirar. Pulsa **1 a 9** para girar 90 grados la losa correspondiente.

## Cómo funciona

El Blueprint `BP_TableroEcos` parte de una espiral completa y aplica giros inversos a varias losas. Al reconstruirla, el marcador suma un puzle resuelto y se genera otra combinación automáticamente. La dificultad aumenta con el número de losas alteradas y con los giros por losa, hasta el límite del tablero de 3 × 3. A partir de ahí, la partida continúa con tableros del nivel máximo.

## Gameplay

[Ver o descargar el vídeo de gameplay (MP4)](gameplay.mp4)

## Empaquetar para Windows

En un equipo Windows con Unreal Engine 5.9, abre el proyecto y selecciona **Platforms → Windows → Package Project**. Elige la configuración **Shipping** si vas a distribuir el ejecutable. Comparte la carpeta empaquetada completa, que incluye el ejecutable y los datos del juego.
