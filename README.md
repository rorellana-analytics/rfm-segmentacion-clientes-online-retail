# Análisis RFM de clientes: ¿quién concentra el gasto y quién se está perdiendo?

Proyecto de portfolio con Python y Tableau sobre las compras de una tienda en línea.

## Pregunta de negocio
¿Qué clientes concentran el gasto de una tienda en línea y cuáles están dejando de comprar? La respuesta sirve para decidir dónde invertir en marketing.

## Datos
Online Retail, UCI Machine Learning Repository (Chen, D., 2015, https://doi.org/10.24432/C5BW33), licencia CC BY 4.0. Los datos originales no están en este repositorio: descárgalos de la UCI y colócalos en `data/Online Retail.xlsx`.

Modificaciones: eliminé duplicados, separé los códigos de servicio, quité las líneas con precio 0, separé las cancelaciones y calculé el RFM.

## Método
1. Limpieza, con cada decisión registrada en el cuaderno.
2. RFM por cliente: recencia (días desde la última compra), frecuencia (número de compras) y valor (gasto neto de cancelaciones).
3. Puntuación de 1 a 5 en cada medida y seis segmentos definidos con reglas simples.
4. Análisis de sensibilidad: cómo cambia el grupo En riesgo al mover los umbrales.
5. Productos principales de cada segmento.

Fecha de referencia: 10 de diciembre de 2011. Analicé 4,325 clientes identificados con gasto neto positivo.

## Hallazgos
- Los 1,112 clientes Campeones suman £5,636,005 (68.2% del gasto neto), unos £5,068 por cliente.
- El grupo En riesgo tiene 174 clientes con la definición base, pero va de 26 a 418 según el corte elegido. Debe leerse como orden de magnitud.
- Campeones y En riesgo comparten 4 de sus 10 productos principales.

## Visualizaciones
![Gasto neto por segmento](Images/1_Segmentos.png)
![Sensibilidad del grupo](Images/2_Sensibilidad.png)
![Top 10 productos](Images/3_Top_10.png)
![Resultados](Images/Resultados.png)

## Recomendaciones (hipótesis, no pruebas)
- Priorizar la retención de los Campeones.
- Probar campañas dirigidas a En riesgo con los productos que ya comparten con Campeones.
- Medirlas con un experimento antes de invertir, porque este análisis no mide el efecto de ninguna campaña.

## Limitaciones
- El 24.8% de las líneas de producto y el 14.7% de las ventas brutas no tienen CustomerID y quedan fuera del RFM.
- Los segmentos dependen de las reglas y umbrales elegidos.
- Es un solo año de datos, y En riesgo se define por inactividad dentro de ese periodo.
- Algunos clientes son mayoristas con ciclos de compra largos.
- El RFM es descriptivo, no causal.
- 37 clientes con gasto neto de cero o negativo quedan excluidos.

## Contenido del repositorio
- `analisis_rfm_online_retail.ipynb`: análisis completo.
- `DECISIONES.md`: decisiones de análisis y sus razones.
- `resumen_segmentos.csv`, `top_productos_por_segmento.csv` y demás CSV de resultados.
- Libro de Tableau con los dashboards.

## Cómo reproducirlo
1. Descarga los datos de la UCI y colócalos en `data/`.
2. Ejecuta el cuaderno de principio a fin.
3. Conecta los CSV generados a Tableau.

## Autor
Rafael Ernesto Orellana Giménez
- LinkedIn: [https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264/](https://www.linkedin.com/in/rafael-ernesto-orellana-gim%C3%A9nez-700346264/)
- Correo: [rorellanagnez64@gmail.com](mailto:rorellanagnez64@gmail.com)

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
