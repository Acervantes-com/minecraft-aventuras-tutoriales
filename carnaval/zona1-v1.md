# El Taller: la mascara del leon

### @flyoutOnly true
### @hideIteration true

## El Taller: la mascara del leon @showdialog

Lleva a Confeti hasta la MASCARA naranja, paso a paso.

## Mira el codigo

Este programa tiene **un error**: un giro va al reves.

## Arreglalo

Cambia el giro que esta mal. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 4)
agent.turn(RIGHT_TURN)
agent.move(FORWARD, 4)
agent.turn(RIGHT_TURN)
agent.move(FORWARD, 3)
agent.destroy(FORWARD)
agent.move(FORWARD, 1)
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
```
