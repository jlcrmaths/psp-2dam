# Apartado 2 – Servidor concurrente: un hilo por cliente

En este apartado el servidor atiende a cada cliente en un hilo distinto. Cada ejemplo y cada ejercicio es un proyecto de NetBeans con varias clases, cada una en su fichero dentro del paquete del proyecto. Siempre aparecen `Servidor`, `HiloServidor` (la tarea que atiende a un cliente) y `Cliente`; algunos añaden más clases. Servidor y cliente son programas distintos que se ejecutan a la vez: se arranca primero el servidor y después los clientes. Usa el puerto 12349.

Para empezar un ejercicio puedes partir del proyecto base: **[descarga Plantilla.zip](Plantilla.zip)**, descomprímelo y ábrelo en NetBeans con Archivo > Abrir proyecto. Trae `Servidor`, `HiloServidor`, `Cliente`, `SimuladorClientes` y `RecursoCompartido` ya preparadas; tú escribes la conversación y los datos compartidos.

### Ejemplo: atención al cliente (proyecto `ServidorMultiCliente`)

Una empresa tiene un servicio de atención al cliente por teléfono. Si hubiera una sola persona contestando, mientras habla con alguien los demás tendrían que esperar. Por eso hay una centralita que recibe las llamadas y asigna cada una a un agente. La centralita no se queda hablando: asigna la llamada y vuelve a esperar la siguiente.

En el programa pasa lo mismo:

- La centralita es el `Servidor`. Espera conexiones y no atiende él mismo a nadie.
- Cada llamada que llega es un cliente que se conecta.
- Asignar la llamada a un agente es crear un hilo con un `HiloServidor` y arrancarlo.
- El registro de llamadas, que es uno solo y lo usan todos los agentes, es el `RecursoCompartido`.

Cuando un cliente se conecta, su hilo apunta la llamada en el registro, le envía el saludo «Hola desde el servidor (4)» y cierra la conexión. El registro cuenta las llamadas y muestra en el servidor «Clientes atendidos:» seguido del número. Como todos los hilos usan el mismo contador, el método que lo suma es `synchronized`: solo apunta un agente cada vez.

El `Cliente` se conecta, lee el saludo, lo muestra y termina.

Para probarlo, ejecuta primero `Servidor` y después `Cliente` varias veces. Observa cómo sube el contador en la salida del servidor. El servidor no termina solo: deténlo con el botón de parar de NetBeans antes de ejecutar otro servidor, porque todos usan el mismo puerto.

## Ejercicio 1: cada llamada con su nombre (proyecto `ClientesConNombre`)

El servicio de atención al cliente funciona, pero en el registro no se sabe qué llamada se está atendiendo. Parte del ejemplo y modifícalo para que cada llamada tenga un nombre: «Cliente 1», «Cliente 2», «Cliente 3»...

- El servidor numera las llamadas según llegan y da ese nombre al hilo que atiende cada una.
- El saludo que recibe el cliente incluye el nombre: «Hola Cliente 1 desde el servidor».
- Antes de mostrar el contador, el registro indica a quién ha atendido: «Cliente 1 atendido».

Ejecuta el cliente varias veces y comprueba que cada una recibe un saludo con un número distinto.

### Pistas
El nombre se le puede dar a un hilo en el momento de crearlo. Solo el servidor sabe cuántas llamadas han llegado, así que la numeración va en su bucle. Cualquier código puede preguntar cómo se llama el hilo que lo está ejecutando, sin necesidad de recibir el nombre como parámetro.

### Más ayuda
El constructor de `Thread` admite un segundo argumento de tipo `String`: el nombre del hilo. En `Servidor`, declara una variable `int i` que empiece en 1 antes del `while` y súmale 1 después de arrancar cada hilo. En `HiloServidor` y en `RecursoCompartido`, usa `Thread.currentThread().getName()`. El `Cliente` no cambia.

