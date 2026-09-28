**Cátedra de Programación Concurrente y Paralela — Universidad Nacional Almirante Brown (UNaB)**  
**Marco Bibliográfico:** Gregory Andrews (*Foundations of Multithreaded, Parallel, and Distributed Programming*, Cap. 1, 2 y 3) y Modelo de Ejecución de CPython.

---

## 1. Marco Teórico Común de la Cátedra

### Concurrencia vs. Paralelismo
*   **Concurrencia:** Es una **propiedad estructural del software**. Consiste en descomponer un programa en múltiples flujos de control o unidades de ejecución independientes (hilos o procesos) cuyas instrucciones pueden intercalarse (*interleaving*) en el tiempo. La concurrencia existe incluso sobre hardware monoprocesador (un único núcleo), donde el sistema operativo simula simultaneidad mediante multiprogramación y multiplexación temporal (*time-slicing*).
*   **Paralelismo:** Es una **propiedad física del hardware**. Ocurre cuando dos o más tareas se ejecutan **literalmente en el mismo instante de tiempo**. Requiere arquitecturas multiprocesador o procesadores multinúcleo (arquitectura MIMD de la taxonomía de Flynn). Todo cómputo paralelo es concurrente, pero no todo programa concurrente corre en paralelo.

### Procesos vs. Hilos
*   **Proceso:** Programa en ejecución con su propio espacio de direcciones de memoria virtual aislado (código, datos globales, heap y pila). La comunicación entre procesos (IPC) es explícita y de costo elevado (requiere sockets, pipes o memoria compartida gestionada por el SO). Presenta alto aislamiento frente a fallas.
*   **Hilo (*Thread*):** Unidad mínima de planificación de la CPU. Múltiples hilos residen dentro de un mismo proceso y **comparten el espacio de direcciones** (variables globales y heap), teniendo únicamente su propia pila privada (*stack*) y registros. La comunicación es barata y directa (basta leer o escribir en variables compartidas), pero introduce el peligro inherente de la **interferencia** y las **condiciones de carrera**.

---

## 2. Issue #1 — Procesamiento Secuencial, Memoria y Determinismo (`secuencial.py`)
*Responsable de implementación y defensa:* **Integrante 1**

### Fundamentos Teóricos de la Ejecución Secuencial
*   **Total Orden y Determinismo:** Un programa secuencial ejecuta una secuencia totalmente ordenada de instrucciones. Se define como **determinístico** porque, para un conjunto idéntico de datos de entrada y estado inicial, ejecutará siempre el mismo camino de ejecución y alcanzará invariablemente la misma salida:
    $$\text{Salida} = f(\text{Entrada})$$
*   **La Línea Base ($T_{seq}$ o $T_s$):** En ingeniería de rendimiento, la solución secuencial representa el límite temporal de referencia sobre un único núcleo. Cualquier intento de paralelización acarrea costos administrativos (*overheads*). Por lo tanto, el tiempo medido $T_{seq}$ es el numerador obligatorio para determinar si la solución concurrente aporta un beneficio real o una degradación.

### Arquitectura de Memoria y Localidad de Referencia
*   **Estructura de Datos Contigua (`array.array('f')`):** En Python, una lista genérica `list` almacena un arreglo de punteros a objetos `PyObject`, dispersos en el heap. Esto ocasiona constantes fallos de caché (*cache misses*).
*   **Principio de Localidad Espacial:** Al utilizar `array.array('f', ...)`, se asigna un búfer contiguo de memoria con flotantes de 32 bits en formato nativo C (IEEE 754, 4 bytes por elemento). Al recorrer linealmente $N = 2^{24}$ flotantes (64 MB de memoria continua):
    1. Las líneas de caché L1/L2/L3 de la CPU se aprovechan al máximo mediante precarga por hardware (*hardware prefetcher*).
    2. Se garantiza que la medición secuencial sea computacionalmente óptima y comparable con implementaciones de bajo nivel como C++ (`std::vector<float>`).

