# 🚀 Clasificación Multiclase con Redes Neuronales (Statlog Shuttle)

**Autores:** Jaime Sánchez Fernández & Alejandro Martín  
**Año:** 2025  
**Asignatura:** Redes Neuronales y Aprendizaje Profundo  

---

## 🎯 Objetivo
El propósito de este proyecto es **clasificar el estado del sistema de control del transbordador espacial Shuttle** en **7 clases posibles**, utilizando técnicas de preprocesamiento y un modelo de red neuronal multicapa (**MLPClassifier**) implementado en Python.

---

## 🧰 Tecnologías y librerías
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn (StandardScaler, LabelEncoder, MLPClassifier, StratifiedKFold)

---

## ⚙️ Flujo del proyecto

1. **Exploración de datos (EDA)**  
   - Revisión de la distribución de clases y detección de desequilibrios.  
   - Limpieza de datos (valores nulos, duplicados, tipos).

2. **Preprocesamiento**  
   - Eliminación de clases con muy pocas observaciones.  
   - Balanceo manual de las clases **1, 4 y 5** para igualar el número de muestras.  
   - Normalización de las variables mediante Z-score.  
   - Codificación de etiquetas (LabelEncoder).  

3. **Entrenamiento del modelo**  
   - Arquitectura: **Multilayer Perceptron (MLPClassifier)**.  
   - Validación cruzada estratificada con 5 particiones.  
   - Entrenamiento final sobre el conjunto balanceado.  

4. **Evaluación del modelo**  
   - Métricas: Accuracy, Precision, Recall, F1-score.  
   - Matriz de confusión.  
   - Análisis del rendimiento por clase.  

---

## 📊 Resultados principales
- **Accuracy global:** 99.99 %  
- **Precision / Recall / F1-score:** superiores al 99.9 % en todas las clases.  
- **Matriz de confusión:** errores mínimos.  

📈 El modelo muestra una clasificación prácticamente perfecta gracias al preprocesamiento y balanceo manual aplicado.

---

## 📁 Archivos del repositorio
| Archivo | Descripción |
|----------|--------------|
| `shuttle_project.ipynb` | Notebook con todo el código del proyecto |
| `shuttle_balanceado.csv` | Dataset balanceado utilizado |
| `shuttle_report.pdf` | Informe en PDF con memoria del proyecto |
| `images/` | (opcional) Carpeta con las visualizaciones del proyecto |

---

## 🧪 Cómo ejecutar
1. Clonar este repositorio:  
   ```bash
   git clone https://github.com/JaimeSanchezFernandez/Shuttle_Classification_MLP.git

2. Instalar las librerías necesarias:
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter

3. Abrir el notebook en Jupyter o Google Colab:
   jupyter notebook shuttle_project.ipynb
  
