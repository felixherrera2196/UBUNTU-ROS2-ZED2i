# Capítulo 0 · Instalación de ROS 2 Jazzy en Ubuntu 24.04

⏱️ Duración aproximada: 30–45 minutos (depende de tu internet)

## 🎯 Objetivos

- Instalar ROS 2 Jazzy desde los paquetes oficiales (`apt`).
- Configurar la terminal para que ROS 2 se cargue solo.
- Comprobar que todo funciona con un ejemplo de "hablar y escuchar".
- Dejar listas las herramientas de desarrollo (`colcon`, `rosdep`).

## 📖 Teoría sencilla

- **ROS 2** no es un sistema operativo: es un conjunto de librerías y herramientas que se instala **encima de Ubuntu**.
- Cada versión de ROS 2 se llama **distribución** y tiene nombre de tortuga en orden alfabético (Humble, Iron, **Jazzy**, Kilted, Lyrical...).
- Cada distribución está pensada para una versión concreta de Ubuntu. **Jazzy ↔ Ubuntu 24.04**. Si mezclas versiones, la instalación falla.
- ROS 2 se instala en `/opt/ros/jazzy/`. Para usarlo, cada terminal tiene que **cargarlo** ("hacer source") con:
  `source /opt/ros/jazzy/setup.bash`

---

## 💻 Paso a paso

### Paso 1 · Comprueba tu versión de Ubuntu

```bash
lsb_release -a
```

Debe decir `Ubuntu 24.04` y `Codename: noble`. Si dice otra cosa, **detente**: Jazzy no funciona en otras versiones.

### Paso 2 · Configura el idioma del sistema (locale UTF-8)

ROS 2 necesita un *locale* con soporte UTF-8.

```bash
locale  # mira qué tienes ahora

sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # comprueba que ahora aparece UTF-8
```

> 💡 Si tu sistema ya está en `es_MX.UTF-8` también sirve; lo importante es que diga **UTF-8**.

### Paso 3 · Activa el repositorio "universe" de Ubuntu

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository universe
```

Pulsa `Enter` si te pide confirmar.

### Paso 4 · Agrega el repositorio oficial de ROS 2

Instalamos un pequeño paquete (`ros2-apt-source`) que configura las llaves y el repositorio de ROS automáticamente:

```bash
sudo apt update && sudo apt install -y curl

export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')

curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"

sudo dpkg -i /tmp/ros2-apt-source.deb
```

¿Qué hace cada línea?

1. Instala `curl` (programa para descargar cosas).
2. Pregunta a GitHub cuál es la última versión del paquete.
3. Descarga ese paquete para tu versión de Ubuntu (`noble`).
4. Lo instala.

### Paso 5 · Actualiza el sistema

```bash
sudo apt update
sudo apt upgrade -y
```

> ⚠️ No te saltes el `upgrade`: en sistemas recién instalados evita errores con paquetes como `systemd` y `udev`.

### Paso 6 · Instala ROS 2 Jazzy (versión Desktop)

```bash
sudo apt install -y ros-jazzy-desktop
```

La versión **Desktop** incluye ROS 2, RViz2, rqt, turtlesim y ejemplos. Pesa varios GB, ten paciencia ☕.

### Paso 7 · Instala las herramientas de desarrollo

```bash
sudo apt install -y ros-dev-tools
```

Esto instala `colcon` (para compilar), `rosdep` (para instalar dependencias), `vcstool` y otras utilidades.

### Paso 8 · Carga ROS 2 automáticamente en cada terminal

Para no escribir `source` cada vez, lo agregamos al final de `~/.bashrc` (el archivo que se ejecuta al abrir una terminal):

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc
source ~/.bashrc
```

La segunda línea activa el autocompletado con `Tab` para `colcon`.

### Paso 9 · Comprueba las variables de entorno

```bash
printenv | grep -i ROS
```

Deberías ver algo como:

```text
ROS_VERSION=2
ROS_PYTHON_VERSION=3
ROS_DISTRO=jazzy
```

