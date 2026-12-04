# 🛣️ Simulador de Enrutamiento OSPF — Algoritmo de Dijkstra en C (C11)

Implementación desde cero del **Algoritmo de Dijkstra** en **C (C11)** para el cálculo de caminos mínimos y construcción de tablas de enrutamiento (*next-hop*) en redes de routers, desarrollado en **Taller de Programación II** (Instituto Politécnico Superior "Gral. San Martín" - UNR).

📄 **[Ver Informe Técnico del Proyecto](Informe_Técnico - Jimena Carracedo.pdf)**

---

### ✨ Características Principales

* **Cálculo de Caminos Mínimos:** Determinación de rutas óptimas desde un nodo origen hacia toda la topología de red mediante matriz de adyacencia y selección greedy de distancia mínima.
* **Construcción de Tablas *Next-Hop*:** Reconstrucción del primer salto óptimo para cada destino en la red.
* **Gestión Dinámica en *Heap*:** Extensión del diseño base mediante asignación dinámica ('malloc'/'free') y mapeo flexible de identificadores de routers por cadenas de caracteres.
* **Auditoría con Valgrind:** Ejecución libre de fugas y accesos inválidos ('0 leaks', '0 errors').

---

### 🧪 Pruebas y Detección de Casos Borde

Incluye una batería de pruebas unitarias (`tests.c`) enfocada en robustez:
* Topologías con nodos aislados / inalcanzables (`INF`).
* Validación de simetría en grafos no dirigidos y detección de inconsistencias en matrices de costos.
* Manejo seguro de entradas inválidas y liberación completa de recursos dinámicos.
