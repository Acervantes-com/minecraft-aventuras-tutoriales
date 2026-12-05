# La Torre: las balizas

### @flyoutOnly true
### @hideIteration true

## La Torre: las balizas @showdialog

Enciende una BALIZA sobre cada baldosa ROJA del anillo.

## Mira el codigo

En cada lado BIT da **un paso menos** de los que hacen falta.

## Arreglalo

Cuenta las casillas de un lado y cambia el numero del **bucle de dentro**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

En la plataforma blanca, construye una **antena** de varios pisos con un bucle dentro de otro.

```template
for (let index = 0; index < 4; index++) {
    for (let index2 = 0; index2 < 5; index2++) {
        agent.move(FORWARD, 1)
        if (agent.inspect(AgentInspection.Block, DOWN) == REDSTONE_BLOCK) {
            agent.place(UP)
        }
    }
    agent.turn(LEFT_TURN)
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