### Paso a paso
1. Crea el proyecto `ClientesConNombre`, el paquete `connombre` y copia las cuatro clases del ejemplo.
2. En el `main` de `Servidor`, antes de todo, declara `int i = 1;`.
3. Cambia la creación del hilo por `new Thread(new HiloServidor(socket, recurso), "Cliente " + i).start();`.
4. Debajo, dentro del `while`, añade `i++;`.
5. En `HiloServidor`, cambia el saludo por `"Hola " + Thread.currentThread().getName() + " desde el servidor"`.
6. En el método `incrementarClientes()` de `RecursoCompartido`, antes de mostrar el contador, muestra `Thread.currentThread().getName() + " atendido"`.
7. Ejecuta primero `Servidor` y después `Cliente` varias veces.

## Ejercicio 2: frase (des)motivadora (proyecto `FraseMotivadora`)

Aplicación cliente-servidor con hilos para manejar muchas conexiones a la vez, y un simulador que lanza varios clientes de forma concurrente. Tres programas principales:

- `Servidor`: acepta clientes y atiende a cada uno en su propio hilo.
- `Cliente`: se conecta al servidor, hace una solicitud y muestra la respuesta recibida.
- `SimuladorClientes`: lanza varios clientes al mismo tiempo.

El servidor guarda dos frases: una motivadora y otra desmotivadora. Cuando un cliente se conecta, el servidor le pregunta qué tipo de frase quiere y, cuando el cliente responde, le envía la frase correspondiente. El simulador pide al usuario cuántos clientes lanzar, los inicia de forma concurrente y espera a que todos terminen antes de volver a preguntar. Si el usuario escribe 0, el programa termina.

¿Te ayudo con la frase desmotivadora? «No vas a aprobar el examen ni de broma».

Ejecuta el simulador varias veces seguidas y comprueba que cada cliente recibe la frase del tipo que ha pedido.

### Pistas
Aquí el servidor habla primero (la pregunta) y el cliente contesta con su elección; después el servidor envía la frase. Cada mensaje es una línea. Cada cliente se atiende en un hilo del servidor: el `main` del servidor solo acepta clientes y lanza hilos. El cliente también es un hilo, para poder lanzar muchos desde el simulador. La elección viaja como texto y el servidor tiene que convertirla en número. Para decidir qué frase enviar según la elección, piensa en un `if` o en un `switch`. El simulador repite mientras el usuario no escriba 0, y espera con `join()` a que terminen todos los hilos de cada tanda.

### Más ayuda
En `Servidor`: `ServerSocket` en el puerto 12349 y un `while (true)` que hace `accept()` y lanza `new Thread(new HiloServidor(socket)).start()`. En `HiloServidor` (implementa `Runnable`): guarda el `Socket` que recibe en el constructor y guarda las dos frases en constantes. En `run()`, crea `br` y `pw`, envía la pregunta con `println()`, lee la elección con `readLine()`, conviértela con `Integer.parseInt` y envía la frase según su valor (por ejemplo, 0 para la motivadora y 1 para la desmotivadora). En `Cliente` (implementa `Runnable`): crea el `Socket` y los canales dentro de `run()`, lee la pregunta y muéstrala, elige 0 o 1 al azar con `new Random().nextInt(2)`, envíala con `println()`, lee la frase y muéstrala. En `SimuladorClientes`: un `do...while` que pregunta cuántos clientes lanzar con un `Scanner`, crea un array de hilos con un `Cliente` cada uno y un nombre propio, los arranca con `start()` y espera a todos con `join()`.

