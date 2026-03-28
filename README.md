# 📱 Análisis de Google Play Store — Data Analytics (SQL + Power BI)

Proyecto final de la materia **Data Analytics** | Diplomatura en Data Science — Coderhouse

---

## 📌 Descripción

Análisis completo de la tienda de aplicaciones Google Play Store. El proyecto abarca desde el diseño del modelo de datos relacional hasta la construcción de un dashboard interactivo en Power BI, con el objetivo de comprender el comportamiento de los usuarios, las tendencias del mercado y los factores que influyen en el éxito de las aplicaciones.

---

## ❓ Hipótesis analizadas

- ¿Cuáles son las características de las apps más descargadas y mejor valoradas?
- ¿Cuáles categorías de apps son las más rentables?
- ¿Cómo afecta la clasificación de madurez a la cantidad de descargas?
- ¿Las apps que se actualizan con más frecuencia tienen mejor calificación?
- ¿Las apps gratuitas tienen más descargas que las de pago?
- ¿Las apps de pago tienen una calificación promedio más alta que las gratuitas?

---

## 🗃️ Dataset

- **Fuente:** [Kaggle — Google Play Store Apps](https://www.kaggle.com/)
- **Variables:** App, Category, Genre, Installs, Price, Rating, Reviews, Size, Type, Content Rating, Last Updated, Current Ver, Android Ver

---

## 🗄️ Modelo de datos

Modelo relacional normalizado con 6 tablas, diseñado desde cero:

| Tabla | Descripción | PK |
|---|---|---|
| `TablaApps` | Tabla de hechos principal | idApp |
| `TablaCategorias` | Categorías de apps | idCat |
| `TablaGeneros` | Géneros de apps | idGen |
| `TablaDescargas` | Rangos de descargas | idDes |
| `TablaEdadRequerida` | Clasificación de madurez | idER |
| `TablaVersionAndroid` | Versiones de Android requeridas | idVerAnd |
| `TablaCalendario` | Tabla de fechas para análisis temporal | Last Updated |
| `TablaMedias` | Tabla de medidas DAX | — |

![Diagrama ER](docs/diagrama_er.png)

---

## 🔧 Transformaciones realizadas (Power Query)

- Creación de columna índice única por registro
- Renombrado y eliminación de columnas irrelevantes
- Conversión de tipos de datos (fechas, numéricos)
- Eliminación de duplicados y valores nulos
- Normalización: reemplazo de valores repetidos por IDs en las columnas Category, Genre, Installs, Content Rating y Android Ver
- Creación de tabla calendario
- Creación de tabla de medidas

---

## 📐 Medidas DAX

```dax
Total de Apps = COUNT(googleplaystore[idApp])

Mayor Precio App = MAX(googleplaystore[Price])

Primera Actualización = MIN(TablaCalendario[Last Updated])

Promedio Reseñas = AVERAGE(googleplaystore[Reviews])

Promedio Rating App Pagas =
CALCULATE(
    AVERAGE(googleplaystore[Rating]),
    googleplaystore[Type] = "Paid",
    googleplaystore[Reviews] > 1000
)

Promedio Rating App Gratis =
CALCULATE(
    AVERAGE(googleplaystore[Rating]),
    googleplaystore[Type] = "Free",
    googleplaystore[Reviews] > 1000
)
```

---

## 📊 Solapas del dashboard

| Solapa | Contenido |
|---|---|
| Portada | Menú de navegación |
| Análisis de Apps | Cantidad de apps por filtros: año/mes de actualización, edad requerida, género y categoría |
| Ranking de Apps | Apps mejor valoradas, más costosas, más descargadas y con más reseñas |
| Tabla de Apps | Tabla completa con buscador por nombre y filtros múltiples |

---

## 📁 Archivos

| Archivo | Descripción |
|---|---|
| `Proyecto_Final_JuanManuelMelo.pbix` | Archivo Power BI con modelo, transformaciones y dashboard |
| `Proyecto_Final_JuanManuelMelo.pdf` | Documentación técnica completa del proyecto |

---

## 🛠️ Herramientas utilizadas

- Power BI Desktop
- Power Query (Lenguaje M)
- DAX (Data Analysis Expressions)

---

## 📚 Contexto académico

**Materia:** Data Analytics  
**Diplomatura:** Data Science — Coderhouse  
**Autor:** Juan Manuel Melo  
**GitHub:** [github.com/juanmamelo](https://github.com/juanmamelo)  
**LinkedIn:** [linkedin.com/in/juan-manuel-melo95](https://www.linkedin.com/in/juan-manuel-melo95/)
