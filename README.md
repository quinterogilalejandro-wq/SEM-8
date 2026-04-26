# SEM-8
Implementación de un Modelo Popular de CNN en TensorFlow + Keras
1. Dataset Usado
Se utiliza el dataset CIFAR-10, un estándar en el aprendizaje profundo que consiste en:
60,000 imágenes a color de 32x32 píxeles.
10 clases distintas: avión, automóvil, pájaro, gato, venado, perro, rana, caballo, barco y camión.
División: 50,000 imágenes para entrenamiento y 10,000 para evaluación (test).

2. Arquitectura del Modelo
La arquitectura sigue un diseño de extracción de características seguido de clasificación:
Capas Convolucionales (Conv2D)
Capas de Reducción (MaxPooling2D)
Capas Densas (Fully Connected)

3. Comparación Realizada
Se analizó el comportamiento del modelo en dos escenarios principales:
Entrenamiento vs. Validación: Evaluación de la brecha entre la precisión en datos conocidos y datos nuevos para detectar overfitting.
Modelo Base vs. Optimizado: Comparación de una red sencilla frente a una con técnicas de regularización y aumento de datos.

4. Resultado Principal
Precisión (Accuracy): El modelo base alcanza aproximadamente un 70% de precisión en el conjunto de prueba. Con optimizaciones (Dropout y más épocas).
Diagnóstico: La matriz de confusión revela que el modelo clasifica con éxito objetos con siluetas únicas (como barcos), pero presenta desafíos en distinguir animales con rasgos similares (perros vs. gatos).
