# Decisiones del análisis RFM – Online Retail (UCI)

**Fuente:** Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. [https://doi.org/10.24432/C5BW33](https://doi.org/10.24432/C5BW33). Licencia CC BY 4.0.

**Modificaciones:** se eliminaron 5,268 duplicados exactos; se separaron 2,905 filas de servicio; se excluyeron de productos 2,496 filas con precio ≤ 0; se separaron 8,668 cancelaciones (prefijo C); se calculó el RFM.

## Datos y clientes

-## Datos y clientes

- **Fecha de referencia:** 10-dic-2011 (el último mes de datos es parcial).
- **Clientes:** solo los que tienen `CustomerID` (4,362). Se excluyen 37 con gasto neto ≤ 0 (7 con exactamente 0). El RFM se calcula sobre 4,325.
- **Sin `CustomerID`:** 24.8% de las líneas de productos, 14.7% de las ventas brutas y 15.4% del gasto neto. La concentración se mide solo sobre clientes identificados.
- **Cálculo:** M es neto de cancelaciones (excluyendo 37 clientes con neto ≤ 0); F y R usan solo facturas de venta para medir recurrencia y última compra efectiva. En entrevista aclararía que también revisaría aparte la tasa de devolución en cuentas con cancelaciones altas.

## Segmentación

¿Por qué reportar "En riesgo" como rango de sensibilidad (26 a 418, base 174)? Porque los umbrales RFM son una convención de negocio y no una frontera natural; mostrar la sensibilidad evita comprometer presupuesto sobre un tamaño de cohorte artificialmente exacto.

Las reglas se aplican en este orden:

1. Campeones: R ≥ 4 y F ≥ 4.
2. En riesgo - alto valor: R ≤ 2, F ≥ 4 y M ≥ 4.
3. Leales: R ≥ 3 y F ≥ 3.
4. Nuevos / prometedores: R ≥ 4 y F ≤ 2.
5. Perdidos: R ≤ 2 y F ≤ 2.
6. Intermedios: el resto.

Resultado: 1,112 Campeones (68.2% del gasto de clientes identificados) y 174 clientes En riesgo con el umbral base.

- **Empates:** `rank(method='first')` garantiza quintiles deterministas y reproducibles ante empates en `qcut` (frecuencia y recencia tienen empates fuertes), asumiendo como limitación que el orden de filas rompe empates en el margen.
- **Umbrales de En riesgo:** son una decisión de análisis; con otros cortes el grupo varía entre 26 y 418 clientes. Ver [`resultados/sensibilidad_en_riesgo.csv`](resultados/sensibilidad_en_riesgo.csv).

- **Empates:** `rank(method='first')` reparte los empates por orden de filas. Es una limitación aceptada y documentada. ¿Por qué rank(method='first') en los empates de qcut?: porque Online Retail tiene empates fuertes en frecuencia y recencia, y first garantiza quintiles deterministas y reproducibles sin fallar por bordes duplicados, asumiendo como limitación explícita que el orden de filas rompe empates en el margen.
- **Umbrales de En riesgo:** son una decisión de análisis. Con otros umbrales el grupo varía entre 26 y 418 clientes; ver [`resultados/sensibilidad_en_riesgo.csv`](resultados/sensibilidad_en_riesgo.csv).

## Productos y servicios

- **Servicios:** quedan fuera de productos. Los cargos de envío no son costos ni rentabilidad. Solo una parte de las filas de servicio trae `CustomerID`.
- **Top de productos:** se calcula con ventas brutas, sin cancelaciones. Caso a vigilar: PAPER CRAFT, LITTLE BIRDIE (Leales) tiene una venta y una cancelación de 168,470 unidades, cada una en una factura, con neto 0.

## Limitaciones

- El análisis es descriptivo, no causal.
- Cubre un solo año.
- Hay muchos mayoristas con ciclos de compra largos.
- No hay costos ni márgenes.