### Paso a paso
1. Crea el proyecto `FraseMotivadora` y el paquete `frases`.
2. Crea la clase `HiloServidor` e indica que implementa `Runnable`. Declara el campo `Socket socket` y dos constantes de texto con la frase motivadora y la desmotivadora (la desmotivadora puede ser «No vas a aprobar el examen ni de broma»). Crea el constructor, que recibe el `Socket` y lo guarda.
3. En `run()`, crea `br` y `pw` a partir del socket (con autoFlush) y envía con `pw.println()` la pregunta: «¿Qué tipo de frase deseas? (0 = motivadora, 1 = desmotivadora)».
4. Lee la elección con `br.readLine()` y conviértela con `Integer.parseInt` en una variable `int eleccion`.
5. Envía con `pw.println()` la frase motivadora si `eleccion` vale 0, la desmotivadora si vale 1 y «Opción no válida.» en otro caso.
6. Rodea todo con un `try` y un `catch (IOException e)` que muestre el error por `System.err`.
7. Crea la clase `Servidor` con su `main`. Abre un `ServerSocket` en el puerto 12349 y muestra «Servidor escuchando en el puerto 12349».
8. Dentro de un `while (true)`, haz `accept()` para obtener el `Socket`, muestra «Cliente conectado.» y lanza `new Thread(new HiloServidor(socket)).start()`. Rodea todo con `try` y `catch (IOException e)`.
9. Crea la clase `Cliente` e indica que implementa `Runnable`.
10. En su `run()`, conéctate a `"localhost"` y 12349 y crea `br` y `pw`.
11. Lee la pregunta con `br.readLine()` y muéstrala.
12. Genera la elección con `new Random().nextInt(2)`. Muestra el nombre del hilo con `Thread.currentThread().getName()` y el tipo de frase que ha elegido.
13. Envía la elección con `pw.println()`, lee la frase con `br.readLine()` y muéstrala.
14. Crea la clase `SimuladorClientes` con su `main` y `throws InterruptedException`. Dentro de un `do...while`, pregunta con un `Scanner` cuántos clientes lanzar (0 para salir).
15. Crea un array de hilos de ese tamaño. Con un `for`, crea cada hilo con `new Thread(new Cliente(), "Cliente" + número)` y arráncalo con `start()`.
16. Con otro `for`, espera a todos con `join()` y muestra «Simulación de clientes terminada.». El `do...while` repite mientras el número de clientes no sea 0.
17. Ejecuta primero `Servidor` y después `SimuladorClientes`. Lanza varias tandas de clientes y comprueba la salida de los dos.

## Ejercicio 3: farmacia (proyecto `Farmacia`)

Una farmacia, «FarmaciaViva», vende tres productos: paracetamol, ibuprofeno y vitamina C. Al abrir tiene 10 unidades de cada uno. Los clientes llegan a la vez por la red y todos compran en la misma farmacia, así que el stock tiene que ser siempre correcto aunque compren muchos a la vez.

Programas:

- `Servidor`: acepta clientes y atiende a cada uno en su propio hilo. Hay una sola farmacia para todos los clientes.
- `Cliente`: elige un producto al azar y pide 1 o 2 unidades. Muestra qué ha pedido y la respuesta de la farmacia.
- `SimuladorClientes`: menú que lanza el número de clientes que se pida, a la vez, y espera a que terminen. Con la opción 2 el programa termina.

El servidor da la bienvenida, pregunta el producto y después cuántas unidades. Si hay stock suficiente, descuenta las unidades y confirma la compra. Si no hay, avisa del stock que queda. Si el producto no existe, dice «Producto no encontrado.». Después de cada compra, el servidor muestra el stock de los tres productos.

Lanza clientes hasta que se agote algún producto y comprueba que ninguno vende unidades que no existen.

### Pistas
Aquí el servidor habla primero (bienvenida y pregunta del producto), el cliente contesta, el servidor pregunta las unidades, el cliente contesta y el servidor envía el resultado. Hay cinco mensajes y cada uno es una línea. La farmacia es un objeto que crea el `main` del servidor una sola vez y se pasa a cada hilo. Si dos hilos compraran a la vez, podrían leer el mismo stock y vender de más: la compra debe hacerse de uno en uno. Para actuar según el producto, piensa en un `switch` con una rama por producto. El cliente lee y no muestra el saludo y la pregunta, porque solo le interesa contestar.

