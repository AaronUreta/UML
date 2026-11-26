### Las clases

- **Laberinto:** contiene la entrada, la salida y todas las celdas transitables.
- **Celda:** representa cada casilla. Guarda su identificador, tipo, estado de visita, vecinos y padre.
- **TipoCelda:** enumeración con tres valores: `PASILLO`, `ENTRADA` y `SALIDA`.
- **Buscador:** se encarga de resolver el laberinto utilizando BFS (cola) o DFS (pila) y reconstruir el camino.

### Las relaciones

- `Laberinto` tiene una celda de inicio y otra de salida.
- `Laberinto` contiene todas las celdas transitables.
- Cada `Celda` puede tener hasta cuatro vecinos.
- Cada `Celda` puede tener un padre para reconstruir el recorrido.
- `Celda` tiene un tipo definido por `TipoCelda`.
- `Buscador` utiliza `Laberinto` y `Celda` para realizar la búsqueda.

### Los muros

Los muros (`#`) no se representan como objetos. Simplemente no se crea una celda ni una conexión en esa dirección.

### Funcionamiento

1. Se crean las celdas transitables y se conectan con sus vecinos.
2. El buscador comienza desde la entrada y la añade a la frontera.
3. Explora las celdas pendientes y marca sus vecinos como visitados.
4. Cuando encuentra la salida, utiliza los atributos `padre` para reconstruir el camino.

### Ventajas

- No necesita matrices ni arrays.
- Solo almacena las celdas transitables.
- Permite utilizar BFS o DFS.
- Separa la estructura del laberinto de la lógica que lo resuelve.