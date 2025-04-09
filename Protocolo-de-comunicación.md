# Protocolo

Este protocolo define los mensajes que se intercambian entre el cliente y el servidor.

## Formato general:
<TIPO_MENSAJE>|<DATOS>

## Ejemplos de mensajes:

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| REGISTER | Registro de jugador | `REGISTER|mario,correo@x.com` |
| PLACE_SHIPS | Envío de posiciones de barcos | `PLACE_SHIPS|A1,A2,A3;B5,B6,...` |
| FIRE | Disparo a coordenada | `FIRE|E7` |
| RESULT | Resultado del disparo | `RESULT|HIT` |
| GAME_OVER | Fin del juego | `GAME_OVER|WIN` |

## Reglas de procedimiento

- El servidor valida todos los comandos.
- El servidor lleva control del turno y responde con `OK` o `ERROR`.
- Toda acción relevante es logueada.


