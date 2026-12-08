# Detección de redes de fraude en un facilitador de pagos mediante analítica de grafos y aprendizaje automático

Trabajo Fin de Máster · Máster en Data Science y Business Analytics · Christian Javier Fernández Ocaña

El estudio modela como un grafo las cuentas y comercios de un facilitador de pagos (PayFac) que comparten pagadores, tarjetas, dispositivos, IP, datos de registro o transferencias. Con esas relaciones entrena modelos supervisados para priorizar la revisión de cuentas con riesgo de fraude y los compara con las reglas de prevención vigentes, usando el mismo volumen de alertas.

> Este repositorio contiene solo el código. Los datos pertenecen a la organización y no se publican. El código trabaja sobre una base seudonimizada y codificada previamente: los identificadores se reemplazaron por códigos irreversibles, y los canales, eventos y rangos de monto por códigos neutros (C1–C5, R1–R7), de modo que ni los datos personales ni la operación de la organización quedan expuestos.

## Cuadernos

| Cuaderno | Objetivo | Contenido |
|---|---|---|
| `01_eda_oe1_anon_cod` | OE1 | Tasa de fraude, desbalance, flujos de fondos, montos y decisión sobre cada variable |
| `02_grafo_oe2_anon_cod` | OE2 | Grafo de entidades por quincena, centralidad, comunidades, homofilia y variables de vecindario |
| `03_reglas_oe3_anon_cod` | OE3 | Precisión, recall y cobertura de las reglas vigentes (línea base) |
| `04_modelos_oe4_anon_cod` | OE4 | Regresión logística, Random Forest y XGBoost con y sin variables de red; desbalance; importancia |
| `05_gnn_oe4_anon_cod` | OE4 | Contraste con GraphSAGE y BWGNN (PyTorch), con una red sin grafo como control |
| `06_impacto_oe5_anon_cod` | OE5 | Fraude adicional con igual volumen de alertas, carga operativa y saldo retenible antes de la salida de los fondos |

## Diseño del estudio

- **Unidad de análisis:** cuenta o comercio receptor, observado por ventanas de 15 días.
- **Partición temporal:** entrenamiento (16 jul – 15 ago), validación (16 – 31 ago) y prueba (septiembre). La primera quincena de julio se usa solo como historial.
- **Sin fuga de información:** cada ventana usa solo sus transacciones; el vecindario considera solo el fraude confirmado en ventanas anteriores; la prueba se usa una sola vez.
- **Métricas:** PR-AUC, ROC-AUC y recall con el mismo número de alertas que las reglas, con intervalos de confianza por bootstrap.

## Codificación de canales

| Código | Significado |
|---|---|
| C1 | Entrada |
| C2 | Movimiento interno entre cuentas |
| C3, C4, C5 | Salida de fondos |
| R1 a R7 | Rangos de monto, de menor a mayor |

## Ejecución

```
pip install -r requirements.txt
```

Colocar la base seudonimizada y codificada en `datos/tfm_base_codificada.parquet` y ejecutar los cuadernos del 01 al 06 en orden. Cada uno usa los archivos que genera el anterior.
