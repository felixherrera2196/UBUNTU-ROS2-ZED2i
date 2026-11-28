# Capítulo 1 · ¿Qué es ROS 2? Nodos y primeros comandos

⏱️ Duración aproximada: 45 minutos

## 🎯 Objetivos

- Entender qué es ROS 2 y para qué sirve.
- Conocer el **grafo de ROS** y la idea de **nodo**.
- Ejecutar nodos con `ros2 run` y explorarlos con `ros2 node`.
- Usar el simulador **turtlesim**, que nos acompañará en todo el curso.

## 📖 Teoría sencilla

### ¿Qué es ROS 2?

**ROS 2 (Robot Operating System 2)** es un conjunto de librerías y herramientas para construir software de robots.
Piensa en un robot real: tiene cámara, motores, sensores, un algoritmo que detecta objetos, otro que planifica rutas... Si todo eso fuera un solo programa gigante sería imposible de mantener.

ROS 2 propone dividirlo en **programas pequeños que se comunican entre sí**.

### El grafo de ROS

```text
   ┌──────────┐   imagen    ┌──────────┐  detecciones  ┌──────────┐
   │  cámara  │ ──────────▶ │   YOLO   │ ────────────▶ │  mapa    │
   └──────────┘             └──────────┘               └──────────┘
       nodo        topic        nodo         topic         nodo
```

- **Nodo**: un programa que hace **una sola cosa** (leer la cámara, detectar objetos, mover motores...).
- Los nodos se comunican por 4 mecanismos que veremos en los próximos capítulos:

| Mecanismo | Analogía | Ejemplo | Capítulo |
|-----------|----------|---------|----------|
| **Topic** | Estación de radio: uno transmite, muchos escuchan | Imágenes de la cámara | 2 |
| **Servicio** | Llamada telefónica: preguntas y esperas respuesta | "Reinicia el mapa" | 3 |
| **Parámetro** | Perilla de configuración del nodo | Resolución de la cámara | 4 |
| **Acción** | Pedido de comida con seguimiento | "Ve al punto (3, 5)" | 5 |

Al conjunto de nodos y sus conexiones se le llama **grafo de ROS**.

### ¿Cómo se encuentran los nodos?

No hay un "servidor central". Los nodos se descubren solos en la red usando un middleware llamado **DDS**. Por eso basta con abrir dos terminales para que se comuniquen.

### Paquetes y ejecutables

- Un **paquete** es una carpeta que agrupa código relacionado (por ejemplo `turtlesim`).
- Un paquete puede tener varios **ejecutables** (programas que lanzan nodos).
- La forma de ejecutar uno es:

```bash
ros2 run <paquete> <ejecutable>
```

---

## 💻 Práctica paso a paso

### Paso 1 · Conoce el comando `ros2`

Casi todo en ROS 2 se hace con el comando `ros2` seguido de una "categoría":

```bash
ros2 --help
```

Verás categorías como `run`, `node`, `topic`, `service`, `param`, `action`, `pkg`, `launch`, `bag`... Las iremos usando todas.

> 💡 Usa la tecla `Tab` para autocompletar. Escribe `ros2 no` + `Tab` y se completa a `ros2 node`.

### Paso 2 · Lista los paquetes y ejecutables

```bash
ros2 pkg list | grep turtle
ros2 pkg executables turtlesim
```

Salida esperada del segundo comando:

```text
turtlesim draw_square
turtlesim mimic
turtlesim turtle_teleop_key
turtlesim turtlesim_node
```

### Paso 3 · Arranca el simulador turtlesim

**Terminal 1:**

```bash
ros2 run turtlesim turtlesim_node
```

Se abre una ventana azul con una tortuga 🐢. ¡Acabas de arrancar tu primer nodo!

### Paso 4 · Controla la tortuga con el teclado

**Terminal 2:**

```bash
ros2 run turtlesim turtle_teleop_key
```

Con esa terminal seleccionada, usa las **flechas del teclado**. La tortuga se mueve y deja un rastro.

> Son **dos nodos** distintos: uno lee el teclado y otro simula la tortuga. Se comunican por un *topic* (capítulo 2).