### Preguntas de Examen Oral para el Integrante 1
1. **¿Por qué la solución secuencial es estrictamente determinística frente a la concurrente?**  
   *Respuesta:* Porque no hay intercalado de instrucciones (*interleaving*). Las sentencias se ejecutan en un orden serial fijo dictado por el contador de programa (*Program Counter*), sin competencia ni dependencia de políticas de planificación del sistema operativo.
2. **¿Por qué se utilizó `array.array('f')` en lugar de una lista nativa `list` de Python para medir $T_{seq}$?**  
   *Respuesta:* Para asegurar contigüidad física en memoria y localidad espacial en las jerarquías de caché de la CPU. Una lista tradicional almacena referencias indirectas que degradan el rendimiento por penalización de accesos a memoria RAM.
3. **¿Qué rol juega este archivo en el cálculo de las métricas de la cátedra?**  
   *Respuesta:* Establece el tiempo de cómputo secuencial $T_s$, necesario para cuantificar el Speedup ($S = T_s / T_p$) y evaluar la fracción paralelizable según la Ley de Amdahl.

---

## 3. Issue #2 — Memoria Compartida, Sección Crítica y Sincronización (`paralelo.py`)
*Responsable de implementación y defensa:* **Integrante 2**

### El Fenómeno del *Interleaving* y el No-Determinismo
Cuando $T$ hilos interactúan sobre variables compartidas, el sistema operativo realiza conmutaciones de contexto (*context switches*) arbitrarias. La ejecución resultante es una **intercalación o historia** (*interleaving*) de acciones atómicas de grano fino. Si dos hilos intentan leer y modificar la misma variable sin sincronización, el resultado final depende del tiempo relativo de los eventos, produciendo una **condición de carrera** (*race condition*) y resultados inconsistentes.

### El Problema de la Sección Crítica (SC)
Una Sección Crítica es un bloque de código que accede a recursos compartidos mutables. Gregory Andrews formaliza que todo proceso concurrente debe respetar la estructura:
*   **Sección de Entrada:** Protocolo para solicitar acceso exclusivo.
*   **Sección Crítica (SC):** Modificación del recurso compartido.
*   **Sección de Salida:** Protocolo para liberar el acceso.
*   **Sección Restante (SNC):** Código independiente que no accede al recurso compartido.

Toda solución correcta al problema de la SC debe satisfacer **estrictamente tres propiedades**:
1.  **Exclusión Mutua (*Mutual Exclusion*) — [Propiedad de Seguridad / Safety]:**  
    A lo sumo un solo proceso/hilo puede estar ejecutando su sección crítica en un instante determinado de tiempo.  
    *Estado malo que evita:* Que dos o más hilos actualicen concurrentemente el índice compartido `proximo`, generando solapamiento o pérdida de bloques de datos.
2.  **Progreso (*Progress*) — [Propiedad de Vida / Liveness]:**  
    Si la sección crítica está libre y hay hilos esperando entrar, la decisión de cuál hilo ingresa no puede demorarse indefinidamente y debe tomarse en tiempo finito. Ningún hilo que se encuentre ejecutando su sección restante puede bloquear a los hilos que intentan entrar a la SC.  
    *Estado malo que evita:* Bloqueos mutuos (*Deadlocks*) o interferencias fuera de la zona crítica.
3.  **Espera Acotada (*Bounded Waiting*) — [Propiedad de Vida / Liveness]:**  
    Si un hilo solicita entrar a su sección crítica, existe un límite finito respecto a cuántas veces otros hilos pueden adelantarse antes de que se le conceda el acceso.  
    *Estado malo que evita:* La inanición (*Starvation*), garantizando equidad (*fairness*).

### Mecanismo de Sincronización y Granularidad de Bloques
*   **Primitiva de Sincronización:** Se utiliza `threading.Lock()`. El bloque sintáctico `with lock_proximo:` ejecuta atómicamente el protocolo de entrada (`acquire()`) y garantiza el protocolo de salida (`release()`) aun frente a excepciones.
*   **Despacho Dinámico (*Dynamic Work Scheduling*):** En lugar de dividir el vector estáticamente ($N/T$), los hilos compiten por bloques de tamaño `BLOQUE = 1 << 16` (65.536 elementos):
    $$\text{Rango} = [\text{lo}, \text{hi}) \quad \text{donde} \quad \text{lo} = \text{proximo}, \quad \text{hi} = \min(\text{proximo} + \text{BLOQUE}, N)$$
