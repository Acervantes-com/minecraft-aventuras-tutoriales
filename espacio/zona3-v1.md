# El Escudo: los 16 huecos

### @flyoutOnly true
### @hideIteration true

## El Escudo: los 16 huecos @showdialog

Tapa los 16 HUECOS del borde. Un bucle para un lado, otro para los 4 lados.

## Mira el codigo

Hay un bucle **dentro** de otro. Pero el **girar** esta en mal sitio: BIT gira en cada paso.

## Arreglalo

Saca el **girar** del bucle de dentro: debe ir despues de un lado entero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

## Reto estrella

Ve a la plataforma blanca, trae a BIT y dibuja un **cuadrado relleno de 3x3** con un bucle dentro de otro.

```template
for (let index = 0; index < 4; index++) {
    for (let index2 = 0; index2 < 4; index2++) {
        agent.move(FORWARD, 1)
        agent.place(DOWN)
        agent.turn(LEFT_TURN)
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
```
