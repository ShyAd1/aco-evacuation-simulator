# aco-evacuation-simulator

Simulador de evacuación y **editor de mapas multi-planta** con algoritmo de **Ant Colony Optimization (ACO)** y **evasión de congestión en vivo**. Desarrollado en Python con **PyQt6** (interfaz), **pygame** (renderizado del editor) y **numpy** (matrices de feromonas y distancias).

Permite diseñar edificios planta por planta, colocar nodos de spawn (`S`), conexión (`N`), escaleras (`L`) y salidas (`E`), definir conexiones entre ellos y ejecutar la simulación de hormigas que buscan la ruta óptima desde los spawns hasta las salidas, evitando nodos saturados por congestión.

## Características principales

- **Editor visual 2D por plantas**: pintar paredes (`#`), borrar celdas y colocar nodos `S`/`N`/`L`/`E` sobre una cuadrícula.
- **Mapas multi-planta**: soporte para varios pisos con escaleras verticales (`L`) que conectan plantas adyacentes en la misma coordenada.
- **Grafo de conexiones editable**: herramienta "Conectar" para enlazar nodos y definir el recorrido posible de las hormigas.
- **Simulación en hilo separado**: el algoritmo ACO corre en segundo plano sin congelar la interfaz; se puede detener en cualquier momento.
- **Penalización por congestión en tiempo real**: los nodos con muchas hormigas simultáneas pierden atractivo, distribuyendo el flujo y evitando embudos.
- **Matrices en vivo**: visualización de la matriz de distancias N-N y de la matriz de feromonas actualizada cada iteración.
- **Log de ejecución**: detalle por hormiga (ruta recorrida, distancia, estado) e iteración.
- **Guardado y carga en JSON**: los mapas se persisten en `mapas/` y son compatibles entre sesiones.

## Estructura del proyecto

```
aco-evacuation-simulator/
├── .gitignore
├── LICENSE
├── README.md
├── main.py              # Punto de entrada de la aplicación
├── requirements.txt     # Dependencias (PyQt6, pygame, numpy)
├── core/
│   ├── __init__.py
│   ├── aco.py           # Solver ACO con congestión, grafos y feromonas
│   └── map_model.py     # Modelo del mapa: nodos, conexiones, plantas, JSON
├── ui/
│   ├── __init__.py
│   ├── main_window.py   # Ventana principal, menú, barra de herramientas
│   ├── aco_panel.py     # Panel de parámetros, ejecución y logs del ACO
│   └── map_editor_widget.py  # Editor visual (pygame embebido en PyQt6)
└── mapas/
    ├── nuevo_mapa.json  # Mapa de ejemplo multi-planta (2 plantas)
    └── grid_prueba.json # Mapa de prueba (1 planta)
```

## Requisitos e instalación

Python **3.12+ / 3.13**. Instala las dependencias:

```bash
pip install -r requirements.txt
```

Dependencias (versiones mínimas compatibles con Python 3.12+/3.13):

| Paquete | Versión mínima |
|---------|----------------|
| PyQt6 | >= 6.7.0 |
| pygame | >= 2.6.0 |
| numpy | >= 1.26.4 |

Ejecuta la aplicación:

```bash
python main.py
```

## Uso y controles

Al iniciar se abre la ventana principal con el editor a la izquierda y el panel ACO a la derecha.

### Barra de herramientas y atajos de teclado

| Herramienta | Atajo | Acción |
|-------------|-------|--------|
| Pared | `P` | Pintar pared (`#`) en la celda |
| Borrar | `B` | Borrar celda (dejar vacía) |
| Nodo S | `S` | Colocar nodo Spawn (punto de inicio) |
| Nodo N | `N` | Colocar nodo Conexión |
| Nodo L | `L` | Colocar Escalera a otra planta |
| Nodo E | `E` | Colocar nodo Salida (destino) |
| Conectar | `C` | Crear conexión entre dos nodos (clic en origen, luego en destino) |
| Mover | `M` | Mover un nodo existente (arrastrar y soltar) |
| Seleccionar | `V` | Seleccionar e inspeccionar un nodo |

### Controles del mouse

- **Rueda del mouse**: hacer zoom (acercar / alejar).
- **Botón medio**: desplazamiento (pan) de la vista.
- **Clic derecho**: eliminar el nodo en la celda clickeada.
- **Selector de planta**: elige la planta actual que se está editando/visualizando.

### Menú

- **Archivo**: Nuevo mapa (`Ctrl+N`), Abrir mapa (`Ctrl+O`), Guardar (`Ctrl+S`), Guardar como (`Ctrl+Shift+S`), Salir.
- **Mapa**: Redimensionar, Centrar vista, Limpiar mapa.

### Panel ACO

Configura y ejecuta la simulación:

- **Iteraciones**: número de iteraciones del algoritmo.
- **Hormigas (0=auto)**: hormigas por iteración (0 = automático según los spawns).
- **Evaporación ρ**: tasa de evaporación de las feromonas en cada iteración.
- **Depósito Q**: cantidad de feromona depositada por hormiga en su ruta.
- **Peso feromona α**: importancia de las feromonas frente a la distancia.
- **Peso heurística β**: importancia de la distancia inversa frente a las feromonas.

Al presionar **▶ Ejecutar ACO**, cada hormiga parte de un nodo `S`, camina por las conexiones hasta llegar a un nodo `E` y deposita feromona si tuvo éxito. Se muestra el rastro de hormigas en tiempo real, la mejor ruta encontrada y su distancia.

## Parámetros del algoritmo ACO

El solver (`core/aco.py`) implementa el clásico sistema de feromonas con heurística de distancia inversa, extendido con una penalización por congestión:

- **α (alfa)**: exponente del rastro de feromona. Mayor α da más peso a los caminos ya recorridos con éxito.
- **β (beta)**: exponente de la heurística `1/distancia`. Mayor β favorece aristas más cortas.
- **ρ (rho)**: tasa de evaporación (0,01–1,0). Valores altos olvidan rápido los caminos anteriores; valores bajos los refuerzan más.
- **Q**: constante de depósito. La feromona depositada por arista es `Q / distancia_recorrida`.
- **Congestión**: si un nodo acumula más hormigas del umbral (por defecto 5), su atractivo se divide por un factor proporcional al exceso, evitando que todas las hormigas se amontonen en una misma arista y forzando la exploración de rutas alternativas.

La condición de parada respeta la bandera de detención, por lo que la simulación se detiene limpiamente al cerrar la ventana o pulsar **■ Detener**.

## Mapas incluidos

| Archivo | Descripción |
|---------|-------------|
| `mapas/nuevo_mapa.json` | Mapa de ejemplo multi-planta con 2 plantas, 20 spawns, 4 salidas y escaleras inter-planta. |
| `mapas/grid_prueba.json` | Mapa de prueba de una sola planta con spawn, conexiones y salidas. |

Ambos se cargan desde **Archivo > Abrir mapa** y se respetan al guardar.

## Licencia

Este proyecto se publica bajo la **GNU General Public License v3.0** (`LICENSE`). Es software libre: puedes redistribuirlo y/o modificarlo bajo los términos de la GPL v3, sin garantías de ningún tipo.