*   **Tamaño de Bloque y Contención:**
    *   *Bloque muy chico (ej: 1 elemento):* Alta contención sobre el Lock, saturación por sobrecarga (*overhead*) de sincronización.
    *   *Bloque muy grande:* Desbalance de carga (*load imbalance*) si los últimos hilos terminan a destiempo.
    *   *Cálculo fuera de la SC:* El bucle de suma de elementos ocurre en la **sección restante**. Si se sumara dentro del Lock, la ejecución se serializaría completamente, anulando cualquier atisbo de concurrencia.

### Preguntas de Examen Oral para el Integrante 2
1. **¿Cuáles son las 3 propiedades que debe cumplir una solución a la Sección Crítica según Gregory Andrews y cómo las garantiza tu código?**  
   *Respuesta:* Exclusión mutua (garantizada por el mutex `lock_proximo`), Progreso (si la SC está libre, el hilo toma el lock sin dependencia de otros; los hilos que ya terminaron o están sumando no interfieren) y Espera Acotada (la cola interna de adquisición del lock del SO evita la inanición).
2. **¿Por qué es un error grave de diseño colocar el bucle que recorre el bloque dentro del `with lock_proximo:`?**  
   *Respuesta:* Porque violaría el principio de concurrencia al forzar que solo un hilo sume a la vez. La fracción secuencial del programa pasaría a ser $s \approx 1$, forzando una ejecución totalmente serializada con el agravante del overhead del lock.
3. **¿Por qué no existe una condición de carrera cuando los hilos guardan su suma en `parciales[tid]`?**  
   *Respuesta:* Porque cada hilo escribe de forma disjunta en su propio índice privado `tid` ($0 \le tid < T$). No existe compartición de memoria en esa escritura; el acceso concurrente con escritura sobre una misma posición es la condición indispensable para que exista carrera.

---

## 4. Issue #3 — Métricas de Rendimiento, Ley de Amdahl y Rigor Estadístico (`benchmark.py`)
*Responsable de implementación y defensa:* **Integrante 3**

### Fórmulas de Rendimiento en Paralelismo
*   **Aceleración / Speedup ($S$):** Cuantifica cuántas veces más rápido corre la versión paralela con $p$ procesadores/hilos respecto a la versión secuencial:
    $$S(p) = \frac{T_s}{T_p}$$
    *   Si $S(p) = p$: Speedup lineal o ideal.
    *   Si $S(p) < 1$: Sublineal o desaceleración (*slowdown*), indicativo de que el costo de coordinar supera al trabajo útil.
*   **Eficiencia ($E$):** Mide la fracción de tiempo durante la cual los procesadores se utilizan eficazmente:
    $$E(p) = \frac{S(p)}{p} = \frac{T_s}{p \cdot T_p} \quad (0 \le E \le 1)$$

### La Ley de Amdahl
La Ley de Amdahl establece el límite teórico superior del Speedup que puede alcanzar un programa cuando se paraleliza sobre $p$ unidades de procesamiento, asumiendo un tamaño de problema fijo:
$$S(p) = \frac{1}{s + \frac{1 - s}{p}}$$
Donde:
*   $s$: Fracción estrictamente secuencial del programa ($0 \le s \le 1$).
*   $1 - s$: Fracción paralelizable del programa.
*   **Límite Asintótico:** Aun disponiendo de procesadores infinitos ($p \to \infty$), la máxima aceleración posible está acotada inversamente por la porción secuencial:
    $$\lim_{p \to \infty} S(p) = \frac{1}{s}$$

