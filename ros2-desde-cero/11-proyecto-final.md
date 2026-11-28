# Capítulo 11 · Proyecto final: tortuga patrullera 🐢🚨

⏱️ Duración aproximada: 2 horas

## 🎯 Objetivos

Construir un sistema completo que use **todo** lo aprendido:

| Concepto | Dónde se usa |
|----------|--------------|
| Suscriptor | Leer la posición de la tortuga (`/turtle1/pose`) |
| Publicador | Enviar velocidades (`/turtle1/cmd_vel`) |
| Servicio | Activar o pausar la patrulla |
| Parámetros | Velocidades y margen de seguridad configurables |
| YAML + launch | Arrancar todo con un comando |
| rosbag2 | Grabar la patrulla |

## 📖 La idea

La tortuga **patrulla** la ventana sin chocar con las paredes:

1. Avanza en línea recta.
2. Si se acerca a una pared (a menos de `margen` unidades) **y** está mirando hacia ella, gira sobre sí misma hasta apuntar hacia el centro.
3. Cuando ya apunta hacia el centro, vuelve a avanzar.
4. Un servicio permite **pausar** y **reanudar** la patrulla.

```text
             ┌───────────────────────────┐
             │  /turtlesim               │
             └──────┬──────────▲─────────┘
       /turtle1/pose│          │/turtle1/cmd_vel
                    ▼          │
             ┌───────────────────────────┐   /activar_patrulla
             │  /patrullero              │◀── (std_srvs/SetBool)
             │  params: velocidad_lineal │
             │          velocidad_giro   │
             │          margen           │
             └───────────────────────────┘
```

Este es el mismo patrón **sensor → decisión → actuador** que tendrá tu proyecto: ZED (sensor) → YOLO + lógica (decisión) → mapa (salida).

---

## 💻 Paso a paso

### Paso 1 · Agrega la dependencia de `std_srvs`

En `~/ros2_ws/src/tutorial_py/package.xml`:

```xml
<depend>std_srvs</depend>
```

`std_srvs/srv/SetBool` es un servicio estándar:

```text
bool data        # petición: true = activar, false = pausar
---
bool success     # respuesta
string message
```

### Paso 2 · Escribe el nodo

`~/ros2_ws/src/tutorial_py/tutorial_py/patrullero.py`:

```python
import math

import rclpy
from geometry_msgs.msg import Twist
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from std_srvs.srv import SetBool
from turtlesim.msg import Pose

CENTRO = 5.5         # centro de la ventana de turtlesim
LIMITE = 11.0        # tamaño aproximado de la ventana


def normalizar_angulo(angulo):
    """Lleva cualquier ángulo al rango [-pi, pi]."""
    return math.atan2(math.sin(angulo), math.cos(angulo))


class Patrullero(Node):

    def __init__(self):
        super().__init__('patrullero')

        # --- Parámetros ---
        self.declare_parameter('velocidad_lineal', 2.0)
        self.declare_parameter('velocidad_giro', 2.0)
        self.declare_parameter('margen', 1.5)

        # --- Estado ---
        self.pose = None
        self.activo = True

        # --- Comunicación ---
        self.pub = self.create_publisher(Twist, 'turtle1/cmd_vel', 10)
        self.create_subscription(Pose, 'turtle1/pose', self.al_recibir_pose, 10)
        self.create_service(SetBool, 'activar_patrulla', self.al_activar)
        self.create_timer(0.05, self.controlar)  # 20 Hz

        self.get_logger().info('Patrullero listo 🚨')

    # Callback del suscriptor: solo guarda la última pose
    def al_recibir_pose(self, msg):
        self.pose = msg

    # Callback del servicio
    def al_activar(self, peticion, respuesta):
        self.activo = peticion.data
        respuesta.success = True
        respuesta.message = 'Patrulla activada' if self.activo else 'Patrulla en pausa'
        self.get_logger().info(respuesta.message)
        return respuesta

    def cerca_de_pared(self):
        m = self.get_parameter('margen').value
        p = self.pose
        return p.x < m or p.x > LIMITE - m or p.y < m or p.y > LIMITE - m

    # Callback del timer: el "cerebro"
    def controlar(self):
        cmd = Twist()  # por defecto todo en 0 = quieto

        if self.pose is None or not self.activo:
            self.pub.publish(cmd)
            return

        v = self.get_parameter('velocidad_lineal').value
        w = self.get_parameter('velocidad_giro').value

        # ¿Hacia dónde está el centro y cuánto me falta girar para mirarlo?
        angulo_centro = math.atan2(CENTRO - self.pose.y, CENTRO - self.pose.x)
        error = normalizar_angulo(angulo_centro - self.pose.theta)

        if self.cerca_de_pared() and abs(error) > 0.3:
            # Cerca de la pared y sin mirar al centro: girar en el sitio
            cmd.angular.z = w if error > 0 else -w
        else:
            # Camino libre: avanzar
            cmd.linear.x = v

        self.pub.publish(cmd)


def main(args=None):
    rclpy.init(args=args)
    nodo = Patrullero()
    try:
        rclpy.spin(nodo)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        nodo.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

**¿Por qué así?**

- El suscriptor **solo guarda** la pose; la decisión se toma en el timer. Separar "leer" de "decidir" hace el código más claro y estable.
- `atan2` calcula el ángulo hacia el centro; `normalizar_angulo` evita que la tortuga gire 350° cuando bastaba con -10°.
- Leer los parámetros en cada ciclo permite ajustarlos en caliente.

### Paso 3 · Archivo de parámetros

`~/ros2_ws/src/tutorial_py/config/patrullero.yaml`:

```yaml
/**:
  ros__parameters:
    velocidad_lineal: 2.5
    velocidad_giro: 2.5
    margen: 1.5
```

### Paso 4 · Archivo launch

`~/ros2_ws/src/tutorial_py/launch/patrulla.launch.py`:

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('tutorial_py'), 'config', 'patrullero.yaml')

    return LaunchDescription([
        DeclareLaunchArgument(
            'margen', default_value='1.5',
            description='Distancia a la pared para empezar a girar'),

        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='turtlesim',
        ),
        Node(
            package='tutorial_py',
            executable='patrullero',
            name='patrullero',
            output='screen',
            # El YAML primero y luego el argumento: el último gana
            parameters=[config, {'margen': LaunchConfiguration('margen')}],
        ),
    ])
```

### Paso 5 · Registra y compila

En `setup.py`, agrega a `console_scripts`:

```python
            'patrullero = tutorial_py.patrullero:main',
```

(Los `data_files` de `launch/` y `config/` ya los configuraste en el capítulo 9.)

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
source install/setup.bash
```

### Paso 6 · ¡Lanza la patrulla!

```bash
ros2 launch tutorial_py patrulla.launch.py
```

La tortuga recorre la ventana y gira al acercarse a las paredes. 🎉

### Paso 7 · Interactúa con el sistema

En otra terminal (con `source ~/ros2_ws/install/setup.bash`):

```bash
# Pausar la patrulla
ros2 service call /activar_patrulla std_srvs/srv/SetBool "{data: false}"

# Reanudar
ros2 service call /activar_patrulla std_srvs/srv/SetBool "{data: true}"

# Más rápido en caliente
ros2 param set /patrullero velocidad_lineal 5.0

# Margen más grande (gira antes)
ros2 param set /patrullero margen 3.0

# Lanzar con otro margen desde el inicio
ros2 launch tutorial_py patrulla.launch.py margen:=2.5
```

### Paso 8 · Inspecciona y graba

```bash
rqt_graph                                               # ver el grafo
ros2 topic hz /turtle1/cmd_vel                           # ~20 Hz
ros2 bag record -o patrulla /turtle1/pose /turtle1/cmd_vel
```

---

## 🏋️ Retos finales

**Reto 1.** Agrega un parámetro `pintar` (bool). Si es `false`, el nodo llama al servicio `/turtle1/set_pen` al arrancar para que la tortuga **no deje rastro**.

<details>
<summary>Pista</summary>

En `__init__`, después de declarar el parámetro, crea un cliente de `turtlesim.srv.SetPen`, espera al servicio con `wait_for_service` y llama con `call_async` usando `off = 1`. No uses `spin_until_future_complete` dentro de `__init__` si el nodo ya está girando; aquí todavía no lo está, así que el patrón del capítulo 8 sirve.
</details>

**Reto 2.** Publica en un topic nuevo `estado_patrulla` (`std_msgs/msg/String`) el texto `"AVANZANDO"`, `"GIRANDO"` o `"PAUSA"` según lo que haga la tortuga. Míralo con `ros2 topic echo`.

<details>
<summary>Pista</summary>

Crea un segundo publicador en `__init__` y publica en `controlar()` en cada rama del `if`. Para no saturar, publica solo cuando el estado **cambie** (guarda el último estado en `self.estado`).
</details>

**Reto 3.** Haz un launch con **dos patrulleros** en namespaces `robot1` y `robot2`, cada uno con su turtlesim y con velocidades distintas.

<details>
<summary>Pista</summary>

Copia el patrón de `dos_robots.launch.py` del capítulo 9 y agrega `namespace='robot1'` / `namespace='robot2'` a cada par de nodos. Como el nodo usa nombres **relativos** (`turtle1/cmd_vel`, sin `/` al inicio), funcionará solo dentro de cada namespace. El servicio quedará como `/robot1/activar_patrulla`.
</details>

**Reto 4 (pensando en tu proyecto).** Usa el mensaje `tutorial_interfaces/msg/Deteccion` del capítulo 8: cada vez que la tortuga pase cerca de un "objeto" imaginario en `(3, 3)` u `(8, 7)`, publica una `Deteccion` en el topic `detecciones` con la posición de la tortuga. Luego crea otro nodo que se suscriba y cuente cuántas detecciones hubo de cada objeto.

> Es una versión en miniatura de tu proyecto real: **detectar** objetos y **acumular** su distribución en un mapa.

---

## 🎓 ¡Felicidades!

Si llegaste hasta aquí ya sabes:

- ✅ Instalar y configurar ROS 2 Jazzy.
- ✅ Usar topics, servicios, parámetros y acciones desde la terminal.
- ✅ Crear workspaces, paquetes y tus propias interfaces.
- ✅ Programar nodos en Python que leen, deciden y actúan.
- ✅ Arrancar sistemas completos con archivos launch.
- ✅ Grabar datos, visualizar en RViz2 y entender TF2.

**Próximo paso del proyecto:** conectar la cámara **ZED 2i** (SDK de Stereolabs + `zed-ros2-wrapper`), ver sus topics de imagen y profundidad en RViz2, y después agregar el detector **YOLO**. 🚀

---

⬅️ [Capítulo 10: Herramientas](10-herramientas-rosbag-rviz-tf2.md) · 🏠 [Índice](README.md)
