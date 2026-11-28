# Capítulo 6 · Workspace y paquetes

⏱️ Duración aproximada: 1 hora

## 🎯 Objetivos

- Entender qué es un **workspace** y cómo se organiza.
- Crear tu primer **paquete** de Python.
- Compilar con **colcon** y ejecutar tu propio nodo.
- Entender los archivos `package.xml`, `setup.py` y `setup.cfg`.

## 📖 Teoría sencilla

### Workspace

Un **workspace** (espacio de trabajo) es una carpeta donde guardas y compilas **tus** paquetes. Por convención se llama `~/ros2_ws`:

```text
~/ros2_ws/
├── src/        ← AQUÍ va tu código (lo único que editas)
├── build/      ← archivos intermedios de compilación
├── install/    ← lo que se "instala" y ejecuta
└── log/        ← registros de la compilación
```

### Underlay y overlay

- **Underlay**: la instalación de ROS 2 en `/opt/ros/jazzy` (la "base").
- **Overlay**: tu workspace, que se pone **encima** de la base.

Por eso siempre cargas primero ROS 2 y luego tu workspace:

```bash
source /opt/ros/jazzy/setup.bash      # underlay (ya está en tu .bashrc)
source ~/ros2_ws/install/setup.bash   # overlay
```

### Paquete

Un **paquete** es la unidad mínima de código en ROS 2. Puede ser de dos tipos:

| Tipo | `--build-type` | Lenguaje | Usaremos para |
|------|----------------|----------|---------------|
| Python | `ament_python` | Python | Nuestros nodos |
| CMake | `ament_cmake` | C++ (y mensajes propios) | Interfaces (cap. 8) |

### colcon

`colcon` es la herramienta que **compila** todos los paquetes de `src/` y deja el resultado en `install/`. Siempre se ejecuta **desde la raíz del workspace** (`~/ros2_ws`), nunca desde `src/`.

---

## 💻 Práctica paso a paso

### Paso 1 · Crea el workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

### Paso 2 · Compila el workspace vacío

```bash
colcon build
ls
```

Ahora aparecen `build/`, `install/` y `log/` junto a `src/`. 

### Paso 3 · Crea tu primer paquete

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name mi_nodo mi_primer_paquete
```

- `--build-type ament_python`: paquete de Python.
- `--license Apache-2.0`: licencia del código.
- `--node-name mi_nodo`: crea un ejecutable de ejemplo llamado `mi_nodo`.
- `mi_primer_paquete`: el nombre del paquete (solo minúsculas, números y `_`).

### Paso 4 · Explora lo que se creó

```bash
cd ~/ros2_ws/src/mi_primer_paquete
tree   # si no lo tienes: sudo apt install tree
```

```text
mi_primer_paquete/
├── mi_primer_paquete/       ← tu código Python va aquí
│   ├── __init__.py
│   └── mi_nodo.py
├── package.xml              ← "ficha" del paquete: nombre, versión, dependencias
├── resource/
│   └── mi_primer_paquete
├── setup.cfg                ← dónde se instalan los ejecutables
├── setup.py                 ← cómo se instala el paquete y qué ejecutables tiene
└── test/                    ← pruebas automáticas
```

### Paso 5 · Entiende los archivos importantes

**`package.xml`** — describe el paquete y sus **dependencias**:

```xml
<package format="3">
  <name>mi_primer_paquete</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="tu@correo.com">tu_usuario</maintainer>
  <license>Apache-2.0</license>
  <!-- Aquí agregarás dependencias, por ejemplo: -->
  <!-- <depend>rclpy</depend> -->
  ...
