# Procesos industriales

Simulador web de líneas de producción que funciona en el navegador, sin instalar nada. Es compañero de los simuladores de [engranajes](https://github.com/maalarconz/engranajes), [polipastos](https://github.com/maalarconz/polipastos) y [estructuras](https://github.com/maalarconz/estructuras): un único `index.html`.

**Demo:** https://maalarconz.github.io/industria/

## Qué hace

- **Planta** de 12 × 8 casillas, ampliable de 4 × 4 a 24 × 16 en el modo edición, en 3D (la vista se gira, se mueve y se acerca) o en planta 2D. Se colocan entradas, cintas, taladrado (con el taladro que baja y sube), atornilladoras, sierra circular (parte cada pieza en 2, 3 o 4 trozos, iguales o con el largo en centímetros que se escriba, que siguen como piezas separadas; se puede cortar en ángulo, girando la base con la pieza, y desechar uno de los trozos, que cae a un cajón), fresadora, prensa (embute o troquela), cortadora láser, estación de soldadura (une las piezas de un conjunto por el borde donde se tocan, no añade ninguna; una pieza suelta pasa sin soldar), estación de pintura, estación de empaquetado (la pieza sale en una caja), buffers (almacenes intermedios), manipuladores, tornos, estaciones de montaje, escáneres de calidad, desviadores, brazos robot y salidas; las cintas se tienden arrastrando.
- **Piezas a medida**: en cada entrada se definen hasta seis tipos de pieza (A a F) con su forma (bloque, placa, chapa fina, barra redonda, cilindro, hexágono, triángulo, tubo, L o engranaje), tamaño, color y proporción. El tamaño puede ser pequeño, mediano, grande o a medida, escribiendo los centímetros (largo, ancho y alto, o los diámetros en las piezas redondas). El robot y el desviador pueden elegir por tipo.
- **Taladrado configurable**: de 1 a 8 agujeros, con su diámetro (pequeño, mediano, grande o a medida, en centímetros) y su posición, que se arrastran sobre un plano de la pieza o se reparten en cuadrícula o en círculo. El tiempo del taladro es por agujero, y donde la broca no encuentra material no hay agujero. Con la casilla «Con avellanado», la broca ensancha además la boca en forma de cono, más pequeño si está cerca de un borde.
- **Prensa**: embute (hunde una forma en la pieza, o levanta un relieve) o troquela (corta chapas de hasta 4 cm con una figura, y se queda con la chapa agujereada o con la figura). Formas: esfera, cono, círculo, cuadrado, rectángulo, hexágono, triángulo, estrella, cruz y, para troquelar, una forma libre que se dibuja a mano o por puntos en centímetros, con su ancho y profundidad en centímetros, su giro y de 1 a 8 golpes que se colocan sobre un plano. Una chapa se deforma entera al embutirla; una pieza gruesa solo queda marcada.
- **Ficha pieza final**: en cuanto hay alguna pieza en una salida aparece este botón, que pide tener puesto un cartel con el nombre del alumno, que sale en la cabecera, y crea un PDF con una ficha por cada pieza distinta: alzado, planta y perfil izquierdo (sistema europeo) con líneas ocultas, medidas en milímetros y escala, la pieza en perspectiva y la imagen de cada estación por la que ha pasado, en orden.
- **Cortadora láser**: el haz recorre el contorno y corta la pieza de arriba abajo, sin límite de grosor. Tiene las mismas figuras que el troquel y la misma forma libre, de 1 a 8 dibujos, cada uno con su figura, su tamaño y su giro, y se queda con la pieza agujereada o con las figuras recortadas. Sustituye a la antigua máquina genérica: las plantas guardadas que la tenían se abren con una cortadora láser en su lugar, salvo si su nombre era el de otro equipo (torno, fresadora, prensa…), que pasa a ser ese.
- **Atornilladora**: pone un tornillo en cada agujero hecho con un taladro, del tamaño del agujero. Los coge de un cargador y los aprieta desde arriba. En un agujero avellanado, la cabeza queda a ras. Una pieza sin agujeros pasa sin parar. El tiempo es por tornillo.
- **Fresado configurable**: de 1 a 6 cortes, rectos o en círculo, que se arrastran o se dibujan sobre un plano de la pieza. De cada círculo se elige el centro, el diámetro y si la fresa quita solo el borde o vacía todo el interior. Hay recorridos ya hechos (recto, paralelos, cruz, contorno, zigzag, círculo, vaciado) y se ajustan el ancho y la profundidad, con tres opciones fijas o a medida, en centímetros. Si una pieza pasa por varias fresadoras, cada corte conserva su profundidad. El tiempo de la fresadora es por pieza, sean los cortes que sean.
- **Manipulador**: una horquilla coge la pieza por los lados, la gira los grados que se elijan en los tres ejes y la deja apoyada en la nueva postura, con vista previa de cómo llega y cómo sale. Junto a los deslizadores se dibujan los ejes X, Y y Z. Cada pieza que llega puede llevar un giro distinto (hasta 12, en el orden que se elija, y vuelta a empezar); una pieza sin giro ni movimiento pasa sin tocarla. También la desplaza hasta 15 cm en X (a lo ancho de la cinta) y en Y (en el avance); sigue así por las cintas y las máquinas trabajan sobre ella donde esté. Las máquinas que van detrás trabajan sobre la cara que queda arriba.
- **Torno**: el torno levanta la pieza, la hace girar y una cuchilla sigue el perfil que se dibuje a mano o por puntos (de 2 a 14), unidos con rectas o con curvas. Las medidas van en % de la pieza o a medida, en centímetros (altura y diámetro), y entonces se conservan aunque cambie el tamaño de la pieza. Hay perfiles ya hechos: eje, peón, polea, cono, bola y botella. Funciona con cualquier forma; para una pieza de revolución completa se parte de una barra redonda o un cilindro.
- **Estación de montaje**: un brazo pone las piezas de una en una sobre la base, y cada una conserva su forma, color y mecanizado. Une dos tipos distintos o una cantidad de piezas. También monta por niveles (hasta 6 niveles y 12 piezas): las primeras forman el nivel 1, las siguientes van encima, y si un manipulador las ha desplazado, cada una se pone en ese sitio. Las de un mismo nivel se apoyan siempre en el de abajo; si dos chocan, la última se aparta lo justo. También se puede elegir en qué pieza se apoya cada una, para encajarlas dentro del conjunto (por ejemplo, las paredes de una caja sobre su base).
- **Traslados continuos**: las piezas entran y salen de cada equipo deslizándose, también cuando llegan de lado, con el robot o al buffer. Ese traslado va dentro del tiempo del equipo, así que no cambia la producción.
- **Brazo robot**: coge piezas de una casilla y las deja en otra, por ejemplo de una cinta a otra distinta. Se elige el origen, el destino, qué piezas coge (todas, las de un tipo, las buenas o las defectuosas) y el tiempo de ida y vuelta. Llega a dos casillas de distancia.
- **Salidas**: las piezas se apilan sobre el palé tal como llegan, con su forma, su color y su postura, y las defectuosas en rojo. Solo van en caja las que han pasado por la estación de empaquetado. Al llenarse, la siguiente pieza empieza otro palé.
- **Cartel**: es un equipo más de la barra. Se coloca en una casilla libre, y se mueve, se gira y se elimina como los demás. Al seleccionarlo se escribe su texto, de hasta 40 letras (el nombre del alumno, del grupo o de la planta). Puede haber varios y se guardan con la planta. No interviene en la producción.
- **Bloqueo**: en el modo avanzado, cada equipo tiene una casilla «Bloqueo», y también la parrilla (en «Editar planta», junto a las columnas y las filas). Se guarda con la planta. Fuera de ese modo, un equipo bloqueado se puede ver pero no modificar, mover, girar ni eliminar, y una parrilla bloqueada no cambia de tamaño.
- **Modo avanzado**: se activa al escribir una palabra clave en el cartel, hasta pulsar «Salir» o recargar la página. El código solo contiene sus huellas SHA-256. Si el texto empieza por «*», se escribe oculto. Solo en este modo aparecen el programa de control (sus reglas actúan siempre, aunque no se vean), la comparación de turnos de 8 horas, las imágenes de las piezas que entran y de cómo quedan al salir (sin embalaje) y las opciones de guardar y abrir la planta en un archivo `.json`. Fuera de él, la planta se sigue recordando en el navegador.
- **Modo edición**: con «Editar planta» se añaden, mueven (arrastrando), giran, renombran y eliminan equipos. Al moverlos conservan sus ajustes y sus reglas. Fuera de ese modo el trazado queda bloqueado y solo se ajusta, se programa y se ve funcionar.
- **Ajustes de cada equipo**: tiempo por pieza, variación, averías, capacidad, velocidad, defectos.
- **Programa de control**: reglas «si… entonces parar/arrancar… hasta que…» que leen sensores (piezas dentro, piezas contadas, avería, bloqueo, interruptor…), con segunda condición (y/o) y temporización. Cada regla se muestra como esquema de contactos (KOP) que se ilumina en directo.
- **Resultados**: piezas por hora, piezas en curso, tiempo de paso, rechazo, estado de cada máquina y cuello de botella.
- **Comparar**: simula al instante un turno de 8 horas y guarda las pruebas para compararlas.

## Lógica del programa

Una regla está activa si `(A y/o B, o ya estaba activa) y no FIN`; sin condición de fin, solo mientras se cumpla `A y/o B`. Un equipo se para si alguna regla de paro está activa. Si tiene reglas de arranque, solo funciona cuando alguna de ellas está activa. Un buffer parado sigue admitiendo piezas, pero no las suelta.

## Modelo

Una casilla equivale a 1 m y el paso de cálculo es de 0,1 s. Los tiempos varían de forma triangular y las averías y reparaciones son exponenciales. Es un modelo simplificado para aprender y comparar.

## Ejercicios por URL

Los ficheros de `ejercicios/` se abren añadiendo su nombre a la dirección, sin `.json`: `https://maalarconz.github.io/industria/mecanizado` o `https://maalarconz.github.io/industria/?mecanizado` (también valen `?ejercicio=mecanizado` y `?f=mecanizado`). La palabra `new` está reservada: `https://maalarconz.github.io/industria/new` (o `?new`) abre la parrilla vacía y se quita de la dirección, así que al refrescar sigue el trabajo actual. Para crear uno, entra en el modo avanzado, pulsa «Guardar» y sube el archivo `.json` a esa carpeta con el nombre que quieras.

## Uso

Abre `index.html` en el navegador o visita la demo. Los ejercicios por URL necesitan un servidor web, como GitHub Pages.

La vista 3D usa [three.js](https://threejs.org) 0.180.0 y la carga de jsDelivr, así que necesita conexión. Sin ella, o si el navegador no tiene WebGL, se muestra un dibujo sencillo con la misma simulación. Si el dispositivo va justo, baja sola la resolución y, al final, las sombras.

| Acción | Cómo |
|---|---|
| Mover un equipo (en modo edición) | Arrastrarlo, o botón «Mover» y tocar la casilla |
| Recorrer la planta en primera persona | «POV»: un robot anda por la planta y se ve por sus ojos. En el ordenador, ratón para mirar, W A S D o flechas para andar, clic izquierdo (o E) para coger una pieza y dejarla en una cinta, un equipo libre, una salida o el suelo, clic derecho o Espacio para saltar, Mayús para correr, rueda para acercar, N para ir a la siguiente estación, V para ver el robot, P para la pausa y Esc para salir. En el móvil, el mando para andar, arrastrar para mirar y los botones «Coger» y «Saltar» |
| Girar la vista 3D | Arrastrar el fondo con «Girar» marcado, o girar dos dedos |
| Mover toda la planta | Con dos dedos, con el botón derecho del ratón o arrastrando el fondo con «Mover» marcado |
| Acercar o alejar | Botones + y −, dos dedos o rueda del ratón |
| Girar el equipo seleccionado | Botón «Girar» o tecla R |
| Eliminarlo | Botón «Eliminar» o tecla Supr |
| Deshacer | Botón «Deshacer» o Ctrl+Z |
