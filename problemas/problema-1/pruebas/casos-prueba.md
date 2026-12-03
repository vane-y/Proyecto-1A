
# Casos de Prueba: Problema 1 (Cálculo Geométrico-Vectorial)

A continuación se presentan los 10 casos de prueba manuales definidos para validar el correcto funcionamiento del programa de cálculo de distancias.

### Tabla de Pruebas

| N° | X1 | Y1 | X2 | Y2 | Cálculo Manual | Esperado | Obtenido | Coincide |
| :---: | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| **1** | 0 | 0 | 3 | 4 | √((3-0)² + (4-0)²) = √25 | 5.0 | 5.0 | Sí |
| **2** | 0 | 0 | 10 | 0 | √((10-0)² + (0-0)²) = √100 | 10.0 | 10.0 | Sí |
| **3** | -5 | -5 | 5 | 5 | √((5 - (-5))² + (5 - (-5))²) = √200 | 14.14 | 14.14 | Sí |
| **4** | 100 | 200 | 400 | 600 | √((400-100)² + (600-200)²) = √250000 | 500.0 | 500.0 | Sí |
| **5** | 50 | 50 | -50 | -50 | √((-50-50)² + (-50-50)²) = √20000 | 141.42 | 141.42 | Sí |
| **6** | 0 | 0 | 1200 | 1600 | √((1200-0)² + (1600-0)²) = √4000000 | 2000.0 | 2000.0 | Sí |
| **7** | 15.5 | 20.5 | 18.5 | 24.5 | √((18.5-15.5)² + (24.5-20.5)²) = √25 | 5.0 | 5.0 | Sí |
| **8** | -10 | 10 | 10 | -10 | √((10 - (-10))² + (-10 - 10)²) = √800 | 28.28 | 28.28 | Sí |
| **9** | 500 | 500 | 500 | 500 | √((500-500)² + (500-500)²) = √0 | 0.0 | 0.0 | Sí |
| **10** | 2 | 3 | 8 | 11 | √((8-2)² + (11-3)²) = √100 | 10.0 | 10.0 | Sí |

### Conclusión de las Pruebas
Las diez pruebas realizadas permitieron comprobar el correcto funcionamiento del programa. Los resultados obtenidos coincidieron exactamente con los cálculos manuales esperados, demostrando que la implementación de las fórmulas matemáticas (Teorema de Pitágoras) y el uso de variables tipo `double` son precisos. Asimismo, el programa demostró ser capaz de manejar valores positivos, negativos, decimales y casos con puntos iguales cumpliendo satisfactoriamente con los objetivos del proyecto.

### Evidencias de Ejecución

![Prueba 1](../../../img/pruebas/p1-prueba1.png)
![Prueba 2](../../../img/pruebas/p1-prueba2.png)
![Prueba 3](../../../img/pruebas/p1-prueba3.png)
![Prueba 4](../../../img/pruebas/p1-prueba4.png)
![Prueba 5](../../../img/pruebas/p1-prueba5.png)
![Prueba 6](../../../img/pruebas/p1-prueba6.png)
![Prueba 7](../../../img/pruebas/p1-prueba7.png)
![Prueba 8](../../../img/pruebas/p1-prueba8.png)
![Prueba 9](../../../img/pruebas/p1-prueba9.png)
![Prueba 10](../../../img/pruebas/p1-prueba10.png)s