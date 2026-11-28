# Capítulo 3 · Servicios

⏱️ Duración aproximada: 45 minutos

## 🎯 Objetivos

- Entender el modelo **petición / respuesta** de los servicios.
- Saber cuándo usar un servicio y cuándo un topic.
- Listar, inspeccionar y llamar servicios desde la terminal.

## 📖 Teoría sencilla

Un **servicio** funciona como una **llamada telefónica**: un nodo (cliente) hace una **petición** y otro nodo (servidor) contesta con una **respuesta**.

```text
  ┌─────────┐   petición (request)   ┌───────────┐
  │ cliente │ ─────────────────────▶ │ servidor  │
  │         │ ◀───────────────────── │(turtlesim)│
  └─────────┘   respuesta (response) └───────────┘
```

| | Topic | Servicio |
|---|-------|----------|
| Comunicación | Continua, en un solo sentido | Una pregunta → una respuesta |
| ¿Espera respuesta? | No | Sí |
| ¿Cuántos responden? | — | Un solo servidor por servicio |
| Ejemplo | Posición de la tortuga 60 veces/s | "Crea una tortuga nueva" |

**Usa servicios para acciones puntuales y rápidas:** reiniciar, crear, borrar, cambiar un modo, pedir un dato una vez.

### Tipo de un servicio

Igual que los topics tienen un tipo de mensaje, los servicios tienen un **tipo de servicio** con dos partes separadas por `---`:

```text
# turtlesim/srv/Spawn
float32 x          ┐
float32 y          │ PETICIÓN: lo que envías
float32 theta      │
string name        ┘
---
string name        ← RESPUESTA: lo que recibes
```

---

## 💻 Práctica paso a paso

### Paso 1 · Arranca turtlesim y el teleop

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

Mueve un poco la tortuga para dejar rastro.

### Paso 2 · Lista los servicios

```bash
# Terminal 3
ros2 service list
ros2 service list -t    # con su tipo
```

Fíjate en los propios de turtlesim: `/clear`, `/kill`, `/reset`, `/spawn`, `/turtle1/set_pen`, `/turtle1/teleport_absolute`, `/turtle1/teleport_relative`.

### Paso 3 · Mira el tipo y la estructura de un servicio

```bash
ros2 service type /spawn
ros2 interface show turtlesim/srv/Spawn
```

### Paso 4 · Llama a `/clear` (borrar el rastro)

```bash
ros2 service call /clear std_srvs/srv/Empty
```

El rastro desaparece. `Empty` significa que no lleva datos ni en la petición ni en la respuesta.

### Paso 5 · Crea una segunda tortuga con `/spawn`

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: 'tortuga2'}"
```

Respuesta:

```text
response:
turtlesim.srv.Spawn_Response(name='tortuga2')
```

¡Aparece otra tortuga! Revisa `ros2 topic list`: ahora existe `/tortuga2/cmd_vel`.

### Paso 6 · Cambia el color del lápiz con `set_pen`

```bash
ros2 interface show turtlesim/srv/SetPen
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 5, 'off': 0}"
```

Mueve la tortuga: ahora dibuja en **rojo** y más grueso. Con `'off': 1` deja de dibujar.

> ⚠️ `off` va entre comillas porque en YAML la palabra `off` se interpreta como "falso".

### Paso 7 · Teletransporta la tortuga

```bash
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 5.5, y: 5.5, theta: 0.0}"
```

La ventana mide unas **11 × 11 unidades**; `(5.5, 5.5)` es el centro.

### Paso 8 · Elimina una tortuga

```bash
ros2 service call /kill turtlesim/srv/Kill "{name: 'tortuga2'}"
```

### Paso 9 · Busca servicios por tipo

```bash
ros2 service find std_srvs/srv/Empty
```

Muestra todos los servicios de tipo `Empty` (`/clear` y `/reset`).

---

## 🏋️ Ejercicios

**Ejercicio 1.** Crea una tortuga llamada `pepe` en la esquina superior derecha mirando hacia abajo.

<details>
<summary>Ver solución</summary>

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 9.5, y: 9.5, theta: -1.57, name: 'pepe'}"
```

`theta` está en radianes: `-1.57` ≈ -90° (hacia abajo).
</details>

**Ejercicio 2.** Controla a `pepe` con el teclado (pista: remapeo del capítulo 2).

<details>
<summary>Ver solución</summary>

```bash
ros2 run turtlesim turtle_teleop_key --ros-args -r /turtle1/cmd_vel:=/pepe/cmd_vel
```

Aquí remapeamos un **topic** concreto: lo que el teleop iba a publicar en `/turtle1/cmd_vel` ahora va a `/pepe/cmd_vel`.
</details>

**Ejercicio 3 (reto).** Dibuja un **cuadrado verde** usando solo servicios: `set_pen` y `teleport_absolute`.

<details>
<summary>Ver solución</summary>

```bash
# Sin dibujar, ve a la primera esquina
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 0, g: 255, b: 0, width: 4, 'off': 1}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 3.0, y: 3.0, theta: 0.0}"
ros2 service call /clear std_srvs/srv/Empty

# Activa el lápiz y recorre las esquinas
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 0, g: 255, b: 0, width: 4, 'off': 0}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.0, y: 3.0, theta: 0.0}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 8.0, y: 8.0, theta: 0.0}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 3.0, y: 8.0, theta: 0.0}"
ros2 service call /turtle1/teleport_absolute turtlesim/srv/TeleportAbsolute "{x: 3.0, y: 3.0, theta: 0.0}"
```

En el capítulo 8 haremos esto mismo desde un programa en Python.
</details>

---

## ✅ Checklist

- [ ] Sé explicar la diferencia entre un topic y un servicio.
- [ ] Sé listar servicios y ver su tipo (`ros2 service list -t`).
- [ ] Sé ver la estructura petición/respuesta (`ros2 interface show`).
- [ ] Sé llamar un servicio con datos (`ros2 service call`).

---

⬅️ [Capítulo 2: Topics](02-topics.md) · ➡️ [Capítulo 4: Parámetros](04-parametros.md)
