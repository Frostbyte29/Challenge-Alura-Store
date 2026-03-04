# Alura Store — Análisis de Tiendas para Decisión de Venta

## Descripción

El Sr. Juan, dueño de la cadena Alura Store (4 tiendas), necesita decidir cuál de ellas vender para financiar un nuevo emprendimiento. Este proyecto analiza los datos de ventas, satisfacción del cliente, costos de envío y distribución geográfica para respaldar esa decisión con datos objetivos.

## Estructura del repositorio

```
├── AluraStoreLatam.ipynb                # Notebook principal
├── base-de-datos-challenge1-latam/      # Datasets (4 CSVs)
│   ├── tienda_1.csv
│   ├── tienda_2.csv
│   ├── tienda_3.csv
│   └── tienda_4.csv
├── Graficos/                            # Gráficos generados
│   ├── Ingreso_Total.png
│   ├── Ventas_Categoria.png
│   ├── Calificacion_Promedio.png
│   ├── Top5_Productos.png
│   ├── Envio_Promedio.png
│   ├── Proporcion_Categorias.png
│   └── Distribucion_Geografica.png
└── README.md
```

## Proceso realizado

### 1. Extracción de datos

- Carga de los 4 datasets desde la API (código base proporcionado)
- Consolidación en un único DataFrame con columna identificadora por tienda
- Exploración: 9,435 registros totales, 12 columnas, 0 valores nulos

### 2. Análisis de datos

- **Ingreso total por tienda:** Tienda 1 lidera (1,151M), Tienda 4 tiene la menor facturación (1,038M)
- **Ventas por categoría:** Muebles y Electrónicos concentran cerca del 40% del volumen en toda la cadena
- **Calificación promedio:** distribución uniforme en las 4 tiendas (3.98 - 4.05)
- **Productos más y menos vendidos:** cada tienda tiene su producto estrella pero comparten el mismo catálogo de 51 productos
- **Envío promedio:** Tienda 1 con el más alto (26,019), Tienda 4 con el más bajo (23,459)

### 3. Visualización

- 7 gráficos generados con 5 tipos diferentes:
  - Barras verticales (ingresos, calificación, envío)
  - Barras agrupadas (categorías por tienda)
  - Barras horizontales (top productos por tienda)
  - Circular (proporción de categorías)
  - Dispersión (distribución geográfica)

### 4. Informe final

- Resumen por métrica analizada
- Tabla comparativa de las 4 tiendas
- Recomendación fundamentada: vender la Tienda 4

## Hallazgos principales

| Métrica               | Tienda 1 | Tienda 2 | Tienda 3 | Tienda 4   |
| --------------------- | -------- | -------- | -------- | ---------- |
| Ingreso total         | 1,151M   | 1,116M   | 1,098M   | **1,038M** |
| Calificación promedio | 3.98     | 4.04     | 4.05     | 4.00       |
| Envío promedio        | 26,019   | 25,216   | 24,806   | 23,459     |

## Recomendación

Se recomienda vender la **Tienda 4** por tener la menor facturación de la cadena, sin ventaja competitiva clara que la diferencie, y por representar la menor pérdida de ingresos al operar en la misma zona geográfica que las demás.

## Cómo ejecutar

1. Abrir `AluraStoreLatam.ipynb` en Google Colab
2. Ejecutar todas las celdas en orden
3. Los datos se cargan automáticamente desde la API
4. Los graficos se generan automaticamente y se guardan en la carpeta Graficos/.

## Tecnologías utilizadas

- **Python** - Lenguaje principal
- **Pandas** - Manipulación y análisis de datos
- **NumPy** - Operaciones numéricas
- **Matplotlib** - Visualización de datos
- **Google Colab** - Entorno de ejecución

---

## Autor

**Carlos Emilio Hurtado Rojas**

GitHub: [Frostbyte29](https://github.com/Frostbyte29)
LinkedIn: [Carlos Emilio Hurtado Rojas](https://www.linkedin.com/in/carlos-emilio-hurtado-rojas-29943621b)
