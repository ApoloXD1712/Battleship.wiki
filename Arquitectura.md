# Arquitectura del Sistema

La arquitectura del juego está basada en un modelo Cliente/Servidor donde:

- El **cliente** representa la interfaz del jugador.
- El **servidor** gestiona las partidas y mantiene el estado del juego.

## Componentes:

- **Cliente**: Python. Consola interactiva para el usuario.
- **Servidor**: C++. Administra conexiones, partidas, turnos y validaciones.
- **Protocolo BS-PROTO**: Encargado de estructurar los mensajes y coordinar las acciones entre cliente y servidor.

![Diagrama UML o Arquitectura](coloca aquí imagen si se desea)

## Diagrama de flujo general

1. Conexión del cliente
2. Registro del jugador
3. Colocación de barcos
4. Juego por turnos
5. Verificación de victoria/derrota
