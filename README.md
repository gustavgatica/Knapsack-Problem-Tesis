# Datos de Réplica: Análisis de Técnicas de Resolución para el Knapsack Problem

Este repositorio consolida el ecosistema de investigación desarrollado para la tesis sobre el **Problema de la Mochila (Knapsack Problem)**. Aquí encontrarás un entorno experimental diseñado para explorar el equilibrio entre la exactitud matemática y la eficiencia computacional de alto rendimiento.

El proyecto contrasta la lógica secuencial tradicional con la potencia del paralelismo moderno utilizando **Julia**, validado contra benchmarks estándar de la industria en **C** y modelos exactos en **AMPL**.

## 📂 Estructura del Repositorio

A continuación se detalla el contenido de cada módulo de investigación:

### `Julia/` (El Núcleo del Estudio)
Aquí reside la implementación principal de los algoritmos. Se han desarrollado versiones comparativas para medir el impacto real del paralelismo:
* **Algoritmos:** Fuerza Bruta, Programación Dinámica y Greedy.
* **Paradigmas:** Cada algoritmo cuenta con su versión `Sequential` (tradicional) y `Parallel` (optimizada para hilos múltiples).
* **Objetivo:** Demostrar las ganancias de velocidad en instancias complejas.

### `Benchmarks/` (Validación Rigurosa)
Contiene el código fuente en **C** utilizado como línea base (baseline) para validar los resultados. Incluye generadores de instancias y soluciones de referencia:
* **Códigos:** `combo.c`, `minknap.c`, `genhard.c`.
* **Propósito:** Asegurar que nuestras métricas compitan con los estándares académicos internacionales.

### `AMPL/` (Modelado Matemático)
Para los puristas de la optimización, esta carpeta contiene la formulación algebraica exacta del problema:
* **Archivos:** `knapsack.mod` (modelo) y archivos `.dat` asociados.
* **Uso:** Resolución exacta mediante solvers comerciales/académicos.

### `Datasets/` (Banco de Pruebas)
Colección de instancias estandarizadas (Pisinger) listas para ser consumidas por los algoritmos.
* **Formatos:** `.csv` y `.dat`.
* **Escala:** Desde problemas pequeños ($n=100$) hasta desafíos masivos ($n=20.000$).

### `Python/` (Análisis de Resultados)
Herramientas de ciencia de datos para interpretar los tiempos de ejecución y la calidad de las soluciones.
* **Archivo:** `Knapsack_problem_by_Felipe_Pereira.ipynb`
* **Contenido:** Notebook de Jupyter con el análisis exploratorio, generación de gráficas y conclusiones estadísticas del estudio.

---

## 🚀 Guía de Inicio Rápido

### Requisitos Previos
* **Julia 1.x** (para ejecutar los scripts principales).
* **GCC/Clang** (si deseas recompilar los benchmarks en C).
* **Python 3.8+** (con Jupyter, Pandas y Matplotlib para ver el notebook).
* **AMPL** (opcional, solo para correr los modelos .mod).

### Ejecución de Pruebas (Ejemplo en Julia)
Para correr una instancia de fuerza bruta paralela:

```bash
julia -t 4 Julia/ParalellBruteForce.jl
