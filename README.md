# Alura Store — Challenge 1 Data Science Latam

Análisis exploratorio de datos de ventas de cuatro tiendas para determinar cuál tiene el menor desempeño y debería ser vendida por el Sr. Juan.

---

## Descripción

Este proyecto analiza los datos de ventas de **Alura Store** (4 tiendas) evaluando:

- Ingresos totales por tienda
- Categorías de productos más y menos vendidas
- Calificaciones promedio de clientes
- Productos más y menos vendidos
- Costo de envío promedio
- Distribución geográfica de ventas (extra)

---

## Requisitos

- Python 3.10+
- Jupyter Notebook o VSCode con extensión Jupyter

### Dependencias

```txt
numpy==1.26.4
pandas==2.2.2
matplotlib==3.9.0
seaborn==0.13.2
```

Instalar todo de una vez:

```bash
pip install -r requirements.txt
```

O instalar manualmente:

```bash
pip install numpy pandas matplotlib seaborn folium
```

---

## Estructura del proyecto

```
├── AluraStoreLatam.ipynb   # Notebook principal con todo el análisis
├── requirements.txt         # Dependencias del proyecto
└── README.md                # Este archivo
```

---

## Cómo ejecutar

1. Clona o descarga el repositorio
2. Instala las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

3. Abre el notebook:

   ```bash
   jupyter notebook analisis_tiendas.ipynb
   ```

   O ábrelo directamente desde VSCode.

4. Ejecuta las celdas en orden con `Shift + Enter`

---

## Datos

Los datos se cargan directamente desde GitHub, no necesitas descargar nada:

```python
url  = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_1%20.csv"
url2 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_2.csv"
url3 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_3.csv"
url4 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_4.csv"
```

### Columnas disponibles

| Columna | Tipo | Descripción |
|---|---|---|
| Producto | object | Nombre del producto vendido |
| Categoría del Producto | object | Categoría a la que pertenece |
| Precio | float64 | Precio de venta |
| Costo de envío | float64 | Costo del envío |
| Fecha de Compra | object | Fecha en que se realizó la compra |
| Vendedor | object | Nombre del vendedor |
| Lugar de Compra | object | Ciudad de la compra |
| Calificación | int64 | Calificación del cliente (1-5) |
| Método de pago | object | Forma de pago utilizada |
| Cantidad de cuotas | int64 | Número de cuotas del pago |
| lat | float64 | Latitud geográfica de la ciudad |
| lon | float64 | Longitud geográfica de la ciudad |

---

## Conclusión

Tras el análisis, se recomienda que el Sr. Juan venda la **Tienda 4**, ya que presenta
los menores ingresos totales ($1,038,375,700) sin destacar en ningún indicador que
justifique su retención frente a las demás tiendas.

---

## Tecnologías utilizadas

- [Pandas](https://pandas.pydata.org/)
- [Matplotlib](https://matplotlib.org/)
- [Seaborn](https://seaborn.pydata.org/)
- [Folium](https://python-visualization.github.io/folium/)
