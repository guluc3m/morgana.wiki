# Vista general

# Componentes

## Card
La carta es el componente básico de los duelos. Al comenzar un duelo, el mazo diseñado por el jugador se carga al comenzar y este mazo está compuesto por las cartas.

Las cartas miden 80x120px y poseen:
- Coste. La cantidad de maná que consume poder activar una carta.
- Nombre. El nombre de la carta, el cual es el único en la collección.
- Nivel de destreza. Puntuación de destreza (atributo del jugador) mínima para poder activar una carta.
- Ilustración. Textura cuyo único fin es estético.
- Marco. Textura que permite identificar visualmente el tipo de la carta.
- Descripción. Texto explicativo de los efectos de la carta.

El nombre, coste, nivel de destreza, ilustración, marco y descripción son atributos del "objeto" y todas las cartas serán variaciones de la carta básica. Además, los valores de los atributos y los nombres de los recursos visuales de las cartas se encuentran referenciados en un fichero `CardDatabase.gd`, por lo que cada carta se contruye visualmente cargando estos datos.

### Atributos
- Coste
- Nombre
- Nivel de destreza
- Tipo

### Funciones
Cada carta tiene llamadas a las funciones generales de efectos configuradas para cada caso.

Por ejemplo, las cartas "Espadazo" y "Mega-Espadazo" tienen configurado su efecto con la función "inflingir daño" llamándola la primera con un valor parámetro fijado a 3 y la segunda con uno fijado a 7.

## Deck
El deck es el conjunto de cartas que utiliza el jugador (y los enemigos) durante el duelo. Se trata como una pila en la que las cartas ordenadas se van recuperando durante el transcurso del duelo.

El deck existe fuera de la pantalla de duelo y trata un aspecto más dedicado a la gestión, pero al comenzar el duelo, el deck es cargado con la configuración presente y pasa a ser un elemento más parecido a una estructura de datos que se encarga de permitir el robo de cartas.

## Hand
La mano es el conjunto de cartas que el jugador (y los enemigos) puede jugar durante el duelo. Suelen añadirse al retirarse del deck, pero pueden llegar a la mano desde otras estructuras. En la mano, el jugador puede visualizar fácilmente las cartas que tiene y obtener información sobre su funcionamiento.

## Graveyard
El cementerio es la estructura donde se almacenan las cartas usadas durante el duelo.
HAY QUE MATIZAR SI EL CEMENTERIO ES IRRECUPERABLE, YA QUE HAY JUEGOS QUE AL ACABARSE LAS CARTAS PARA ROBAR PIERDES, Y JUEGOS EN LOS QUE AL ACABAR EL DECK, SE BARAJEA EL CEMANTERIO Y SE RELLENA EL DECK.

## Exile
Es un cementerio más estricto del que recuperar las cartas es más complicado.