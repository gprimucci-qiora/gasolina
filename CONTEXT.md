# CONTEXT — Control FV · Gasolina

## Reglas de cálculo (validadas contra "Resultados semanal 43" y "Resultados Septiembre 2026")
- Semana = viernes→jueves; número = semana ISO de la fecha fin (16–22 oct 2026 = Semana 43).
- Fechas de semana con error de captura se anclan a la cuadrícula (fin en jueves o inicio en viernes). En el Excel 2026: 13-mar (fin mal) y 18-jun (inicio mal).
- Gasto semanal por razón social = Σ CONSUMO de PRESUPUESTO (cuadra exacto: Lidercel $514,327.19 / Sunify $295,301.82 en S43).
- % eficiencia = (presupuesto − consumo) / presupuesto, por sucursal.
- Exclusiones por defecto del ranking: centros que no son CTA-TPI-INT/MLT/DLR (corporativo, IFR, seguridad). Con eso el top semanal S43 cuadra exacto. Ajustable en la app (se guarda en el navegador).
- Sucursal = nombre sin código; DLR e INT del mismo nombre se fusionan; IFR-TPX-TPX lleva sufijo " PE".
- Mensual: consumo y unidades activas salen de CONSUMO X PLACA (total sep = $3,423,126.68 exacto; YTD $29,781,348.64). Razón social por placa = CATALOGO PLACAS de la captura, si no, la de la sucursal (diferencia ~$7k vs presentación de sep).
- Semanas del mes: por defecto fecha fin dentro del mes; la presentación de septiembre usó 5 semanas (S36–S40) para dispersiones extra y 4 para eficiencia → se eligen con checkboxes.
- Regiones (pie de extras): OCCIDENTE (GDL, Tepic, Colima, Red Jalisco), BAJIO (León, Irapuato, Ags, Morelia), ORIENTE (Puebla, Veracruz, Xalapa, Córdoba), SUR (Mérida, Cancún, Tuxtla), PE, OTROS.
- Siniestros de la semana: semana ISO de la FECHA SINIESTRO (lun–dom).

## Pendientes / ideas
- Llenar CATALOGO PLACAS para láminas de consumo promedio por modelo.
- Unidades dispersadas semanales: si no se capturan, se usa # dispersiones generales (no coincide con lo reportado, p.ej. 834 en S43).
