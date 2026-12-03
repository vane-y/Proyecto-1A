# T11. Casos de prueba del problema 2

## Objetivo
Realizar diez casos de prueba manuales del Problema 2 para comprobar el cálculo del impuesto, registrar los resultados y verificar si fue necesario corregir algún error.

## Reglas que se usan para el cálculo
Entradas: precio del equipo (número, no negativo), estudiante acreditado (1 o 0) y equipo de catálogo educativo (1 o 0).

| Estudiante acreditado | Equipo de catálogo educativo | Impuesto aplicable |
|---|---|---|
| 1 | 1 | 0% |
| 1 | 0 | 8% |
| 0 | 1 | 8% |
| 0 | 0 | 16% |

Impuesto a pagar = precio × porcentaje. Total a pagar = precio + impuesto.
Para comparar decimales se usan 2 cifras, porque son pesos y centavos.

## Registro de pruebas

| Caso | Entradas | Cálculo manual | Esperado | Obtenido | Coincide |
|---|---|---|---|---|---|
| 1 | Precio: 1000<br>Estudiante acreditado: 1<br>Catálogo educativo: 1 | Ambos 1, tasa 0%<br>1000 × 0 = 0<br>1000 + 0 = 1000 | Impuesto aplicable: 0%<br>Impuesto a pagar: 0.0<br>Total a pagar: 1000.0 | Impuesto aplicable: 0%<br>Impuesto a pagar: 0.0<br>Total a pagar: 1000.0 | Sí |
| 2 | Precio: 1000<br>Estudiante acreditado: 1<br>Catálogo educativo: 0 | Solo uno es 1, tasa 8%<br>1000 × 0.08 = 80<br>1000 + 80 = 1080 | Impuesto aplicable: 8%<br>Impuesto a pagar: 80.0<br>Total a pagar: 1080.0 | Impuesto aplicable: 8%<br>Impuesto a pagar: 80.0<br>Total a pagar: 1080.0 | Sí |
| 3 | Precio: 1000<br>Estudiante acreditado: 0<br>Catálogo educativo: 1 | Solo uno es 1, tasa 8%<br>1000 × 0.08 = 80<br>1000 + 80 = 1080 | Impuesto aplicable: 8%<br>Impuesto a pagar: 80.0<br>Total a pagar: 1080.0 | Impuesto aplicable: 8%<br>Impuesto a pagar: 80.0<br>Total a pagar: 1080.0 | Sí |
| 4 | Precio: 1000<br>Estudiante acreditado: 0<br>Catálogo educativo: 0 | Ambos 0, tasa 16%<br>1000 × 0.16 = 160<br>1000 + 160 = 1160 | Impuesto aplicable: 16%<br>Impuesto a pagar: 160.0<br>Total a pagar: 1160.0 | Impuesto aplicable: 16%<br>Impuesto a pagar: 160.0<br>Total a pagar: 1160.0 | Sí |
| 5 | Precio: 2500<br>Estudiante acreditado: 1<br>Catálogo educativo: 0 | Solo uno es 1, tasa 8%<br>2500 × 0.08 = 200<br>2500 + 200 = 2700 | Impuesto aplicable: 8%<br>Impuesto a pagar: 200.0<br>Total a pagar: 2700.0 | Impuesto aplicable: 8%<br>Impuesto a pagar: 200.0<br>Total a pagar: 2700.0 | Sí |
| 6 | Precio: 1250.50<br>Estudiante acreditado: 0<br>Catálogo educativo: 0 | Ambos 0, tasa 16%<br>1250.50 × 0.16 = 200.08<br>1250.50 + 200.08 = 1450.58 | Impuesto aplicable: 16%<br>Impuesto a pagar: 200.08<br>Total a pagar: 1450.58 | Impuesto aplicable: 16%<br>Impuesto a pagar: 200.08<br>Total a pagar: 1450.58 | Sí |
| 7 | Precio: 0<br>Estudiante acreditado: 0<br>Catálogo educativo: 0 | Ambos 0, tasa 16%<br>0 × 0.16 = 0<br>0 + 0 = 0 | Impuesto aplicable: 16%<br>Impuesto a pagar: 0.0<br>Total a pagar: 0.0 | Impuesto aplicable: 16%<br>Impuesto a pagar: 0.0<br>Total a pagar: 0.0 | Sí |
| 8 | Precio: -100<br>Estudiante acreditado: 1<br>Catálogo educativo: 1 | El precio es menor que 0, dato no válido; no se calcula impuesto | Error: el precio no puede ser negativo. | Error: el precio no puede ser negativo. | Sí |
| 9 | Precio: 1000<br>Estudiante acreditado: 2<br>Catálogo educativo: 0 | El valor 2 no es 0 ni 1, dato no válido; no se calcula impuesto | Error: escribe solo 1 o 0. | Error: escribe solo 1 o 0. | Sí |
| 10 | Precio: 1000<br>Estudiante acreditado: 0<br>Catálogo educativo: -1 | El valor -1 no es 0 ni 1, dato no válido; no se calcula impuesto | Error: escribe solo 1 o 0. | Error: escribe solo 1 o 0. | Sí |

## Registro de correcciones
No hubo correcciones: los diez casos coincidieron con el cálculo manual.

## Conclusión
Los casos 1 a 7 comprobaron las tres tasas (0%, 8% y 16%) y el valor límite de precio 0. Los casos 8 a 10 comprobaron que el programa rechaza datos no válidos. Los resultados obtenidos coincidieron con los esperados.