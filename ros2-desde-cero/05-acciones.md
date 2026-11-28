# Capítulo 5 · Acciones

⏱️ Duración aproximada: 30 minutos

## 🎯 Objetivos

- Entender qué es una acción y en qué se diferencia de un servicio.
- Enviar objetivos (goals) desde la terminal y ver su feedback.
- Cancelar una acción en curso.

## 📖 Teoría sencilla

Una **acción** sirve para **tareas que tardan** y de las que quieres saber el **progreso**. Es como pedir comida por una app:

1. **Objetivo (goal):** "Quiero una pizza" → el servidor acepta o rechaza.
2. **Feedback:** "Preparando... en camino... a 2 minutos" (mensajes periódicos).
3. **Resultado (result):** "Entregada" ✅.
4. Puedes **cancelar** a mitad del camino.

```text
  ┌─────────┐ ── goal ──────────▶ ┌──────────┐
  │ cliente │ ◀── feedback ────── │ servidor │
  │         │ ◀── feedback ────── │          │
  │         │ ◀── result ──────── │          │
  └─────────┘                     └──────────┘
```

| | Servicio | Acción |
|---|----------|--------|
| Duración | Rápido | Largo (segundos o minutos) |
| Progreso | No | Sí (feedback) |
| ¿Se puede cancelar? | No | Sí |
| Ejemplo robot | "Toma una foto" | "Navega hasta la cocina" |

Una acción tiene **tres partes** en su definición, separadas por `---`:

```text
# turtlesim/action/RotateAbsolute
float32 theta          # GOAL: ángulo al que quieres girar
---
float32 delta          # RESULT: cuánto giró en total
---
float32 remaining      # FEEDBACK: cuánto le falta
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

### Paso 2 · Usa la acción desde el teclado

En la terminal del teleop, además de las flechas, puedes pulsar estas teclas alrededor de la **F**:

```text
 E   R   T
 D   F   G
 C   V   B
```

Cada una gira la tortuga a una orientación absoluta (por ejemplo **G** = derecha, **T** = arriba-derecha). Esas teclas **envían un goal** a una acción. La **F cancela** el goal en curso.

Prueba: pulsa **G** y, mientras gira, pulsa **F**. En la terminal 1 verás `Rotation goal canceled`.

### Paso 3 · Lista las acciones

```bash
# Terminal 3
ros2 action list -t
```

```text
/turtle1/rotate_absolute [turtlesim/action/RotateAbsolute]
```

### Paso 4 · Información de la acción

```bash
ros2 action info /turtle1/rotate_absolute
```

Muestra quién es el **cliente** (`/teleop_turtle`) y quién el **servidor** (`/turtlesim`).

### Paso 5 · Mira su estructura

```bash
ros2 interface show turtlesim/action/RotateAbsolute
```

### Paso 6 · Envía un goal desde la terminal

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}"
```

La tortuga gira hasta mirar hacia arriba (1.57 rad ≈ 90°) y verás:

```text
Goal accepted with ID: ...
Result:
    delta: -1.5679...
Goal finished with status: SUCCEEDED
```

### Paso 7 · Envía un goal y mira el feedback

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback
```

Ahora verás los mensajes `remaining: ...` mientras gira, cada vez más pequeños. Ese es el **feedback**.

---

## 🏋️ Ejercicios

**Ejercicio 1.** Haz que la tortuga mire hacia la izquierda (180°) mostrando el feedback.

<details>
<summary>Ver solución</summary>

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 3.14}" --feedback
```
</details>

**Ejercicio 2.** Envía un goal desde la terminal y, mientras gira, pulsa una tecla de giro en el teleop. ¿Qué pasa con el primer goal?

<details>
<summary>Ver solución</summary>

El servidor de turtlesim **aborta** el goal anterior cuando llega uno nuevo. En la terminal verás `Goal finished with status: ABORTED`, y en la terminal 1 un mensaje como `Rotation goal received before a previous goal finished. Aborting previous goal`.

Cada servidor decide qué hace en estos casos; este es el comportamiento elegido por turtlesim.
</details>

**Ejercicio 3 (pregunta).** Para cada caso, ¿usarías topic, servicio o acción?

1. Enviar las imágenes de la ZED 2i.
2. Pedir que el detector YOLO cambie de modelo.
3. Mover el robot a una coordenada del mapa.
4. Enviar las detecciones de YOLO al nodo que construye el mapa.

<details>
<summary>Ver solución</summary>

1. **Topic** (flujo continuo de datos).
2. **Servicio** (petición puntual y rápida), o también un **parámetro**.
3. **Acción** (tarea larga, quieres progreso y poder cancelar).
4. **Topic** (flujo continuo).
</details>

---

## ✅ Checklist

- [ ] Sé explicar las 3 partes de una acción: goal, feedback, result.
- [ ] Sé listar acciones y ver su información (`ros2 action list / info`).
- [ ] Sé enviar un goal con `--feedback`.
- [ ] Sé decidir entre topic, servicio, parámetro y acción.

> 🎓 ¡Ya conoces los 4 mecanismos de comunicación de ROS 2! A partir del próximo capítulo empezamos a **programar**.

---

⬅️ [Capítulo 4: Parámetros](04-parametros.md) · ➡️ [Capítulo 6: Workspace y paquetes](06-workspace-y-paquetes.md)
