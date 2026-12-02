<!-- html -->
  <h2>Servidor concurrente</h2>
  <p>PSP · 2º DAM · Unidad 2 · Apartado 2</p>

--

<!-- html -->
  <h3>Objetivo de la clase</h3>
  <ul>
    <li>Entender por qué un servidor con un solo hilo no sirve</li>
    <li>Atender a <b>varios clientes a la vez</b> con un hilo para cada uno</li>
    <li>Conocer las tres piezas: <code>Servidor</code>, <code>HiloServidor</code> y <code>RecursoCompartido</code></li>
    <li>Saber por qué lo que comparten los hilos debe ir <b>sincronizado</b></li>
  </ul>

---

<!-- html -->
  <h3>El problema: un cliente cada vez</h3>
  <p>Hasta ahora nuestro servidor atendía a <b>un solo cliente</b> y después terminaba.</p>
  <p class="fragment">Un servidor de verdad no puede hacer eso: mientras habla con el cliente 1, el cliente 2 <b>tiene que esperar</b> a que acabe.</p>
  <p class="fragment caja">Como un servicio de atención al cliente con una sola persona al teléfono: mientras habla con alguien, los demás esperan.</p>

--

<!-- html -->
  <h3>La idea: un servicio de atención al cliente</h3>
  <ul>
    <li>El programa principal del servidor es la <b>centralita</b>: solo <b>recibe</b> las llamadas (los clientes que se conectan).</li>
    <li class="fragment">Cada llamada se <b>asigna a un agente</b>: eso es crear un <b>hilo</b> que se ocupa solo de ese cliente.</li>
    <li class="fragment">La centralita vuelve a esperar la siguiente llamada. No se queda hablando con nadie.</li>
    <li class="fragment">Así se atienden varias llamadas <b>a la vez</b>.</li>
  </ul>
  <p class="fragment caja">Es lo que aprendiste en la unidad 1: un hilo por tarea. Ahora la tarea es «atender una llamada».</p>

--

<!-- html -->
  <h3>Animación: llegan las llamadas</h3>
  <div class="escena-hilos">
    <div class="col">
      <div class="equipo fragment" data-fragment-index="1">📞<br><span class="peque">Cliente 1</span></div>
      <div class="equipo fragment" data-fragment-index="2">📞<br><span class="peque">Cliente 2</span></div>
      <div class="equipo fragment" data-fragment-index="3">📞<br><span class="peque">Cliente 3</span></div>
    </div>
    <div class="flechas">⇄</div>
    <div class="caja-servidor">
      <div class="icono">🎧</div><b>Servidor (centralita)</b>
      <div class="peque">el bucle espera con <code>accept()</code></div>
      <div class="hilo fragment" data-fragment-index="1">hilo 1: llamada del Cliente 1</div>
      <div class="hilo fragment" data-fragment-index="2">hilo 2: llamada del Cliente 2</div>
      <div class="hilo fragment" data-fragment-index="3">hilo 3: llamada del Cliente 3</div>
    </div>
  </div>
  <p class="fragment caja" data-fragment-index="4">Cada llamada se asigna a un hilo solo para ella. El bucle del servidor queda libre para la siguiente.</p>

---

<!-- html -->
  <h3>Las tres piezas</h3>
  <div class="nuevo">
  <div class="nuevo-item"><span class="etiqueta">Clase</span><p><code>Servidor</code>: tiene el <code>main</code>. Abre el <code>ServerSocket</code>, espera clientes con <code>accept()</code> y arranca un hilo por cada uno. Es la centralita.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Clase</span><p><code>HiloServidor</code>: implementa <code>Runnable</code>. Su método <code>run()</code> atiende a <b>un</b> cliente. Es la llamada asignada a un agente.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Clase</span><p><code>RecursoCompartido</code>: un objeto que usan <b>todos</b> los hilos a la vez (aquí, el registro de llamadas: un contador de clientes). Sus métodos son <code>synchronized</code>.</p></div>
  </div>

--

<!-- html -->
  <h3>El servidor: el bucle que acepta clientes</h3>
  {{codigo: ServidorMultiCliente/Servidor.java :: 9-17 @@ 1|2|4|6|7-8|9}}
  <ol class="peque">
    <li class="fragment">Abre el puerto 12349, como en todos los servidores.</li>
    <li class="fragment">Crea <b>un solo</b> <code>RecursoCompartido</code>. Será el mismo para todos los clientes.</li>
    <li class="fragment">Muestra un aviso: el servidor está listo.</li>
    <li class="fragment">El <code>while (true)</code> no acaba nunca: el servidor siempre espera clientes.</li>
    <li class="fragment">El método <code>accept()</code> de la clase <code>ServerSocket</code> espera hasta que llega un cliente y devuelve su <code>Socket</code>. Luego crea un hilo con <code>new Thread(...)</code> y le pasa el <code>Socket</code> de ese cliente y el recurso compartido. El método <code>start()</code> de la clase <code>Thread</code> lo arranca.</li>
    <li class="fragment">Se cierra la llave y el bucle vuelve arriba a esperar al siguiente cliente.</li>
  </ol>

--

<!-- html -->
  <h3>Esquema: cómo funciona por dentro</h3>
  <ol>
    <li class="fragment">Se publica el puerto con <code>ServerSocket</code> (una sola vez).</li>
    <li class="fragment">El bucle espera con <code>accept()</code>. Cuando llega un cliente se crea su hilo y el bucle vuelve a esperar.</li>
    <li class="fragment">Cada hilo envía y recibe datos con <b>su</b> cliente.</li>
    <li class="fragment">Al terminar, cada hilo cierra <b>su</b> socket. El <code>ServerSocket</code> sigue abierto para los demás.</li>
  </ol>

---

<!-- html -->
  <h3>Qué vamos a programar ahora</h3>
  <p>Ya tenemos el bucle del servidor. Falta lo que hace <b>cada hilo</b> con su cliente. Queremos esto:</p>
  <ul>
    <li class="fragment">Cada vez que se conecta un cliente, el servidor <b>lo cuenta</b> y muestra cuántos clientes lleva atendidos.</li>
    <li class="fragment">Después le <b>envía un saludo</b> por la red.</li>
    <li class="fragment">Por último <b>cierra la conexión</b> con ese cliente. El servidor sigue esperando a los demás.</li>
  </ul>
  <p class="fragment caja">Primero veremos <code>HiloServidor</code>, que atiende al cliente. Después veremos <code>RecursoCompartido</code>, que lleva la cuenta de todos.</p>

