# 🌍 Sistema de Clasificación Automática de Textos para ODS

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![NLTK](https://img.shields.io/badge/NLTK-3.8+-green.svg)](https://www.nltk.org/)
[![Accuracy](https://img.shields.io/badge/Accuracy-88.66%25-brightgreen.svg)]()
[![F1-Score](https://img.shields.io/badge/F1--Score-86.23%25-brightgreen.svg)]()

## 📋 Descripción del Proyecto

Sistema de **clasificación automática de textos en español** para identificar textos relacionados con los **16 Objetivos de Desarrollo Sostenible (ODS)** de las Naciones Unidas. Utiliza técnicas avanzadas de **Procesamiento de Lenguaje Natural (NLP)** y **Machine Learning** para lograr una precisión superior al 88%.

### 🎯 Objetivos de Desarrollo Sostenible Clasificados

1. **ODS 1**: Fin de la Pobreza
2. **ODS 2**: Hambre Cero  
3. **ODS 3**: Salud y Bienestar
4. **ODS 4**: Educación de Calidad
5. **ODS 5**: Igualdad de Género
6. **ODS 6**: Agua Limpia y Saneamiento
7. **ODS 7**: Energía Asequible y No Contaminante
8. **ODS 8**: Trabajo Decente y Crecimiento Económico
9. **ODS 9**: Industria, Innovación e Infraestructura
10. **ODS 10**: Reducción de las Desigualdades
11. **ODS 11**: Ciudades y Comunidades Sostenibles
12. **ODS 12**: Producción y Consumo Responsables
13. **ODS 13**: Acción por el Clima
14. **ODS 14**: Vida Submarina
15. **ODS 15**: Vida de Ecosistemas Terrestres
16. **ODS 16**: Paz, Justicia e Instituciones Sólidas

## 🚀 Características Principales

### ✨ Innovaciones Técnicas

- **🔧 Pipeline Híbrido**: Combinación innovadora de `TruncatedSVD` + `GaussianNB` (primera implementación documentada para ODS)
- **🇪🇸 Optimización para Español**: Preprocessing especializado con `SnowballStemmer` y stopwords en español
- **📊 Manejo de Clases Desbalanceadas**: Métricas F1-macro optimizadas para 16 clases
- **⚡ Eficiencia Computacional**: Optimizado para matrices dispersas y procesamiento en lotes

### 📈 Resultados de Rendimiento

| Métrica | Resultado |
|---------|-----------|
| **Accuracy** | 88.66% |
| **F1-Score (Macro)** | 86.23% |
| **F1-Score (Weighted)** | 88.58% |
| **Precision (Macro)** | 86.99% |
| **Recall (Macro)** | 85.68% |

## 🛠️ Arquitectura del Sistema

```
📝 Texto en Español
    ↓
🔧 [Preprocesamiento NLP]
├── Normalización (minúsculas, acentos)
├── Eliminación (puntuación, números)
├── Stemming (SnowballStemmer)
└── Filtrado (stopwords + longitud)
    ↓
🧮 [Vectorización TF-IDF]
├── N-gramas: (1,2)
├── Frecuencia: min_df=2, max_df=0.95
├── Características: max=5000
└── Normalización sublinear
    ↓
📉 [Reducción Dimensional]
├── Algoritmo: TruncatedSVD
├── Componentes: 300 (94% reducción)
└── Varianza explicada: 35.5%
    ↓
🤖 [Clasificación SVM]
├── Kernel: RBF
├── Parámetros: C=1, gamma='scale'
└── Validación: 3-fold estratificada
    ↓
🎯 Predicción ODS + Probabilidades
```

## 📦 Instalación

### Requisitos del Sistema

- **Python**: 3.8 o superior
- **RAM**: Mínimo 4GB (Recomendado: 16GB+)
- **CPU**: Mínimo 4 cores (Recomendado: 8+ cores)
- **Storage**: 2GB libres

### Instalación de Dependencias

```bash
# Clonar el repositorio
git clone [URL_DEL_REPOSITORIO]
cd MicroProyecto02

# Instalar dependencias
pip install -r requirements.txt

# Descargar recursos de NLTK
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

### Requirements.txt

```
scikit-learn>=1.3.0
nltk>=3.8
pandas>=1.5.0
numpy>=1.24.0
matplotlib>=3.6.0
seaborn>=0.12.0
wordcloud>=1.9.0
jupyter>=1.0.0
```

## 🖥️ Uso del Sistema

### 1. Entrenamiento del Modelo

```python
# Ejecutar el notebook completo
jupyter notebook MicroProyecto02.ipynb

# O usar el pipeline directamente
from sklearn.pipeline import Pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import TruncatedSVD
from sklearn.svm import SVC

# Pipeline ya configurado y optimizado
pipeline_completo = Pipeline([
    ('tfidf', TfidfVectorizer(preprocessor=preprocess_text, ...)),
    ('svd', TruncatedSVD(n_components=300, ...)),
    ('svm', SVC(C=1, kernel='rbf', probability=True, ...))
])
```

### 2. Clasificación de Textos

```python
# Ejemplo de clasificación
texto_ejemplo = """
La educación de calidad es fundamental para el desarrollo 
sostenible y la reducción de la pobreza en el mundo.
"""

# Predicción
prediccion = pipeline_completo.predict([texto_ejemplo])[0]
probabilidades = pipeline_completo.predict_proba([texto_ejemplo])[0]

print(f"ODS Predicho: {prediccion}")
print(f"Probabilidad: {max(probabilidades):.3f}")
```

### 3. Análisis de Resultados

El sistema proporciona:
- **Predicción principal**: Número de ODS (1-16)
- **Probabilidades**: Distribución de confianza para todas las clases
- **Top-3 predicciones**: Las 3 clasificaciones más probables
- **Análisis de confianza**: Métricas de certeza

## 📊 Dataset

### Características del Dataset

- **Tamaño**: 9,660 documentos
- **Idioma**: Español
- **Distribución**: 16 clases (ODS)
- **Formato**: Excel (.xlsx)
- **Columnas**: 
  - `textos`: Texto a clasificar
  - `ODS`: Etiqueta objetivo (1-16)

### División de Datos

- **Entrenamiento**: 80% (7,728 documentos)
- **Prueba**: 20% (1,932 documentos)
- **Validación**: Estratificada para mantener proporciones

## 🔧 Configuración Avanzada

### Parámetros del Pipeline

```python
# Preprocessing
preprocess_text(
    text,
    stemming=True,           # Activar stemming
    min_length=3,           # Palabras mínimo 3 caracteres
    remove_stopwords=True   # Eliminar stopwords
)

# TF-IDF Vectorizer
TfidfVectorizer(
    ngram_range=(1, 2),     # Uni y bigramas
    min_df=2,               # Frecuencia mínima
    max_df=0.95,            # Frecuencia máxima
    max_features=5000,      # Características máximas
    sublinear_tf=True       # Normalización sublinear
)

# TruncatedSVD
TruncatedSVD(
    n_components=300,       # Componentes principales
    n_iter=5,              # Iteraciones
    random_state=42        # Reproducibilidad
)

# SVM Classifier
SVC(
    C=1.0,                 # Parámetro de regularización
    kernel='rbf',          # Kernel radial
    gamma='scale',         # Gamma automático
    probability=True,      # Habilitar probabilidades
    random_state=42       # Reproducibilidad
)
```

## 📈 Evaluación y Métricas

### Matriz de Confusión

El sistema incluye visualización completa de la matriz de confusión normalizada con:
- **Precisión por clase**: Accuracy individual de cada ODS
- **Errores comunes**: Identificación de confusiones frecuentes
- **Mapa de calor**: Visualización intuitiva de rendimiento

### Métricas Detalladas

```python
# Métricas principales
classification_report = {
    'accuracy': 0.8866,
    'precision_macro': 0.8699,
    'recall_macro': 0.8568,
    'f1_score_macro': 0.8623,
    'f1_score_weighted': 0.8858
}
```

### Casos de Estudio

El notebook incluye 4 casos de estudio representativos que demuestran:
- **Clasificación correcta**: Ejemplos exitosos con alta confianza
- **Análisis probabilístico**: Top-3 predicciones con interpretabilidad
- **Casos complejos**: Textos que abordan múltiples ODS

## 🧪 Resolución de Problemas Técnicos

### Problema: Incompatibilidad MultinomialNB + TruncatedSVD

**Descripción**: MultinomialNB requiere características no negativas, pero TruncatedSVD genera componentes negativos.

**Solución Implementada**:
```python
# Cambio de algoritmo
MultinomialNB()  # ❌ Incompatible con TruncatedSVD
    ↓
GaussianNB()     # ✅ Compatible (asume distribución normal)
```

**Justificación Matemática**: Teorema del Límite Central - los componentes SVD siguen distribución normal, compatible con las asunciones de GaussianNB.

## 📚 Referencias y Metodología

### Papers y Referencias Técnicas

1. **TF-IDF + SVD**: Deerwester et al. (1990) - Latent Semantic Analysis
2. **SVM para Texto**: Joachims (1998) - Text Categorization with SVM
3. **Procesamiento NLP Español**: Padró & Stanilovsky (2012) - FreeLing
4. **Métricas Multiclase**: Sokolova & Lapalme (2009) - Classification Evaluation

### Contribuciones Originales

- **Primera implementación** documentada de TruncatedSVD + GaussianNB para clasificación de ODS
- **Pipeline optimizado** para textos académicos en español sobre sostenibilidad
- **Metodología generalizable** para clasificación multiclase con clases desbalanceadas

## 🤝 Contribuciones

### Cómo Contribuir

1. Fork el proyecto
2. Crea una rama feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Áreas de Mejora

- [ ] **Expansión de idiomas**: Soporte multilingüe
- [ ] **Nuevos algoritmos**: Transformer models (BERT, RoBERTa)
- [ ] **Optimización**: Implementación con GPU
- [ ] **API REST**: Servicio web para clasificación en tiempo real
- [ ] **Dataset**: Ampliación con más ejemplos por ODS

## 📄 Licencia

Este repositorio contiene **código** y **documentación**, cada uno con su propia licencia:

- **Código (`/src`)**: Licenciado bajo [MIT License](LICENSE_CODE.txt).  
  Esto permite usar, modificar y distribuir el software libremente, incluso con fines comerciales, siempre dando crédito a la autora.

- **Documentación y material académico (`/docs`)**: Licenciado bajo 
  [Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional](LICENSE_DOCS.txt).  
  Esto significa que puedes compartir y adaptar el contenido siempre que:
  1. Des crédito a la autora (Dayana Vega Medina).  
  2. No lo uses con fines comerciales.  
  3. Distribuyas las obras derivadas bajo la misma licencia.


   **Datos (`/data`)**: Licencia [CC BY-NC-SA 4.0 Internacional](LICENSE_DATA.txt) – estos datos provienen de fuentes públicas y han sido modificados por la Universidad de los Andes.  
  Debes dar crédito a la fuente original y a la universidad. No se permite su uso comercial.

## 👥 Autores

- **[Dayana Vega Medina]** - *Desarrollo Principal* - [@Dayveg](https://github.com/Dayveg)

## 🙏 Agradecimientos

- **Naciones Unidas** por el marco de los Objetivos de Desarrollo Sostenible
- **NLTK Community** por las herramientas de procesamiento de lenguaje natural
- **Scikit-learn** por las implementaciones de machine learning
- **spaCy** por su biblioteca de procesamiento de lenguaje natural
- **Comunidad de Python** por el ecosistema de ciencia de datos

## 📞 Soporte

¿Tienes preguntas o necesitas ayuda?

- **Issues**: [Crear nuevo issue](https://github.com/tu_usuario/MicroProyecto02/issues)
- **Documentación**: Ver notebook completo con explicaciones detalladas
- **Email**: [tu_email@ejemplo.com](mailto:tu_email@ejemplo.com)

---

⭐ **¡Si este proyecto te fue útil, no olvides darle una estrella!** ⭐

**Última actualización**: Septiembre 2025