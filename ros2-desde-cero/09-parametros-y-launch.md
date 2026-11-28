# Capítulo 9 · Parámetros en código y archivos launch

⏱️ Duración aproximada: 1.5 horas

## 🎯 Objetivos

- Declarar y leer **parámetros** dentro de tus nodos.
- Crear archivos **launch** para arrancar varios nodos con un solo comando.
- Pasar parámetros desde YAML y argumentos desde la terminal.
- Usar **namespaces** en launch para tener varios robots.

## 📖 Teoría sencilla

### Parámetros en código

En el capítulo 4 cambiamos parámetros de turtlesim. Ahora tus nodos tendrán los suyos:

```python
self.declare_parameter('velocidad', 2.0)              # nombre y valor por defecto
v = self.get_parameter('velocidad').value             # leer el valor
```

- **Declarar** es obligatorio: un nodo solo acepta los parámetros que declaró.
- El **tipo** se deduce del valor por defecto (`2.0` → `double`). Si luego intentas poner `3` (entero), dará error: usa `3.0`.

### Archivos launch

Un robot real arranca **muchos** nodos: cámara, detector, mapa, visualización... Abrir una terminal por nodo no es práctico. Un **archivo launch** (`.launch.py`) arranca todo junto, con sus parámetros, nombres y namespaces.

```bash
ros2 launch <paquete> <archivo.launch.py>
```

> Cuando uses la ZED 2i harás algo como `ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i`. ¡Ya sabrás exactamente qué está pasando!

---

## 💻 Práctica paso a paso

### Paso 1 · Un nodo con parámetros

Crea `~/ros2_ws/src/tutorial_py/tutorial_py/circulo_param.py`:

```python
import rclpy
from geometry_msgs.msg import Twist
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node


class CirculoParam(Node):

    def __init__(self):
        super().__init__('circulo_param')
        # 1. Declarar parámetros con su valor por defecto
        self.declare_parameter('velocidad_lineal', 2.0)
        self.declare_parameter('velocidad_angular', 1.0)

        self.pub = self.create_publisher(Twist, 'turtle1/cmd_vel', 10)
        self.create_timer(0.1, self.mover)

    def mover(self):
        # 2. Leerlos en cada ciclo: así los cambios en caliente se aplican al momento
        msg = Twist()
        msg.linear.x = self.get_parameter('velocidad_lineal').value
        msg.angular.z = self.get_parameter('velocidad_angular').value
        self.pub.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    nodo = CirculoParam()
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

Regístralo en `setup.py` (`'circulo_param = tutorial_py.circulo_param:main',`) y compila:

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
source install/setup.bash
```