--

<!-- html -->
  <h3>El hilo: sabe con quién habla</h3>
  {{codigo: ServidorMultiCliente/HiloServidor.java :: 4-13 @@ 1-4|6-10}}
  <ol class="peque">
    <li class="fragment">La clase implementa <code>Runnable</code>, como en la unidad 1. Guarda dos cosas: el <code>Socket</code> de <b>su</b> cliente y el recurso compartido.</li>
    <li class="fragment">El constructor las recibe y las guarda. Así cada hilo sabe con quién habla.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo: atiende a un cliente</h3>
  {{codigo: ServidorMultiCliente/HiloServidor.java :: 15-28 @@ 1-3|4|6-8|9|11-13}}
  <ol class="peque">
    <li class="fragment">El trabajo va en el método <code>run()</code> de la interfaz <code>Runnable</code>, dentro de un <code>try</code>.</li>
    <li class="fragment">Avisa al recurso compartido: «un cliente más». Es el único punto donde todos los hilos se encuentran.</li>
    <li class="fragment">Crea el <code>PrintWriter</code> para hablar con el cliente y le envía un saludo.</li>
    <li class="fragment">Cierra el <code>Socket</code> de este cliente: ya está atendido.</li>
    <li class="fragment">Si algo falla, lo muestra por pantalla. El fallo de un cliente no tumba a los demás.</li>
  </ol>

---

<!-- html -->
  <h3>¿Por qué un recurso compartido sincronizado?</h3>
  <p>Todos los hilos usan el <b>mismo</b> contador. Si dos hilos hacen <code>contadorClientes++</code> a la vez, pueden pisarse y perder una cuenta.</p>
  <p class="fragment">La unidad 1 ya nos dio la solución: <code>synchronized</code>. Solo <b>un hilo</b> a la vez puede estar dentro del método; los demás esperan su turno.</p>

--

<!-- html -->
  <h3>Animación: un hilo a la vez</h3>
  <div class="escena-hilos">
    <div class="col">
      <div class="hilo fragment" data-fragment-index="1">hilo 1</div>
      <div class="hilo fragment" data-fragment-index="1">hilo 2</div>
      <div class="hilo fragment" data-fragment-index="1">hilo 3</div>
    </div>
    <div class="flechas">➜</div>
    <div class="recurso">
      <b>RecursoCompartido</b><br>
      <span class="peque">contadorClientes</span><br>
      <span class="contador">
        <span class="fragment fade-out" data-fragment-index="2">0</span>
        <span class="fragment fade-in-then-out" data-fragment-index="2">1</span>
        <span class="fragment fade-in-then-out" data-fragment-index="3">2</span>
        <span class="fragment" data-fragment-index="4">3</span>
      </span>
    </div>
  </div>
  <ol class="peque">
    <li class="fragment" data-fragment-index="1">Los tres hilos llegan a la vez a <code>incrementarClientes()</code>.</li>
    <li class="fragment" data-fragment-index="2">Entra el hilo 1 y cuenta: <b>1</b>. Los otros dos esperan.</li>
    <li class="fragment" data-fragment-index="3">Sale el 1, entra el 2: <b>2</b>.</li>
    <li class="fragment" data-fragment-index="4">Entra el 3: <b>3</b>. Ninguna cuenta se ha perdido.</li>
  </ol>

--

<!-- html -->
  <h3>El recurso compartido</h3>
  {{codigo: ServidorMultiCliente/RecursoCompartido.java :: 1-10 @@ 3|5|6|7-8}}
  <ol class="peque">
    <li class="fragment">El contador, privado: solo se toca desde los métodos de esta clase.</li>
    <li class="fragment">El método es <code>synchronized</code>: un solo hilo a la vez.</li>
    <li class="fragment">Suma 1 al contador.</li>
    <li class="fragment">Muestra cuántos clientes se han atendido.</li>
  </ol>
  <p class="fragment caja">El contador está dentro del objeto y es <b>el mismo objeto</b> para todos los hilos, porque el <code>Servidor</code> lo crea una vez y se lo pasa a cada <code>HiloServidor</code>.</p>

--

<!-- html -->
  <h3>El cliente: se conecta y lee el saludo</h3>
