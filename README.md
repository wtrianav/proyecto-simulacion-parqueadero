# Actividad Didáctica 2 - M4: Simulación de Parqueaderos (Centro Comercial Supercentro)

## Descripción del Proyecto

Este repositorio contiene la solución a la **Actividad didáctica 2 - M4**, enfocada en el modelado, análisis de estado estable, verificación, calibración, validación y optimización del sistema de pago de parqueaderos del centro comercial **Supercentro**.

Cada punto de salida dispone actualmente de **3 cajeros automáticos** modelados como sistemas de colas **M/M/1 independientes** (sin cambio de fila ni deserción). El objetivo es determinar si tres cajeros son suficientes para suplir la demanda o si se requiere implementar una estrategia de mejora.

* **Repositorio en GitHub:** [https://github.com/wtrianav/proyecto-simulacion-parqueadero.git](https://github.com/wtrianav/proyecto-simulacion-parqueadero.git)

## Parámetros del Modelo

| Tipo de usuario | Probabilidad | Media de servicio (min) | Media de llegada (min) |
| :--- | :---: | :---: | :---: |
| Rápido | 25.0 % | 1.0 | 3.0 |
| Normal | 20.0 % | 3.0 | 3.0 |
| Lento | 27.5 % | 4.0 | 5.0 |
| Muy lento | 27.5 % | 6.0 | 7.0 |

* **Jornada simulada:** 8 horas (480 minutos).
* **Réplicas ejecutadas:** 50 réplicas independientes (semilla `42`).
* **Corte de estado transitorio:** Primeras 15 réplicas descartadas (análisis sobre réplicas 16 a 50).
* **Criterio de decisión:** Tiempo promedio de espera máximo aceptable de **5.00 minutos**.

## Requisitos Previos

Se requiere Python 3.x junto con las siguientes librerías:

* `simpy`
* `numpy`
* `pandas`
* `matplotlib`

## Instrucciones de Instalación y Ejecución

1. Clona este repositorio en tu equipo local e ingresa a la carpeta del proyecto:

   ```bash
   git clone https://github.com/wtrianav/proyecto-simulacion-parqueadero.git
   cd proyecto-simulacion-parqueadero
   ```

2. Instala las dependencias necesarias ejecutando:

   ```bash
   pip install simpy numpy pandas matplotlib
   ```

3. Ejecuta el notebook `simulacion_parqueadero.ipynb` (en VS Code o Jupyter) o corre el script equivalente en Python.

4. Al finalizar la ejecución, se mostrarán las estadísticas en consola y se generarán automáticamente las 4 gráficas de análisis en la carpeta raíz:

   * `1_estado_estable.png`: Media acumulada del tiempo de espera para identificar el estado estable.
   * `2_antes_despues_transitorio.png`: Comparación antes y después de eliminar el estado transitorio.
   * `3_verificacion_validacion.png`: Contraste entre el modelo simulado y la fórmula teórica M/M/1.
   * `4_estrategia_mejora.png`: Comparación del escenario actual (3 cajeros) frente a la estrategia propuesta (4 cajeros).

## Evidencias y Resumen de Resultados

* **Validación M/M/1:**
  * Tasa de utilización teórica ($\rho$): **77.42 %**
  * Espera teórica analítica ($W_q$): **12.34 min**
  * Espera simulada antes de eliminar transitorio: **12.12 min**
  * Espera simulada en estado estable (después): **11.75 min**

* **Tiempos promedio de atención por cajero (estado estable, 3 cajeros):**
  * Cajero 1: **3.541 min**
  * **Cajero 2 (mayor tiempo):** **3.637 min**
  * **Cajero 3 (menor tiempo):** **3.431 min**

* **Promedio de usuarios por tipo en los 3 cajeros (jornada de 8h):**
  * Rápido: **77.06** | Normal: **63.74** | Lento: **81.94** | Muy lento: **84.00**

* **Estrategia de mejora (instalación de un 4.º cajero):**
  * Reduce el tiempo promedio de espera de **11.75 min** a **5.42 min**, logrando una mejora del **53.92 %**.