### Paso 2 · Prueba los parámetros

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2: arrancar con un valor distinto
ros2 run tutorial_py circulo_param --ros-args -p velocidad_angular:=0.5
```

```bash
# Terminal 3: cambiar en caliente
ros2 param list /circulo_param
ros2 param set /circulo_param velocidad_lineal 4.0
ros2 param set /circulo_param velocidad_angular -2.0
```

La tortuga cambia su círculo al instante. 🌀

### Paso 3 · Prepara las carpetas `launch` y `config`

```bash
cd ~/ros2_ws/src/tutorial_py
mkdir launch config
```

### Paso 4 · Crea un archivo de parámetros

`~/ros2_ws/src/tutorial_py/config/circulo.yaml`:

```yaml
/**:
  ros__parameters:
    velocidad_lineal: 3.0
    velocidad_angular: 1.5
```

`/**` significa "para cualquier nodo que cargue este archivo", así funciona aunque cambies el nombre o el namespace del nodo.

### Paso 5 · Crea tu primer archivo launch

`~/ros2_ws/src/tutorial_py/launch/circulo.launch.py`:

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    # Ruta al YAML instalado dentro del paquete
    config = os.path.join(
        get_package_share_directory('tutorial_py'), 'config', 'circulo.yaml')

    return LaunchDescription([
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='simulador',
        ),
        Node(
            package='tutorial_py',
            executable='circulo_param',
            name='circulo',
            parameters=[config],
            output='screen',   # muestra los logs en la terminal
        ),
    ])
```

Cada `Node(...)` equivale a un `ros2 run`:

| En `ros2 run` | En launch |
|---------------|-----------|
| `ros2 run turtlesim turtlesim_node` | `package='turtlesim', executable='turtlesim_node'` |
| `--ros-args -r __node:=simulador` | `name='simulador'` |
| `--ros-args --params-file x.yaml` | `parameters=[config]` |
| `--ros-args -r __ns:=/robot1` | `namespace='robot1'` |
| `--ros-args -r a:=b` | `remappings=[('a', 'b')]` |

### Paso 6 · Instala los archivos launch y config

Para que `ros2 launch` los encuentre, hay que **instalarlos**. Edita `~/ros2_ws/src/tutorial_py/setup.py`:

```python
import os
from glob import glob

from setuptools import find_packages, setup

package_name = 'tutorial_py'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        # 👇 Nuevas líneas
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'config'), glob('config/*.yaml')),
    ],
    # ... deja el resto igual (install_requires, entry_points, etc.)
)
```

Y en `package.xml` agrega:

```xml
<exec_depend>ros2launch</exec_depend>
```

### Paso 7 · Compila y lanza

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
source install/setup.bash
ros2 launch tutorial_py circulo.launch.py
```

¡Con **un solo comando** se abre turtlesim y la tortuga empieza a dibujar! `Ctrl + C` cierra todos los nodos a la vez.

### Paso 8 · Argumentos de launch

Los **argumentos** permiten cambiar cosas al lanzar, sin editar archivos. Crea `~/ros2_ws/src/tutorial_py/launch/circulo_args.launch.py`:

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    velocidad = LaunchConfiguration('velocidad')

    return LaunchDescription([
        DeclareLaunchArgument(
            'velocidad', default_value='2.0',
            description='Velocidad lineal de la tortuga'),

        Node(package='turtlesim', executable='turtlesim_node'),
        Node(
            package='tutorial_py',
            executable='circulo_param',
            parameters=[{'velocidad_lineal': velocidad}],
        ),
    ])
```

Como agregaste un archivo nuevo a `launch/`, recompila y prueba:

```bash
cd ~/ros2_ws && colcon build --symlink-install --packages-select tutorial_py
ros2 launch tutorial_py circulo_args.launch.py --show-args   # ver argumentos disponibles
ros2 launch tutorial_py circulo_args.launch.py velocidad:=5.0
```

### Paso 9 · Dos robots con namespaces

`~/ros2_ws/src/tutorial_py/launch/dos_robots.launch.py`:

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        # Robot 1
        Node(package='turtlesim', executable='turtlesim_node',
             namespace='robot1', name='sim'),
        Node(package='tutorial_py', executable='circulo_param',
             namespace='robot1', name='circulo',
             parameters=[{'velocidad_angular': 1.0}]),

        # Robot 2
        Node(package='turtlesim', executable='turtlesim_node',
             namespace='robot2', name='sim'),
        Node(package='tutorial_py', executable='circulo_param',
             namespace='robot2', name='circulo',
             parameters=[{'velocidad_angular': -2.0}]),
    ])
```

```bash
cd ~/ros2_ws && colcon build --symlink-install --packages-select tutorial_py
ros2 launch tutorial_py dos_robots.launch.py
```

Se abren dos ventanas con círculos distintos. Mira `rqt_graph`: cada robot vive en su propio namespace. Este patrón es el que se usa con **varias cámaras** o **varios robots**.

---

## 🏋️ Ejercicios

**Ejercicio 1.** Cambia en caliente la velocidad del robot 2 del paso 9.

<details>
<summary>Ver solución</summary>

```bash
ros2 param set /robot2/circulo velocidad_lineal 4.0
```

El nombre completo del nodo incluye el namespace: `/robot2/circulo`.
</details>

**Ejercicio 2.** Crea un launch `hablar_escuchar.launch.py` que arranque tu `hablador` y tu `oyente` del capítulo 7.

<details>
<summary>Ver solución</summary>

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(package='tutorial_py', executable='hablador', output='screen'),
        Node(package='tutorial_py', executable='oyente', output='screen'),
    ])
```

Guárdalo en `launch/`, recompila y ejecuta `ros2 launch tutorial_py hablar_escuchar.launch.py`.
</details>

**Ejercicio 3 (reto).** Agrega al launch del paso 8 un segundo argumento `color_fondo_r` que cambie el parámetro `background_r` de turtlesim.

<details>
<summary>Ver solución</summary>

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    velocidad = LaunchConfiguration('velocidad')
    rojo = LaunchConfiguration('color_fondo_r')

    return LaunchDescription([
        DeclareLaunchArgument('velocidad', default_value='2.0'),
        DeclareLaunchArgument('color_fondo_r', default_value='69'),

        Node(package='turtlesim', executable='turtlesim_node',
             parameters=[{'background_r': rojo}]),
        Node(package='tutorial_py', executable='circulo_param',
             parameters=[{'velocidad_lineal': velocidad}]),
    ])
```

```bash
ros2 launch tutorial_py circulo_args.launch.py velocidad:=3.0 color_fondo_r:=255
```
</details>

---

## ✅ Checklist

- [ ] Sé declarar (`declare_parameter`) y leer (`get_parameter`) parámetros.
- [ ] Sé escribir un archivo `.launch.py` con varios `Node(...)`.
- [ ] Sé instalar `launch/` y `config/` en `setup.py` (`data_files`).
- [ ] Sé usar argumentos de launch (`DeclareLaunchArgument`, `LaunchConfiguration`).
- [ ] Sé usar `namespace` para separar robots.

---

⬅️ [Capítulo 8: Servicios e interfaces](08-servicios-e-interfaces-python.md) · ➡️ [Capítulo 10: Herramientas](10-herramientas-rosbag-rviz-tf2.md)
