# Capítulo 8 · Servicios e interfaces personalizadas en Python

⏱️ Duración aproximada: 1.5 horas

## 🎯 Objetivos

- Programar un **servidor** y un **cliente** de servicio en Python.
- Llamar servicios de turtlesim desde código.
- Crear tus **propios mensajes (`.msg`) y servicios (`.srv`)** en un paquete de interfaces.

## 📖 Teoría sencilla

### Servidor y cliente en código

- **Servidor**: `self.create_service(Tipo, 'nombre', callback)`. El callback recibe la **petición**, llena la **respuesta** y la devuelve.
- **Cliente**: `self.create_client(Tipo, 'nombre')`, luego `call_async(peticion)`. Devuelve un **futuro** (*future*): una "promesa" de que la respuesta llegará.

### ¿Por qué interfaces propias?

ROS 2 trae muchos mensajes (`std_msgs`, `geometry_msgs`, `sensor_msgs`...), pero a veces necesitas uno a tu medida. Por ejemplo, para tu proyecto de **YOLO + mapa** querrás un mensaje "detección" con clase, confianza y posición.

- Las interfaces se escriben en archivos de texto: `.msg` (mensajes), `.srv` (servicios), `.action` (acciones).
- Se compilan en un paquete **`ament_cmake`** (aunque luego las uses desde Python).
- Buena práctica: un paquete **solo** para interfaces, separado del código.

### Tipos básicos para los campos

`bool`, `int32`, `int64`, `float32`, `float64`, `string`, listas como `float64[]`, y otros mensajes como `geometry_msgs/Point`.

---

## 💻 Práctica paso a paso

### Parte A · Servidor y cliente con un tipo existente

Usaremos `example_interfaces/srv/AddTwoInts`:

```bash
ros2 interface show example_interfaces/srv/AddTwoInts
```

```text
int64 a
int64 b
---
int64 sum
```

#### Paso 1 · Agrega la dependencia

En `~/ros2_ws/src/tutorial_py/package.xml`, junto a los otros `<depend>`:

```xml
<depend>example_interfaces</depend>
```

#### Paso 2 · Escribe el servidor

`~/ros2_ws/src/tutorial_py/tutorial_py/servidor_suma.py`:

```python
import rclpy
from example_interfaces.srv import AddTwoInts
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node


class ServidorSuma(Node):

    def __init__(self):
        super().__init__('servidor_suma')
        self.srv = self.create_service(
            AddTwoInts, 'sumar_dos_enteros', self.sumar)
        self.get_logger().info('Servidor listo. Esperando peticiones...')

    def sumar(self, peticion, respuesta):
        respuesta.sum = peticion.a + peticion.b
        self.get_logger().info(
            f'Petición: {peticion.a} + {peticion.b} = {respuesta.sum}')
        return respuesta  # ¡no olvides devolverla!


def main(args=None):
    rclpy.init(args=args)
    nodo = ServidorSuma()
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

#### Paso 3 · Escribe el cliente

`~/ros2_ws/src/tutorial_py/tutorial_py/cliente_suma.py`:

```python
import sys

import rclpy
from example_interfaces.srv import AddTwoInts
from rclpy.node import Node


class ClienteSuma(Node):

    def __init__(self):
        super().__init__('cliente_suma')
        self.cliente = self.create_client(AddTwoInts, 'sumar_dos_enteros')
        # Espera a que el servidor exista
        while not self.cliente.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Esperando al servidor...')

    def enviar_peticion(self, a, b):
        peticion = AddTwoInts.Request()
        peticion.a = a
        peticion.b = b
        return self.cliente.call_async(peticion)  # devuelve un "futuro"


def main(args=None):
    if len(sys.argv) < 3:
        print('Uso: ros2 run tutorial_py cliente_suma <a> <b>')
        return

    rclpy.init(args=args)
    nodo = ClienteSuma()
    futuro = nodo.enviar_peticion(int(sys.argv[1]), int(sys.argv[2]))
    # Gira hasta que llegue la respuesta
    rclpy.spin_until_future_complete(nodo, futuro)
    respuesta = futuro.result()
    nodo.get_logger().info(f'Resultado: {respuesta.sum}')

    nodo.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