### Más ayuda
En `Farmacia`: tres campos `int` con el stock (10 cada uno) y un método `procesarCompra(String producto, int cantidad)` declarado con `synchronized` que devuelve un `String`. Dentro, un `switch` sobre el producto; en cada `case`, un `if` que comprueba si el stock es mayor o igual que la cantidad, y entonces resta y devuelve la confirmación, y si no, devuelve el aviso con el stock disponible; el `default` devuelve «Producto no encontrado.». Al final, muestra el stock y devuelve el resultado. En `Servidor`: crea una `Farmacia` antes del `while (true)` y pásala al constructor de `HiloServidor` junto con el `Socket`. En `HiloServidor` (implementa `Runnable`): guarda el `Socket` y la `Farmacia`, y en `run()` usa `println()` y `readLine()`, convierte las unidades con `Integer.parseInt` y llama a `procesarCompra`. En `Cliente` (implementa `Runnable`): un método auxiliar que elige un producto de un array con `Math.random()`, y las unidades con `(int) (Math.random() * 2) + 1`. En `SimuladorClientes`: un menú con `Scanner` y `switch`, una lista de hilos con nombres `Cliente1`, `Cliente2`..., `start()` para lanzarlos y `join()` para esperarlos.

### Paso a paso
1. Crea el proyecto `Farmacia` y el paquete `farmacia`.
2. Crea la clase `Farmacia` con tres campos `int` privados (`paracetamol`, `ibuprofeno` y `vitaminaC`), cada uno con valor 10.
3. Añade el método `procesarCompra(String producto, int cantidad)`, que devuelve un `String` y lleva la palabra `synchronized`. Declara dentro `String resultado`.
4. Escribe un `switch (producto)` con un `case` por producto: `"paracetamol"`, `"ibuprofeno"` y `"vitaminaC"`.
5. En cada `case`, comprueba con un `if` que el stock es mayor o igual que `cantidad`. Si lo es, resta la cantidad y guarda en `resultado` «Compra exitosa de ... unidad(es) de ...». Si no, guarda «Stock insuficiente de ... Stock disponible: ...». No olvides el `break`.
6. Añade el `default` con «Producto no encontrado.».
7. Después del `switch`, muestra el stock de los tres productos con `System.out.println` y devuelve `resultado`.
8. Crea la clase `HiloServidor` (implementa `Runnable`) con los campos `Socket socket` y `Farmacia farmacia`, y un constructor que recibe los dos.
9. En `run()`, abre el socket y los canales `br` y `pw` en un `try` con recursos. Envía la bienvenida preguntando por el producto y lee la respuesta.
10. Envía «¿Cuántas unidades desea?», lee la respuesta y conviértela con `Integer.parseInt`.
11. Llama a `farmacia.procesarCompra(producto, cantidad)` y envía el resultado con `pw.println()`. Añade el `catch (IOException e)`.
12. Crea la clase `Servidor` con su `main`: abre un `ServerSocket` en el puerto 12349 y crea una sola `Farmacia`.
13. En un `while (true)`, haz `accept()` y lanza `new Thread(new HiloServidor(socket, farmacia)).start()`.
14. Crea la clase `Cliente` (implementa `Runnable`). En `run()`, conéctate a `"localhost"` y 12349 y crea `br` y `pw`.
15. Lee el saludo del servidor sin mostrarlo. Elige un producto al azar con un método `elegirProductoAleatorio()` y envíalo.
16. Lee la pregunta de las unidades sin mostrarla. Genera 1 o 2 unidades con `Math.random()`, muestra el nombre del hilo, el producto y la cantidad, y envía la cantidad.
17. Lee la respuesta y muéstrala junto con el nombre del hilo.
18. Crea `SimuladorClientes` con un menú: 1 para simular clientes y 2 para terminar. En la opción 1 pregunta cuántos clientes, crea los hilos con nombre «Cliente» más número, arráncalos y después espera a todos con `join()`.
19. Ejecuta primero `Servidor` y después `SimuladorClientes`. Lanza varias tandas hasta que se agote algún producto y comprueba el stock en la salida del servidor.

## Ejercicio 4: Pollos Hermanos (proyecto `PollosHermanos`)

El asador «Pollos Hermanos» recibe encargos por la red. Al abrir tiene 100 pollos asados y 100 raciones de patatas fritas. Muchos clientes encargan a la vez y todos compran en el mismo asador, así que las existencias tienen que ser siempre correctas.

