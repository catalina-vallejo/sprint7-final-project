# Análisis ConnectaTel – Sprint 7

Este repositorio contiene el análisis realizado durante el Sprint 7 del caso ConnectaTel

El análisis utiliza 3 datasets: 
- plans.csv: Catálogo de planes con sus precios y beneficios. Incluye 2 valores correspondientes a los planes ofrecidos por la empresa.
- users_latam.csv: Información de cada usuario (datos personales, plan, fecha de registro, churn). Este dataset incluye 4000 entradas de dato por usuario con problemas de edades con valores imposibles (-999) y fechas de registros fuera del rango de análisis (2026)
- usage.csv: Actividad generada por los usuarios: llamadas, mensajes, duración, longitud. este dataset contienen 4000 registros de datos correspondeinte al uso de cada usuario. El dataset tiene datos faltantes en las columnas duración y longitud asociados a la columna "tipo" refiriendose a si se ejecuta una llamada o un mensaje de texto. Adicionalmente, el dataset presenta valores outliers en las columnas de duración indicando llamadas de larga duración que deben ser estudiadas en profundidad.

##Etapas del Análisis##
1. Reconocimiento del dataset: columnas, tipos de datos, datos faltantes, columnas ID para unificar tablas.
2. Análisis estadístico descriptivo para la detección temprana de outliers y datos imposibles.
3. Limpieza de datos en columnas con valores imposibles: age, city y años fuera del rango del análisis.
4. Cálculo de la cantidad de mensajes, cantidad de llamadas y duración de las llamadas por usuario.
5. Generación de un nuevo dataset integrando la información calculada anteriormente.
6. Cración de gráficos de histograma y boxplot para la detección de patrones, distribución y datos outliers.
7. Segmentación de clientes según nivel de uso y rango etario para el análisis final.

## 📂 Contenido del repositorio

- `S7 Version-Estudiante-Project-ConnectaTel.ipynb`
  → Notebook principal con limpieza, gráficos de distribución, detección de outliers, segmentación por cantidad de uso y edad y conclusiones.

## 📘 Cómo reproducir el análisis

1. Abre `S7 Version-Estudiante-Project-ConnectaTel.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)


## 🧠 Objetivo del análisis

- identificar patrones de uso
- detectar comportamientos atípicos
- comprender qué segmentos de clientes muestran necesidades diferenciadas
- Generar acciones que permitan mejorar la oferta comercial y la experiencia del usuario.
