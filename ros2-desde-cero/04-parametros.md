# Capítulo 4 · Parámetros

⏱️ Duración aproximada: 40 minutos

## 🎯 Objetivos

- Entender qué es un parámetro y para qué sirve.
- Leer y cambiar parámetros mientras el nodo corre.
- Guardar parámetros en un archivo **YAML** y cargarlos al arrancar.

## 📖 Teoría sencilla

Un **parámetro** es un valor de **configuración** de un nodo. Es como las perillas de un aparato: cambian su comportamiento **sin tocar el código**.

- Cada parámetro pertenece a **un nodo**.
- Tiene **nombre**, **tipo** (`bool`, `int`, `double`, `string`, listas...) y **valor**.
- Se pueden definir al arrancar el nodo, desde un archivo YAML o cambiarse en caliente.

Ejemplos reales:

| Nodo | Parámetro | Valor |
|------|-----------|-------|
| Cámara ZED | `grab_resolution` | `HD720` |
| Detector YOLO | `confidence_threshold` | `0.5` |
| turtlesim | `background_r` | `69` |

> Todos los nodos tienen el parámetro `use_sim_time`, que indica si usan el reloj real o el de un simulador o una grabación (capítulo 10).

---

## 💻 Práctica paso a paso

### Paso 1 · Arranca turtlesim

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
```

### Paso 2 · Lista los parámetros

```bash
# Terminal 2
ros2 param list
```

```text
/turtlesim:
  background_b
  background_g
  background_r
  holonomic
  qos_overrides./parameter_events.publisher.depth
  ...
  use_sim_time
```

### Paso 3 · Lee el valor de un parámetro

```bash
ros2 param get /turtlesim background_g
```

```text
Integer value is: 86
```

### Paso 4 · Mira la descripción de un parámetro

```bash
ros2 param describe /turtlesim background_r
```

Te dice el tipo y los límites permitidos (de 0 a 255).

### Paso 5 · Cambia un parámetro en caliente

```bash
ros2 param set /turtlesim background_r 150
```

```text
Set parameter successful
```

¡El fondo cambia de color al instante! 🎨

### Paso 6 · Guarda todos los parámetros en un archivo

```bash
cd ~
ros2 param dump /turtlesim > turtlesim.yaml
cat turtlesim.yaml
```

Verás algo así:

```yaml
/turtlesim:
  ros__parameters:
    background_b: 255
    background_g: 86
    background_r: 150
    holonomic: false
    ...
    use_sim_time: false
```

La estructura siempre es: **nombre del nodo → `ros__parameters` → parámetros** (ojo: `ros__parameters` lleva **dos** guiones bajos).

### Paso 7 · Carga un archivo de parámetros en un nodo que ya corre

Primero cambia el color a otro y luego recupera el guardado:

```bash
ros2 param set /turtlesim background_g 0
ros2 param load /turtlesim turtlesim.yaml
```

### Paso 8 · Arranca un nodo con un archivo de parámetros

Cierra turtlesim (`Ctrl + C`) y vuelve a abrirlo así:

```bash
ros2 run turtlesim turtlesim_node --ros-args --params-file ~/turtlesim.yaml
```

Arranca directamente con tu color.

### Paso 9 · Define un parámetro suelto al arrancar

```bash
ros2 run turtlesim turtlesim_node --ros-args -p background_r:=0 -p background_g:=0 -p background_b:=0
```

Fondo negro. `-p nombre:=valor` es la forma rápida.

> 💡 En turtlesim, algunos cambios de color se ven cuando se limpia la pantalla. Si no ves el cambio, llama a `ros2 service call /clear std_srvs/srv/Empty`.

---

## 🏋️ Ejercicios

**Ejercicio 1.** Pon el fondo de turtlesim en verde puro en caliente.

<details>
<summary>Ver solución</summary>

```bash
ros2 param set /turtlesim background_r 0
ros2 param set /turtlesim background_g 255
ros2 param set /turtlesim background_b 0
```
</details>

**Ejercicio 2.** Crea a mano un archivo `~/fondo_blanco.yaml` que ponga el fondo blanco, y úsalo para arrancar turtlesim.

<details>
<summary>Ver solución</summary>

Crea el archivo con `nano ~/fondo_blanco.yaml`:

```yaml
/turtlesim:
  ros__parameters:
    background_r: 255
    background_g: 255
    background_b: 255
```

Guarda (`Ctrl + O`, `Enter`) y sal (`Ctrl + X`). Luego:

```bash
ros2 run turtlesim turtlesim_node --ros-args --params-file ~/fondo_blanco.yaml
```

> Truco: si en lugar de `/turtlesim` pones `/**`, los parámetros se aplican a **cualquier** nodo.
</details>

**Ejercicio 3.** ¿Qué parámetros tiene el nodo `/teleop_turtle`? Cambia la velocidad de giro a 4.0.

<details>
<summary>Ver solución</summary>

```bash
ros2 run turtlesim turtle_teleop_key   # en otra terminal
ros2 param list /teleop_turtle
ros2 param set /teleop_turtle scale_angular 4.0
```

Ahora la tortuga gira más rápido con las flechas.
</details>

---

## ✅ Checklist

- [ ] Sé explicar qué es un parámetro.
- [ ] Sé usar `ros2 param list / get / set / describe`.
- [ ] Sé guardar (`dump`) y cargar (`load`) parámetros con YAML.
- [ ] Sé arrancar un nodo con `--params-file` y con `-p nombre:=valor`.

---

⬅️ [Capítulo 3: Servicios](03-servicios.md) · ➡️ [Capítulo 5: Acciones](05-acciones.md)
