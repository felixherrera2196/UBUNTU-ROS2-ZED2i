# 🐢 ROS 2 desde cero (Jazzy · Ubuntu 24.04)

Curso práctico de ROS 2 dividido en capítulos. Cada capítulo tiene:

- 🎯 **Objetivos**: qué vas a saber hacer al terminar.
- 📖 **Teoría sencilla**: solo lo necesario para entender lo que haces.
- 💻 **Práctica paso a paso**: comandos y código para copiar, pegar y ejecutar.
- 🏋️ **Ejercicios**: retos cortos, con la solución escondida (haz clic en "Ver solución").
- ✅ **Checklist**: lista para comprobar que dominas el capítulo antes de seguir.

> **Distribución usada:** ROS 2 **Jazzy Jalisco** (versión LTS, con soporte hasta mayo de 2029) sobre **Ubuntu 24.04 (Noble)**.
> Elegimos Jazzy porque es la versión LTS de Ubuntu 24.04 y es compatible con el wrapper de la cámara ZED 2i que usaremos más adelante.

---

## 📚 Índice

| # | Capítulo | ¿Qué aprendes? |
|---|----------|----------------|
| 0 | [Instalación de ROS 2 Jazzy](00-instalacion.md) | Instalar y comprobar que ROS 2 funciona |
| 1 | [¿Qué es ROS 2? Nodos y primeros comandos](01-que-es-ros2-y-nodos.md) | Conceptos básicos, `turtlesim`, `ros2 run`, `ros2 node` |
| 2 | [Topics: publicar y suscribirse](02-topics.md) | Mensajes, `ros2 topic`, `rqt_graph` |
| 3 | [Servicios](03-servicios.md) | Petición/respuesta, `ros2 service` |
| 4 | [Parámetros](04-parametros.md) | Configurar nodos, archivos YAML |
| 5 | [Acciones](05-acciones.md) | Tareas largas con feedback, `ros2 action` |
| 6 | [Workspace y paquetes](06-workspace-y-paquetes.md) | `colcon`, crear tu primer paquete |
| 7 | [Publicador y suscriptor en Python](07-publicador-suscriptor-python.md) | Escribir tus propios nodos |
| 8 | [Servicios e interfaces personalizadas](08-servicios-e-interfaces-python.md) | Servidor/cliente y tus propios `.msg`/`.srv` |
| 9 | [Parámetros en código y archivos launch](09-parametros-y-launch.md) | Arrancar varios nodos con un solo comando |
| 10 | [Herramientas: rosbag2, rqt, RViz2 y TF2](10-herramientas-rosbag-rviz-tf2.md) | Grabar datos, visualizar y manejar marcos de referencia |
| 11 | [Proyecto final: tortuga patrullera](11-proyecto-final.md) | Juntar todo en un proyecto completo |

---

## 🧭 Cómo usar este curso

1. Sigue los capítulos **en orden**: cada uno usa lo del anterior.
2. Ten **varias terminales** abiertas (en Ubuntu: `Ctrl + Alt + T`; para una pestaña nueva: `Ctrl + Shift + T`).
3. Cuando veas un bloque como este, cópialo en la terminal:

   ```bash
   ros2 --help
   ```

4. Si un comando no funciona, revisa primero que hayas cargado ROS 2 en esa terminal (`source /opt/ros/jazzy/setup.bash`). Es el error número 1 de los principiantes.
5. Intenta los ejercicios **antes** de ver la solución.

## 🗂️ Estructura del workspace que construirás

Al terminar el curso tendrás algo así en tu computadora:

```text
~/ros2_ws/
├── src/
│   ├── mi_primer_paquete/      # Capítulo 6
│   ├── tutorial_py/            # Capítulos 7, 8, 9 y 11 (nodos en Python)
│   └── tutorial_interfaces/    # Capítulo 8 (mensajes y servicios propios)
├── build/                      # Lo genera colcon (no se edita)
├── install/                    # Lo genera colcon (no se edita)
└── log/                        # Lo genera colcon (no se edita)
```

## 📎 Referencias oficiales

- Documentación de ROS 2 Jazzy: https://docs.ros.org/en/jazzy/
- Tutoriales oficiales: https://docs.ros.org/en/jazzy/Tutorials.html

---

⬅️ [Volver al inicio del repositorio](../README.md) · ➡️ [Empezar: Capítulo 0](00-instalacion.md)
