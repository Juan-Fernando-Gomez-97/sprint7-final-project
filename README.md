# sprint7-final-project
Análisis de uso y segmentación de clientes de telecomunicaciones (ConnectaTel) - 
# Análisis de comportamiento de clientes ConnectaTel

## Objetivo
Analizar el uso de servicios (llamadas y mensajes) de los clientes de ConnectaTel para construir un perfil estadístico, detectar comportamientos atípicos y crear segmentos de clientes.

## Datasets
- `plans.csv`: planes actuales (precio, minutos, mensajes, GB y costos por exceso).
- `users_latam.csv`: clientes (edad, ciudad, fecha de registro, plan, churn).
- `usage.csv`: detalle de uso (llamadas y mensajes).

## Etapas del análisis
1. Carga y exploración de los datasets.
2. Identificación de problemas de calidad (nulos, sentinels, fechas inválidas).
3. Limpieza básica.
4. Agregación de uso por usuario.
5. Visualización de distribuciones y outliers (histogramas y boxplots).
6. Tratamiento de outliers por winsorización (método IQR).
7. Segmentación por uso y por edad.
8. Conclusiones de negocio.

## Cómo ejecutar
1. Abre el notebook en Google Colab (o en Jupyter).
2. Sube los archivos CSV o ajusta las rutas de lectura en la primera celda de carga.
3. Ejecuta las celdas en orden (`Kernel → Restart & Run All`).

## Requisitos
- Python 3.9+
- pandas, numpy, seaborn, matplotlib

- # Guía de reproducción

1. Instala las librerías: `pip install pandas numpy seaborn matplotlib`
2. Descarga el repositorio o abre el notebook en Google Colab.
3. Coloca `plans.csv`, `users_latam.csv` y `usage.csv` en la misma carpeta del notebook.
4. Ejecuta las celdas en orden (`Kernel → Restart & Run All` en Jupyter o `Runtime → Run all` en Colab).
