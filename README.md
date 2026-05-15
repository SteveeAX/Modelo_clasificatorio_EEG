# Modelo clasificatorio EEG

Proyecto de procesamiento y clasificacion de senales EEG usando el conjunto CHB-MIT.

## Libretas

1. `01_filtrado_eeg_chbmit.ipynb`  
   Analisis y filtrado de senales EEG CHB-MIT. Incluye revision espectral, seleccion de canales, aplicacion de filtros y validacion de senales filtradas.

2. `02_pipeline_modelos_clasicos_v3.ipynb`  
   Construccion del dataset `v3`, extraccion de caracteristicas y entrenamiento de modelos clasicos con validacion intrasujeto.

3. `03_clasificacion_lstm_preictal_interictal.ipynb`  
   Clasificacion preictal vs interictal mediante redes LSTM y analisis por bandas clinicas.

## Datos

Los archivos originales CHB-MIT, archivos filtrados y arreglos generados no se incluyen en el repositorio por tamano. Las libretas esperan carpetas o archivos locales como `chbmit_data/`, `chbmit_filtered/`, `salidas_modelos_v3/` y algunos `.npy` generados durante el pipeline.

## Dependencias principales

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- MNE
- scikit-learn
- TensorFlow/Keras
