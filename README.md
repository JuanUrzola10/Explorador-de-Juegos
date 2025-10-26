# ENLACE DEL VIDEO
https://youtu.be/cUkQjN2ptgg

# 🎮 ExplorerApp — Explorador de Juegos

## 📋 Descripción del programa
**ExplorerApp** es una aplicación de consola en Java que permite gestionar una colección de videojuegos de manera interactiva.  
El programa ofrece un conjunto de funcionalidades que simulan un sistema de catálogo de juegos, permitiendo al usuario registrar, buscar, listar y eliminar títulos almacenados en una estructura de datos tipo **tabla hash**.

Además, el sistema incluye una función para **cargar automáticamente 10 juegos de ejemplo**, lo que facilita la demostración y prueba de su funcionamiento.

---

## ⚙️ Funcionalidades principales

- **Registrar juegos:** permite agregar un nuevo juego indicando nombre, desarrollador, género, plataforma y año de lanzamiento.  
- **Buscar juegos:** busca un título específico por su nombre dentro de la tabla hash.  
- **Listar juegos:** muestra todos los juegos registrados en orden alfabético.  
- **Eliminar juegos:** elimina un juego específico por nombre.  
- **Mostrar la tabla hash:** visualiza la estructura interna de la tabla hash y los índices ocupados.  
- **Cargar datos de ejemplo:** agrega automáticamente 10 juegos populares al iniciar el programa.

---

## 🧩 Estructura utilizada

El proyecto utiliza una **estructura de datos basada en una Tabla Hash (HashMap)** para almacenar los juegos.  
Cada posición del mapa contiene una **lista enlazada (ArrayList)** que guarda los objetos `Juego` que comparten el mismo índice hash.

### Estructura general:
- `HashTableJuegos`
  - Usa un `Map<Integer, List<Juego>> tabla`
  - La **clave** es el índice calculado con el hash del nombre del juego.
  - El **valor** es una lista de juegos que colisionan en ese índice.
- `Juego`
  - Clase interna que representa un videojuego con los atributos:
    - `nombre`
    - `desarrollador`
    - `genero`
    - `plataforma`
    - `anio`

Esta combinación (hashing + lista) permite **acceso rápido** en las operaciones de búsqueda y, al mismo tiempo, maneja las **colisiones** de manera eficiente mediante **listas enlazadas**, técnica conocida como **encadenamiento (chaining)**.

---

## 🏗️ Estructura del código
com.explorerapp/
│
├── ExplorerApp.java # Archivo principal con la clase del programa
│ ├── Juego # Clase interna: modelo de videojuego
│ ├── HashTableJuegos # Clase interna: estructura de almacenamiento
│ └── main() # Menú principal interactivo

En el menú principal podrás:

Agregar juegos

Buscar por nombre

Listar en orden alfabético

Eliminar registros

Visualizar la tabla hash

EXPLORADOR DE JUEGOS
1. Registrar nuevo juego
2. Buscar juego por nombre
3. Lista juegos
4. Eliminar juego
5. Mostrar tabla hash
0. Salir
Seleccione una opción:

Lista de juegos (orden alfabético):
🎮 Cyberpunk 2077        | CD Projekt Red  | Acción/RPG   | Windows   | 2020
🎮 Elden Ring            | FromSoftware    | RPG          | Multiplataforma | 2022
🎮 GTA V                 | Rockstar Games  | Acción       | Multiplataforma | 2013
...

🧠 Conclusión

El proyecto ExplorerApp demuestra cómo implementar una estructura de almacenamiento tipo tabla hash para organizar objetos complejos en Java.
Esta estructura proporciona eficiencia en la inserción, búsqueda y eliminación, y su integración con listas enlazadas asegura un manejo adecuado de las colisiones.
La interfaz por consola facilita la interacción del usuario y evidencia el funcionamiento interno de la estructura.
