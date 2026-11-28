# Capítulo 2 · Topics: publicar y suscribirse

⏱️ Duración aproximada: 1 hora

## 🎯 Objetivos

- Entender el modelo **publicador / suscriptor**.
- Ver los topics y los tipos de mensaje que viajan por ellos.
- Leer y publicar mensajes desde la terminal.
- Visualizar el grafo con `rqt_graph`.

## 📖 Teoría sencilla

Un **topic** es un "canal" con nombre por el que viajan **mensajes**.

```text
                         /turtle1/cmd_vel
  ┌───────────────┐   (geometry_msgs/msg/Twist)   ┌────────────┐
  │ teleop_turtle │ ────────────────────────────▶ │ turtlesim  │
  └───────────────┘                               └────────────┘
     PUBLICADOR                                     SUSCRIPTOR
```

- **Publicador (publisher)**: nodo que **envía** mensajes al topic.
- **Suscriptor (subscriber)**: nodo que **recibe** los mensajes del topic.
- Puede haber **muchos** publicadores y **muchos** suscriptores en un mismo topic.
- El publicador **no sabe** quién lo escucha. Solo publica, como una estación de radio.
- Cada topic tiene **un tipo de mensaje** fijo. Por ejemplo `geometry_msgs/msg/Twist` (velocidades) o `sensor_msgs/msg/Image` (imágenes, como las de la ZED).

### ¿Qué es un mensaje?

Es una estructura de datos con campos. `Twist`, por ejemplo, es:

```text
Vector3 linear     # velocidad lineal  (x, y, z) en m/s
Vector3 angular    # velocidad angular (x, y, z) en rad/s
```

En turtlesim solo importan `linear.x` (avanzar) y `angular.z` (girar).

**Usa topics para datos que fluyen continuamente:** sensores, imágenes, posición, velocidades.

---

## 💻 Práctica paso a paso

### Paso 1 · Prepara el escenario

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

### Paso 2 · Mira el grafo con rqt_graph

```bash
# Terminal 3
rqt_graph
```

Verás los dos nodos (óvalos) unidos por el topic `/turtle1/cmd_vel`. Si no ves nada, pulsa el botón de **refrescar** (flecha circular arriba a la izquierda) y desmarca las opciones **Hide** para ver todo.

### Paso 3 · Lista los topics

```bash
ros2 topic list
ros2 topic list -t     # -t muestra también el tipo de mensaje
```

```text
/parameter_events [rcl_interfaces/msg/ParameterEvent]
/rosout [rcl_interfaces/msg/Log]
/turtle1/cmd_vel [geometry_msgs/msg/Twist]
/turtle1/color_sensor [turtlesim/msg/Color]
/turtle1/pose [turtlesim/msg/Pose]
```

### Paso 4 · Escucha un topic (`echo`)

```bash
ros2 topic echo /turtle1/cmd_vel
```

Ahora ve a la terminal 2 y mueve la tortuga con las flechas. En la terminal 3 verás cada mensaje que envía el teclado:

```text
linear:
  x: 2.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.0
---
```

Detén con `Ctrl + C`. Ahora escucha la posición de la tortuga:

```bash
ros2 topic echo /turtle1/pose
```

### Paso 5 · Información de un topic

```bash
ros2 topic info /turtle1/cmd_vel
```

```text
Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 1
```

Con `-v` (verbose) también ves qué nodos son y su calidad de servicio (QoS):

```bash
ros2 topic info /turtle1/cmd_vel -v
```

### Paso 6 · Mira la estructura de un mensaje

```bash
ros2 interface show geometry_msgs/msg/Twist
ros2 interface show turtlesim/msg/Pose
```

`Pose` tiene `x`, `y`, `theta` (orientación en radianes), `linear_velocity` y `angular_velocity`.

### Paso 7 · Publica tú mismo desde la terminal

Cierra el teleop (terminal 2, `Ctrl + C`). Ahora tú serás el publicador.

**Una sola vez:**

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 1.8}}"
```

La tortuga avanza un poco girando y se detiene (turtlesim se detiene si no recibe órdenes en ~1 segundo).

**De forma continua (1 vez por segundo):**

```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"
```

¡La tortuga dibuja círculos! 🌀 Los campos que no escribes valen `0`.

> 💡 El texto entre comillas está en formato **YAML**. Ojo con los espacios después de `:` y con usar `2.0` (decimal) en campos `float`.

### Paso 8 · Mide la frecuencia de un topic

Con el `pub` corriendo, en otra terminal:

```bash
ros2 topic hz /turtle1/pose
```

turtlesim publica su posición unas **62 veces por segundo**. Esta herramienta será clave con la ZED: te dirá a cuántos FPS llega la cámara.

### Paso 9 · Escucha solo un campo

```bash
ros2 topic echo /turtle1/pose --field x
```

### Paso 10 · Separa dos tortugas con remapeo de topics

Recuerda el problema del capítulo 1: dos simuladores escuchaban el mismo topic. Lo resolvemos renombrando topics con **namespaces** (espacios de nombres):

```bash
# Terminal A
ros2 run turtlesim turtlesim_node --ros-args -r __ns:=/robot1
# Terminal B
ros2 run turtlesim turtlesim_node --ros-args -r __ns:=/robot2
# Terminal C: el teclado solo controla al robot1
ros2 run turtlesim turtle_teleop_key --ros-args -r __ns:=/robot1
```

`ros2 topic list` ahora muestra `/robot1/turtle1/cmd_vel` y `/robot2/turtle1/cmd_vel`. (`-r` es la forma corta de `--remap`.)

---

## 🏋️ Ejercicios

**Ejercicio 1.** Haz que la tortuga avance en línea recta **hacia atrás** de forma continua.

<details>
<summary>Ver solución</summary>

```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: -1.0}}"
```
</details>

**Ejercicio 2.** Haz que la tortuga gire sobre sí misma sin avanzar.

<details>
<summary>Ver solución</summary>

```bash
ros2 topic pub --rate 1 /turtle1/cmd_vel geometry_msgs/msg/Twist "{angular: {z: 2.0}}"
```
</details>

**Ejercicio 3.** ¿Qué tipo de mensaje tiene el topic `/turtle1/color_sensor` y qué campos tiene?

<details>
<summary>Ver solución</summary>

```bash
ros2 topic type /turtle1/color_sensor        # turtlesim/msg/Color
ros2 interface show turtlesim/msg/Color      # uint8 r, uint8 g, uint8 b
```

Es el color del fondo justo debajo de la tortuga.
</details>

**Ejercicio 4 (reto).** Con dos simuladores en `/robot1` y `/robot2`, haz que `robot1` dibuje círculos a la izquierda y `robot2` a la derecha, al mismo tiempo.

<details>
<summary>Ver solución</summary>

```bash
ros2 topic pub --rate 1 /robot1/turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.5}}"
# en otra terminal
ros2 topic pub --rate 1 /robot2/turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: -1.5}}"
```

`angular.z` positivo gira a la izquierda (antihorario) y negativo a la derecha.
</details>

---

## ✅ Checklist

- [ ] Sé explicar qué es un publicador y un suscriptor.
- [ ] Sé listar topics con su tipo (`ros2 topic list -t`).
- [ ] Sé leer (`echo`), publicar (`pub`) y medir (`hz`) un topic.
- [ ] Sé ver la estructura de un mensaje (`ros2 interface show`).
- [ ] Sé separar nodos con namespaces (`-r __ns:=/nombre`).

---

⬅️ [Capítulo 1: Nodos](01-que-es-ros2-y-nodos.md) · ➡️ [Capítulo 3: Servicios](03-servicios.md)
