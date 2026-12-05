# El Invernadero: las macetas

### @flyoutOnly true
### @hideIteration true

## El Invernadero: las macetas @showdialog

Planta MUSGO en las 4 MACETAS de las esquinas del cuadrado.

## Mira el codigo

BIT avanza y planta... pero **nunca cambia de direccion**.

## Arreglalo

Anade un **girar** dentro del bucle. Hacia que lado? Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

Haz que BIT de **dos vueltas** al cuadrado cambiando **un solo numero**.

```template
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 5)
    agent.place(DOWN)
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
```