### Paso 5 · Lista los nodos que están corriendo

**Terminal 3:**

```bash
ros2 node list
```

```text
/teleop_turtle
/turtlesim
```

Fíjate que el nombre del **nodo** (`/turtlesim`) no tiene por qué ser igual al nombre del **ejecutable** (`turtlesim_node`).

### Paso 6 · Mira la información de un nodo

```bash
ros2 node info /turtlesim
```

Verás cuatro secciones:

- **Subscribers**: topics que el nodo **escucha** (por ejemplo `/turtle1/cmd_vel`, las órdenes de velocidad).
- **Publishers**: topics que el nodo **publica** (por ejemplo `/turtle1/pose`, la posición).
- **Service Servers**: servicios que **ofrece** (por ejemplo `/spawn`, `/clear`).
- **Action Servers**: acciones que **ofrece** (por ejemplo `/turtle1/rotate_absolute`).

No te preocupes si aún no entiendes todo: en los próximos capítulos usaremos cada una.

### Paso 7 · Cambia el nombre de un nodo (remapeo)

Puedes cambiar nombres al arrancar un nodo con `--ros-args --remap`. Abre una **terminal 4**:

```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=mi_tortuga
```

Se abre una **segunda ventana**. Comprueba:

```bash
ros2 node list
```

```text
/mi_tortuga
/teleop_turtle
/turtlesim
```

> 🤔 Si mueves la tortuga con el teclado... ¡se mueven las dos! Ambos simuladores escuchan el mismo topic `/turtle1/cmd_vel`. Lo arreglaremos en el capítulo 2.

### Paso 8 · Herramienta gráfica rqt

```bash
rqt
```

`rqt` es una caja de herramientas gráficas. En el menú **Plugins → Introspection → Node Graph** verás el grafo de nodos. Lo usaremos mucho.

### Paso 9 · Cierra todo

En cada terminal presiona `Ctrl + C`. Si alguna ventana queda abierta, ciérrala.

---

## 🏋️ Ejercicios

**Ejercicio 1.** ¿Qué ejecutables tiene el paquete `demo_nodes_py`?

<details>
<summary>Ver solución</summary>

```bash
ros2 pkg executables demo_nodes_py
```

Verás `listener`, `talker`, `add_two_ints_client`, `add_two_ints_server` y otros.
</details>

**Ejercicio 2.** Arranca el `talker` de `demo_nodes_cpp` con el nombre de nodo `hablador` y confírmalo con `ros2 node list`.

<details>
<summary>Ver solución</summary>

```bash
# Terminal 1
ros2 run demo_nodes_cpp talker --ros-args --remap __node:=hablador
# Terminal 2
ros2 node list   # aparece /hablador
```
</details>

**Ejercicio 3.** Con turtlesim corriendo, usa `ros2 node info` para responder: ¿cuántos servicios ofrece `/turtlesim`?

<details>
<summary>Ver solución</summary>

```bash
ros2 node info /turtlesim
```

Cuenta las líneas bajo `Service Servers:`. Verás servicios propios (`/clear`, `/kill`, `/reset`, `/spawn`, `/turtle1/set_pen`, `/turtle1/teleport_absolute`, `/turtle1/teleport_relative`) y otros que **todo nodo** tiene para manejar parámetros (`/turtlesim/get_parameters`, `/turtlesim/set_parameters`...).
</details>

**Ejercicio 4 (reto).** El ejecutable `draw_square` de turtlesim dibuja un cuadrado. Arráncalo junto con el simulador.

<details>
<summary>Ver solución</summary>

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run turtlesim draw_square
```
</details>

---

## ✅ Checklist

- [ ] Sé explicar qué es un **nodo** y qué es el **grafo de ROS**.
- [ ] Sé usar `ros2 run <paquete> <ejecutable>`.
- [ ] Sé listar nodos (`ros2 node list`) y ver su información (`ros2 node info`).
- [ ] Sé cambiar el nombre de un nodo con `--ros-args --remap __node:=...`.

---

⬅️ [Capítulo 0: Instalación](00-instalacion.md) · ➡️ [Capítulo 2: Topics](02-topics.md)
