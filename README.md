# Tablero Analítico: Deserción Estudiantil en la UNAL 🎓

Este es un tablero analítico interactivo y premium diseñado para la **Universidad Nacional de Colombia (UNAL)**, utilizando datos oficiales del SNIES correspondientes al período **2018–2023** (con más de **584,334 registros de matrícula**).

El diseño está optimizado para su visualización y análisis detallado de factores socioeconómicos, demográficos, geográficos y académicos asociados con la deserción escolar.

---

## 🚀 Características Principales

- **Visualización Completa**: 11 gráficos interactivos dinámicos implementados con **Chart.js**.
- **Alineación Visual Premium**: Estilo premium oscuro, tipografías modernas (`Bebas Neue`, `DM Sans`, `DM Mono`), sombras de neón dinámicas y gradientes sofisticados.
- **Análisis Multidimensional**:
  - Evolución temporal de matrículas por nivel (Pregrado, Maestría, Doctorado, Especialización).
  - Concentración y brechas de género por cada una de las 9 sedes de la UNAL.
  - Perfil detallado del estudiante (estrato socioeconómico, rango de edad, género).
  - Análisis de riesgo por programa académico, facultad y departamentos de procedencia.
- **Diseño Responsivo**: Adaptable a dispositivos móviles, tablets y pantallas de escritorio grandes.

---

## 💻 Ejecución Local

Para visualizar el tablero en tu máquina local de forma interactiva y sin problemas de seguridad de recursos cruzados (CORS) con las fuentes:

1. Abre tu terminal en la carpeta del proyecto.
2. Ejecuta un servidor local simple:
   ```bash
   python3 -m http.server 8080
   ```
3. Abre tu navegador e ingresa a:
   [http://127.0.0.1:8080](http://127.0.0.1:8080)

---

## 🌐 Cómo Desplegar en GitHub Pages

Al ser un sitio web estático (HTML, CSS y JS puro), puedes desplegarlo **completamente gratis** y en menos de un minuto usando **GitHub Pages**:

1. Sube este código a tu repositorio en GitHub (`https://github.com/nicolaswagimin/power_bi`).
2. Ve a la pestaña **Settings** (Configuración) de tu repositorio en GitHub.
3. En la barra lateral izquierda, selecciona la opción **Pages**.
4. En la sección **Build and deployment**:
   - Bajo **Source**, asegúrate de que esté seleccionado **Deploy from a branch** (Desplegar desde una rama).
   - Bajo **Branch**, cambia **None** por **main** (o la rama donde subiste el código) y mantén la carpeta en **`/ (root)`**.
5. Haz clic en el botón **Save** (Guardar).
6. Espera aproximadamente 1-2 minutos. GitHub generará un enlace público como:
   `https://nicolaswagimin.github.io/power_bi/`
