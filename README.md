# Análisis ConnectaTel – Sprint 7

Este repositorio contiene el análisis realizado durante el Sprint 7 del caso ConnectaTel

El análisis utiliza 3 datasets: 
- plans.csv: Catálogo de planes con sus precios y beneficios. Incluye 2 valores correspondientes a los planes ofrecidos por la empresa.
- users_latam.csv: Información de cada usuario (datos personales, plan, fecha de registro, churn). Este dataset incluye 4000 entradas de dato por usuario con problemas de edades con valores imposibles (-999) y fechas de registros fuera del rango de análisis (2026)
- usage.csv: Actividad generada por los usuarios: llamadas, mensajes, duración, longitud. este dataset contienen 4000 registros de datos correspondeinte al uso de cada usuario. El dataset tiene datos faltantes en las columnas duración y longitud asociados a la columna "tipo" refiriendose a si se ejecuta una llamada o un mensaje de texto. Adicionalmente, el dataset presenta valores outliers en las columnas de duración indicando llamadas de larga duración que deben ser estudiadas en profundidad. 

## 📂 Contenido del repositorio

- `S7 Version-Estudiante-Project-ConnectaTel.ipynb`
  → Notebook principal con limpieza, gráficos de distribución, detección de outliers, segmentación por cantidad de uso y edad y conclusiones.

## 🧠 Objetivo del análisis

- identificar patrones de uso
- detectar comportamientos atípicos
- comprender qué segmentos de clientes muestran necesidades diferenciadas
- Generar acciones que permitan mejorar la oferta comercial y la experiencia del usuario.
