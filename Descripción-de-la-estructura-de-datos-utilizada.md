## Estructuras de Datos Desarrolladas

El sistema implementado utiliza un grafo para modelar la red de conexiones entre los nodos, donde cada nodo representa una ubicación. En particular, se emplea un grafo ponderado y no dirigido.

### Clases y Objetos Utilizados

#### 1. Servidor

##### Atributos:

- `ventana_chat`: Objeto JFrame para la interfaz gráfica del servidor.
- `btn_enviar`: Objeto JButton para el botón de envío en la interfaz.
- `txt_mensaje`: Objeto JTextField para la entrada de mensajes.
- `area_chat`: Objeto JTextArea para mostrar el chat.
- `contenedor_areachat` y `contenedor_btntxt`: Objetos JPanel para organizar la interfaz.
- `scroll`: Objeto JScrollPane para permitir desplazamiento en el área de chat.
- `servidor`: Objeto ServerSocket para manejar conexiones entrantes.
- `socket`: Objeto Socket para representar la conexión con el cliente.
- `lector`: Objeto BufferedReader para leer mensajes del cliente.
- `escritor`: Objeto PrintWriter para enviar mensajes al cliente.
- `grafo`: Objeto de la clase Grafo para representar la estructura de conexiones entre nodos.

##### Métodos:

- `hacerInterfaz()`: Inicializa y configura la interfaz gráfica del servidor.
- `leer()`: Inicia un hilo para leer mensajes del cliente.
- `escribir()`: Inicia un hilo para enviar mensajes al cliente.
- `procesarMensaje(String mensaje)`: Procesa los mensajes recibidos, realiza operaciones basadas en el contenido JSON.
- `enviarRutaAlCliente(List<Integer> camino)`: Envia la ruta combinada al cliente en formato JSON.
- `generarGrafo()`: Genera un grafo aleatorio con aristas ponderadas.
- `mostrarGrafo(List<Integer> camino)`: Inicia un hilo para mostrar el grafo.

#### 2. Grafo

- La clase Grafo representa la estructura de grafo con métodos para agregar aristas y calcular rutas utilizando el algoritmo de Dijkstra.

#### 3. VisualizadorGrafo

- Se crea un objeto VisualizadorGrafo para mostrar visualmente el grafo.

### Análisis General

- **Estructuras de Datos:**
  - Se utiliza un grafo (`grafo`) para modelar la red de conexiones entre nodos (empleados).
  - Se emplean listas (ej. `List<Integer>`) para representar rutas y caminos.
  - Uso de objetos JSON (`JSONObject` y `JSONArray`) para procesar mensajes JSON.

- **Algoritmos:**
  - Se implementa el algoritmo de Dijkstra para calcular rutas entre nodos.

- **Interfaz Gráfica:**
  - Se utiliza la biblioteca Swing para crear la interfaz gráfica del servidor.

### Funcionamiento del Código

El código implementa un servidor para un sistema de Carpooling. A continuación, se explica el flujo principal del programa:

1. **Inicialización:**
   - Se crean las instancias de las clases necesarias y se configura la interfaz gráfica del servidor.

2. **Conexión:**
   - Se inicia un hilo principal que escucha las conexiones entrantes en el puerto 1234.

3. **Lectura y Escritura:**
   - Se inician hilos separados para la lectura (`leer()`) y la escritura (`escribir()`) de mensajes con el cliente.

4. **Procesamiento de Mensajes:**
   - Se procesan los mensajes JSON recibidos del cliente para obtener información sobre el origen y destino.
   - Se utiliza el algoritmo de Dijkstra para calcular rutas y se envían al cliente.

5. **Graficación:**
   - Se genera y muestra visualmente el grafo.

 Es importante destacar que el código está diseñado para ser utilizado en conjunto con una aplicación cliente.