Programas:

- `Servidor`: acepta clientes y atiende a cada uno en su propio hilo. Hay un solo asador para todos.
- `Cliente`: envía su nombre y encarga de 1 a 3 pollos y de 0 a 4 patatas, al azar. Muestra lo que ha encargado.
- `SimuladorClientes`: menú que lanza el número de clientes que se pida, a la vez, y espera a que terminen. Con la opción 2 el programa termina.

El servidor recibe el nombre, pregunta cuántos pollos, después cuántas patatas y al final se despide.

Reglas del asador:

- Si no quedan pollos suficientes, se rechaza todo el encargo y se informa de que no ha sido posible.
- Si hay pollos pero no hay patatas suficientes, se sirven las patatas que queden.
- Si no queda ninguna patata, se avisa y se sirven solo los pollos.
- Las existencias nunca bajan de 0.

De cada encargo, el servidor muestra qué cliente es, los pollos y patatas que ha pedido, lo que se le entrega y, después, los pollos y las patatas que quedan.

Lanza clientes hasta que se agoten los pollos o las patatas y comprueba las cuentas.

### Ampliación: alioli de regalo
Cuando ya funcione, haz una copia del proyecto y añade una promoción:

- Quien encargue 3 pollos, y se le puedan servir, se lleva un alioli de regalo.
- El servidor se lo comunica al cliente al darle las gracias.
- Al terminar el programa, `SimuladorClientes` muestra cuántos aliolis han recibido entre todos los clientes.

El total tiene que ser correcto aunque haya muchos clientes a la vez.

### Pistas
El cliente habla primero (su nombre). Después el servidor pregunta y el cliente contesta dos veces, y el servidor cierra con las gracias. El asador es un objeto que crea el `main` del servidor una sola vez y se pasa a cada hilo. La reserva tiene que hacerse de uno en uno. Hay dos existencias distintas: primero decide si hay pollos y solo entonces mira las patatas. Para las patatas, puedes restar primero y mirar después si el resultado ha quedado por debajo de cero.

### Más ayuda
En `Asador`: dos campos `int` que empiezan en 100 y un método `reserva(int pollos, int patatas, String nombreCliente)` declarado con `synchronized`. Dentro, un `if` para los pollos y, dentro de él, otro para las patatas. Si al restar las patatas el campo queda negativo, la suma de lo pedido y ese número negativo es lo que quedaba; después pon el campo a 0. En `HiloServidor` (implementa `Runnable`): guarda el `Socket` y el `Asador`, lee el nombre con `readLine()`, pregunta con `println()` y convierte las respuestas con `Integer.parseInt`. En `Cliente` (implementa `Runnable`): el nombre llega por el constructor y las cantidades salen de `new Random().nextInt()`. En `SimuladorClientes`: un menú con `Scanner` y `switch` y una lista de hilos que se esperan con `join()` y se vacía al final de cada vuelta.

### Paso a paso
1. Crea el proyecto `PollosHermanos` y el paquete `polloshermanos`.
2. Crea la clase `Asador` con dos campos `int` privados, `pollosAsados` y `patatasFritas`, los dos con valor 100.
3. Añade el método `reserva`, con la palabra `synchronized`, que recibe los pollos, las patatas y el nombre del cliente y no devuelve nada.
4. Si los pollos pedidos son menos o iguales que los que hay, réstalos. Si no, muestra que lo sientes y que no quedan tantos pollos.
5. Dentro del primer caso, si quedan patatas o el cliente no ha pedido ninguna, resta las patatas. Si no, muestra que no quedan patatas.
6. Si después de restar el campo es negativo, muestra cuántas patatas se han servido de verdad y pon el campo a 0. Si no es negativo, muestra el encargo completo.
7. Al final del método, muestra los pollos y las patatas que quedan.
8. Crea la clase `HiloServidor` (implementa `Runnable`) con los campos del socket y del asador, y su constructor.
9. En `run()`, abre el socket y los canales en un `try` con recursos y lee el nombre del cliente.
10. Pregunta los pollos, lee y convierte. Haz lo mismo con las patatas.
11. Llama a `reserva`, envía las gracias y añade el `catch`.
12. Crea la clase `Servidor`: abre el `ServerSocket` en el puerto 12349, crea un solo `Asador` y, en un `while (true)`, acepta y lanza un hilo.
13. Crea la clase `Cliente` (implementa `Runnable`) con un campo para el nombre y su constructor.
14. En `run()`, conéctate, envía el nombre, lee la pregunta, envía los pollos (1 a 3), lee la otra pregunta y envía las patatas (0 a 4).
15. Muestra lo encargado y lee las gracias.
16. Crea `SimuladorClientes` con el menú. En la opción 1 crea los hilos, arráncalos y espera a todos.
17. Ejecuta primero `Servidor` y después `SimuladorClientes`. Lanza tandas grandes hasta agotar existencias.

