# Listado de objetos

Los objetos disponibles en el juego están definidos en el archivo "ItemDatabase.gd" de la carpeta "realdeal/scripts/utils" dentro de la variable DATA. Cada objeto posee los siguientes campos:

```
"nombre_del_objeto_para_cargar_archivos": {
	"name": Nombre a mostrar dentro del juego,
	"type": Tipo del objeto. Posibles valores: [object, equipment],
	"description": Breve descripción del objeto,
	"effects": Si el objeto hace algo, como curar, daño o incluir una carta en el mazo, se dice aquí,
	"add_cart": En caso de añadir carta al mazo, se especifica aquí. Posibles valores [true, false],
	"card_name": Si añade una carta al mazo, el nombre de la carta que añade. Debe estar definida en CardDatabase.gd,
	"actions": Si el objeto al usarse realiza algún efecto, viene definido aquí en formato lista, de igual forma que los efectos de las cartas
}
```

## Objetos definidos

### Consumibles

- Baya. Restaura 5 puntos de vida.

### Equipo

- TBD

## De exploración

## Cartas

| Nombre     | Usuarios           | Imagen                               | Daño | Descripción (En cursiva como una cita) | Efecto                                                       |
| ---------- | ------------------ | ------------------------------------ | ---- | -------------------------------------- | ------------------------------------------------------------ |
| Enmarañar  | Enredadera asesina | \<Tallo cogiendo un pie>             | 0    | -                                      | Al comienzo del turno, el jugador descarta una carta al azar de la mano |
| Constreñir | Enredadera asesina | \<Tallo estrangulando a un fantasma> | 1    | -                                      | Inflige 1 de daño adicional por cada contador de enmarañar que posea el jugador. |

## Materiales

- Seda. Sólo para vender.
- Fibra. Se utiliza en la creación de objetos básicos.