### Metodología de Medición y Rigor Estadístico
*   **Eliminación del Arranque en Frío (*Cold Start*):** La primera ejecución de una función incluye sobrecargas no representativas (carga de módulos en memoria, asignación de páginas en el Administrador de Memoria Virtual del SO, calentamiento de cachés L1/L2). Medir una única corrida introduce un sesgo inaceptable.
*   **Mediana vs. Media Aritmética:** En sistemas operativos multitarea contemporáneos, existen perturbaciones externas (interrupciones de hardware, demonios en segundo plano, recolección de basura). La media aritmética es altamente sensible a valores extremos espurios (*outliers*). La **mediana de $k \ge 3$ repeticiones** es un estimador robusto que refleja el rendimiento real de la arquitectura.

### Preguntas de Examen Oral para el Integrante 3
1. **¿Qué predice la Ley de Amdahl si un programa posee un 10% de código estrictamente secuencial ($s = 0.10$)?**  
   *Respuesta:* El Speedup teórico máximo absoluto jamás podrá superar $1 / 0.10 = 10\times$, sin importar si utilizamos 100, 1.000 o infinitos núcleos.
2. **¿Por qué el TODO del código exigía la mediana de 3 o más corridas en vez de tomar el primer resultado?**  
   *Respuesta:* Para mitigar el efecto de arranque en frío (fallos de página iniciales, cachés vacías) y descartar el ruido estocástico del planificador (*scheduler*) del SO, garantizando reproducibilidad científica.
3. **¿Qué es la sobre-suscripción (*oversubscription*) y qué efecto tiene en el benchmark cuando $T > \text{hardware\_concurrency}$?**  
   *Respuesta:* Ocurre cuando se lanzan más hilos que núcleos físicos disponibles en la máquina. Los hilos compiten por el tiempo de CPU, provocando una explosión de cambios de contexto (*context switches*), invalidación de líneas de caché y degradación del Speedup.

---

## 5. Issue #4 — El Global Interpreter Lock (GIL), Hilos vs. Procesos y Colab (`notebook_ejecucion.ipynb`)
*Responsable de implementación y defensa:* **Integrante 4**

### El Global Interpreter Lock (GIL) de CPython
*   **Naturaleza del GIL:** CPython (la implementación oficial de Python escrita en C) utiliza un sistema principal de recolección de basura basado en **conteo de referencias** (*reference counting*). Para evitar que dos hilos corrompan las estructuras internas del intérprete al modificar contadores simultáneamente, CPython utiliza un candado global: el **GIL**.
*   **Regla Fundamental:** En un proceso Python, **a lo sumo un único hilo puede estar ejecutando bytecode a la vez**, sin importar cuántos núcleos de CPU físicos tenga la máquina.
*   **Distinción Vital de la Cátedra:**  
    *El GIL protege las estructuras internas del intérprete de CPython, pero **NO evita las condiciones de carrera a nivel de aplicación**.*  
    Una instrucción como `contador += 1` se compila en 4 operaciones de bytecode:
    1. `LOAD_GLOBAL (contador)`
    2. `LOAD_CONST (1)`
    3. `BINARY_OP (+)`
    4. `STORE_GLOBAL (contador)`  
    El GIL puede conmutar a otro hilo entre la lectura y la escritura, ocasionando pérdidas de actualización. Por eso los Locks de usuario (`threading.Lock`) siguen siendo estrictamente necesarios en Python.

### Por qué el Speedup de Hito 1 con `threading` da $S(T) \le 1$
La suma de un arreglo es un problema puramente **ligado a CPU (*CPU-bound*)**. Al ejecutar `paralelo.py`:
1. Los hilos no pueden repartirse el cómputo en núcleos distintos; se turnan para ejecutar bytecode secuencialmente sobre el mismo núcleo.
2. Cada conmutación de hilo impone una sobrecarga de sistema (*context switch overhead*) y disputa por adquirir el GIL.
3. Como resultado, $T_{par} \ge T_{seq}$, produciendo una eficiencia $E(T) < 1$ y un Speedup $S(T) \le 1$.
4. **Interpretación con la Ley de Amdahl:** A nivel de ejecución de bytecode bajo CPython, la fracción secuencial efectiva impuesta por el entorno es prácticamente total ($s \to 1$).

