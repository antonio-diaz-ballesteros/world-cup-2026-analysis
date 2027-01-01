# Mundial 2026: lo que dicen los datos

[English](README.md) · **Español**

**104 partidos · 48 selecciones · 1.248 jugadores.** Un proyecto de datos de principio a fin: de unos CSV llenos de errores a paneles interactivos, contrastes de hipótesis, un cuadro de mando en Power BI y datos de APIs.

`Python` `pandas` `scikit-learn` `Plotly` `Streamlit` `Power BI` `APIs REST` `OpenStreetMap`

![Power BI](docs/img/powerbi_espana.png)

> **Para verlo a fondo:** las [presentaciones](#presentaciones) explican cada análisis sin ejecutar nada; el código está en `bloque1/` a `bloque4/`; y en el [dashboard de Streamlit](#ejecución) se puede explorar cualquier selección, jugador o partido.

## Índice

- [De un vistazo](#de-un-vistazo)
- [Presentaciones](#presentaciones)
- [La plantilla pesa más que las estrellas](#la-plantilla-pesa-más-que-las-estrellas)
- [¿Importa el mes en que naces?](#importa-el-mes-en-que-naces)
- [¿Cuándo llegan los goles?](#cuándo-llegan-los-goles)
- [Un Mundial más grande y más repartido](#un-mundial-más-grande-y-más-repartido)
- [Mapa de estadios](#mapa-de-estadios)
- [Más del dashboard](#más-del-dashboard)
- [Nacer pronto: más fácil llegar, no rendir más](#nacer-pronto-más-fácil-llegar-no-rendir-más)
- [Ligas y edad](#ligas-y-edad)
- [También analizado](#también-analizado)
- [Power BI](#power-bi)
- [Contenido](#contenido)
- [Ejecución](#ejecución)
- [Fuentes de datos](#fuentes-de-datos)
- [Autores](#autores)

## De un vistazo

Estos son **algunos** de los análisis, no todos. Hay más, y con más detalle, en las [presentaciones](#presentaciones).

| Pregunta | Respuesta | Cómo |
|---|---|---|
| ¿El dinero gana partidos? | El equipo sí se relaciona (r = 0,76), el jugador poco (r = 0,31) | Correlación |
| ¿Importa el mes de nacimiento? | Para ser convocado sí, para rendir no se aprecia | Contraste chi-cuadrado |
| ¿Cambia el arbitraje en eliminatorias? | Sin evidencia (p = 0,95) | Contraste t |
| ¿Intervienen más los árbitros de un solo partido? | Sí, con muestra pequeña (p = 0,017) | Contraste t |
| ¿Pesa la edad en la calificación? | No se aprecia (p = 0,76) | Kruskal-Wallis |
| ¿Llegan más lejos las selecciones de grandes ligas? | Tienden a hacerlo (rho = 0,67) | Spearman |

**Calidad de los datos:** antes de analizar se corrigieron penaltis multiplicados por 10, minutos imposibles, duplicados, ceros que eran datos faltantes, nombres cortados y fechas en varios formatos; los huecos se imputaron por media, regresión e interpolación.

## Presentaciones

En ellas está el detalle completo de cada bloque, con más gráficas y comentarios.

- [Limpieza de datos](bloque1/Slides_bloque_1.pdf)
- [Análisis visual](bloque2/Slides_bloque_2.pdf)
- [Power BI](bloque3/Slides_bloque_3.pdf)
- [APIs](bloque4/Slides_bloque_4.pdf)

## La plantilla pesa más que las estrellas

El valor de mercado de un jugador dice poco de su calificación (r = 0,31). r es el coeficiente de correlación lineal de Pearson. El de la plantilla entera se relaciona mucho con los puntos por partido (r = 0,76, con el valor de los jugadores que disputaron algún minuto). Es correlación, no prueba de causa.

![Valor de la plantilla frente a puntos por partido](docs/img/plantilla_puntos.png)

## ¿Importa el mes en que naces?

Los nacimientos no se reparten por igual y abundan en la primera mitad del año (p = 0,003).

![Jugadores por mes de nacimiento](docs/img/nacimiento.png)

## ¿Cuándo llegan los goles?

El tramo 76-90', con el descuento, reúne el 24 % de los goles.

![Goles por tramos de 15 minutos](docs/img/goles.png)

## Un Mundial más grande y más repartido

El porcentaje de jugadores del Mundial que juegan en las cinco grandes ligas europeas baja del 52,3 % (2018) al 37,1 % (2026). En número suben de 385 a 463. La bajada viene sobre todo de la ampliación a 48: las 26 selecciones que ya jugaron en 2022 tienen un 48,9 % de sus jugadores en las cinco grandes, frente al 23,1 % de las otras 22.

![Peso de las cinco grandes ligas](docs/img/grandes_ligas.png)

| Mundial | Jugadores | En las 5 grandes ligas | % |
|---|---|---|---|
| 2018 | 736 | 385 | 52,3 |
| 2022 | 831 | 417 | 50,2 |
| 2026 | 1.248 | 463 | 37,1 |

## Mapa de estadios

Las 16 sedes localizadas con OpenStreetMap; el tamaño indica los partidos jugados y el color, los goles. Se muestra la fase de grupos.

![Mapa de estadios](docs/img/estadios.png)

## Más del dashboard

**Eventos a favor y en contra de cada selección**

![Eventos a favor y en contra](docs/img/a_favor_en_contra.png)

**Minutos, calificación y valor de los delanteros** (en verde, los que marcaron)

![Burbujas de delanteros](docs/img/burbujas.png)

**¿Cuánto intervinieron los árbitros en los partidos de España?**

![Índice de intervención arbitral](docs/img/arbitros_espana.png)

**Jugadores del Mundial en cada una de las cinco grandes ligas**

![Jugadores por liga](docs/img/ligas.png)

📊 [Diapositivas completas](bloque2/Slides_bloque_2.pdf)

## Nacer pronto: más fácil llegar, no rendir más

Hay más convocados nacidos a principio de año, pero una vez dentro ni puntúan mejor ni valen más.

![](docs/img/trimestres.png)

![Porcentaje por trimestre](docs/img/trimestre_pct.png)

## Ligas y edad

Las selecciones con más jugadores en las grandes ligas tendieron a llegar más lejos (correlación de Spearman, que compara el orden de ambas cosas: 0,67 en una escala de -1 a 1; no demuestra causa). La Serie A probablemente aporta menos porque Italia no jugó el Mundial. Los de LaLiga tienen el mayor valor medio y más goles y asistencias. La calificación es casi igual en todos los grupos de edad (p = 0,76).

![](docs/img/valor_liga.png)

![](docs/img/ga_liga.png)

![Grupos de edad](docs/img/edad.png)

## También analizado

- Eventos de cualquier partido, minuto a minuto, y a favor y en contra de cada selección.
- Valor frente a calificación por posición; top 15 con métricas por 90 minutos; sobre e infrarrendimiento.
- Tarjetas por ronda: sin evidencia de cambio de criterio arbitral (p = 0,95).
- Índice de intervención arbitral: los árbitros de un solo partido intervinieron más (p = 0,017, muestra pequeña).

## Power BI

Un panel por selección, sobre un modelo en estrella.

![](docs/img/powerbi_argentina.png)

![](docs/img/powerbi_uruguay.png)

## Contenido

| Carpeta | Qué hace |
|---|---|
| `bloque1/` | Limpieza, fechas con expresiones regulares e imputación |
| `bloque2/` | Dashboard con Streamlit y Plotly, notebook y diapositivas |
| `bloque3/` | Cuadro de mando en Power BI por selección |
| `bloque4/` | football-data.org y OpenStreetMap: nacimientos, ligas y mapa de estadios |

## Ejecución

Desde la raíz del repositorio:

```bash
pip install -r requirements.txt
python bloque1/bloque1_limpieza_datos_grupo_15.py
streamlit run bloque2/bloque_2_streamlit.py
streamlit run bloque4/bloque4_api_estadios.py
```

Los datos descargados de Football-Data no se incluyen: para ejecutar el notebook de la API hace falta un token gratuito en `bloque4/.env` (`FD_TOKEN=su_token`), sujeto a lo que permita el plan de la API. Sus salidas guardadas se pueden leer sin él.

Las diapositivas y el Power BI se hicieron con los datos de la entrega; algunos segundos decimales difieren de la versión actual.

**Notas sobre los datos:** los eventos registran 306 goles y los marcadores suman 308 (partidos 8 y 16). En el índice arbitral, «Desconocido» cuenta como un árbitro y «Rafael Claus» y «Raphael Claus» se mantienen separados, como en los datos originales, así que esa comparación es orientativa.

## Fuentes de datos

Las cifras de jugadores de 2018 y 2022 proceden del enunciado de la asignatura. Los CSV de `datasetsWC26/` son material proporcionado por la asignatura. Datos de fútbol de la API de Football-Data.org (descargados en diciembre de 2026). Datos del mapa © colaboradores de OpenStreetMap.

## Autores

Proyecto en grupo de Adquisición y Visualización de Datos (iMAT, Comillas ICAI) de **Antonio Díaz Ballesteros** y **Pablo Ibarrarán Olivares**. Se usó IA como apoyo, también para preparar este repositorio.
