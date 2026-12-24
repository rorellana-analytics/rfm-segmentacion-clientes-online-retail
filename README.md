# 📊 Análisis RFM de clientes: ¿quién concentra el gasto y quién se está perdiendo?

Proyecto de portfolio con Python y Tableau sobre las compras de una tienda en línea.

## Resumen ejecutivo

Este análisis RFM evalúa **4,325 clientes identificados** (£8.26M en gasto neto, corte al 10 de diciembre de 2011) para identificar dónde se concentra el ingreso y qué clientes están en riesgo de abandono. Los **1,112 Campeones** (25.7% de la base) concentran **£5,636,005 (68.2% del gasto neto)**, mientras que **174 clientes En riesgo - alto valor** representan **£396,376 (4.8%)** con una recencia mediana de 60 días (rango de sensibilidad: 26 a 418 clientes según el umbral elegido). Dado que *Campeones* y *En riesgo* comparten 4 de sus 10 productos principales, la hipótesis prioritaria es retener a los *Campeones* y testear campañas de reactivación dirigidas a *En riesgo* con ese catálogo compartido, midiéndolas mediante un experimento antes de escalar inversión.

## Pregunta de negocio

¿Qué clientes concentran el gasto de una tienda en línea y cuáles están dejando de comprar? La respuesta sirve para decidir dónde invertir en marketing.

## Datos

Online Retail, UCI Machine Learning Repository (Chen, D., 2015, [https://doi.org/10.24432/C5BW33](https://doi.org/10.24432/C5BW33)). Licencia CC BY 4.0. Los datos originales no están en este repositorio: descárgalos de la UCI y colócalos en `data/Online Retail.xlsx`.

Modificaciones: eliminé duplicados, separé los códigos de servicio, quité las líneas con precio ≤ 0, separé las cancelaciones y calculé el RFM.

## Método

1. Limpieza, con cada decisión registrada en el cuaderno.
2. RFM por cliente: recencia (días desde la última compra), frecuencia (número de compras) y valor (gasto neto de cancelaciones).
3. Puntuación de 1 a 5 en cada medida y seis segmentos definidos con reglas simples.
4. Análisis de sensibilidad: cómo cambia el grupo En riesgo al mover los umbrales.
5. Productos principales de cada segmento.

Fecha de referencia: 10 de diciembre de 2011. Se analizan 4,325 clientes identificados con gasto neto positivo.

## Hallazgos

- Los 1,112 clientes Campeones suman £5,636,005 (68.2% del gasto neto), unos £5,068 por cliente.
- El grupo "En riesgo" tiene 174 clientes con la definición base, pero va de 26 a 418 según el corte elegido. Debe leerse como orden de magnitud.
- Campeones y En riesgo comparten 4 de sus 10 productos principales.

¿Por qué reportar "En riesgo" como rango de sensibilidad (26 a 418, base 174)?: porque los umbrales RFM son una convención de negocio y no una frontera natural; mostrar la sensibilidad evita comprometer presupuesto sobre un tamaño de cohorte artificialmente exacto.

## Visualizaciones

![Gasto neto por segmento](Images/1_Segmento.png)

![Sensibilidad del grupo En riesgo según el umbral](Images/2_Sensibilidad.png)

![Top 10 de productos por ingreso según segmento](Images/3_Top_10.png)

![Resumen de resultados del análisis RFM](Images/Resultados.png)

## Recomendaciones (hipótesis, no pruebas)

- Priorizar la retención de los Campeones.
- Probar campañas dirigidas a En riesgo con los productos que ya comparten con Campeones.
- Medirlas con un experimento antes de invertir, porque este análisis no mide el efecto de ninguna campaña.

## Limitaciones

- El 24.8% de las líneas de producto y el 14.7% de las ventas brutas no tienen `CustomerID` y quedan fuera del RFM.
- Los segmentos dependen de reglas y umbrales elegidos.
- Es un solo año de datos, y "En riesgo" se define por inactividad dentro de ese periodo.
- Algunos clientes son mayoristas con ciclos de compra largos.
- El RFM es descriptivo, no causal.
- 37 clientes con gasto neto de cero o negativo quedan excluidos.

¿Cómo defender que el RFM no prueba ROI?: porque la segmentación describe comportamiento pasado (y además mezcla mayoristas con ciclos largos y deja fuera un 14.7% de ventas brutas sin CustomerID); la única forma de saber si una campaña funciona es con un test A/B o holdout incremental.

## 📂 Estructura

```text
├── Images/                              # Capturas de las visualizaciones
├── resultados/                          # CSV de resultados generados por el cuaderno
├── .gitignore                           # Archivos que Git ignora
├── DECISIONES.md                        # Decisiones de limpieza y método
├── LICENSE                              # MIT (aplica al código, no a los datos)
├── README.md                            # Documentación
├── analisis_rfm_online_retail.ipynb     # Cuaderno principal
└── rfm-online-retail.twbx               # Libro de Tableau con los dashboards
```

Las decisiones de limpieza y método están en [DECISIONES.md](DECISIONES.md).

## Cómo reproducirlo

1. Descarga *Online Retail* desde el [repositorio de la UCI](https://doi.org/10.24432/C5BW33) y guárdalo como `data/Online Retail.xlsx`.
2. Instala las dependencias: `pip install pandas numpy openpyxl`.
3. Ejecuta el cuaderno `analisis_rfm_online_retail.ipynb` de principio a fin. Los CSV se generan en `resultados/`.
4. Para ver los dashboards, abre [Ver el dashboard interactivo en Tableau Public](https://public.tableau.com/app/profile/rafael.ernesto.orellana.gim.nez/viz/SegmentacinRFMdeclientes-OnlineRetail/Resultados) en Tableau Public, o conecta los CSV de `resultados/` si quieres rehacerlos.

## Autor

Rafael Ernesto Orellana Giménez

- LinkedIn: [https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264/](https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264/)
- Correo: [rorellanagnez64@gmail.com](mailto:rorellanagnez64@gmail.com)
