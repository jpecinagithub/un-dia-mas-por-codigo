# un dia mas. — recreación por código

Cortometraje de **52,17 s** recreado plano a plano con código, en **vista
comparada**: el vídeo original (`original.mp4`) y la recreación dibujada en
un canvas 1280×720 se ven a la vez, lado a lado (apilados en móvil),
sincronizados con un solo reloj. La recreación no usa fotogramas ni imágenes
del original; el MP4 se incluye únicamente para la comparación. Sin
dependencias externas (ni CDN ni fuentes remotas; solo fuentes del sistema).

> **Al desplegar**, `original.mp4` (26 MB) debe acompañar a `index.html` en
> la misma carpeta: la página lo carga como `original.mp4` junto a ella.

## Cómo abrirlo

- **Doble clic** en `index.html` (funciona como archivo local), o
- con un servidor estático cualquiera, por ejemplo:
  `python3 -m http.server` en esta carpeta y abrir la dirección que indique.

Controles: reproducir/pausar (arranca ambos a la vez), reiniciar, barra de
tiempo 0–52,17 s con el nombre del plano actual y pantalla completa sobre el
contenedor comparado. **Vista**: Ambos / Solo código / Solo original.
**Audio**: Original (por defecto, suena al dar play) / Sintetizado (motor
WebAudio por código, sincronizado con el mismo reloj) / Silencio; se puede
cambiar en caliente sin desincronizar. Se puede abrir pausado en un instante
con `?t=SEGUNDOS` (p. ej. `index.html?t=41`), en ambos paneles. Teclas:
`Espacio` pausa, flechas ±5 s.

**Sincronización**: el reloj maestro es el `<video>` original. El canvas se
dibuja siempre desde `video.currentTime` en cada `requestAnimationFrame`,
así que la deriva entre ambos es imposible por construcción: no hay dos
relojes que puedan desincronizarse. Pausa, reinicio, barra de tiempo y fin
del vídeo propagan a ambos; al terminar, los dos quedan en el fotograma
final y el botón pasa a «Ver otra vez».

## Estructura de planos

| Tiempo | Plano |
|---|---|
| 0–7 s | General desde atrás: camina hacia el peto; su sombra crece sobre el muro blanco |
| 7–12,5 s | Detalle bajo de piernas y manos: se sube al peto, botas marrones en primer plano |
| 12,5–17 s | Primer plano de perfil contra el cielo cian; la mirada baja |
| 17–19 s | POV cenital: botas en el borde y la calle muy abajo, coche blanco, sombras de cables |
| 19–22,5 s | Perfil de nuevo: respira, gesto de resolución |
| 22,5–30 s | Manos y cintura: se desata la cinta rosa y la estira entre las manos |
| 30–36 s | Contrapicado con sol de frente y flare: se ata la cinta como venda |
| 36–39 s | Primer plano del nudo; torre de comunicaciones desenfocada al fondo |
| 39–43 s | Contrapicado frontal vendada, quietud (silencio casi total) |
| 43–46 s | Se quita la venda y se la deja al cuello: decide quedarse |
| 46–49 s | General con la torre a la izquierda: salta del peto y corre fuera de campo |
| 49–52,17 s | Azotea vacía y texto centrado en serif: «un dia mas.» |

## Cómo está hecho

- `draw(t)` puro y determinista (scrubbing exacto): tabla de planos con
  cámara de deriva/push-in y parallax cielo/ciudad/muro/personaje, sacudida
  mínima solo al subir y bajar del peto.
- Personaje con rig 2D articulado coherente en todos los planos (espaldas,
  perfil, detalle de piernas/manos, contrapicado, carrera): pelo rizado como
  masa de rizos sembrados con viento, cárdigan negro con ribete blanco en
  puños y bajo, polo blanco, pantalón negro, botas marrones con cordones.
- La cinta rosa es una banda de tela determinista por segmentos, función de
  `t`: cuelga de la cintura, se estira entre las manos, pasa a venda y
  termina al cuello.
- Fondos pintados en planchas offscreen sembradas una vez (skyline con hotel
  alto y árboles, calle cenital) más montaña, torre roja/blanca, azotea con
  sombras duras diagonales y desconchones.
- Grade teal/cian, negros profundos contra blancos quemados, grano de
  película sembrado por fotograma y viñeta suave. Sin letterbox.
- Audio original sintetizado (cue table sincronizada con los planos): motivo
  de piano de pocas notas, acordes cálidos, viento filtrado, pasos y roce de
  tela; silencio casi total con la venda puesta y resolución cálida al
  quitársela.

## Fidelidad y límites

Fiel en estructura, planos, ritmo, composición, vestuario, luz cian dura y
texto final exacto. Es animación 2D pintada, no fotorrealismo: el rostro es
sencillo y digno, sin pretender el parecido fotográfico, y el desenfoque de
fondo se simula con velos atmosféricos pintados. La verificación se hizo sin
navegador (Node con stubs de canvas que registran órdenes + rasterización
PIL; ver `capturas/contacto.png` y los PNG por instante): quedan sin
verificar en navegador real la reproducción fluida, el audio y el
rendimiento, aunque el coste por fotograma es modesto (~3.100 órdenes de
dibujo como máximo).