#### Paso 4 · Registra, compila y prueba

En `setup.py`, agrega a `console_scripts`:

```python
            'servidor_suma = tutorial_py.servidor_suma:main',
            'cliente_suma = tutorial_py.cliente_suma:main',
```

```bash
cd ~/ros2_ws
colcon build --symlink-install --packages-select tutorial_py
```

```bash
# Terminal 1
source ~/ros2_ws/install/setup.bash && ros2 run tutorial_py servidor_suma
# Terminal 2
source ~/ros2_ws/install/setup.bash && ros2 run tutorial_py cliente_suma 7 35
```

```text
[INFO] [cliente_suma]: Resultado: 42
```

También puedes llamar a tu servidor desde la terminal, igual que en el capítulo 3:

```bash
ros2 service call /sumar_dos_enteros example_interfaces/srv/AddTwoInts "{a: 2, b: 3}"
```

---

### Parte B · Tus propias interfaces

#### Paso 5 · Crea el paquete de interfaces

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_cmake --license Apache-2.0 tutorial_interfaces
cd tutorial_interfaces
rm -rf include src     # no tendremos código C++
mkdir msg srv
```

#### Paso 6 · Escribe un mensaje propio

`~/ros2_ws/src/tutorial_interfaces/msg/Deteccion.msg` (pensado para tu futuro proyecto con YOLO):

```text
# Un objeto detectado
string clase          # por ejemplo "persona"
float32 confianza     # de 0.0 a 1.0
float64 x             # posición en metros
float64 y
```

> ⚠️ El nombre del archivo debe empezar con **mayúscula** y usar *CamelCase* (`Deteccion.msg`, no `deteccion.msg`).

#### Paso 7 · Escribe un servicio propio

`~/ros2_ws/src/tutorial_interfaces/srv/CalcularArea.srv`:

```text
float64 base
float64 altura
---
float64 area
string mensaje
```

#### Paso 8 · Configura `CMakeLists.txt`

Abre `~/ros2_ws/src/tutorial_interfaces/CMakeLists.txt` y agrega estas líneas **antes** de `ament_package()`:

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Deteccion.msg"
  "srv/CalcularArea.srv"
)
```

#### Paso 9 · Configura `package.xml`

En `~/ros2_ws/src/tutorial_interfaces/package.xml`, agrega dentro de `<package>` (por ejemplo después de `<buildtool_depend>ament_cmake</buildtool_depend>`):

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

#### Paso 10 · Compila y comprueba

```bash
cd ~/ros2_ws
colcon build --packages-select tutorial_interfaces
source install/setup.bash
ros2 interface show tutorial_interfaces/msg/Deteccion
ros2 interface show tutorial_interfaces/srv/CalcularArea
```

Si ves los campos, ¡tus interfaces existen! 🎉

#### Paso 11 · Usa tu servicio desde Python

1. En `tutorial_py/package.xml` agrega:

   ```xml
   <depend>tutorial_interfaces</depend>
   ```

2. Crea `~/ros2_ws/src/tutorial_py/tutorial_py/servidor_area.py`:

   ```python
   import rclpy
   from rclpy.executors import ExternalShutdownException
   from rclpy.node import Node
   from tutorial_interfaces.srv import CalcularArea


   class ServidorArea(Node):

       def __init__(self):
           super().__init__('servidor_area')
           self.create_service(CalcularArea, 'calcular_area', self.calcular)
           self.get_logger().info('Servidor de áreas listo')

       def calcular(self, peticion, respuesta):
           if peticion.base < 0 or peticion.altura < 0:
               respuesta.area = 0.0
               respuesta.mensaje = 'Error: no se permiten valores negativos'
           else:
               respuesta.area = peticion.base * peticion.altura
               respuesta.mensaje = 'OK'
           return respuesta


   def main(args=None):
       rclpy.init(args=args)
       nodo = ServidorArea()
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

3. Regístralo en `setup.py`:

   ```python
               'servidor_area = tutorial_py.servidor_area:main',
   ```

4. Compila **todo** (colcon compila primero `tutorial_interfaces` porque `tutorial_py` depende de él):

   ```bash
   cd ~/ros2_ws
   colcon build --symlink-install
   source install/setup.bash
   ros2 run tutorial_py servidor_area
   ```

5. En otra terminal:

   ```bash
   source ~/ros2_ws/install/setup.bash
   ros2 service call /calcular_area tutorial_interfaces/srv/CalcularArea "{base: 3.0, altura: 4.5}"
   ```

---

## 🏋️ Ejercicios

**Ejercicio 1.** Crea un nodo `publicador_detecciones` que publique un mensaje `Deteccion` inventado cada segundo en el topic `detecciones`. Compruébalo con `ros2 topic echo /detecciones`.

<details>
<summary>Ver solución</summary>

`tutorial_py/publicador_detecciones.py`:

```python
import random

