# El Laboratorio: luces de colores

### @flyoutOnly true
### @hideIteration true

## El Laboratorio: luces de colores @showdialog

Luz AMARILLA sobre baldosa amarilla y luz AZUL sobre baldosa azul.

## Mira el codigo

BIT solo pregunta por el **amarillo**. Las azules se quedan a oscuras.

## Arreglalo

Anade **otro si** para el **azul**, con la **ranura 2**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

Explica a tu pareja por que el segundo **si** tambien va **dentro** del bucle.

```template
for (let index = 0; index < 12; index++) {
    agent.move(FORWARD, 1)
    if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
        agent.setSlot(1)
        agent.place(UP)
    }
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
if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
}
if (agent.inspect(AgentInspection.Block, DOWN) == DIAMOND_BLOCK) {
}
agent.setSlot(1)
agent.setSlot(2)
```
