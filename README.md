# 🔄 Push_swap

[🇪🇸 Español](#español) | [🇬🇧 English](#english)

---

## Español

**Push_swap** es un proyecto algorítmico de la escuela 42 que consiste en ordenar datos en un stack (pila), utilizando un conjunto muy limitado de instrucciones y buscando utilizar el **menor número posible de acciones**.

### 🎯 De qué trata el proyecto
El reto aborda dos pilas de números enteros, a las que llamaremos `A` y `B`. 
Al inicio:
- El **stack A** contiene una cantidad aleatoria de números, ya sean positivos o negativos, sin ningún número duplicado.
- El **stack B** está vacío.

El objetivo: Organizar los números presentes en el stack A en estricto orden ascendente (de menor a mayor), usando exclusivamente la pila B como almacenamiento secundario e imprimiendo la secuencia de operaciones utilizadas para lograrlo. 

### ⚙️ Uso y Compilación

Para compilar el proyecto, utiliza el archivo `Makefile` que incluye la librería de utilidades (`libft`):

```bash
make
```

Para ejecutar Push_swap, pásale los números que quieras ordenar como parámetros (pueden ser varios argumentos o un solo string, dependiendo de tu implementación):

```bash
./push_swap [numero1] [numero2] [numero3] ...
```

**Parámetros:**
- Recibe un listado de números enteros válidos (dentro de los límites de un INT).
- Se prohíben números duplicados y caracteres no numéricos. 
- En caso de error, el programa mostrará el mensaje `Error` seguido de un salto de línea en su salida de errores estándar.

**Ejemplo de ejecución:**
```bash
./push_swap 2 1 3 6 5 8
```
*(El programa imprimirá la lista de acciones necesarias para ordenar todos esos valores, por ejemplo `sa`, `pb`, `ra`...)*

### 📂 Estructura del Código

Este proyecto divide sus responsabilidades entre el propio ejecutable `push_swap` en `src/` y una biblioteca base en `libft/`:

```text
/
├── Makefile            # Compila la librería libft y luego el ejecutable de push_swap
├── push_swap.h         # Headers, macros, estructuras de datos y prototipos principales
├── libft/              # Funciones auxiliares genéricas (split, atoi, manejo de memoria/strings)
└── src/                # Código fuente del proyecto
    ├── main.c              # Punto de entrada, ejecución principal
    ├── validation.c        # Validación de duplicados, límites (INT_MAX/MIN) y caracteres válidos
    ├── parsing.c           # Procesamiento de los argumentos y llenado del stack A
    ├── parsing_utils.c     # Funciones auxiliares para parsear texto
    ├── algorithm.c         # Selección del método de ordenamiento y control general
    ├── algorithm_utils.c   # Utilidades accesorias usadas en la lógica de ordenamiento
    ├── small_sort.c        # Algoritmos precisos (hardcodeados) para pocos números (ej: 2, 3, 5)
    ├── radix_sort.c        # Algoritmo principal para grandes cantidades de números (100, 500)
    ├── stack_utils.c       # Manejo interno de los nodos de las pilas
    ├── free_stack.c        # Liberación final de memoria, prevención de leaks
    ├── push.c              # Operaciones 'pa' y 'pb' (pasar tope a otra pila)
    ├── swap.c              # Operaciones 'sa', 'sb' y 'ss' (intercambiar dos valores tope)
    ├── rotate.c            # Operaciones 'ra', 'rb' y 'rr' (rotar pila arriba)
    └── reverse_rotate.c    # Operaciones 'rra', 'rrb' y 'rrr' (rotar pila al revés)
```

### 📈 Operaciones (Acciones de la pila)

Cada línea en la consola refleja el movimiento que ejecuta Push_swap. Estos son los comandos válidos:

- **Swap (Intercambio):** `sa` (intercambia top de A), `sb` (intercambia top de B), `ss` (ambos).
- **Push (Empujar):** `pa` (saca el top de B y lo pone en A), `pb` (saca el top de A y lo pone en B).
- **Rotate (Rotar):** `ra` (desplaza elementos de A hacia arriba, el de arriba pasa abajo), `rb` (igual en B), `rr` (ambos).
- **Reverse Rotate (Rotar inverso):** `rra` (desplaza elementos de A hacia abajo, el de abajo pasa arriba), `rrb` (igual en B), `rrr` (ambos).

### 🛑 Complejidad vs Eficiencia

La dificultad de Push_swap está en combinar sabiamente las instrucciones limitadas para no hacer ejecuciones innecesarias:
1. **Pocos números (≤ 5):** Se utiliza `small_sort.c` para resolver casos de 2 y 3 instantáneamente con condicionales, y estrategias especiales enviando factores a la pila B para completar rangos de 5 elementos.
2. **Muchos números (100 a 500):** Se recurre frecuentemente a **Radix Sort** (`radix_sort.c`). Al convertir los números a su posición indexada relativa y tratar todo bajo una perspectiva bit a bit, se asegura una cantidad de operaciones controlada y matemáticamente predecible.

### ⚠️ Reglas y Control de Errores
- **Protección contra leaks (fugas de memoria):** Cada struct nodo de pila y arreglo dinámico generado se limpia completamente (`free_stack.c`).
- **Validación extrema:** No debe arrojar errores crasheos ("Segfault") incluso si recibe comillas vacías `""`, palabras inválidas `"42 hola"`, o cifras que superen la capacidad de `int`.
- **Globales prohibidas:** Ninguna variable global compartida; los estados de listas fluyen a través de referencias de punteros a las rutinas adecuadas.

---

## English

**Push_swap** is an algorithmic project from the 42 school that involves sorting data directly on a stack, using a tightly limited set of operations, all while seeking to execute the **smallest possible number of actions**.

### 🎯 Project Overview
The challenge provides us with two stacks of integers, creatively called `A` and `B`. 
At the beginning:
- **Stack A** contains a random amount of both positive and negative integers, completely free of duplicates.
- **Stack B** starts empty.

The unified goal: Arrange the numbers in stack A into strict ascending order (from smallest to largest). We can only use stack B as an auxiliary space, and our overarching program must reliably print out every sorting instruction utilized along the way.

### ⚙️ Usage & Compilation

To build the project executable, use the provided `Makefile` which also handles the compilation of our `libft` utilities:

```bash
make
```

Run Push_swap by providing the sequence of numbers to be sorted (whether as distinct arguments or a single string format argument):

```bash
./push_swap [number1] [number2] [number3] ...
```

**Parameter Breakdown:**
- Requires a listing of perfectly valid integers (fitting inside the limits of an INT).
- Duplicate numbers or alphabetical characters are strictly forbidden.
- On any formatting error, the program must display the string `Error` followed by a newline on standard error output.

**Execution Example:**
```bash
./push_swap 2 1 3 6 5 8
```
*(The binary prints out the required instructions list line-by-line, e.g., `sa`, `pb`, `ra`...)*

### 📂 Codebase Structure

This project neatly separates general utility code (in `libft/`) from core sorting/stack logic (in `src/`):

```text
/
├── Makefile            # Builds the libft library and then compiles 'push_swap'
├── push_swap.h         # Headers, macros, data structures, and the main prototypes
├── libft/              # Utility functions (split, atoi, memory & string operations)
└── src/                # Project's source code
    ├── main.c              # Program entry point and execution setup
    ├── validation.c        # Ensures input logic is correct (no duplicates, no strings, INT_MAX checks)
    ├── parsing.c           # Parses input arrays into the actual 'stack A'
    ├── parsing_utils.c     # Extra tools needed for input string-to-array interpretation
    ├── algorithm.c         # Decides how to perform the sort depending on total stack sizing
    ├── algorithm_utils.c   # Extra logic helper routines tied to the sorting routine
    ├── small_sort.c        # Hardcoded quick solutions for few numbers (e.g., 2, 3, 5 elements)
    ├── radix_sort.c        # The main sorting algorithm primarily targeting massive arrays
    ├── stack_utils.c       # Management logic for linked-list stack node manipulation
    ├── free_stack.c        # Memory leak prevention handlers and free-ers
    ├── push.c              # 'pa', 'pb' moves (pushes root level node to other stack)
    ├── swap.c              # 'sa', 'sb', 'ss' moves (swaps top two root elements)
    ├── rotate.c            # 'ra', 'rb', 'rr' moves (shifts up all elements by 1 index)
    └── reverse_rotate.c    # 'rra', 'rrb', 'rrr' moves (shifts down all elements by 1 index)
```

### 📈 Instruction Set (Allowed operations)

Every single printed line output correlates with a valid action that updates stack states:

- **Swap:** `sa` (swaps top two in A), `sb` (top two in B), `ss` (both stacks simultaneously).
- **Push:** `pa` (takes the top element of B and places it on top of A), `pb` (takes the top element of A and places it on top of B).
- **Rotate:** `ra` (shifts up all elements of A, top becomes bottom), `rb` (same for B), `rr` (both stacks).
- **Reverse Rotate:** `rra` (shifts down all elements of A, bottom becomes top), `rrb` (same for B), `rrr` (both stacks).

### 🛑 Algorithm vs Efficiency

Push_swap's primary difficulty curve stems from minimizing the executed instruction length instead of simply sorting efficiently relative to raw CPU time:
1. **Extremely few values (≤ 5):** Specialized methods inside `small_sort.c` algorithmically solve arrays of 2 or 3 instantaneously, while exactly 5 elements requires pushing factors to B and ordering realistically to finish rapidly.
2. **Massive arrays (100 to 500):** This is often handled mathematically with **Radix Sort** (`radix_sort.c`). By normalizing the initial integers to simplified index markers and sorting bit by bit rather than explicit digit values, the output maneuvers remain completely bounded and reliably predictable.

### ⚠️ Rules & Constraints
- **Absolute memory safety:** No memory leaks are permitted. Everything built from pointer structures must be efficiently dismantled in `free_stack.c` upon program conclusion or unexpected error.
- **Heavy fault tolerance:** The program gracefully exits (triggering `Error`) during out-of-bounds `long`/`int` limits, or bizarre inputs like `""` and `"42 invalid"`, avoiding segmentation faults natively.
- **No global variable scopes:** Operations impacting memory bounds or linked list updates must persist functionally by injecting pointers into related actions rather than statically scoped global pointers.
