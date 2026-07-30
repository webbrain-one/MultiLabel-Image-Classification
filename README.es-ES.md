

# Clasificación de imágenes multi-etiqueta.



## Preprocesamiento de datos

En este proyecto utilizaré un conjunto de datos de pósters de películas para la clasificación de imágenes multi-etiqueta mediante la adopción de redes neuronales profundas. El conjunto de datos se proporciona en dos carpetas: en una tenemos los pósters de películas y en la otra los metadatos de cada póster. Los metadatos del póster contienen Id (correspondiente al póster de la película) y otros atributos, incluido el campo Genres.

Para etiquetar los pósters de películas, debemos utilizar el ID en el archivo de metadatos y cargar el póster correspondiente en un dataframe de pandas. De esta manera, nos aseguraremos de que las etiquetas de los pósters correspondientes coincidan con los metadatos. Esto se debe a que la secuencia de los metadatos y la secuencia de los pósters de películas no son iguales.


## Propiedades de los datos

Contamos con 8052 pósters de películas, con Id como nombre de las imágenes. Disponemos de metadatos para 7255 pósters de películas. Esto significa que no podremos utilizar todos los pósters. Para este proyecto podremos usar 7255 pósters junto con sus metadatos. Los metadatos tienen 27 columnas. Por motivos computacionales, no utilizaremos los 7255 pósters, sino que usaremos los primeros 3000 pósters.

## Entrenamiento y validación

Entrenar con 2400 muestras, validar con 600 muestras. 

## Pruebas

Utilizando un póster de película aleatorio (después del preprocesamiento) y prediciendo las diez etiquetas principales con el modelo entrenado.


Predicción del modelo a continuación:
```
Comedy (0.728)
Drama (0.504)
Romance (0.29)
Adventure (0.106)
Crime (0.105)
Family (0.0754)
Action (0.0734)
Fantasy (0.0488)
Music (0.0404)
Thriller (0.0301)
```




---

## TODO
* [ ] Añadir gráficos de precisión y pérdida para el entrenamiento y la validación
* [ ] Descripción detallada de la función de pérdida y la función de activación de la última capa
* [ ] Experimentar con la arquitectura de la red
* [ ] Aumentar las muestras de entrenamiento y las épocas (publicar los resultados)

---

Conjunto de datos: https://www.cs.ccu.edu.tw/~wtchu/projects/MoviePoster/



Referencias:
-  "Python for Microscopists": https://github.com/bnsreenu/python_for_microscopists/blob/master/142-multi_label_classification.py
- Wei-Ta Chu y Hung-Jui Guo, “Clasificación de géneros cinematográficos basada en imágenes de pósteres con redes neuronales profundas”, Actas del Taller Internacional sobre Comprensión Multimodal de Atributos Sociales, Afectivos y Subjetivos, pp. 39-45, 2017. (en conjunto con ACM Multimedia 2017)
