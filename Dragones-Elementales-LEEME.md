# Dragones Elementales (datapack + resource pack)

Seis dragones jefe: fuego, viento, tierra, agua, hielo y rayo. **No probado en un servidor real** (v1): usa los comandos de admin para verificar.

## Instalación
1. `Dragones-Elementales-Datapack-v1.zip` -> `world/datapacks/` y reinicia (o `/reload`).
2. En `server.properties` usa el pack `Pack-Servidor-Mytril-v2.zip` (ver líneas abajo). Debes tener `use-resource-pack: false` en BackpackPlus.

```
resource-pack=https\://raw.githubusercontent.com/KaiaTenshi/datapacks-recursos/main/Pack-Servidor-Mytril-v2.zip
resource-pack-id=7ef5bc89-de9b-4a00-8897-1744a0e87916
resource-pack-sha1=91b841f769f5baf3392c704c0064cc68285affdd
```

## Aparición (siempre hostiles, con barra de jefe)
| Dragón | Dónde |
|---|---|
| Fuego | desiertos, badlands o cerca de bloques volcánicos (magma, basalto, blackstone, lava, obsidiana) |
| Viento | bosques frondosos, jungla, taiga, cerezos, picos altos |
| Tierra (no vuela) | montañas, windswept, stony peaks, biomas de cuevas |
| Agua | océanos, ríos, pantanos |
| Hielo | biomas nevados/congelados |
| Rayo | llanuras y sabanas, solo en tormenta |

Cada 10 s, a cada jugador con cielo abierto en el Overworld, se le da una probabilidad (35 %) de que aparezca uno a 40-90 bloques; cooldown de 20 min por jugador, máximo 4 dragones a la vez. Junto a cada dragón aparecen 2 huevos.

## Huevos y crías montables
Haz clic en el huevo para recogerlo. Usa el objeto para colocarlo y cumple la condición:
fuego: sobre una fogata encendida · viento: Y ≥ 180 con cielo abierto · tierra: Y ≤ 0 · agua: dentro del agua · hielo: sobre hielo/nieve · rayo: tormenta a cielo abierto.
Tarda 90 s acumulados (el progreso baja si no se cumple). La cría es un Happy Ghast con arnés invisible (tierra: caballo domado con silla invisible) y modelo de dragón.

## Comandos (op)
`/function dragones:admin/help` lista todo: spawn_<elemento>, egg_<elemento>, pet_<elemento>, hatch_now, clear, flip_models.
Config: `/scoreboard players set #spawn_chance drg.cfg 35` (también #cooldown, #hatch_secs, #max_dragons).
Si el dragón mira hacia atrás: `/function dragones:admin/flip_models`.

Los dragones salvajes atacan también a cualquier otro mob (menos a dragones y crías domesticadas). Si no hay jugadores cerca, escogen el mob más cercano (40 bloques). No aparecen en dificultad Pacífica.

## Comandos cortos (Skript)
Copia `boss.sk` a `plugins/Skript/scripts/` y usa `/skript reload boss`:
`/boss spawn <fuego|viento|tierra|agua|hielo|rayo> [x y z]`, `/boss huevo <dragón>`, `/boss cria <dragón>`, `/boss eclosionar`, `/boss limpiar`, `/boss estado`, `/boss girar`, `/boss ayuda`.

## Crías defensoras
Las crías atacan a los mobs hostiles que se acerquen a 24 bloques de su dueño (el jugador que estaba más cerca al eclosionar), como los lobos.
