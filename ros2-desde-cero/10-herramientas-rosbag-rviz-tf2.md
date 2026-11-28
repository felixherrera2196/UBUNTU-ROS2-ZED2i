# Capítulo 10 · Herramientas: rosbag2, rqt, RViz2 y TF2

⏱️ Duración aproximada: 1.5 horas

## 🎯 Objetivos

- **Grabar y reproducir** datos con `ros2 bag`.
- Ver logs y graficar datos con **rqt**.
- Entender qué es **TF2** (marcos de referencia) y por qué es clave para una cámara.
- Visualizar datos en **RViz2**.

> Estas herramientas serán tu día a día con la ZED 2i: grabar recorridos, visualizar la nube de puntos y ubicar las detecciones de YOLO en el mapa.

## 📖 Teoría sencilla

### rosbag2: la "grabadora" de ROS

`ros2 bag` guarda los mensajes de uno o varios topics en un archivo (*bag*). Después los puedes **reproducir** como si los sensores estuvieran funcionando. Es ideal para:

- Probar tu código **sin** tener la cámara conectada.
- Repetir exactamente el mismo experimento varias veces.
- Compartir datos con otras personas.

### TF2: ¿dónde está cada cosa?

Un robot tiene muchas piezas, cada una con su propio **marco de referencia** (*frame*):

```text
           map               ← el mundo / el mapa
            │
          odom               ← odometría
            │
        base_link            ← el centro del robot
            │
       camera_link           ← la cámara ZED 2i (p. ej. 0.5 m arriba)
            │
  camera_left_optical_frame  ← el lente izquierdo
```

Si YOLO detecta una persona **a 2 m frente a la cámara**, ¿dónde está esa persona **en el mapa**? TF2 hace esa cuenta por ti, encadenando las transformaciones (traslación + rotación) del árbol.

- **Transformada estática**: no cambia (la cámara atornillada al robot).
- **Transformada dinámica**: cambia con el tiempo (el robot moviéndose en el mapa).

### RViz2

**RViz2** es el visor 3D de ROS: muestra marcos TF, nubes de puntos, imágenes, mapas, marcadores... No simula nada, solo **muestra** lo que llega por los topics.

---

## 💻 Práctica paso a paso

### Parte A · Grabar y reproducir con rosbag2

#### Paso 1 · Prepara el escenario

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

#### Paso 2 · Graba

```bash
# Terminal 3
mkdir -p ~/bags && cd ~/bags
ros2 bag record -o mi_recorrido /turtle1/cmd_vel /turtle1/pose
```

Ve a la terminal 2 y mueve la tortuga unos 15 segundos dibujando algo. Luego detén la grabación con `Ctrl + C` en la terminal 3.

> Para grabar **todos** los topics: `ros2 bag record -a -o todo`. ¡Cuidado con la cámara! Las imágenes ocupan mucho espacio.

#### Paso 3 · Mira qué grabaste

```bash
ros2 bag info mi_recorrido
```

Verás la duración, el número de mensajes por topic y el formato (en Jazzy, por defecto **MCAP**).

#### Paso 4 · Reproduce

1. Cierra el teleop (terminal 2).
2. Reinicia la tortuga: `ros2 service call /reset std_srvs/srv/Empty`
3. Reproduce **solo** las órdenes de velocidad:

```bash
ros2 bag play mi_recorrido --topics /turtle1/cmd_vel
```

¡La tortuga repite tu dibujo! (Puede no ser idéntico porque turtlesim no es perfectamente determinista.)

Opciones útiles:

```bash
ros2 bag play mi_recorrido --rate 2.0   # al doble de velocidad
ros2 bag play mi_recorrido --loop       # en bucle
```

### Parte B · rqt: logs y gráficas

#### Paso 5 · Mira los logs con rqt_console

```bash
ros2 run rqt_console rqt_console
```

Ahora choca la tortuga contra una pared (con el teleop). Verás mensajes `WARN` de turtlesim. Puedes filtrar por nivel (`DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`) y por nodo.

#### Paso 6 · Grafica datos con rqt_plot

```bash
ros2 run rqt_plot rqt_plot
```

En la caja **Topic** escribe `/turtle1/pose/x` y pulsa `+`. Repite con `/turtle1/pose/y`. Mueve la tortuga y mira las curvas en tiempo real 📈.

> Si `rqt_plot` no existe: `sudo apt install ros-jazzy-rqt-plot`.

### Parte C · TF2 y RViz2

#### Paso 7 · Instala la demo de TF2

```bash
sudo apt install -y ros-jazzy-turtle-tf2-py ros-jazzy-tf2-tools ros-jazzy-tf-transformations
```

#### Paso 8 · Lanza la demo

