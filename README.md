# Deteccion-de-voz-clonada-con-python
Este proyecto consistió en analizar una serie de audios realizados por personas reales y clonados y usar modelos de la libreria `scikit learn` para detectar cual es el real y cual el clonado

## 🎥 Demostración y Resultados
En primer lugar se analizaron algunas caracteristicas de los audios, como caracteristicas temporales(RMS, curtosis, entropia de energia), de envolvente temporal, en el dominio espectral, etc, obtuviendose los siguientes grupos de graficas:
<img width="1970" height="1632" alt="Image" src="https://github.com/user-attachments/assets/c19dcd5c-0b05-4ac5-a255-d94f85a6bdde" />
<img width="1980" height="1632" alt="Image" src="https://github.com/user-attachments/assets/5b6b775a-d45c-4fb3-8f60-bfb59ea5c9f3" />
<img width="1980" height="1632" alt="Image" src="https://github.com/user-attachments/assets/a4e42654-aaff-4add-838f-76fff9068994" />
<img width="1316" height="1166" alt="Image" src="https://github.com/user-attachments/assets/e5144661-292e-4d64-9edd-bda515b08008" />

Luego se probaron 5 modelos para determinar cual es el audio real y el clonado obteniendo las siguientes graficas comparando los modelos base, con estandarizacion y añadiendole PCA
<img width="1589" height="495" alt="Image" src="https://github.com/user-attachments/assets/3fb51d81-6328-4941-afe0-94512c6335df" />

Finalmente se optimizo el modelo con mejores resultados y se obtuvo la siguiente matriz de confusion
<img width="451" height="479" alt="Image" src="https://github.com/user-attachments/assets/f1706276-9482-4cd4-a56c-d164bc6ceedb" />
