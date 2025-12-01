# 🏢 Proyecto 10: Simulador de Rigidez Sísmica 3D (Análisis Modal Simplificado)

Este proyecto implementa un simulador interactivo en 3D para visualizar el comportamiento dinámico de una estructura (edificio) bajo la excitación de un sismo. Permite a los usuarios modificar la **rigidez** y la **intensidad sísmica** para observar cómo estas variables afectan el desplazamiento, la energía y el estado estructural del edificio.

El código está desarrollado completamente en **HTML, CSS y JavaScript** (utilizando la librería **Three.js** para la visualización 3D), lo que permite que el simulador sea desplegado fácilmente en cualquier navegador, sin necesidad de un servidor backend.

---

## 🧑‍💻 Autores del Proyecto

| Nombre Completo | Rol |
| :--- | :--- |
| **Jonathan Tonathiu Mondragon Albarran** | Desarrollo de Lógica de Simulación y UI |
| **Luis Antonio Roman Rey** | Modelado 3D y Ajuste de Parámetros Dinámicos |

**Proyecto Integrador: Modelos Matemáticos en Ingeniería - UPT**

---

## ✨ Características Clave del Simulador

El simulador cumple con todos los requisitos del Proyecto 10 (Simulador de Rigidez Sísmica) mediante el uso de un modelo de cálculo simplificado de Masa Concentrada.

* **Representación 3D Dinámica:** Visualización de un edificio de múltiples plantas que se deforma en tiempo real.
* **Análisis Modal:** Permite seleccionar entre los **Modos de Vibración 1, 2 y 3** para observar sus formas de deformación características ($\Phi_n$).
* **Código Único:** El proyecto es un solo archivo `index.html` (HTML/CSS/JS) para fácil despliegue en GitHub Pages.
* **Tema Oscuro (Black UI):** Interfaz limpia y profesional para una mejor experiencia de usuario.
* **Control Total:** Botones **Play/Pausa** para detener la animación en cualquier momento y analizar una posición de estrés específica.

---

## ⚙️ Conceptos de Ingeniería Implementados

La lógica de la simulación se basa en los siguientes principios:

### 1. Modelo de Cálculo
Se emplea una aproximación del **Modelo de Masa Concentrada** para determinar la respuesta dinámica de la estructura.

$$\text{Ecuación de Auto-problema:} \quad (\mathbf{K} - \omega^2 \mathbf{M}) \Phi = \mathbf{0}$$

Donde $\mathbf{K}$ es la matriz de rigidez, $\mathbf{M}$ es la matriz de masa, $\omega$ es la frecuencia natural, y $\Phi$ es la forma modal.

### 2. Rigidez y Color
* **Alta Rigidez ($K$ alto):** El edificio se desplaza menos y se visualiza en tonos **Azules/Verdes**.
* **Baja Rigidez ($K$ bajo) / Estrés Alto:** El edificio presenta mayor desplazamiento inter-piso y se visualiza en tonos **Rojos**.

### 3. Salidas Cuantificadas
El simulador entrega las siguientes métricas de rendimiento en tiempo real:
* **Deformación Máx ($u$ max):** El mayor desplazamiento lateral alcanzado por el último piso.
* **Energía Elástica Total ($U$):** Calculada como la sumatoria de la energía de deformación por capa ($U = \sum \frac{1}{2} k_i x_i^2$).
* **Período Aprox ($T_1$):** El tiempo que tarda el modo fundamental en completar un ciclo, crucial para evitar la resonancia.
* **Piso de Mayor Flexión:** Identifica la planta con el mayor desplazamiento inter-piso (Drift), que es el punto más vulnerable al daño.

---

## ▶️ Instrucciones de Uso

Para ejecutar el simulador, simplemente sigue estos pasos:

1.  Clona o descarga este repositorio.
2.  Abre el archivo `index.html` en tu navegador web de preferencia (Chrome, Firefox, Edge, etc.).
3.  Utiliza los sliders y selectores del panel izquierdo:
    * Ajusta la **Rigidez Promedio** para ver cómo afecta el desplazamiento.
    * Selecciona el **Modo de Vibración** para cambiar el patrón de oscilación.
4.  Presiona el botón **▶️ Play Simulación** para iniciar la animación y ver los cálculos en tiempo real.