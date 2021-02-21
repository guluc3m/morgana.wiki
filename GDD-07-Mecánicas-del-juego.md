El juego estará compuesto de 3 mecánicas principales:

* Exploración de los niveles
* Gestión de mazos
* Juego de cartas (combates)


***

## Exploración de niveles

El nivel se explorará de forma libre colisionando con objetos sólidos, pudiendo interacturar con los objetos del mismo y pudiendo enfrentarse a los enemigos que habiten el nivel.

La vista durante la exploración será [isométrica](https://www.google.com/search?q=vista+isom%C3%A9trica+juego&tbm=isch&ved=2ahUKEwj7iJny6-fuAhWQIRoKHXfTCOcQ2-cCegQIABAA&oq=vista+isom%C3%A9trica+juego&gs_lcp=CgNpbWcQAzICCAA6BAgAEB46BggAEAgQHjoECAAQGFCXBVi4DGCKDWgAcAB4AIABoQGIAeADkgEDMC4zmAEAoAEBqgELZ3dzLXdpei1pbWfAAQE&sclient=img&ei=rkkoYPv5C5DDaPemo7gO&bih=938&biw=1920&client=firefox-b-d).

En los niveles tendremos 4 tipos de objetos/assets distintos con los que interactuar:

1. Puertas:
    * Las puertas separan las distintas salas con las que se compone un nivel.
    * El jugador no tiene visión de la sala detrás de la puerta cerrada.
    * El jugador es totalmente libre de moverse por las salas una vez haya abierto la puerta.
    * Las puertas pueden necesitar de llaves para abrirse, por lo tanto en ese caso, el jugador deberá obtener previamente la llave.
    * Todas las llaves valen para todas las puertas.

2. Objetos:
    * Cofres. Los cofres pueden contener cualquier tipo de objeto presente en el juego, equipamiento, cartas, consumibles... y por ahora ya.
    * Llaves. Como previamente indicado, las llaves se utilizarán para abrir puertas.
    * Cartas. Cartas presente en el juego, pueden ser nuevas o duplicados.
    * Consumibles. Objetos de un solo uso. Lista de objetos existentes:
        * Poción de Vida: Restaura vida.
        * Poción de Destreza: Aumenta la destreza disponible para el siguiente combate.

3. Cambios de nivel:
    * Para pasar a niveles más avanzados o difíciles, deberá existir en cada nivel una puerta o similar, que permita seguir avanzando.
    * No se puede volver hacia niveles previos.

4. Enemigos:
    * Uno de los aspectos más importantes del nivel.
    * El número de enemigos se podrán diferenciar desde la vista isométrica a través de su miniatura, pero solo entre "enemigo individual" y "múltiples enemigos".
    * Los combates serán como máximo contra 3 enemigos diferentes.
    * Los enemigos son siempre derrotables. No hay enemigos invencibles.
    * Hay 3 tipos de enemigos principales:
        * Normaluchos: Enemigos que no deberían suponer un mayor problema, aunque en gran cantidad pueden doler.
        * Mini jefes: Enemigos que individualmente suponen un pequeño desafío y en gran número un gran problema.
        * Jefes: Enemigos que sólo se enfrentan individualmente, deberán suponer un reto al jugador.
    * Se podrán mezclar "Normaluchos + Mini Jefes / Jefes" y "Mini Jefe + Normaluchos", los Mini Jefes no se pueden combinar con Jefes, ya que serían combates muy muy difíciles.
    * Los "Normaluchos" tienen cierta probabilidad de dejar botín al ser vencidos.
    * Los "Mini Jefes" y los "Jefes" siempre dejarán siempre un botín al ser vencidos.
    * TBD: Puede que algunos enemigos tengan debilidad contra cierto tipo de cartas, por ejemplo, un slime de fuego es débil a una carta de agua.
    * TBD: Los enemigos tendrán un area de influencia y si el jugador entra dentro de ella, le perseguirán para entablar combate.

## Gestión de mazos

* El jugador contará con un mazo básico con el que inicia la partida. Las cartas que componen este mazo básico se podrán modificar a medida que se avancen en los niveles y se desbloqueen cartas.

* El mazo de puede modificar en cualquier momento durante la exploración de la mazmorra. No se puede modificar (como es de esperar) dentro del combate.

* El jugador podrá gestionar un mazo de juego con el que enfrentarse a los enemigos. Esto ocurrirá dentro del nivel en el que se sitúe el jugador.

* La gestión del mazo ocurrirá en una opción del menú de juego, y tendrá una vista similar a la del Heartstone (TBD)

<img src="http://oyster.ignimgs.com/mediawiki/apis.ign.com/hearthstone-heroes-of-warcraft/b/be/Hearthstone_2013-08-23_12-08-44-50.jpg" width="611" height="344"  alt="Pantalla de gestión de mazos en el Heartstone"/>

* El número máximo de cartas repetidas del mismo tipo es de 2.

* El número máximo de cartas en la baraja es de 20.

* El número mínimo de cartas en la baraja es de 15.

* Adicionalmente a las cartas del mazo, el jugador se podrá equipar objetos en forma de cartas que podrán proporcionarle bonificadores o cartas extras a la baraja. Por ejemplo: El jugador se equipa "Espada del Fuego Infernal", la carta/objeto podría otorgarle un bonus de daño a las cartas que causen "Quemadura" y/o añadirle a la baraja una carta relacionada con la carta, quizás algo como "Quemadura" que tendrá su daño, efecto...

* Las cartas extras otorgadas por los objetos no cuentan de cara al límite de 20 del mazo. Por lo que el jugador puede acabar con más de 20 cartas en la baraja.

* **TBD**: El jugador podrá crear/no podrá cartas que le falten de la "colleción"
* **TBD**: Relacionado con la creación de cartas, el jugador podrá/no podrá crear duplicados de cartas ya conocidas.

## Juego de cartas