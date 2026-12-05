# La Esclusa: las fugas

### @flyoutOnly true
### @hideIteration true

## La Esclusa: las fugas @showdialog

Pon un SELLO solo encima de las baldosas ROJAS.

## Mira el codigo

BIT pone sellos en **todas** las casillas. Asi no vale!

## Arreglalo

Mete **colocar arriba** dentro de un **si** que mire si abajo hay **rojo**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

Consiguelo con el **menor numero de bloques** posible. Cuantos usas?

```template
for (let index = 0; index < 12; index++) {
    agent.move(FORWARD, 1)
    agent.place(UP)
}
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
for (let index = 0; index < 4; index++) {
}
agent.place(DOWN)
if (agent.inspect(AgentInspection.Block, DOWN) == REDSTONE_BLOCK) {
}
agent.place(UP)
```
