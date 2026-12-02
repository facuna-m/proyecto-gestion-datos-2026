# Contribuciones

## Quién hizo qué

Cada integrante es responsable de sus componentes según los roles del equipo (ver README). El responsable revisa los notebooks y documentos de su componente y debe poder explicarlos ante el Comité.

| Integrante | Rol | Responsable de |
|---|---|---|
| Felipe Acuña | Ingeniería de datos | R1 ingesta y arquitectura (`01_ingesta`, arquitectura por capas, comparación CSV/Parquet) · R3 Data Warehouse e integración (`03_dw_estrella`, `05_fuentes_externas`) · repositorio y reproducibilidad |
| Pablo Peña | Calidad y gobierno | R2 calidad y gobierno (`02_calidad`, diccionario de datos, registro de decisiones, índice de calidad) · R6 protección de datos y ética (`07_proteccion_datos`) |
| Nicolás Alvarado | Análisis y modelos | R4 análisis histórico (P1 a P7 en `04` y `05`) · R5 minería y predicción (`alerta()`, `pronosticar()`, backtesting, `06_segmentacion`) |
| Brandon Martínez | Tablero y comunicación | R7 tablero (`dashboard/app.py`, publicación y capturas) · R8 informe al Comité (`docs/informe_comite.pdf`) |

## Uso de herramientas de IA generativa

Usamos Claude (Anthropic) como apoyo en la escritura de código, documentación e informes. Todo lo generado se ejecutó, se verificó con los datos y fue revisado por el responsable de cada componente.
Para el video, usamos Claude para grabar la pantalla durante las demostraciones de los notebooks. El guion y las explicaciones fueron desarrolladas/grabadas por nosotros.

> Recordatorio del enunciado: lo que no podamos explicar en la sesión del Comité se considera no realizado. Todos deben revisar y entender estos notebooks.
