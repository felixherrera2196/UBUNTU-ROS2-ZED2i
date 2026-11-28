# Capítulo 7 · Publicador y suscriptor en Python

⏱️ Duración aproximada: 1.5 horas

## 🎯 Objetivos

- Escribir tu primer **nodo** de ROS 2 en Python con `rclpy`.
- Crear un **publicador** y un **suscriptor**.
- Controlar la tortuga desde tu propio código.
- Combinar publicador + suscriptor en un mismo nodo.

## 📖 Teoría sencilla

### La "receta" de todo nodo en Python

Todos los nodos que escribas seguirán este esquema:

```python
import rclpy                      # 1. Librería de ROS 2 para Python
from rclpy.node import Node


class MiNodo(Node):               # 2. Tu nodo es una clase que hereda de Node
    def __init__(self):
        super().__init__('mi_nodo')   # 3. Nombre del nodo en el grafo
        # 4. Aquí creas publicadores, suscriptores, timers...


def main(args=None):
    rclpy.init(args=args)         # 5. Arranca ROS 2
    nodo = MiNodo()
    rclpy.spin(nodo)              # 6. "Gira": mantiene vivo el nodo y atiende callbacks
    nodo.destroy_node()
    rclpy.shutdown()              # 7. Apaga ROS 2
```

### Conceptos clave

- **Callback**: función que ROS 2 llama **automáticamente** cuando pasa algo (llega un mensaje, se cumple un tiempo...). Tú no la llamas.
- **Timer**: llama a un callback cada cierto tiempo (por ejemplo cada 0.5 s).
- **`spin`**: bucle infinito que espera eventos y ejecuta los callbacks. Sin `spin`, tu nodo no hace nada.
- **Logger**: `self.get_logger().info('texto')` imprime mensajes con hora y nombre del nodo (mejor que `print`).
- **QoS (tamaño de cola)**: el número `10` que verás al crear publicadores y suscriptores indica cuántos mensajes se guardan si no se alcanzan a procesar.

---

## 💻 Práctica paso a paso

### Paso 1 · Crea el paquete del curso

Usaremos este paquete en los siguientes capítulos. Lo creamos con sus **dependencias** desde el inicio:

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python --license Apache-2.0 tutorial_py \
  --dependencies rclpy std_msgs geometry_msgs turtlesim
```

Abre `tutorial_py/package.xml` y verás que se agregaron solas:

```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
<depend>geometry_msgs</depend>
<depend>turtlesim</depend>
```

### Paso 2 · Escribe el publicador

Crea el archivo `~/ros2_ws/src/tutorial_py/tutorial_py/hablador.py`:

```python
import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from std_msgs.msg import String


class Hablador(Node):

    def __init__(self):
        super().__init__('hablador')
        # Publicador: tipo de mensaje, nombre del topic, tamaño de cola
        self.publicador = self.create_publisher(String, 'chatter', 10)
        self.contador = 0
        # Timer: cada 0.5 segundos llama a self.publicar
        self.timer = self.create_timer(0.5, self.publicar)

    def publicar(self):
        msg = String()
        msg.data = f'Hola ROS 2: {self.contador}'
        self.publicador.publish(msg)
        self.get_logger().info(f'Publicando: "{msg.data}"')
        self.contador += 1


def main(args=None):
    rclpy.init(args=args)
    nodo = Hablador()
    try:
        rclpy.spin(nodo)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass  # Ctrl + C: salimos sin mostrar errores
    finally:
        nodo.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

Línea por línea, lo importante:

1. `create_publisher(String, 'chatter', 10)`: "voy a publicar mensajes `String` en el topic `chatter`".
2. `create_timer(0.5, self.publicar)`: "llama a `publicar` cada 0.5 s".
3. En `publicar`: se crea el mensaje, se llena su campo `data` y se envía con `publish`.
4. El `try/except/finally` permite cerrar con `Ctrl + C` de forma limpia.

### Paso 3 · Escribe el suscriptor

