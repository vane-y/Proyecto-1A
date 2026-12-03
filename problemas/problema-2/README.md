# Problema 2: Financiero-Logico

## Enunciado y propósito

Al comprar un equipo informático, el costo final depende de políticas fiscales y de esquemas de subsidio educativo. Este programa de consola determina automáticamente el porcentaje de impuesto (o la exención) que corresponde a un comprador, y con él calcula el impuesto y el total a pagar.

La decisión se basa en dos proposiciones lógicas:

- **p:** el comprador es estudiante acreditado (1 = verdadero, 0 = falso).
- **q:** el equipo adquirido es de catálogo educativo (1 = verdadero, 0 = falso).

## Reglas fiscales

| Regla | Condición | Expresión lógica | Tasa |
|---|---|---|---|
| 1. Exención total | Estudiante **y** equipo educativo | p ∧ q | 0 % |
| 2. Impuesto subvencionado | Se cumple exactamente una condición | p ⊕ q | 8 % |
| 3. Impuesto general | No es estudiante **y** el equipo no es educativo | ¬p ∧ ¬q | 16 % |

### Tabla de verdad

| p | q | p ∧ q | p ⊕ q | ¬p ∧ ¬q | Tasa |
|---|---|---|---|---|---|
| 1 | 1 | V | F | F | 0 % |
| 1 | 0 | F | V | F | 8 % |
| 0 | 1 | F | V | F | 8 % |
| 0 | 0 | F | F | V | 16 % |

En cada fila solo una de las tres columnas lógicas es verdadera, por lo que las reglas cubren todos los casos sin traslaparse.

## Entradas y salidas

**Entradas** (en este orden):

| Dato | Tipo en Java | Valores válidos |
|---|---|---|
| Precio del equipo | `double` | Número real mayor o igual a 0 |
| p (estudiante acreditado) | `int` | Solo 1 o 0 |
| q (catálogo educativo) | `int` | Solo 1 o 0 |

**Salidas:**

- Impuesto aplicable (porcentaje).
- Impuesto a pagar.
- Total a pagar.
- Un mensaje de error si algún dato no es válido.

## Procedimiento de solución

1. Leer el precio, p y q.
2. Si el precio es negativo, mostrar error y terminar.
3. Si p o q no valen 0 o 1, mostrar error y terminar.
4. Convertir p y q a valores booleanos.
5. Determinar la tasa:
   - si p y q son verdaderos, la tasa es 0 %;
   - si solo uno es verdadero, la tasa es 8 %;
   - en cualquier otro caso, la tasa es 16 %.
6. Calcular: `impuesto = precio * tasa / 100` y `total = precio + impuesto`.
7. Mostrar tasa, impuesto y total.

### Pseudocódigo

```
INICIO
  LEER precio, p, q
  SI precio < 0 ENTONCES
    MOSTRAR "Error: el precio no puede ser negativo."
  SINO SI p no es 0 ni 1, o q no es 0 ni 1 ENTONCES
    MOSTRAR "Error: escribe solo 1 o 0."
  SINO
    SI p = 1 Y q = 1 ENTONCES tasa = 0
    SINO SI solo uno es 1 ENTONCES tasa = 8
    SINO tasa = 16
    impuesto = precio * tasa / 100
    total = precio + impuesto
    MOSTRAR tasa, impuesto, total
  FIN SI
FIN
```

## Explicación del programa

- **`Scanner`:** lee los datos que el usuario escribe en la terminal.
- **`double precio`:** guarda el precio y admite decimales.
- **`int p` y `int q`:** guardan las proposiciones como 1 o 0.
- **Validaciones:** dos `if` al inicio rechazan precios negativos y valores de p y q distintos de 0 y 1.
- **`boolean esEstudiante` y `boolean esEducativo`:** convierten los enteros en valores lógicos para aplicar las reglas.
- **`&&`:** representa la conjunción p ∧ q (regla 1).
- **`^`:** aplicado a booleanos representa la disyunción exclusiva p ⊕ q (regla 2).
- **`else`:** cubre el caso restante, ¬p ∧ ¬q (regla 3).
- **Cálculo final:** el impuesto es el precio por el porcentaje entre 100, y el total es precio más impuesto.

## Cómo compilar y ejecutar

Requiere tener instalado el JDK de Java. Desde la raíz del repositorio:

```
cd problemas/problema-2/src
javac Problema2.java
java Problema2
```

El programa pide los datos en este orden: precio, p y q.

### Ejemplo explicado

Un estudiante acreditado compra un equipo de 1,000,000 que no es de catálogo educativo.

```
Precio del equipo: 1000000
Comprador estudiante acreditado (1 = si, 0 = no): 1
Equipo de catalogo educativo (1 = si, 0 = no): 0
Impuesto aplicable: 8%
Impuesto a pagar: 80000.0
Total a pagar: 1080000.0
```

Se cumple solo una condición (p verdadero, q falso), por lo que aplica la regla 2 con tasa de 8 %. El impuesto es 1,000,000 × 8 / 100 = 80,000 y el total es 1,080,000.

## Limitaciones

- Si se escribe una letra o se usa coma como separador decimal, Java lanza `InputMismatchException` y el programa se detiene.
- El programa calcula una sola vez por ejecución (no se usan ciclos en este semestre).
- `double` guarda unas 15 a 16 cifras significativas, por lo que con cantidades muy grandes se pierde exactitud.
- Java muestra números de diez millones o más en notación científica (por ejemplo `1.0E7`).

## Pruebas

Los diez casos de prueba, con su cálculo manual y la comparación de resultados, están en [pruebas/casos-prueba.md](pruebas/casos-prueba.md).