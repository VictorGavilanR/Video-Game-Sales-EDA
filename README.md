# Análisis Exploratorio (EDA) de Ventas Globales de Videojuegos (VGSales) 🎮

**Autor:** Víctor Manuel Gavilán Riquelme
**Fecha:** 25 de Octubre, 2025
**Contacto:**
* [Mi GitHub](https://github.com/VictorGavilanR)
* [Mi LinkedIn](https://www.linkedin.com/in/victorgavilan)

---

## 📄 Descripción del Proyecto

Este proyecto presenta un Análisis Exploratorio de Datos (EDA) completo sobre el popular dataset `vgsales.csv` (proveniente de Kaggle). El objetivo es descubrir tendencias históricas, patrones de mercado y relaciones clave en la industria de las ventas físicas de videojuegos hasta aproximadamente 2016.

---

## 🎯 Objetivo del Análisis

Las principales preguntas de negocio que este EDA busca responder son:

* ¿Cuáles son los **géneros**, **plataformas** y **publishers** más dominantes en términos de cantidad de lanzamientos y ventas globales?
* ¿Cómo han **evolucionado las ventas y la popularidad** de las principales plataformas y géneros a lo largo de los años?
* ¿Qué **relación existe entre las ventas de las diferentes regiones** (Norteamérica, Europa, Japón) y cuál es su importancia relativa?

---

## 💾 El Dataset

* **Fuente:** `vgsales.csv` (Kaggle).
* **Contenido:** Más de 16,500 registros de videojuegos con información sobre plataforma, año de lanzamiento, género, publisher y ventas (en millones de unidades) por región (NA, EU, JP, Other) y globales.

---

## 🛠️ Herramientas Utilizadas

* **Lenguaje:** Python 3
* **Librerías Principales:**
    * **Pandas:** Carga, limpieza, transformación y agregación de datos.
    * **NumPy:** Operaciones numéricas.
    * **Seaborn & Matplotlib:** Visualización de datos y generación de gráficos estadísticos.

---

## ✨ Hallazgos Clave (Insights)

El análisis reveló varios insights importantes sobre el mercado histórico de videojuegos:

1.  **Mercado Asimétrico:** La gran mayoría de los juegos venden menos de 1 millón de copias, mientras que unos pocos "mega-hits" dominan desproporcionadamente las ventas totales (distribución de cola larga).
2.  **Similitud NA-EU vs. Singularidad JP:** Norteamérica y Europa muestran patrones de venta muy similares, indicando gustos parecidos. Japón, en cambio, opera con dinámicas distintas, mostrando una fuerte preferencia por títulos de Nintendo.
3.  **Era Dorada y Declive Físico:** Las ventas físicas globales alcanzaron su pico alrededor de 2008-2009, seguido de un declive constante, probablemente reflejando el auge digital.
4.  **Dominio de 'Action' y EA:** El género 'Action' lidera tanto en cantidad de juegos como en ventas totales. Electronic Arts (EA) es el publisher más prolífico en número de lanzamientos.
5.  **Ciclos de Consolas:** Se visualizan claramente los ciclos de vida de las plataformas, destacando el dominio de PS2/Wii en sus picos y la intensa competencia entre PS3/X360.

---

## 🚀 Cómo Explorar el Análisis

El análisis completo, incluyendo todo el código Python, las visualizaciones y las interpretaciones detalladas, se encuentra en el notebook de Jupyter: `[Video-Game-Sales-EDA.ipynb]`