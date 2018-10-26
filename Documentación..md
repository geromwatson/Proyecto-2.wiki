Breve descripción del problema.

En el siguiente trabajo nos piden realizar un juego implementándolo en java, utilizando el paradigma orientado a objetos y patrones de diseño, que tenga las siguientes especificaciones. El juego consiste en un caballero medieval el cual lo controla el jugador, este debe eliminar a los enemigos, los cuales son dragones que se mueven al contrario del jugador, estos tienen diferentes características los cuales hacen que sean más difíciles de eliminar, en la pantalla deben aparecer los datos del juego.

Planificación y administración del proyecto.

•	Lista de features e historias de usuario.

1.	Mover el caballero medieval hacia cualquier dirección.
2.	El juego avanza hacia la derecha.
3.	Al presionar un botón el grifo escupe fuego.
4.	Los enemigos aparecen en oleadas.
5.	Los enemigos lanzan fuego tratando de derribar al caballero.
6.	Si más de tres enemigos esquivan al caballero, se pierde la partida.
7.	Al darle clic al dragón, se despliega su información en pantalla.
8.	Al avanzar el nivel se aumenta la oleada anterior en 20%
9.	Cuando se derriba a un dragón la oleada cambia de alineación.
10.	Se debe indicar la alineación actual en todo momento.
11.	Se debe mostrar en todo momento un árbol B con los enemigos ordenados por nombre.
12.	El servidor genera y ordena las oleadas de enemigos.
13.	Registrar y mostrar en pantalla los eventos en un logger.
14.	Mostrar en consola los eventos del log del server.

•	Distribución de historias de usuario.

[Haga click aqui para ver el diagrama de secuencia de uso.](https://www.dropbox.com/s/agnj5kenlsxcowk/Diagrama%20de%20secuencia%20de%20uso.png?dl=0)


•	Plan de iteraciones.

1.	Span 1, Minimal System Span:

	El juego avanza hacia la derecha.
	Mover el caballero hacia cualquier dirección.
	Servidor genera y ordena las oleadas.
	Los enemigos aparecen en oleadas.
	Se debe indicar la alineación actual en todo momento.
	Registrar y mostrar en pantalla los eventos del logger.

2.	Span 2:

	Si tres enemigos esquivan al caballero se pierde la partida.
	Al presionar un botón el grifo escupe fuego.
	Al avanzar el nivel se aumenta la oleada en 20%.
	Los enemigos lanzan fuego intentando derribar al caballero.
	En todo momento mostrar un árbol B con los enemigos ordenados por nombre.
	Mostrar en consola los eventos del log del server.

3.	Span 3:

	Cuando se derriba a un dragon, la oleada cambia de alineación.
	Al darle click al dragón, despliega su información.


•	Descomposición de cada user story en tareas.

1.	Crear una interfaz donde se tenga el control de un objeto en pantalla.
2.	Hacer una animación constante del juego para que parezca que este se mueve a la derecha.
3.	Crear en la interfaz una animación para que el grifo escupa un objeto para derribar a los enemigos.
4.	Desplegar en pantalla los enemigos y que estos aparezcan en grupos.
5.	Los enemigos lanzan un objeto fuego para intentar derribar al jugador.
6.	Cuando mas de tres enemigos pasen los limites de la pantalla, se debe terminar el juego.
7.	Desplegar la información del dragon cuando se le da click a este.
8.	A cada nivel añadir a la cantidad de dragones desplegados el 20%.
9.	Al derribar un enemigo se debe crear una animación que enseñe el cambio de alineación en pantalla.
10.	Desplegar en pantalla la alineación que se esta utilizando.
11.	Desplegar la imagen de un árbol B con los enemigos ordenados.
12.	El servidor debe encargarse por medio de Rest api y archivos xml en ordenar y generar las oleadas de dragones.
13.	Desplegar en pantalla y guardar información del juego en un logger.
14.	Imprimir en consola los eventos del log del servidor.

•	Asignación de tareas a cada miembro del equipo.

1.	Daniel Brenes Martínez:

	Los enemigos lanzan un objeto fuego para intentar derribar al jugador.
	Desplegar la información del dragón cuando se le da click a este
	Desplegar en pantalla la alineación que se está utilizando.
	El servidor debe encargarse por medio de Rest api y archivos xml en ordenar y generar las oleadas de dragones

2.	Aaron Retana Salazar:

	Crear una interfaz donde se tenga el control de un objeto en pantalla.
	Crear en la interfaz una animación para que el grifo escupa un objeto para derribar a los enemigos.
	Desplegar la imagen de un árbol B con los enemigos ordenados.
	Desplegar en pantalla y guardar información del juego en un logger.

3.	Yenson Umaña Solano:

	Hacer una animación constante del juego para que parezca que este se mueve a la derecha.
	Al derribar un enemigo se debe crear una animación que enseñe el cambio de alineación en pantalla.
	Imprimir en consola los eventos del log del servidor.

4.	Gerom Watson Araya:

	Desplegar en pantalla los enemigos y que estos aparezcan en grupos.
	Cuando más de tres enemigos pasen los límites de la pantalla, se debe terminar el juego.
	A cada nivel añadir a la cantidad de dragones desplegados el 20%.

Diagrama de clases.

[Haga click aqui para ver el diagrama de clases](https://www.dropbox.com/s/c7sd816ilstkewq/Diagrama%20de%20clases.png?dl=0)

Diagrama de componentes.

[Haga click aqui para ver el diagrama de componentes](https://www.dropbox.com/s/sb6mtufolrm7y8c/Diagrama%20de%20Componentes.png?dl=0)

Diagrama de secuencia.

[Haga click aqui para ver el diagrama de secuencia](https://www.dropbox.com/s/idbo1exu6rq7lwg/Diagrama%20de%20secuencia.png?dl=0)

Descripción de las estructuras de datos utilizadas.

Se crea la clase Dragon la cual se inicializan todos los atributos que va a tener todos los dragones. Los dragones se almacenan en listas simplemente enlazadas, las cuales son recorridas y con una serie de métodos hacer las funciones que se necesitan.
Se crea una clase árbol para ordenar lo dragones por familia, este árbol es un árbol binario y cada vez que muere un dragon s e busca reemplazo y se modifica el árbol.
Se crea un Arbol AVL para ordenar los dragones por edad.

Descripción detallada de los algoritmos utilizados.

Se utilizan Selection Sort, Quick Sort para ordenar a los dragones en la lista por edad y los grafica en la interfaz del juego
Insertion Sort para ordenar a los dragones por su velocidad de Recarga.
El juego comienza cuando se intancia el Nivl 1 donde se instancian 15 dragones con sus respectivos atributos. Cuando matan a n dragon se ordenan por algún sort o árbol y caudno las lista esta vacia de dragones, se inicializa el Nivel 2 y asi hasta el nivel 5. A la hora de graficar los dragones en la interfaz del juego lo que se hace es que se la cambian las coordenadas de cada uno con un método depndiendo si es un sort, que seria un ordenamiento lineal o un árbol que es una grafico mas complejo.