```bash
# Terminal 1
ros2 launch turtle_tf2_py turtle_tf2_demo.launch.py
# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

Mueve la tortuga 1 con el teclado: la tortuga 2 **la persigue**. 🐢💨🐢

¿Cómo? Cada tortuga publica su posición como un frame TF (`turtle1` y `turtle2` respecto a `world`). Un nodo pregunta a TF2: "¿dónde está `turtle1` vista desde `turtle2`?" y con eso calcula hacia dónde moverse.

#### Paso 9 · Mira el árbol de frames

```bash
# Terminal 3
cd ~
ros2 run tf2_tools view_frames
```

Genera un PDF (`frames_<fecha>.pdf`) en tu carpeta personal con el árbol:

```text
        world
       /     \
  turtle1   turtle2
```

Ábrelo con doble clic desde el explorador de archivos.

#### Paso 10 · Consulta una transformada

```bash
ros2 run tf2_ros tf2_echo turtle2 turtle1
```

Muestra la traslación y rotación de `turtle1` vista desde `turtle2`. Mueve la tortuga y mira cómo cambian los números.

#### Paso 11 · Visualiza en RViz2

```bash
ros2 run rviz2 rviz2 -d $(ros2 pkg prefix --share turtle_tf2_py)/rviz/turtle_rviz.rviz
```

Verás los ejes de cada frame moviéndose (rojo = X, verde = Y, azul = Z).

Partes de la ventana de RViz2:

- **Displays** (izquierda): qué se muestra. Botón **Add** para agregar más cosas (TF, Image, PointCloud2, Marker...).
- **Fixed Frame** (en *Global Options*): el marco desde el que "miras" todo. Aquí es `world`.
- **Vista 3D** (centro): clic izquierdo rota, rueda hace zoom, clic central mueve.

Cierra todo cuando termines.

#### Paso 12 · Publica una transformada estática (como una cámara montada)

Imagina que tu ZED 2i está montada **0.5 m arriba** y **0.1 m adelante** del centro del robot:

```bash
# Terminal 1
ros2 run tf2_ros static_transform_publisher \
  --x 0.1 --y 0.0 --z 0.5 --roll 0.0 --pitch 0.0 --yaw 0.0 \
  --frame-id base_link --child-frame-id camera_link
```

```bash
# Terminal 2
rviz2
```

En RViz2:

1. En **Global Options → Fixed Frame** escribe `base_link`.
2. Pulsa **Add → TF → OK**.
3. Verás dos ejes: `base_link` en el origen y `camera_link` desplazado.

Comprueba también con:

```bash
ros2 run tf2_ros tf2_echo base_link camera_link
```

---

## 🏋️ Ejercicios

**Ejercicio 1.** Graba solo `/turtle1/pose` durante 10 segundos con la tortuga dibujando círculos (usa tu nodo `circulo` del capítulo 7). ¿Cuántos mensajes se grabaron? ¿Coincide con la frecuencia que mediste con `ros2 topic hz`?

<details>
<summary>Ver solución</summary>

```bash
ros2 run turtlesim turtlesim_node
ros2 run tutorial_py circulo
ros2 bag record -o circulos /turtle1/pose   # Ctrl + C a los 10 s
ros2 bag info circulos
```

Debería haber unos **620 mensajes** (~62 Hz × 10 s).
</details>

**Ejercicio 2.** Publica una transformada estática de la cámara inclinada **15° hacia abajo** y visualízala en RViz2.

<details>
<summary>Ver solución</summary>

Inclinar hacia abajo es girar sobre el eje **Y** (pitch). 15° ≈ 0.26 rad. En ROS, un pitch **positivo** inclina el eje X hacia abajo:

```bash
ros2 run tf2_ros static_transform_publisher \
  --x 0.1 --z 0.5 --pitch 0.26 \
  --frame-id base_link --child-frame-id camera_link
```

En RViz2 verás el eje rojo (X) de `camera_link` apuntando un poco hacia abajo.
</details>

**Ejercicio 3 (pregunta).** Tu YOLO detecta una botella en el frame `camera_link`. Para ponerla en un mapa, ¿a qué frame debes transformarla?

<details>
<summary>Ver solución</summary>

Al frame **`map`** (o `odom` si aún no tienes un mapa). TF2 encadena `camera_link → base_link → odom → map` automáticamente, siempre que alguien publique cada eslabón del árbol. La ZED 2i publica varios de estos frames por sí sola.
</details>

---

## ✅ Checklist

- [ ] Sé grabar (`record`), inspeccionar (`info`) y reproducir (`play`) bags.
- [ ] Sé usar `rqt_console` y `rqt_plot`.
- [ ] Sé explicar qué es un frame y una transformada en TF2.
- [ ] Sé usar `view_frames`, `tf2_echo` y `static_transform_publisher`.
- [ ] Sé abrir RViz2, elegir el *Fixed Frame* y agregar el display **TF**.

---

⬅️ [Capítulo 9: Parámetros y launch](09-parametros-y-launch.md) · ➡️ [Capítulo 11: Proyecto final](11-proyecto-final.md)
