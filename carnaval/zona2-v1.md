# La Banda: las 6 mascaras

### @flyoutOnly true
### @hideIteration true

## La Banda: las 6 mascaras @showdialog

Hay 6 MASCARAS en el paseo. Confeti tiene que recogerlas todas.

## Mira el codigo

El bloque **repetir** se repite pocas veces.

## Arreglalo

Cuenta las mascaras y cambia el numero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 3; index++) {
    agent.destroy(FORWARD)
    agent.move(FORWARD, 2)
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
```