### Paso 10 · Prueba de fuego: talker y listener 🔥

Abre **dos terminales**.

**Terminal 1** (un nodo en C++ que "habla"):

```bash
ros2 run demo_nodes_cpp talker
```

**Terminal 2** (un nodo en Python que "escucha"):

```bash
ros2 run demo_nodes_py listener
```

Si en la terminal 2 aparece `I heard: [Hello World: 1]`, `2`, `3`... **¡ROS 2 está funcionando!** 🎉
Detén ambos con `Ctrl + C`.

> Fíjate que un nodo está escrito en C++ y el otro en Python y aun así se entienden. Esa es una de las ventajas de ROS 2.

### Paso 11 · Inicializa rosdep

`rosdep` instala automáticamente las dependencias de los paquetes que descargues. Se inicializa **una sola vez**:

```bash
sudo rosdep init
rosdep update
```

> Si `sudo rosdep init` dice que el archivo ya existe, no pasa nada: ya estaba inicializado. Solo corre `rosdep update`.

### Paso 12 (opcional, recomendado) · Instala un editor de código

```bash
sudo snap install code --classic
```

Esto instala **VS Code**. Dentro de VS Code instala las extensiones **Python** y **ROS** (de Microsoft/Ranch Hand Robotics).

---

## 🛠️ Problemas comunes

| Síntoma | Causa probable | Solución |
|---------|---------------|----------|
| `ros2: command not found` | No cargaste ROS 2 en esa terminal | `source /opt/ros/jazzy/setup.bash` o revisa el paso 8 |
| `Unable to locate package ros-jazzy-desktop` | Falló el paso 4 o no es Ubuntu 24.04 | Repite los pasos 1, 4 y 5 |
| El listener no recibe nada | Firewall o variables de red distintas | Prueba en la misma terminal con `ROS_DOMAIN_ID` igual en ambas (ver ejercicio 2) |
| Se cargó ROS dos veces en `.bashrc` | Corriste el paso 8 varias veces | Abre `~/.bashrc` con `nano ~/.bashrc` y borra la línea repetida |

---

## 🏋️ Ejercicios

**Ejercicio 1.** Ejecuta el talker en Python y el listener en C++ (al revés que en el paso 10).

<details>
<summary>Ver solución</summary>

```bash
# Terminal 1
ros2 run demo_nodes_py talker
# Terminal 2
ros2 run demo_nodes_cpp listener
```
</details>

**Ejercicio 2.** ROS 2 separa "redes" con la variable `ROS_DOMAIN_ID` (un número de 0 a 101). Pon el talker en el dominio `5` y el listener en el dominio `7`. ¿Se escuchan? Ahora pon los dos en `5`.

<details>
<summary>Ver solución</summary>

```bash
# Terminal 1
export ROS_DOMAIN_ID=5
ros2 run demo_nodes_cpp talker

# Terminal 2
export ROS_DOMAIN_ID=7
ros2 run demo_nodes_py listener   # ❌ no recibe nada
```

Con los dos en `5` sí se escuchan. Esto sirve cuando varias personas usan ROS 2 en la misma red Wi‑Fi y no quieren mezclar sus robots. El `export` solo dura mientras esa terminal esté abierta.
</details>

**Ejercicio 3.** Usa `ros2 doctor` para revisar tu instalación.

<details>
<summary>Ver solución</summary>

```bash
ros2 doctor
ros2 doctor --report   # informe detallado
```

Si al final dice `All N checks passed`, todo está bien. Algunas advertencias de red son normales.
</details>

---

## ✅ Checklist

- [ ] `lsb_release -a` muestra Ubuntu 24.04.
- [ ] `printenv | grep ROS_DISTRO` muestra `jazzy` al abrir una terminal nueva.
- [ ] El talker y el listener se comunican.
- [ ] `colcon --help` y `rosdep --help` funcionan.

---

⬅️ [Índice](README.md) · ➡️ [Capítulo 1: ¿Qué es ROS 2? Nodos y primeros comandos](01-que-es-ros2-y-nodos.md)
