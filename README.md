# Avalancha de mamuts

Todo el juego está en `index.html`. No necesita servidor propio ni compilación.

## Jugar online
1. Activa GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root) → Save**. El juego queda en https://jaimesgar.github.io/avalancha-mamuts/
2. Abre la dirección, pulsa **Crear sala online** y manda el enlace o el código a tus amigos (hasta 8 jugadores).
3. Mejor que cree la sala quien tenga ordenador y buena conexión: su navegador lleva la carrera. Si cierra la pestaña, la sala termina.

Cada invitado se conecta directamente con el anfitrión (WebRTC, con PeerJS para encontrarse). Si su red no lo permite, entra
automáticamente a través de un servidor MQTT público y gratuito (HiveMQ o EMQX); en la sala aparece como «Por servidor» y va con algo más de retraso.
- Quien entra con la partida empezada ocupa el sitio de un bot o, si no hay, entra en la siguiente carrera.
- Si a alguien se le corta, un bot conduce su mamut hasta que vuelve.
- En conexión directa, los jugadores pueden llegar a ver la IP de los demás. Por los servidores públicos solo pasan los apodos y las posiciones, sin cifrado propio.

## Cómo se juega
- Un solo botón: saltar. Se puntúa en cada una de las 10 metas; la última vale doble. Cada carrera dura algo más de 2 minutos.
- **Tallas:** los pequeños saltan más y adelantan fácil, pero es fácil saltarles. Los grandes aceleran más cuesta abajo y aguantan los empujones, pero saltan menos y dan más rebufo.
- **Rampas:** te lanzan solas; si además saltas en su parte alta, haces un supersalto.
- **Bifurcaciones:** si llegas saltando vas por arriba (cima o puente); si llegas rodando, por abajo (túnel o rocas).

## En el móvil
Toca la pantalla para saltar. Mejor en horizontal: en Android se pone solo a pantalla completa; en iPhone, usa **Compartir → Añadir a pantalla de inicio**.
Con «Misma pantalla», cada jugador toca su franja. Si creas la sala desde un móvil, no cambies de app: la partida se pararía.

## Ajustar
La constante `P` del script controla el tacto: velocidad `V`, salto `JUMP`, gravedad `G`, frenazo al caer `LAND`,
ayuda a los rezagados `CATCH`, rebufo `DRAFT`, ventaja de los grandes cuesta abajo `STEEP`, ventaja de los pequeños `NIMBLE`, frenazo del cabezazo `HEAD`,
número de metas `GATES` y distancia entre ellas `LEN`. Las tallas están en `SKINS`.
