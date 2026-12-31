# Avalancha de mamuts

Todo el juego está en `index.html`. No necesita servidor propio ni compilación.

## Jugar online
1. Activa GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root) → Save**. El juego queda en https://jaimesgar.github.io/avalancha-mamuts/
2. Abre la dirección, pulsa **Crear sala online** y manda el enlace o el código a tus amigos (hasta 6 jugadores).
3. Mejor que cree la sala quien tenga ordenador y buena conexión: su navegador lleva la carrera. Si cierra la pestaña, la sala termina.

Los navegadores se conectan directamente entre sí con PeerJS. Su servidor público gratuito solo sirve para que se encuentren.
Al ser conexión directa, los jugadores de una sala pueden llegar a ver la IP de los demás.

## Ajustar
La constante `P` al principio del script controla el tacto: velocidad `V`, salto `JUMP`, gravedad `G`, frenazo al caer `LAND`,
ayuda a los rezagados `CATCH`, rebufo `DRAFT`, número de metas `GATES` y distancia entre ellas `LEN`.
