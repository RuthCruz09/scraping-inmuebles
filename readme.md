# 🏘️ Web Scraping de Inmuebles con Python y Selenium

## 📌 Descripción del Proyecto

Este proyecto realiza web scraping de la pág. web  [inmuebles.clarin.com](https://www.inmuebles.clarin.com), con el objetivo de extraer información estructurada sobre departamentos en venta en la Ciudad de Buenos Aires.

>  *Nota*: Este notebook presenta una **muestra representativa** del proceso de scraping, limitada a dos páginas del sitio web y a los barrios de Chacarita y Once.
---

## 🎯 Objetivo

El objetivo principal es demostrar la lógica modular del scraping, validar los selectores HTML y documentar el flujo completo de extracción, limpieza y estructuración de datos de una página web obteniendo datos limpios y estructurados de propiedades inmobiliarias para un posterior proyecto de Data Science.

---

## 📁 Estructura del archivo
- `data`: archivos CSV 
- `notebook`:   Notebook principal con todo el flujo
- `requirements.txt`: dependencias del entorno
---

## 🛠️ Tecnologías Utilizadas

- `Selenium` + `undetected_chromedriver`: navegación dinámica y evasión de bloqueos
- `BeautifulSoup`: análisis y extracción de contenido HTML
- `Pandas`: estructuración, limpieza y exportación de datos
- `CSV`: almacenamiento de resultados
- `time` y `random`: simulación de comportamiento humano para evitar bloqueos

---

## 🏙️ Proyecto completo ya realizado

El scraping completo ya fue ejecutado sobre **todos los barrios de Capital Federal**, generando un dataset robusto con **20.000 de propiedades en venta**. Esta versión completa incluye:

- Paginación total por barrio
- Normalización de zonas y características
- Control de duplicados y trazabilidad por fecha

---

##  Próxima etapa: proyecto de predicción

El dataset de 20.000 registros será utilizado en un segundo proyecto de **Data Science aplicado al mercado inmobiliario**, actualmente en desarrolo. Este incluirá:

- Análisis exploratorio
- Visualización geográfica
- Predicción de precios de venta usando diferentes modelos de ML

## Autora
Ruth Cruz