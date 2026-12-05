# El Modulo Solar: los paneles

### @flyoutOnly true
### @hideIteration true

## El Modulo Solar: los paneles @showdialog

Hay 6 PANELES rotos en el pasillo. BIT tiene que quitarlos todos.

## Mira el codigo

El bucle **repetir** se repite pocas veces.

## Arreglalo

Cuenta los paneles y cambia el numero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

Ya lo tienes? Haz que BIT **vuelva a la casilla verde** al terminar.

```template
for (let index = 0; index < 4; index++) {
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
