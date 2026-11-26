```mermaid
classDiagram
    class Laberinto {
        +Celda inicio
        +Celda fin
        +Set~Celda~ celdas
    }

    class Celda {
        +Identificador id
        +TipoCelda tipo
        +Boolean visitada
        +Set~Celda~ vecinos
        +Celda padre
        +esMeta() Boolean
        +obtenerVecinosNoVisitados() Set~Celda~
    }

    class TipoCelda {
        <<enumeration>>
        PASILLO
        ENTRADA
        SALIDA
    }

    class Buscador {
        +ColeccionDinamica frontera
        +resolver(Laberinto) Lista~Celda~
        +reconstruirRuta(Celda) Lista~Celda~
    }

    Laberinto "1" --> "1" Celda : inicio
    Laberinto "1" --> "1" Celda : fin
    Laberinto "1" *-- "1..*" Celda : contiene
    Celda "1" --> "0..4" Celda : vecinos (adyacencia)
    Celda "0..1" --> "0..1" Celda : padre
    Celda --> TipoCelda : es de tipo
    Buscador ..> Laberinto : explora
    Buscador ..> Celda : navega

    note for Celda "Sin matrices ni arrays:\nLa adyacencia se modela mediante\nreferencias directas entre objetos.\nLos muros (#) no generan instancias."
```