</package>
```

**`setup.py`** — la parte clave es `entry_points`, que conecta un **nombre de ejecutable** con una **función** de Python:

```python
entry_points={
    'console_scripts': [
        'mi_nodo = mi_primer_paquete.mi_nodo:main'
    ],
},
```

Se lee así: "el ejecutable `mi_nodo` corre la función `main` del archivo `mi_primer_paquete/mi_nodo.py`".

### Paso 6 · Compila el paquete

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

- `--symlink-install`: en Python crea "accesos directos" a tus archivos, así **no tienes que recompilar** cada vez que cambias el código (solo cuando agregas ejecutables nuevos o cambias `setup.py`).

Al final debe decir `Summary: 1 package finished`.

### Paso 7 · Carga el overlay y ejecuta tu nodo

Abre una **terminal nueva** (buena práctica: no cargar el overlay en la misma terminal donde compilas):

```bash
cd ~/ros2_ws
source install/setup.bash
ros2 run mi_primer_paquete mi_nodo
```

```text
Hi from mi_primer_paquete.
```

🎉 ¡Tu primer paquete funciona! (Todavía no es un "nodo ROS" de verdad; eso lo haremos en el capítulo 7.)

### Paso 8 · Agrega el overlay a tu `.bashrc` (opcional)

Para no hacer `source` del workspace cada vez:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

> ⚠️ Esta línea debe ir **después** de la de `/opt/ros/jazzy/setup.bash`.

### Paso 9 · Comandos útiles de colcon

```bash
cd ~/ros2_ws
colcon build --symlink-install                                  # compila todo
colcon build --symlink-install --packages-select mi_primer_paquete  # solo un paquete
colcon list                                                      # lista los paquetes del workspace
rm -rf build install log                                         # "limpieza total" si algo se rompe
```

### Paso 10 · Instala dependencias con rosdep

Cuando descargues paquetes de otros (como el wrapper de la ZED), instalarás sus dependencias así:

```bash
cd ~/ros2_ws
rosdep install -i --from-path src --rosdistro jazzy -y
```

Lee los `package.xml` de todo `src/` e instala lo que falte.

---

## 🏋️ Ejercicios

**Ejercicio 1.** Cambia el mensaje de `mi_nodo.py` para que diga `¡Hola desde mi primer paquete de ROS 2!`. ¿Necesitas recompilar?

<details>
<summary>Ver solución</summary>

Edita `~/ros2_ws/src/mi_primer_paquete/mi_primer_paquete/mi_nodo.py`:

```python
def main():
    print('¡Hola desde mi primer paquete de ROS 2!')


if __name__ == '__main__':
    main()
```

Como compilaste con `--symlink-install`, **no hace falta recompilar**: basta con volver a ejecutar `ros2 run mi_primer_paquete mi_nodo`.
</details>

**Ejercicio 2.** Agrega un segundo ejecutable llamado `despedida` que imprima `¡Adiós!`.

<details>
<summary>Ver solución</summary>

1. Crea `~/ros2_ws/src/mi_primer_paquete/mi_primer_paquete/despedida.py`:

   ```python
   def main():
       print('¡Adiós!')
   ```

2. Agrégalo en `setup.py`:

   ```python
   entry_points={
       'console_scripts': [
           'mi_nodo = mi_primer_paquete.mi_nodo:main',
           'despedida = mi_primer_paquete.despedida:main',
       ],
   },
   ```

3. Como cambiaste `setup.py`, **sí** hay que recompilar:

   ```bash
   cd ~/ros2_ws
   colcon build --symlink-install --packages-select mi_primer_paquete
   source install/setup.bash
   ros2 run mi_primer_paquete despedida
   ```
</details>

**Ejercicio 3.** Comprueba que ROS 2 "ve" tu paquete con los comandos del capítulo 1.

<details>
<summary>Ver solución</summary>

```bash
ros2 pkg list | grep mi_primer
ros2 pkg executables mi_primer_paquete
ros2 pkg prefix mi_primer_paquete   # dónde está instalado
```

Si no aparece, olvidaste `source install/setup.bash` en esa terminal.
</details>

---

## ✅ Checklist

- [ ] Tengo un workspace en `~/ros2_ws` con la carpeta `src/`.
- [ ] Sé crear un paquete con `ros2 pkg create`.
- [ ] Sé compilar con `colcon build --symlink-install` desde la raíz del workspace.
- [ ] Sé cargar mi overlay con `source install/setup.bash`.
- [ ] Sé para qué sirven `package.xml` y `entry_points` en `setup.py`.

---

⬅️ [Capítulo 5: Acciones](05-acciones.md) · ➡️ [Capítulo 7: Publicador y suscriptor en Python](07-publicador-suscriptor-python.md)
