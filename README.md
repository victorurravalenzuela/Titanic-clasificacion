# Predicción de supervivencia en el Titanic

Proyecto de clasificación para predecir si un pasajero sobrevivió al hundimiento del Titanic, a partir de sus características (clase, sexo, edad, tarifa, entre otras).

## Resultado principal

El mejor modelo es **Random Forest**, con un **accuracy de 84,4%** en validación cruzada estratificada de 5 particiones.

| Modelo | Accuracy (validación cruzada) |
|---|---|
| Random Forest | 0,844 |
| Decision Tree | 0,837 |
| Logistic Regression | 0,807 |
| KNN | 0,765 |

## Hallazgos

- **Sexo y clase** fueron los factores más determinantes: el 74% de las mujeres sobrevivió, frente al 19% de los hombres.
- Las variables más importantes del modelo fueron la tarifa, la edad, el sexo y el título "Mr", extraído del nombre del pasajero.
- **Escalar las variables** mejoró SVC y KNN de 0,68–0,72 a 0,81, pero los modelos de árboles siguieron siendo superiores.
- El modelo identifica al 91% de quienes no sobrevivieron, pero solo al 74% de quienes sí sobrevivieron.

## Proceso

1. **Análisis exploratorio:** relación de cada variable con la supervivencia.
2. **Ingeniería de variables:** extracción del título desde el nombre, creación de `FamilySize` e `IsAlone`, imputación de valores faltantes.
3. **Modelación:** comparación de 9 algoritmos con validación cruzada, análisis del efecto del escalado y ajuste de hiperparámetros con `GridSearchCV`.
4. **Evaluación:** análisis de errores con matriz de confusión e importancia de variables.

## Una lección del proyecto

La primera versión evaluaba los modelos contra `gender_submission.csv`, un archivo de ejemplo de Kaggle que no contiene los resultados reales. Eso inflaba el accuracy hasta un 92%. Al detectarlo, la evaluación se cambió a validación cruzada sobre los datos de entrenamiento, lo que entrega el desempeño real del modelo.

## Estructura del proyecto

```
├── data/
│   ├── train_titanic.csv
│   └── test_titanic.csv
├── notebooks/
│   └── titanic.ipynb
├── outputs/
│   └── submission.csv
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

```bash
git clone https://github.com/victorurravalenzuela/Titanic-clasificacion.git
cd Titanic-clasificacion
python -m venv .venv
.venv\Scripts\activate        # En Linux o Mac: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/titanic.ipynb
```

Probado con Python 3.13.

## Datos

Competencia [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) de Kaggle.

## Autor

Víctor Urra Valenzuela

