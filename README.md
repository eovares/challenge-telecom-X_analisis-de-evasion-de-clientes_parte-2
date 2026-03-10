# TelecomX LATAM - Analisis de Evasion de Clientes - Parte 2

## Proposito

Este proyecto desarrolla modelos de machine learning para predecir que clientes de Telecom X tienen mayor probabilidad de cancelar sus servicios (churn). Se construye a partir del dataset tratado en la Parte 1 del desafio.

## Estructura del Proyecto

```
├── TelecomX_LATAM_Parte2.ipynb   # Notebook principal con todo el analisis
├── datos_tratados.csv             # Dataset limpio de la Parte 1
└── README.md                      # Este archivo
```

## Flujo del Analisis

1. Preparacion de datos: eliminacion de ID, encoding categorico, verificacion de proporciones
2. Balanceo de clases: SMOTE manual para igualar clases (73%/26% -> 50%/50%)
3. Normalizacion: StandardScaler para Regresion Logistica
4. Analisis de correlacion: matriz de correlacion y boxplots dirigidos
5. Modelado: Regresion Logistica y Random Forest
6. Evaluacion: accuracy, precision, recall, F1, matrices de confusion
7. Interpretacion: importancia de variables y conclusion estrategica

## Resultados

| Modelo               | Exactitud | F1-Score |
|----------------------|-----------|----------|
| Regresion Logistica  | ~76%      | ~0.77    |
| Random Forest        | ~86%      | ~0.85    |

Random Forest fue el mejor modelo.

## Factores Clave de Cancelacion

- Contratos mes a mes
- Pocos meses de permanencia
- Pago con cheque electronico
- Servicio de fibra optica
- Cargos mensuales elevados

## Como Ejecutar

### Requisitos

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

### Instalacion

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Ejecucion

```bash
jupyter notebook TelecomX_LATAM_Parte2.ipynb
```

Ejecutar todas las celdas en orden (`Kernel > Restart & Run All`).

## Notas

- El archivo `datos_tratados.csv` debe estar en el mismo directorio que el notebook.
- El balanceo SMOTE esta implementado de forma nativa sin dependencias externas.
- La normalizacion se aplica solo al modelo de Regresion Logistica.
