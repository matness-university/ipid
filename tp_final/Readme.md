# Trabajo final - Segmentación y conteo de núcleos

Trabajo final (Tema 5) de Introducción al Procesamiento Digital de Imágenes
(Grupo 8: Eduardo Matías Luna y Nahuel Chuichui).

Pipeline híbrido para contar núcleos en imágenes de fluorescencia del dataset BBBC039
(Ljosa, Sokolnicki y Carpenter, 2012): estiramiento lineal a trozos y filtro de mediana,
U-Net con encoder ResNet-34 (BCE + Dice), y transformada de distancia + Watershed para
separar los núcleos pegados. Se compara con una línea base sin red (Otsu + morfología + Watershed).

Resultados en test (50 imágenes): U-Net IoU = 0,945, Dice = 0,972 y MAE del conteo = 5,6 núcleos
por imagen; línea base IoU = 0,903 y MAE = 6,5.

## Archivos

-   `tpf_nucleos.ipynb`: notebook para Google Colab, ya ejecutado.
-   `Informe TPF - Grupo 8.pdf`: informe técnico.
-   `Diapositivas TP final - Núcleos.pptx`: presentación.

En la sección *Releases* del repositorio ([tp_final](https://github.com/matness-university/ipid/releases/tag/tp_final)) están:

-   `tpf_modelos.zip`: los dos modelos entrenados y sus curvas (no entran en el repositorio: GitHub no acepta archivos de más de 100 MB).
-   `bbbc039.zip`: el dataset.

## Cómo correrlo

Abrir `tpf_nucleos.ipynb` en Google Colab con GPU (*Entorno de ejecución → T4 GPU*) y *Ejecutar todo*.

-   Si se sube `tpf_modelos.zip` a `/content` (o se deja en el Drive), el notebook no re-entrena y reproduce los números del informe.
-   Sin `tpf_modelos.zip`, entrena los dos modelos desde cero y los números de la U-Net pueden variar levemente.
-   Sin `bbbc039.zip`, descarga el dataset de la página del Broad Institute.
