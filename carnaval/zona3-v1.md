# La Pista: las 4 esquinas

### @flyoutOnly true
### @hideIteration true

## La Pista: las 4 esquinas @showdialog

Hay 4 MASCARAS en las 4 ESQUINAS de la pista.

## Mira el codigo

Confeti avanza y recoge... pero **no gira**.

## Arreglalo

Pon un **girar** dentro del bucle. Hacia que lado? Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 1)
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 4)
    agent.destroy(DOWN)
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
agent.destroy(DOWN)
```