Crea `~/ros2_ws/src/tutorial_py/tutorial_py/oyente.py`:

```python
import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from std_msgs.msg import String


class Oyente(Node):

    def __init__(self):
        super().__init__('oyente')
        # Suscriptor: tipo, topic, callback, tamaño de cola
        self.suscriptor = self.create_subscription(
            String, 'chatter', self.al_recibir, 10)

    def al_recibir(self, msg):
        # Esta función se llama sola cada vez que llega un mensaje
        self.get_logger().info(f'Escuché: "{msg.data}"')


def main(args=None):
    rclpy.init(args=args)
    nodo = Oyente()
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

### Paso 4 · Registra los ejecutables en `setup.py`

Abre `~/ros2_ws/src/tutorial_py/setup.py` y deja `entry_points` así:

```python
    entry_points={
        'console_scripts': [
            'hablador = tutorial_py.hablador:main',
            'oyente = tutorial_py.oyente:main',
        ],
    },
```

### Paso 5 · Compila y ejecuta

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
```

```bash
# Terminal 1
source ~/ros2_ws/install/setup.bash
ros2 run tutorial_py hablador
```

```bash
# Terminal 2
source ~/ros2_ws/install/setup.bash
ros2 run tutorial_py oyente
```

🎉 ¡Tus propios nodos se comunican!

> 🧪 Prueba cruzada: detén tu `oyente` y ejecuta `ros2 run demo_nodes_py listener`. También escucha tu `hablador`, porque usan el **mismo topic y el mismo tipo**. Esa es la magia de ROS 2.

### Paso 6 · Controla la tortuga: dibujar un círculo

Ahora publicaremos en `/turtle1/cmd_vel` como hicimos con `ros2 topic pub` en el capítulo 2, pero desde código.

Crea `~/ros2_ws/src/tutorial_py/tutorial_py/circulo.py`:

```python
import rclpy
from geometry_msgs.msg import Twist
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node


class Circulo(Node):

    def __init__(self):
        super().__init__('circulo')
        self.pub = self.create_publisher(Twist, 'turtle1/cmd_vel', 10)
        self.timer = self.create_timer(0.1, self.mover)  # 10 veces por segundo
        self.get_logger().info('Dibujando un círculo...')

    def mover(self):
        msg = Twist()
        msg.linear.x = 2.0    # avanzar
        msg.angular.z = 1.0   # girar a la izquierda
        self.pub.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    nodo = Circulo()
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

### Paso 7 · Lee la posición de la tortuga

Crea `~/ros2_ws/src/tutorial_py/tutorial_py/lector_pose.py`:

```python
import math

import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from turtlesim.msg import Pose


class LectorPose(Node):

    def __init__(self):
        super().__init__('lector_pose')
        self.create_subscription(Pose, 'turtle1/pose', self.al_recibir, 10)

    def al_recibir(self, msg):
        grados = math.degrees(msg.theta)
        # throttle: imprime como máximo 1 vez por segundo
        self.get_logger().info(
            f'x={msg.x:.2f}  y={msg.y:.2f}  theta={grados:.0f}°',
            throttle_duration_sec=1.0)


def main(args=None):
    rclpy.init(args=args)
    nodo = LectorPose()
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

### Paso 8 · Registra, compila y prueba

En `setup.py`:

```python
    entry_points={
        'console_scripts': [
            'hablador = tutorial_py.hablador:main',
            'oyente = tutorial_py.oyente:main',
            'circulo = tutorial_py.circulo:main',
            'lector_pose = tutorial_py.lector_pose:main',
        ],
    },
```

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
```

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
source ~/ros2_ws/install/setup.bash && ros2 run tutorial_py circulo
# Terminal 3
source ~/ros2_ws/install/setup.bash && ros2 run tutorial_py lector_pose
```

Abre `rqt_graph` y verás tus nodos `/circulo` y `/lector_pose` conectados a `/turtlesim`.

---

## 🏋️ Ejercicios