## Ejercicio 5: restaurante exclusivo (proyecto `Restaurante`)

El restaurante «Exclusivo 25» admite como máximo 25 comensales por día. Solo abre los sábados y los domingos al mediodía, y recibe las reservas por la red.

Programas, como mínimo:

- `Servidor`: gestiona las reservas. Cada cliente tiene un hilo que procesa la suya.
- `Cliente`: elige al azar el día (1 = sábado, 2 = domingo) y de 2 a 6 comensales. No muestra esos números según los genera; después muestra su nombre y para qué día y cuántos comensales pide mesa. Espera a saber el resultado y termina.
- `SimuladorClientes`: menú con dos opciones: 1, lanzar a la vez los clientes que se pidan; 2, terminar. El menú vuelve cuando todos los clientes han terminado.

El servidor pregunta para qué día se quiere reservar y para cuántos comensales. Comprueba de forma sincronizada si hay plazas.

El servidor muestra qué cliente reserva, para qué día, cuántos comensales y las plazas que quedan en los dos días. Si no hay plazas suficientes, indica que no ha sido posible la reserva de ese cliente, para ese día y esos comensales.

### Pistas
Se parece a Pollos Hermanos: el cliente envía primero su nombre y después contesta a dos preguntas. El restaurante es un solo objeto que comparten todos los hilos. Cada día tiene sus propias plazas. Aquí no se sirve una parte: o caben todos o no hay reserva. El hilo del servidor necesita saber si la reserva ha salido bien para contestar una cosa u otra.

### Más ayuda
En `Restaurante`: dos campos `int` que empiezan en 25 y un método `synchronized` que recibe el día, los comensales y el nombre y devuelve un `boolean`. Antes de restar, comprueba el día y las plazas a la vez en la misma condición. En `HiloServidor`: usa lo que devuelve ese método en un `if` para elegir la respuesta. En `Cliente`: el día sale de `new Random().nextInt(2) + 1`; para los comensales, piensa qué número hay que sumar para que el mínimo sea 2.

### Paso a paso
1. Crea el proyecto `Restaurante` y el paquete `restaurante`.
2. Crea la clase `Restaurante` con las plazas del sábado y del domingo, las dos a 25.
3. Añade el método `reservar`, con `synchronized`, que devuelve un `boolean`. Empieza con una variable a `false`.
4. Si el día es 1 y hay plazas suficientes el sábado, resta y cambia la variable a `true`. Haz lo mismo con el día 2 y el domingo.
5. En cualquier otro caso, muestra que no hay plazas, con el nombre, el día y los comensales.
6. Muestra las plazas que quedan en los dos días y devuelve la variable.
7. Crea `HiloServidor` (implementa `Runnable`): lee el nombre, pregunta el día y los comensales, llama a `reservar` y responde según el resultado.
8. Crea `Servidor`: puerto 12349, un solo `Restaurante` y un hilo por cliente.
9. Crea `Cliente` (implementa `Runnable`): envía el nombre, contesta las dos preguntas, muestra lo que pide y lee la respuesta.
10. Crea `SimuladorClientes` con el menú y espera a los hilos con `join()`.
11. Ejecuta primero `Servidor` y después `SimuladorClientes`. Lanza clientes hasta que se llene algún día.