<pre><code class="language-java" data-trim data-line-numbers="1|2|3-5|6">public static void main(String[] args) throws Exception {
    Socket s = new Socket("localhost", 12349);
    BufferedReader br =
            new BufferedReader(new InputStreamReader(
                    s.getInputStream()));
    String linea = br.readLine();</code></pre>
  <ol class="peque">
    <li class="fragment">El cliente de este ejemplo es una clase con su <code>main</code>. No es un hilo.</li>
    <li class="fragment">Crea el <code>Socket</code> para conectarse: <code>localhost</code> es este mismo ordenador y 12349 es el puerto del servidor.</li>
    <li class="fragment">El método <code>getInputStream()</code> de la clase <code>Socket</code> da el canal de entrada. <code>InputStreamReader</code> y <code>BufferedReader</code> permiten leer líneas de texto.</li>
    <li class="fragment">El método <code>readLine()</code> de la clase <code>BufferedReader</code> espera el saludo del servidor.</li>
  </ol>

--

<!-- html -->
  <h3>El cliente: muestra el saludo y cierra</h3>
  {{codigo: ServidorMultiCliente/Cliente.java :: 12-15 @@ 1|2-3}}
  <ol class="peque">
    <li class="fragment">Muestra por pantalla lo que ha dicho el servidor.</li>
    <li class="fragment">Cierra el lector y el <code>Socket</code>: la conversación ha terminado.</li>
  </ol>
  <p class="fragment caja">Ejecuta primero <code>Servidor</code> y después <code>Cliente</code> varias veces: el contador de clientes atendidos sube.</p>

---

<!-- html -->
  <h3>Ejercicio 1: cada llamada con su nombre</h3>
  <p>En el registro no se sabe qué llamada se está atendiendo. Modifica el ejemplo para que cada una tenga nombre:</p>
  <ul>
    <li>El hilo de cada llamada se llama «Cliente 1», «Cliente 2», «Cliente 3»...</li>
    <li>El saludo incluye el nombre: «Hola Cliente 1 desde el servidor».</li>
    <li>Antes del contador, el registro muestra «Cliente 1 atendido».</li>
  </ul>

--

<!-- html -->
  <h3>Solución: el servidor pone el nombre</h3>
  {{codigo: ClientesConNombre/Servidor.java :: 9-20 @@ 1|8|9-10|11}}
  <ol class="peque">
    <li class="fragment">Una variable <code>i</code> para numerar las llamadas. Empieza en 1 y está <b>antes</b> del <code>while</code>.</li>
    <li class="fragment"><code>accept()</code> espera la siguiente llamada, como en el ejemplo.</li>
    <li class="fragment">El segundo dato del constructor de la clase <code>Thread</code> es el <b>nombre</b> del hilo.</li>
    <li class="fragment">Suma 1: la siguiente llamada tendrá otro número.</li>
  </ol>

--

<!-- html -->
  <h3>Solución: el saludo con el nombre</h3>
  {{codigo: ClientesConNombre/HiloServidor.java :: 20-22}}
  <p class="fragment">El método <code>currentThread()</code> de la clase <code>Thread</code> devuelve el hilo que está ejecutando esa línea. Su método <code>getName()</code> devuelve el nombre.</p>

--

<!-- html -->
  <h3>Solución: el registro muestra quién se atiende</h3>
  {{codigo: ClientesConNombre/RecursoCompartido.java :: 5-11 @@ 3-4}}
  <p class="fragment">Antes del contador, el registro muestra el nombre del hilo que lo está usando, con la misma pareja de métodos.</p>
  <p class="fragment caja">El número del nombre y el del contador pueden no coincidir: «Cliente 2» puede llegar al registro antes que «Cliente 1».</p>

---

<!-- html -->
  <h3>Ampliamos el ejercicio 1: una llamada con diálogo</h3>
  <p>Ahora el cliente no solo se conecta: <b>mantiene una conversación</b> y el servidor mide cuánto dura. Partimos de la <b>Plantilla</b>, con sus cinco clases:</p>
  <ul>
    <li><b>Servidor</b>: acepta clientes y lanza un hilo para cada uno. Pone nombre al hilo, como en el ejercicio 1.</li>
    <li><b>HiloServidor</b>: atiende la llamada, mide cuánto dura y se lo dice al cliente con la media.</li>
    <li><b>RecursoCompartido</b>: cuenta las llamadas, suma sus tiempos y calcula la media.</li>
    <li><b>Cliente</b>: saluda, habla un rato y se despide.</li>
    <li><b>SimuladorClientes</b>: lanza muchos clientes a la vez. Viene hecho en la Plantilla.</li>
  </ul>

--

<!-- html -->
  <h3>Antes de programar: los turnos</h3>
  <ol>
    <li class="fragment"><b>Cliente</b> habla: «Hola». <b>Servidor</b> escucha.</li>
    <li class="fragment"><b>Servidor</b> habla: «Hola Cliente 1», con el nombre de su hilo. <b>Cliente</b> lo lee y lo muestra.</li>
    <li class="fragment"><b>Cliente</b> se calla un rato: de 1 a 5 segundos al azar. Es lo que dura la conversación.</li>
    <li class="fragment"><b>Cliente</b> habla: «Adiós». <b>Servidor</b> escucha.</li>
    <li class="fragment"><b>Servidor</b> habla: «Adiós Cliente 1, la llamada ha durado 3 segundos. Media hasta ahora: 2.5 segundos». <b>Cliente</b> lo lee y lo muestra.</li>
  </ol>
  <p class="fragment caja">Cada <code>println()</code> tiene su <code>readLine()</code> en el otro programa.</p>

--

<!-- html -->
  <h3>Piensa antes de programar</h3>
  <ol>
    <li class="fragment">¿Quién pone el nombre «Cliente 1»: el cliente o el servidor? ¿Dónde se le da al hilo?</li>
    <li class="fragment">¿Quién espera ese rato al azar: el cliente o el servidor?</li>
    <li class="fragment">El servidor no sabe cuánto va a tardar el cliente. ¿Cómo puede saber cuánto ha durado la llamada?</li>
    <li class="fragment">¿Qué dos datos tiene que guardar el recurso compartido para calcular la media?</li>
    <li class="fragment">La media es «hasta ese momento»: ¿entre cuántas llamadas se calcula? ¿Cómo se la cuenta el servidor al cliente?</li>
    <li class="fragment">Dos llamadas terminan a la vez y las dos suman su tiempo a la vez. ¿Qué puede salir mal?</li>
  </ol>

--

<!-- html -->
  <div class="nuevo">
  <h3>Lo nuevo de esta ampliación (1)</h3>
  <div class="nuevo-item"><span class="etiqueta">Método</span><p>El método <code>random()</code> de la clase <code>Math</code> devuelve un decimal al azar, mayor o igual que 0 y menor que 1. Multiplicado por 5 sale de 0 a menos de 5.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Palabra</span><p><code>(int)</code>: quita los decimales, sin redondear. <code>(int) (Math.random() * 5)</code> da 0, 1, 2, 3 o 4. Con <code>+ 1</code> da de 1 a 5.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Método</span><p>El método <code>sleep()</code> de la clase <code>Thread</code> duerme al hilo los milisegundos que le digas. <code>segundos * 1000</code> los pasa a milisegundos.</p></div>
  </div>

--

<!-- html -->
  <div class="nuevo">
  <h3>Lo nuevo de esta ampliación (2)</h3>
  <div class="nuevo-item"><span class="etiqueta">Método</span><p>El método <code>currentTimeMillis()</code> de la clase <code>System</code> devuelve la hora actual en milisegundos. Restando dos horas sale el tiempo que ha pasado.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Palabra</span><p><code>long</code>: un número entero más grande que <code>int</code>. La hora en milisegundos no cabe en un <code>int</code>.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Palabra</span><p><code>(double)</code>: convierte un número a decimal antes de dividir. <code>7 / 2</code> da 3, pero <code>(double) 7 / 2</code> da 3.5.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Un método que devuelve un dato</b>: <code>double</code> antes del nombre dice que devuelve un decimal, y <code>return media;</code> lo entrega a quien lo llamó.</p></div>
  </div>

--

<!-- html -->
  <h3>El servidor: pone nombre a cada hilo</h3>
  {{codigo: ClientesConTiempo/Servidor.java :: 9-20 @@ 3|9-10|11}}
  <ol class="peque">
    <li class="fragment">Una variable <code>i</code> para numerar las llamadas, antes del <code>while</code>.</li>
    <li class="fragment">El segundo dato del constructor de la clase <code>Thread</code> es el <b>nombre</b> del hilo: «Cliente 1», «Cliente 2»...</li>
    <li class="fragment">Suma 1: la siguiente llamada tendrá otro número.</li>
  </ol>
  <p class="fragment caja">Es el mismo servidor del ejercicio 1.</p>

--

<!-- html -->
  <h3>El cliente: saluda y habla un rato</h3>
  {{codigo: ClientesConTiempo/Cliente.java :: 23-31 @@ 1-2|4-5|6|8-9}}
  <ol class="peque">
    <li class="fragment">Saluda con «Hola», lee la respuesta («Hola Cliente 1») y la muestra con su nombre.</li>
    <li class="fragment">Sortea cuántos segundos hablará, de 1 a 5, y lo muestra.</li>
    <li class="fragment">Habla: el hilo se duerme <code>segundos * 1000</code> milisegundos. El servidor no sabe nada de este número.</li>
    <li class="fragment">Se despide con «Adiós» y lee la respuesta, que trae la duración y la media.</li>
  </ol>
  <p class="fragment caja">El <code>catch</code> ahora es de <code>Exception</code>: <code>Thread.sleep()</code> puede lanzar <code>InterruptedException</code>, además de <code>IOException</code>.</p>

--

<!-- html -->
  <h3>El hilo del servidor: saluda y arranca el reloj</h3>
  {{codigo: ClientesConTiempo/HiloServidor.java :: 26-31 @@ 1|3|4|5-6}}
  <ol class="peque">
    <li class="fragment">El nombre del hilo («Cliente 1») viene del <code>Servidor</code>, igual que en el ejercicio 1.</li>
    <li class="fragment">Lee el saludo del cliente.</li>
    <li class="fragment">Guarda la hora en que empieza la llamada, en un <code>long</code>.</li>
    <li class="fragment">Muestra lo que ha dicho el cliente y le contesta con su nombre.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo del servidor: despedida, duración y media</h3>
  {{codigo: ClientesConTiempo/HiloServidor.java :: 33-41 @@ 1-2|3|4|5-9}}
  <ol class="peque">
    <li class="fragment">Lee la despedida y guarda la hora en que acaba la llamada.</li>
    <li class="fragment">Resta las dos horas y divide entre 1000: los milisegundos pasan a segundos.</li>
    <li class="fragment">Registra la llamada en el recurso compartido, que <b>devuelve la media</b> hasta este momento.</li>
    <li class="fragment">Muestra la despedida y contesta al cliente con el nombre, la duración y la media.</li>
  </ol>

--

<!-- html -->
  <h3>Cómo mide el servidor la llamada</h3>
  <ol>
    <li class="fragment">Llega el «Hola»: <code>inicio</code> = 10:00:00.000.</li>
    <li class="fragment">El cliente habla (se duerme) 3 segundos. El servidor <b>espera</b> en <code>readLine()</code>.</li>
    <li class="fragment">Llega el «Adiós»: <code>fin</code> = 10:00:03.012.</li>
    <li class="fragment"><code>fin - inicio</code> = 3012 milisegundos. Dividido entre 1000 son <b>3</b> segundos: con enteros, la división descarta los decimales.</li>
  </ol>
  <p class="fragment caja">El servidor no sabe cuánto va a hablar el cliente: lo descubre midiendo el tiempo entre el saludo y la despedida.</p>

--

<!-- html -->
  <h3>El recurso compartido: contar y sumar</h3>
  {{codigo: ClientesConTiempo/RecursoCompartido.java :: 1-8 @@ 3-4|6|7-8}}
  <ol class="peque">
    <li class="fragment">Dos datos privados: cuántas llamadas se han atendido y cuántos segundos han hablado entre todas.</li>
    <li class="fragment">El método recibe los segundos de esta llamada y <b>devuelve un <code>double</code></b>: la media. Es <code>synchronized</code>: entra un solo hilo a la vez.</li>
    <li class="fragment">Cuenta una llamada más y suma sus segundos al total.</li>
  </ol>

--

<!-- html -->
  <h3>El recurso compartido: la media</h3>
  {{codigo: ClientesConTiempo/RecursoCompartido.java :: 9-18 @@ 1|2-7|8}}
  <ol class="peque">
    <li class="fragment">La media es el total entre las llamadas contadas. El <code>(double)</code> hace que la división conserve los decimales.</li>
    <li class="fragment">Muestra quién ha hablado, cuántos clientes van y la media hasta ahora.</li>
    <li class="fragment"><code>return</code> entrega la media al <code>HiloServidor</code>, que se la cuenta al cliente.</li>
  </ol>

--

<!-- html -->
  <h3>¿Y si quitamos <code>synchronized</code>?</h3>
  <p>Dos llamadas terminan casi a la vez. El tiempo total vale 7.</p>
  <ol>
    <li class="fragment"><b>Cliente 1</b> lee el tiempo total: <b>7</b>. Todavía no ha escrito.</li>
    <li class="fragment"><b>Cliente 2</b> lee el tiempo total: <b>7</b>. Se ha colado entre la lectura y la escritura.</li>
    <li class="fragment"><b>Cliente 1</b> escribe 7 + 3 = <b>10</b>.</li>
    <li class="fragment"><b>Cliente 2</b> escribe 7 + 4 = <b>11</b>.</li>
  </ol>
  <p class="fragment caja">Se han hablado 3 + 4 = 7 segundos más: el total debería ser <b>14</b>, pero vale <b>11</b>. El tiempo del Cliente 1 se ha perdido, y la media saldrá mal. Es una <b>condición de carrera</b>. Ocurre pocas veces, y por eso es tan peligrosa: una prueba que sale bien no demuestra que esté bien.</p>

--

<!-- html -->
  <h3>El simulador: preparar</h3>
  {{codigo: ClientesConTiempo/SimuladorClientes.java :: 9-12 @@ 1|2|3|4}}
  <ol class="peque">
    <li class="fragment">Un <code>Scanner</code> para leer lo que escribe el usuario por teclado.</li>
    <li class="fragment">Una <code>List</code> de hilos para guardar los clientes que lance.</li>
    <li class="fragment"><code>numCliente</code>: cuántos clientes se han lanzado en total, para no repetir nombres.</li>
    <li class="fragment">La opción del menú. El programa repite hasta que se elige la 2.</li>
  </ol>
  <p class="fragment caja">El menú usa un <code>switch</code>. Lo explicamos en el ejercicio siguiente.</p>

--

<!-- html -->
  <h3>El simulador: crear y arrancar</h3>
  {{codigo: ClientesConTiempo/SimuladorClientes.java :: 22-32 @@ 2-4|5-9}}
  <ol class="peque">
    <li class="fragment">Con la opción 1 pregunta cuántos clientes quiere simular y lee la respuesta.</li>
    <li class="fragment">Por cada uno: crea un hilo con un <code>Cliente</code> llamado «Cliente» más su número, lo guarda en la lista y lo arranca con <code>start()</code>. Todos empiezan casi a la vez.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador: esperar a todos</h3>
  {{codigo: ClientesConTiempo/SimuladorClientes.java :: 41-45 @@ 1-3|5}}
  <ol class="peque">
    <li class="fragment">Recorre la lista y llama a <code>join()</code> de la clase <code>Thread</code> en cada hilo: espera a que todos los clientes terminen antes de volver al menú.</li>
    <li class="fragment">Vacía la lista para la siguiente tanda de clientes.</li>
  </ol>

--

<!-- html -->
  <h3>Pruébalo: muchas llamadas y la media</h3>
  <ol>
    <li>Ejecuta <code>Servidor</code> del proyecto <code>ClientesConTiempo</code>. Muestra «Servidor iniciado...».</li>
    <li>Ejecuta <code>SimuladorClientes</code>, elige la opción 1 y pide 6 clientes.</li>
    <li>Las líneas de los clientes salen <b>mezcladas</b>: cada llamada dura un tiempo distinto.</li>
    <li>Cada cliente recibe «la llamada ha durado X segundos» y la <b>media hasta ahora</b>.</li>
    <li>La media va cambiando: la primera llamada que termina tiene como media su propio tiempo, y la última, la media de todas.</li>
    <li>Suma tú los tiempos y divide entre el número de clientes: comprueba que la última media coincide.</li>
  </ol>
  <p class="fragment caja">Fíjate: el «Cliente 3» del servidor puede no ser el «Cliente3» del simulador. El servidor numera por <b>orden de llegada</b>, y las conexiones no llegan en el mismo orden en que se lanzaron.</p>

---

<!-- html -->
  <h3>Ejercicio 2: frase (des)motivadora</h3>
  <p>Vamos a hacer un servidor de frases con <b>cuatro clases</b>:</p>
  <ul>
    <li><b>Servidor</b>: acepta clientes y lanza un hilo para cada uno.</li>
    <li><b>HiloServidor</b>: le pregunta al cliente qué tipo de frase quiere y se la envía.</li>
    <li><b>Cliente</b>: elige al azar frase motivadora o desmotivadora y muestra la respuesta.</li>
    <li><b>SimuladorClientes</b>: lanza muchos clientes a la vez.</li>
  </ul>

--

<!-- html -->
  <h3>Piensa antes de programar (1): ¿quién hace qué?</h3>
  <ol>
    <li class="fragment">Muchos clientes piden frase a la vez. ¿Cuántos <b>hilos</b> necesita el servidor y quién los crea?</li>
    <li class="fragment">¿Qué hace el <code>main</code> del servidor mientras un hilo atiende a un cliente?</li>
    <li class="fragment">¿Qué necesita el hilo para hablar con su cliente? ¿De dónde lo saca?</li>
    <li class="fragment">¿Los clientes comparten algo entre sí o cada uno va por su lado?</li>
  </ol>
  <p class="fragment caja">Pista: en el ejemplo anterior el registro de llamadas se compartía y por eso era <code>synchronized</code>. Aquí, ¿hace falta algo así?</p>

--

<!-- html -->
  <h3>Piensa antes de programar (2): la conversación</h3>
  <ol>
    <li class="fragment">¿Quién habla primero, el servidor o el cliente?</li>
    <li class="fragment">¿Qué tiene que saber el servidor para elegir la frase? ¿Cómo se lo dice el cliente?</li>
    <li class="fragment">¿Qué pasa si el cliente manda algo que no es ni 0 ni 1?</li>
    <li class="fragment">¿Dónde guardamos las dos frases? ¿Pueden cambiar mientras el servidor funciona?</li>
    <li class="fragment">Cada <code>println()</code> de un programa necesita un <code>readLine()</code> en el otro. ¿Cuántos envíos y lecturas hay en total?</li>
  </ol>
  <p class="fragment caja">Con las respuestas ya tienes el diseño. Ahora lo ordenamos en turnos.</p>

--

<!-- html -->
  <h3>Antes de programar: los turnos</h3>
  <ol>
    <li class="fragment"><b>Servidor</b> habla: «¿Qué tipo de frase deseas?». <b>Cliente</b> escucha.</li>
    <li class="fragment"><b>Cliente</b> habla: envía 0 (motivadora) o 1 (desmotivadora). <b>Servidor</b> escucha.</li>
    <li class="fragment"><b>Servidor</b> habla: envía la frase. <b>Cliente</b> la lee y la muestra.</li>
  </ol>
  <p class="fragment caja">Esta vez habla primero el servidor. Cada <code>println()</code> tiene su <code>readLine()</code> en el otro programa.</p>

--

<!-- html -->
  <div class="nuevo">
  <h3>Lo nuevo de hoy</h3>
  <div class="nuevo-item"><span class="etiqueta">Palabra</span><p><code>static final</code>: una <b>constante</b> de la clase, como el puerto o las frases. Su valor no cambia nunca. Se escribe en MAYÚSCULAS.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>try con recursos</b>: lo que abres entre los paréntesis del <code>try</code> (<code>Socket</code>, <code>br</code>, <code>pw</code>...) se <b>cierra solo</b> al terminar. No hace falta <code>close()</code>.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Palabra</span><p><code>switch</code>: según el valor de una variable, ejecuta el <code>case</code> que coincide. <code>break</code> sale del <code>switch</code>. <code>default</code> se ejecuta si no coincide ninguno.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Clase</span><p><code>Random</code>: su método <code>nextInt(2)</code> devuelve 0 o 1 al azar.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Array de hilos</b>: <code>Thread[]</code> guarda muchos hilos para arrancarlos y esperarlos después.</p></div>
  </div>

--

<!-- html -->
  <h3>Solución: el servidor (1)</h3>
  {{codigo: FraseMotivadora/Servidor.java :: 7-13 @@ 1|4|5-6}}
  <ol class="peque">
    <li class="fragment">La constante <code>PUERTO</code>, con <code>static final</code>.</li>
    <li class="fragment">El <code>ServerSocket</code> se abre dentro del <code>try</code>: se cerrará solo.</li>
    <li class="fragment">Avisa de que escucha.</li>
  </ol>

--

<!-- html -->
  <h3>Solución: el servidor (2)</h3>
  {{codigo: FraseMotivadora/Servidor.java :: 14-24 @@ 1-3|5|7-10}}
  <ol class="peque">
    <li class="fragment">Bucle infinito: <code>accept()</code> espera a un cliente y avisa de que se ha conectado.</li>
    <li class="fragment">Un hilo nuevo atiende a ese cliente, y el servidor vuelve a esperar.</li>
    <li class="fragment">Si el servidor falla, muestra el error con <code>System.err</code>.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo del servidor: sus datos</h3>
  {{codigo: FraseMotivadora/HiloServidor.java :: 9-17 @@ 1|2-5|7-9}}
  <ol class="peque">
    <li class="fragment">Guarda el <code>Socket</code> de su cliente.</li>
    <li class="fragment">Las dos frases son <b>constantes</b>: no cambian nunca.</li>
    <li class="fragment">El constructor recibe el <code>Socket</code> y lo guarda.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo del servidor: pregunta y lee</h3>
  {{codigo: FraseMotivadora/HiloServidor.java :: 19-31 @@ 3-10|11-12|13}}
  <ol class="peque">
    <li class="fragment">El <code>try</code> con recursos abre el <code>Socket</code> y los dos canales. Al terminar el bloque se cierran los tres solos.</li>
    <li class="fragment">Envía la pregunta al cliente. Fíjate: ahora habla primero el servidor.</li>
    <li class="fragment">Lee la elección y la convierte en número con <code>Integer.parseInt</code>.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo del servidor: elige la frase (1)</h3>
  {{codigo: FraseMotivadora/HiloServidor.java :: 33-43 @@ 1|2-4|5-7|8-10}}
  <ol class="peque">
    <li class="fragment">El <code>switch</code> mira el valor de <code>eleccion</code>.</li>
    <li class="fragment">Si vale 0, envía la frase motivadora. El <code>break</code> sale del <code>switch</code>.</li>
    <li class="fragment">Si vale 1, envía la desmotivadora.</li>
    <li class="fragment">Con cualquier otro valor, el <code>default</code> envía «Opción no válida.».</li>
  </ol>

--

<!-- html -->
  <h3>El hilo del servidor: elige la frase (2)</h3>
  {{codigo: FraseMotivadora/HiloServidor.java :: 44-48 @@ 1-4}}
  <ol class="peque">
    <li class="fragment">Si algo falla con este cliente, se muestra el error. Los demás clientes siguen.</li>
  </ol>

--

<!-- html -->
  <h3>Solución: el cliente (1)</h3>
  {{codigo: FraseMotivadora/Cliente.java :: 10-22 @@ 1-2|6-13}}
  <ol class="peque">
    <li class="fragment">Constantes con el servidor y el puerto.</li>
    <li class="fragment">El <code>try</code> con recursos: se conecta y abre los canales.</li>
  </ol>

--

<!-- html -->
  <h3>Solución: el cliente (2)</h3>
  {{codigo: FraseMotivadora/Cliente.java :: 23-33 @@ 1-2|4|5-7|8|10-11}}
  <ol class="peque">
    <li class="fragment">Lee la pregunta del servidor y la muestra.</li>
    <li class="fragment"><code>new Random().nextInt(2)</code> elige 0 o 1 al azar.</li>
    <li class="fragment">Muestra el nombre de su hilo y qué tipo de frase ha elegido.</li>
    <li class="fragment">Envía la elección al servidor.</li>
    <li class="fragment">Lee la frase y la muestra.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador: preguntar y crear</h3>
  {{codigo: FraseMotivadora/SimuladorClientes.java :: 5-17 @@ 3-5|7|8-11|13}}
  <ol class="peque">
    <li class="fragment"><code>numeroClientes</code>, <code>total</code> (cuántos clientes se han lanzado en total, para no repetir nombres) y un <code>Scanner</code>.</li>
    <li class="fragment">Un <code>do...while</code>: se ejecuta al menos una vez y repite mientras la condición del final sea cierta.</li>
    <li class="fragment">Pregunta cuántos clientes lanzar y lee la respuesta.</li>
    <li class="fragment">Crea un array de hilos del tamaño pedido.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador: lanzar y esperar</h3>
  {{codigo: FraseMotivadora/SimuladorClientes.java :: 19-31 @@ 1-5|7|8-10|12-13}}
  <ol class="peque">
    <li class="fragment">Por cada cliente: crea un hilo con un <code>Cliente</code> y el nombre «Cliente» más su número, y lo arranca con <code>start()</code>.</li>
    <li class="fragment">Suma los clientes de esta tanda al total.</li>
    <li class="fragment">Espera con <code>join()</code> a que terminen todos.</li>
    <li class="fragment">Avisa de que la simulación ha terminado. Si el usuario escribió 0, el <code>do...while</code> acaba.</li>
  </ol>

--

<!-- html -->
  <h3>Pruébalo: muchos clientes</h3>
  <ol>
    <li>Ejecuta <code>Servidor</code> del proyecto <code>FraseMotivadora</code>.</li>
    <li>Ejecuta <code>SimuladorClientes</code> y escribe 5.</li>
    <li>Verás los cinco clientes pidiendo su frase, con las líneas <b>mezcladas</b>.</li>
    <li>Escribe 3 en la pregunta siguiente: los nombres continúan en Cliente6, Cliente7 y Cliente8.</li>
    <li>Escribe 0 para terminar.</li>
  </ol>
  <p class="fragment caja">El servidor muestra «Cliente conectado.» una vez por cada cliente: todos usan el mismo puerto, pero cada uno tiene su hilo.</p>

---

<!-- html -->
  <h3>Ejercicio 3: la farmacia</h3>
  <p>«FarmaciaViva» vende <b>paracetamol, ibuprofeno y vitamina C</b>, con 10 unidades de cada uno. Muchos clientes compran a la vez. Cinco clases:</p>
  <ul>
    <li><b>Farmacia</b>: guarda el stock y procesa las compras. Es el objeto <b>compartido</b>.</li>
    <li><b>Servidor</b>: crea <b>una sola</b> farmacia y lanza un hilo por cliente.</li>
    <li><b>HiloServidor</b>: pregunta producto y unidades y llama a la farmacia.</li>
    <li><b>Cliente</b>: compra un producto al azar, 1 o 2 unidades.</li>
    <li><b>SimuladorClientes</b>: lanza muchos clientes a la vez.</li>
  </ul>

--

<!-- html -->
  <h3>Antes de programar: los turnos</h3>
  <ol>
    <li class="fragment"><b>Servidor</b> habla: bienvenida y «¿Qué producto desea comprar?». <b>Cliente</b> lee y no muestra nada.</li>
    <li class="fragment"><b>Cliente</b> habla: envía el producto.</li>
    <li class="fragment"><b>Servidor</b> habla: «¿Cuántas unidades desea?». <b>Cliente</b> lee y no muestra nada.</li>
    <li class="fragment"><b>Cliente</b> habla: envía la cantidad.</li>
    <li class="fragment"><b>Servidor</b> habla: envía el resultado de la compra. <b>Cliente</b> lo muestra.</li>
  </ol>
  <p class="fragment caja">Cinco mensajes: cada <code>println()</code> tiene su <code>readLine()</code> en el otro programa.</p>

--

<!-- html -->
  <h3>¿Por qué la compra es <code>synchronized</code>?</h3>
  <ol>
    <li class="fragment">Quedan 10 de paracetamol. Dos clientes piden 2 a la vez.</li>
    <li class="fragment">Sin protección, los dos leen «10», los dos restan y los dos escriben «8». <b>Se han vendido 4 y solo se descuentan 2.</b></li>
    <li class="fragment">Con <code>synchronized</code> entra <b>un hilo cada vez</b>: el primero deja 8 y el segundo lo ve y deja 6.</li>
  </ol>
  <p class="fragment caja">Es el mismo contador sincronizado de antes, pero ahora lo que se protege es el stock de una farmacia.</p>

--

<!-- html -->
  <div class="nuevo">
  <h3>Lo nuevo de este ejercicio</h3>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Un solo objeto para todos los hilos</b>: el servidor crea <code>Farmacia</code> <b>antes</b> del <code>while</code> y se la pasa a cada <code>HiloServidor</code>. Si la creara dentro del bucle, cada cliente tendría su propia farmacia con 10 unidades.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Método que devuelve el resultado</b>: <code>procesarCompra</code> es <code>synchronized</code> y devuelve un <code>String</code>; el hilo lo envía al cliente.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Leer sin mostrar</b>: el cliente llama a <code>readLine()</code> y no guarda el resultado, porque solo necesita avanzar al siguiente turno.</p></div>
  </div>

--

<!-- html -->
  <h3>La farmacia: el stock</h3>
  {{codigo: Farmacia/Farmacia.java :: 2-12 @@ 3-5|8|8|9-11}}
  <ol class="peque">
    <li class="fragment">Tres variables con el stock de cada producto. Empiezan en 10.</li>
    <li class="fragment"><code>synchronized</code>: solo un cliente a la vez puede estar dentro de <code>procesarCompra</code>.</li>
    <li class="fragment">Recibe el producto y la cantidad, y <b>devuelve</b> un texto con el resultado.</li>
    <li class="fragment"><code>resultado</code> guardará ese texto. Se muestra el producto y la cantidad pedidos.</li>
  </ol>

--

<!-- html -->
  <h3>La farmacia: un producto</h3>
  {{codigo: Farmacia/Farmacia.java :: 14-24 @@ 1|2|3|4-6|7-9|11}}
  <ol class="peque">
    <li class="fragment">El <code>switch</code> mira el nombre del producto.</li>
    <li class="fragment">El <code>case "paracetamol"</code> se ejecuta si coincide.</li>
    <li class="fragment">Si el stock es mayor o igual que lo pedido...</li>
    <li class="fragment">...resta la cantidad con <code>-=</code> y guarda la confirmación de compra.</li>
    <li class="fragment">Si no, guarda el aviso con el stock que queda.</li>
    <li class="fragment"><code>break</code> sale del <code>switch</code>.</li>
  </ol>

--

<!-- html -->
  <h3>La farmacia: el resto (1)</h3>
  {{codigo: Farmacia/Farmacia.java :: 25-34 @@ 1-10}}
  <ol class="peque">
    <li class="fragment">Los <code>case</code> de ibuprofeno hacen lo mismo con su variable.</li>
  </ol>

--

<!-- html -->
  <h3>La farmacia: el resto (2)</h3>
  {{codigo: Farmacia/Farmacia.java :: 35-45 @@ 1-11}}
  <ol class="peque">
    <li class="fragment">Y los de vitaminaC también.</li>
  </ol>

--

<!-- html -->
  <h3>La farmacia: el resto (3)</h3>
  {{codigo: Farmacia/Farmacia.java :: 46-56 @@ 1-3|6-9}}
  <ol class="peque">
    <li class="fragment">El <code>default</code> responde «Producto no encontrado.» si el nombre no es ninguno de los tres.</li>
    <li class="fragment">Muestra el stock de los tres productos y devuelve el resultado.</li>
  </ol>

--

<!-- html -->
  <h3>El servidor: una farmacia para todos</h3>
  {{codigo: Farmacia/Servidor.java :: 10-20 @@ 2-5|6|8-11}}
  <ol class="peque">
    <li class="fragment">Abre el <code>ServerSocket</code> y avisa de que está iniciado.</li>
    <li class="fragment">Crea <b>una sola</b> <code>Farmacia</code>, fuera del bucle.</li>
    <li class="fragment">Por cada cliente: <code>accept()</code> y un hilo nuevo que recibe el <code>Socket</code> <b>y la misma farmacia</b>.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo: sus datos</h3>
  {{codigo: Farmacia/HiloServidor.java :: 8-16 @@ 3|4|6-9}}
  <ol class="peque">
    <li class="fragment">Guarda el <code>Socket</code> de su cliente.</li>
    <li class="fragment">Guarda la <code>Farmacia</code> compartida.</li>
    <li class="fragment">El constructor recibe las dos cosas y las guarda con <code>this</code>.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo: la compra (1)</h3>
  {{codigo: Farmacia/HiloServidor.java :: 20-29 @@ 1-6|7-9}}
  <ol class="peque">
    <li class="fragment">El <code>try</code> con recursos abre el socket y los dos canales, que se cierran solos.</li>
    <li class="fragment">Envía la bienvenida y la pregunta del producto, y lee la respuesta.</li>
  </ol>

--

<!-- html -->
  <h3>El hilo: la compra (2)</h3>
  {{codigo: Farmacia/HiloServidor.java :: 30-36 @@ 1-2|4-6}}
  <ol class="peque">
    <li class="fragment">Pregunta las unidades y las convierte en número con <code>Integer.parseInt</code>.</li>
    <li class="fragment">Llama a <code>procesarCompra</code> de la farmacia compartida y envía el resultado al cliente.</li>
  </ol>

--

<!-- html -->
  <h3>El cliente: pedir (1)</h3>
  {{codigo: Farmacia/Cliente.java :: 10-18 @@ 2-9}}
  <ol class="peque">
    <li class="fragment">Se conecta a <code>localhost</code> y al puerto 12349, y abre los canales.</li>
  </ol>

--

<!-- html -->
  <h3>El cliente: pedir (2)</h3>
  {{codigo: Farmacia/Cliente.java :: 19-27 @@ 1|2-3|5-6}}
  <ol class="peque">
    <li class="fragment"><code>readLine()</code> sin guardar nada: lee el saludo y lo descarta.</li>
    <li class="fragment">Elige un producto al azar y lo envía.</li>
    <li class="fragment">Lee y descarta la pregunta de las unidades. Después genera 1 o 2 con <code>(int) (Math.random() * 2) + 1</code>.</li>
  </ol>

--

<!-- html -->
  <h3>El cliente: respuesta y producto al azar (1)</h3>
  {{codigo: Farmacia/Cliente.java :: 25-36 @@ 1-3|5-8}}
  <ol class="peque">
    <li class="fragment">Muestra su nombre, el producto y la cantidad, y envía la cantidad.</li>
    <li class="fragment">Lee la respuesta de la farmacia y la muestra con su nombre.</li>
  </ol>

--

<!-- html -->
  <h3>El cliente: respuesta y producto al azar (2)</h3>
  {{codigo: Farmacia/Cliente.java :: 37-44 @@ 2-7}}
  <ol class="peque">
    <li class="fragment"><code>elegirProductoAleatorio()</code>: un array con los tres productos y <code>Math.random() * productos.length</code> para elegir una posición al azar.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador (1)</h3>
  {{codigo: Farmacia/SimuladorClientes.java :: 8-21 @@ 1-4|6-11|13-14}}
  <ol class="peque">
    <li class="fragment">Un <code>Scanner</code>, una lista de hilos y el número del siguiente cliente.</li>
    <li class="fragment">El menú se repite hasta que se elige la opción 2.</li>
    <li class="fragment">Lee la opción y la mira con un <code>switch</code>.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador (2)</h3>
  {{codigo: Farmacia/SimuladorClientes.java :: 22-33 @@ 1-12}}
  <ol class="peque">
    <li class="fragment">Opción 1: pregunta cuántos clientes y crea cada hilo con el nombre «Cliente» más su número.</li>
  </ol>

--

<!-- html -->
  <h3>El simulador (3)</h3>
  {{codigo: Farmacia/SimuladorClientes.java :: 34-48 @@ 1-6|9-12}}
  <ol class="peque">
    <li class="fragment">Opción 2 o cualquier otra: muestra el mensaje y sale del <code>switch</code>.</li>
    <li class="fragment">Después, <code>join()</code> espera a todos los clientes y se vacía la lista.</li>
  </ol>

--

<!-- html -->
  <h3>Pruébalo: agota el stock</h3>
  <ol>
    <li>Ejecuta <code>Servidor</code> del proyecto <code>Farmacia</code>.</li>
    <li>Ejecuta <code>SimuladorClientes</code>, elige la opción 1 y pide 6 clientes.</li>
    <li>En el servidor verás el stock bajar después de cada compra.</li>
    <li>Repite varias veces hasta que aparezca «Stock insuficiente».</li>
    <li>Comprueba que el stock <b>nunca baja de 0</b> ni se vende de más.</li>
  </ol>
  <p class="fragment caja">Quita <code>synchronized</code> y repite con muchos clientes: el stock puede salir mal. Con <code>synchronized</code>, siempre sale bien.</p>

---

<!-- html -->
  <h3>Ejercicio 4: Pollos Hermanos</h3>
  <p>Un asador con <b>100 pollos y 100 raciones de patatas</b>. Muchos clientes encargan a la vez. Como mínimo:</p>
  <ul>
    <li><b>Servidor</b>: un hilo por cliente; comprueba las existencias de forma sincronizada.</li>
    <li><b>Cliente</b>: encarga de 1 a 3 pollos y de 0 a 4 patatas, al azar.</li>
    <li><b>SimuladorClientes</b>: lanza muchos clientes a la vez.</li>
  </ul>

--

<!-- html -->
  <div class="nuevo">
  <h3>Lo nuevo de este ejercicio</h3>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>El cliente habla primero</b>: nada más conectarse envía su nombre. El nombre se le da al crearlo, por el constructor, y viaja por la red porque el servidor no puede preguntárselo de otra forma.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Dos existencias en el mismo objeto</b>: pollos y patatas se comprueban y se restan en la misma reserva, así que se protegen juntos.</p></div>
  <div class="nuevo-item"><span class="etiqueta">Concepto</span><p><b>Servir solo una parte</b>: sin pollos suficientes se rechaza todo; sin patatas suficientes se entregan las que queden.</p></div>
  </div>

--

<!-- html -->
  <h3>Ampliación: alioli de regalo</h3>
  <ul>
    <li class="fragment">Quien encargue <b>3 pollos</b>, y se le puedan servir, se lleva un alioli.</li>
    <li class="fragment">El servidor se lo dice al darle las gracias.</li>
    <li class="fragment">Al terminar, el simulador muestra <b>cuántos aliolis</b> han recibido entre todos los clientes.</li>
  </ul>
  <p class="fragment caja">Piensa: ¿quién sabe que hay regalo? ¿Quién lo cuenta? ¿Qué comparten los clientes entre sí?</p>