**Ejercicio 1.** Modifica `hablador.py` para que publique **1 vez por segundo** y que el mensaje incluya tu nombre.

<details>
<summary>Ver solución</summary>

```python
self.timer = self.create_timer(1.0, self.publicar)
...
msg.data = f'Hola, soy Félix: {self.contador}'
```

Gracias a `--symlink-install` no necesitas recompilar, solo volver a ejecutar.
</details>

**Ejercicio 2.** Crea un nodo `cuadrado_lento` que haga avanzar la tortuga 2 segundos y girar 1 segundo, repitiendo (dibujará algo parecido a un cuadrado).

<details>
<summary>Ver solución</summary>

`tutorial_py/cuadrado_lento.py`:

```python
import math

import rclpy
from geometry_msgs.msg import Twist
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node


class CuadradoLento(Node):

    def __init__(self):
        super().__init__('cuadrado_lento')
        self.pub = self.create_publisher(Twist, 'turtle1/cmd_vel', 10)
        self.ticks = 0  # cuenta las veces que corre el timer (cada 0.1 s)
        self.create_timer(0.1, self.mover)

    def mover(self):
        msg = Twist()
        fase = self.ticks % 30          # ciclo de 3 segundos = 30 ticks
        if fase < 20:                   # 2 s avanzando
            msg.linear.x = 1.5
        else:                           # 1 s girando 90° (pi/2 rad en 1 s)
            msg.angular.z = math.pi / 2
        self.pub.publish(msg)
        self.ticks += 1


def main(args=None):
    rclpy.init(args=args)
    nodo = CuadradoLento()
    try:
        rclpy.spin(nodo)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        nodo.destroy_node()
        rclpy.try_shutdown()
```

Agrega `'cuadrado_lento = tutorial_py.cuadrado_lento:main',` a `setup.py` y recompila.
</details>

**Ejercicio 3 (reto).** Crea un nodo `avanzar_hasta` que **lea** la pose y **publique** velocidad: la tortuga avanza en línea recta y se **detiene** cuando `x > 9.0`.

<details>
<summary>Ver solución</summary>

`tutorial_py/avanzar_hasta.py`:

```python
import rclpy
from geometry_msgs.msg import Twist
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from turtlesim.msg import Pose


class AvanzarHasta(Node):

    def __init__(self):
        super().__init__('avanzar_hasta')
        self.pub = self.create_publisher(Twist, 'turtle1/cmd_vel', 10)
        self.create_subscription(Pose, 'turtle1/pose', self.al_recibir_pose, 10)
        self.detenida = False

    def al_recibir_pose(self, pose):
        msg = Twist()
        if pose.x < 9.0:
            msg.linear.x = 1.0
        elif not self.detenida:
            self.get_logger().info(f'¡Llegué! x = {pose.x:.2f}')
            self.detenida = True
        self.pub.publish(msg)  # si x >= 9, msg va en ceros = detenerse


def main(args=None):
    rclpy.init(args=args)
    nodo = AvanzarHasta()
    try:
        rclpy.spin(nodo)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        nodo.destroy_node()
        rclpy.try_shutdown()
```

Este patrón **leer sensor → decidir → actuar** es la base de cualquier robot. ¡Lo usaremos en el proyecto final!
</details>

---

## ✅ Checklist

- [ ] Sé la estructura básica de un nodo en Python (`init` → nodo → `spin` → `shutdown`).
- [ ] Sé crear un publicador con `create_publisher` y un timer con `create_timer`.
- [ ] Sé crear un suscriptor con `create_subscription` y su callback.
- [ ] Sé registrar ejecutables en `entry_points` de `setup.py`.
- [ ] Sé combinar lectura y escritura en un mismo nodo.

---

⬅️ [Capítulo 6: Workspace y paquetes](06-workspace-y-paquetes.md) · ➡️ [Capítulo 8: Servicios e interfaces personalizadas](08-servicios-e-interfaces-python.md)