import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from tutorial_interfaces.msg import Deteccion


class PublicadorDetecciones(Node):

    def __init__(self):
        super().__init__('publicador_detecciones')
        self.pub = self.create_publisher(Deteccion, 'detecciones', 10)
        self.create_timer(1.0, self.publicar)
        self.clases = ['persona', 'silla', 'botella']

    def publicar(self):
        msg = Deteccion()
        msg.clase = random.choice(self.clases)
        msg.confianza = random.uniform(0.5, 1.0)
        msg.x = random.uniform(0.0, 10.0)
        msg.y = random.uniform(0.0, 10.0)
        self.pub.publish(msg)
        self.get_logger().info(f'{msg.clase} ({msg.confianza:.2f}) en ({msg.x:.1f}, {msg.y:.1f})')


def main(args=None):
    rclpy.init(args=args)
    nodo = PublicadorDetecciones()
    try:
        rclpy.spin(nodo)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass
    finally:
        nodo.destroy_node()
        rclpy.try_shutdown()
```

Regístralo en `setup.py`, recompila y prueba con `ros2 topic echo /detecciones`.
</details>

**Ejercicio 2 (reto).** Crea un nodo `crear_tortugas` que, al arrancar, llame **desde código** al servicio `/spawn` de turtlesim para crear 3 tortugas en posiciones distintas.

<details>
<summary>Ver solución</summary>

`tutorial_py/crear_tortugas.py`:

```python
import rclpy
from rclpy.node import Node
from turtlesim.srv import Spawn


class CrearTortugas(Node):

    def __init__(self):
        super().__init__('crear_tortugas')
        self.cliente = self.create_client(Spawn, 'spawn')
        while not self.cliente.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Esperando a turtlesim...')

    def crear(self, x, y, nombre):
        peticion = Spawn.Request()
        peticion.x = x
        peticion.y = y
        peticion.theta = 0.0
        peticion.name = nombre
        futuro = self.cliente.call_async(peticion)
        rclpy.spin_until_future_complete(self, futuro)
        self.get_logger().info(f'Creada: {futuro.result().name}')


def main(args=None):
    rclpy.init(args=args)
    nodo = CrearTortugas()
    nodo.crear(2.0, 2.0, 'ana')
    nodo.crear(8.0, 2.0, 'beto')
    nodo.crear(5.0, 8.0, 'carla')
    nodo.destroy_node()
    rclpy.try_shutdown()
```

Regístralo en `setup.py`, recompila, arranca `turtlesim_node` y luego `ros2 run tutorial_py crear_tortugas`.
</details>

---

## ✅ Checklist

- [ ] Sé crear un servidor (`create_service`) y devolver la respuesta.
- [ ] Sé crear un cliente (`create_client`, `call_async`, `spin_until_future_complete`).
- [ ] Sé crear un paquete de interfaces con `.msg` y `.srv`.
- [ ] Sé configurar `CMakeLists.txt` y `package.xml` para generar interfaces.
- [ ] Sé usar mis interfaces desde un paquete de Python.

---

⬅️ [Capítulo 7: Publicador y suscriptor](07-publicador-suscriptor-python.md) · ➡️ [Capítulo 9: Parámetros en código y launch](09-parametros-y-launch.md)