### Comparación Arquitectónica: C++ vs. Python en CPU
*   **En C++ (`std::thread`):**  
    Núcleo 0 ejecuta Worker 1 en paralelo real con Núcleo 1 ejecutando Worker 2. Resultado: $\text{Speedup Real} > 1$.
*   **En Python (`threading` + GIL):**  
    Núcleo 0 alterna: `[GIL: Hilo 1] -> [GIL: Hilo 2] -> [Overhead de Switch]`. El Núcleo 1 permanece ocioso. Resultado: $\text{Speedup} \le 1$.

### Hilos vs. Procesos según el Tipo de Tarea
| Escenario | Módulo Recomendado | Razón Teórica |
|---|---|---|
| **Tareas CPU-Bound** (Cálculo numérico, suma de vectores, matrices) | `multiprocessing` | Crea procesos independientes del SO. Cada uno posee su propia instancia de CPython y su propio GIL, logrando **paralelismo real** en hardware multinúcleo. |
| **Tareas I/O-Bound** (Descarga de archivos, sockets, lectura en disco) | `threading` o `asyncio` | Cuando un hilo realiza una operación bloqueante de Entrada/Salida, **libera automáticamente el GIL**, permitiendo que otro hilo avance. |

### Entorno de Ejecución Google Colab
*   Google Colab asigna una máquina virtual (contenedor bajo Linux) con recursos compartidos, típicamente **2 vCPUs** (hilos lógicos asignados por hyperthreading en procesadores Intel Xeon o AMD EPYC).
*   El archivo puente `notebook_ejecucion.ipynb` automatiza la clonación limpia en `/content/concu-tp-grupo` para garantizar que las pruebas se ejecuten en un entorno reproducible y estandarizado, libre del estado previo de la máquina anfitriona.

### Preguntas de Examen Oral para el Integrante 4
1. **Si CPython cuenta con el GIL que serializa la ejecución de hilos, ¿por qué sigue siendo necesario utilizar un `threading.Lock` para proteger variables compartidas?**  
   *Respuesta:* Porque el GIL garantiza la integridad interna de la memoria del intérprete C, pero no la atomicidad de las operaciones de alto nivel del usuario. Una línea de código Python se traduce en múltiples instrucciones de bytecode, y el intérprete puede suspender un hilo en medio de ellas, generando condiciones de carrera.
2. **¿Por qué la curva empírica de Speedup en `benchmark.py` no coincide con la aceleración ideal que plantea Amdahl para 4 u 8 procesadores?**  
   *Respuesta:* Porque la Ley de Amdahl asume procesadores físicos independientes ejecutando en paralelo ($s < 1$). En CPython, el GIL anula el paralelismo en CPU forzando $s \approx 1$, haciendo que la adición de hilos aumente el tiempo total debido al costo de sincronización y alternancia.
3. **¿Cómo resolverías la suma de vectores en Python si se exigiera un Speedup $S(p) > 1$ en hardware multinúcleo?**  
   *Respuesta:* Utilizando el módulo `multiprocessing` (o memoria compartida con `multiprocessing.shared_memory`), para instanciar procesos con espacios de direcciones separados, cada uno con su propio intérprete y GIL independiente ejecutando simultáneamente en núcleos físicos distintos.

---

## 6. Cuadro Sinóptico para la Mesa Evaluadora

| Integrante | Rol en el Proyecto | Concepto Central (Gregory Andrews) | Concepto Central (Python / SO) |
|---|---|---|---|
| **1** | `secuencial.py` | Determinismo, línea base secuencial ($T_{seq}$). | Localidad de memoria espacial contigua (`array.array`). |
| **2** | `paralelo.py` | Exclusión mutua, progreso y espera acotada. | Primitiva `threading.Lock` y despacho por bloques (`BLOQUE`). |
| **3** | `benchmark.py` | Speedup ($S$), Eficiencia ($E$) y Ley de Amdahl. | Mediana estadística, eliminación de arranque en frío. |
| **4** | `notebook_ejecucion.ipynb` | Paradigmas de interacción, paralelismo real vs. aparente. | Impacto del GIL en CPU-bound vs. I/O-bound y Colab. |