# Proyecto4-Critico de arte artificial

## Grupo i

- FILIMON ALEXANDRU
- HARGUINDEY RODRIGUEZ GERARDO

## Sobre el Dataset: _Best Artworks of All Time_

### 1. Fuente original y estructura

El conjunto de datos proviene de la colección **Best Artworks of All Time** (disponible en [Kaggle](https://www.kaggle.com/datasets/ikarus777/best-artworks-of-all-time)), que reúne originalmente **50 pintores** reconocidos de la historia del arte occidental y más de **8.000 reproducciones** digitalizadas en formato `.jpg`, acompañadas del fichero de metadatos `artists.csv` con información biográfica, nacionalidad, movimiento artístico (`genre`) y número de obras por autor.

### 2. Criterios de selección, filtrado y congelación (`freezed_artists.csv`)

Para garantizar la reproducibilidad experimental, evitar el fuerte desbalanceo del catálogo original (donde autores como _Vincent van Gogh_ alcanzan 877 obras frente a otros con apenas 24) se construyó un subconjunto congelado (`freezed_artists.csv`, indexado de forma determinista por `row_id` en `0..4980`) aplicando tres reglas:

1. **Selección de los 10 movimientos artísticos principales:** Se conservaron los 10 movimientos con mayor volumen de obras en el dataset, cubriendo la evolución cronológica desde el Renacimiento hasta las vanguardias del siglo XX: _Northern Renaissance_, _High Renaissance_, _Baroque_, _Impressionism_, _Symbolism_, _Post-Impressionism_, _Primitivism_, _Expressionism_, _Cubism_ y _Surrealism_.
2. **Filtrado de artistas (`37 pintores`):** Se mantuvieron los **37 artistas** asociados exclusivamente a ese conjunto de movimientos (descartando los 13 pintores pertenecientes a corrientes minoritarias), distinguiendo entre:
   - **30 artistas monolabel** (un único movimiento asignado en `genre_top10`, los movimientos excluidos se han eliminado tambien de la lista de etiquetas de cada pintor).
   - **7 artistas multilabel** (dos movimientos simultáneos en `genre_top10`: _Camille Pissarro_, _Edvard Munch_, _Frida Kahlo_, _Henri Matisse_, _Paul Gauguin_, _Paul Klee_ y _Rene Magritte_).
3. **Acotación a un máximo de 200 obras por artista:** Para equilibrar la representación entre pintores sin perder diversidad interna, se limitó el número de cuadros a un tope de **200 imágenes por autor** eliminando primero los duplicados mediante un analisis dhash y un posterior muestreo aleatorio con semilla fija (`seed = 42`).

### 3. Resumen cuantitativo del subconjunto final

| Magnitud                                              | Valor en el subconjunto congelado                                                               |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| **Total de imágenes (`N`)**                           | **4.981 obras** (tras verificar integridad y dimensiones válidas)                               |
| **Número de artistas**                                | **37 pintores** (30 monolabel + 7 multilabel)                                                   |
| **Movimientos artísticos**                            | **10 movimientos** (`genre_top10`)                                                              |
| **Obras por artista (Mín. / Mediana / Media / Máx.)** | **42** / **128,0** / **134,6** / **200** (tope)                                                 |
| **Resoluciones disponibles en el paquete**            | Originales sin reescalar                                                                        |
| **Resoluciones utilizadas**                           | 224 proporcional (LAB, colores dominantes); 448 proporcional (LBP,GLCM); 224x224 (CLIP, RESNET) |

### 4. Particularidad clave del etiquetado

En `artists.csv`, el movimiento artístico está asignado **a nivel de pintor y no de obra individual**. En consecuencia, todas las piezas de un mismo autor heredan su misma etiqueta de movimiento (`genre_top10`), incluso cuando un pintor atravesó distintas etapas estilísticas (por ejemplo, paisajes de corte impresionista pintados por _Gustav Klimt_, catalogado globalmente como _Symbolism_).

Este fenómeno constituye una hipótesis central para analizar las confusiones en la anotación _zero-shot_ y las distancias en el espacio vectorial.

### 5. Enlaces

[Dataset OneDrive](https://upm365-my.sharepoint.com/:u:/g/personal/a_filimon_alumnos_upm_es/IQByRl-bLFfVR5uxTJch8r7jAcSHz7cadmMRjRxPq67QjFI?e=Zcs5jM)

[Video OneDrive](https://upm365-my.sharepoint.com/:v:/g/personal/a_filimon_alumnos_upm_es/IQCqkhM73LnNR4LqkvuwZsc7AbmF6nLpQzjzBndWynwI1mY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=RK1an7)

### 6. Boton Collab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alejandroFili/Proyecto4-CriticoArte/blob/main/Proyecto_4_Entrega.ipynb)

### A:Extraccion de caracteristicas

#### Tabla descriptores individuales

| Descriptor             | Dims | 1-NN Acc | P@5    | Hit@5  | MRR    | Cos Margin | Silhouette | Eval (s) |
| ---------------------- | ---- | -------- | ------ | ------ | ------ | ---------- | ---------- | -------- |
| CLIP ViT-B/32          | 512  | 0.7322   | 0.6368 | 0.8974 | 0.8057 | 0.1079     | 0.0093     | 2.73     |
| ResNet50 (ImageNet V2) | 2048 | 0.5736   | 0.4667 | 0.8095 | 0.6790 | 0.1061     | -0.0316    | 3.24     |
| LBP (Textura)          | 54   | 0.2865   | 0.2261 | 0.5621 | 0.4150 | 0.2195     | -0.2884    | 2.56     |
| X_lab_hist_1d          | 96   | 0.2471   | 0.2112 | 0.5220 | 0.3757 | 0.1699     | -0.1562    | 3.39     |
| X_lab_hist_3d          | 512  | 0.2261   | 0.1903 | 0.4907 | 0.3543 | 0.1300     | -0.1210    | 3.21     |
| GLCM (Textura)         | 36   | 0.2004   | 0.1645 | 0.4694 | 0.3288 | 0.2075     | -0.2982    | 2.52     |
| X_dom_colors           | 20   | 0.1841   | 0.1558 | 0.4445 | 0.3123 | 0.1324     | -0.1484    | 2.51     |

#### Tabla descriptores combinados

| Descriptor                                                 | Dims | 1-NN Acc | P@5    | Hit@5  | MRR    | Cos Margin | Silhouette | Eval (s) |
| ---------------------------------------------------------- | ---- | -------- | ------ | ------ | ------ | ---------- | ---------- | -------- |
| Fusión Óptima (clip=0.75, resnet=0.20, lab1d=0.05)         | 2656 | 0.7633   | 0.6621 | 0.9070 | 0.8279 | 0.1107     | 0.0131     | 4.59     |
| Fusión Deep (clip=0.80, resnet=0.20)                       | 2560 | 0.7549   | 0.6587 | 0.9048 | 0.8229 | 0.1076     | 0.0102     | 3.32     |
| Fusión Fija (clip=0.65, resnet=0.25, lbp=0.05, lab1d=0.05) | 2710 | 0.7527   | 0.6538 | 0.9058 | 0.8211 | 0.1162     | 0.0107     | 3.33     |
| CLIP ViT-B/32                                              | 512  | 0.7322   | 0.6368 | 0.8974 | 0.8057 | 0.1079     | 0.0093     | 2.73     |
| ResNet50 (ImageNet V2)                                     | 2048 | 0.5736   | 0.4667 | 0.8095 | 0.6790 | 0.1061     | -0.0316    | 3.24     |
| LBP (Textura)                                              | 54   | 0.2865   | 0.2261 | 0.5621 | 0.4150 | 0.2195     | -0.2884    | 2.56     |
| X_lab_hist_1d                                              | 96   | 0.2471   | 0.2112 | 0.5220 | 0.3757 | 0.1699     | -0.1562    | 3.39     |
| X_lab_hist_3d                                              | 512  | 0.2261   | 0.1903 | 0.4907 | 0.3543 | 0.1300     | -0.1210    | 3.21     |
| GLCM (Textura)                                             | 36   | 0.2004   | 0.1645 | 0.4694 | 0.3288 | 0.2075     | -0.2982    | 2.52     |
| X_dom_colors                                               | 20   | 0.1841   | 0.1558 | 0.4445 | 0.3123 | 0.1324     | -0.1484    | 2.51     |

![Visualizacion](attachments/1.png)
![Visualizacion](attachments/2.png)

### B. Anotacion

#### Prompts

P1 — Baseline nominal: plantilla directa sugerida en el enunciado (`"a {movement} painting"`).

P2 — Contexto histórico-artístico: sitúa la obra en la historia del arte y el medio pictórico.
`"a fine art oil painting from the {m} art movement in art history"`

P3 — Descriptivo visual por movimiento: traduce cada etiqueta abstracta a rasgos pictóricos observables (pincelada, luz, composición y temática).

`"Northern Renaissance": [
            "a detailed Northern Renaissance oil painting with fine brushwork, realistic textures, and religious or domestic scenes"
        ]`

P4 — Prompt Ensemble de los anteriores

#### Resultados Zero-Shot CLIP por estrategia de prompt

| Estrategia            | Top-1 Multi-Label Acc | Top-2 Multi-Label Hit | Top-1 Monolabel Acc | Balanced Acc (Mono) | Macro-F1 (Mono) |
| :-------------------- | --------------------: | --------------------: | ------------------: | ------------------: | --------------: |
| P4_Ensemble           |                0.4871 |                0.7077 |              0.4885 |              0.4251 |          0.4158 |
| P2_Contexto_Historico |                0.4842 |                0.7077 |              0.4806 |              0.4462 |          0.4251 |
| P3_Visual_Descriptivo |                 0.422 |                0.6567 |              0.4187 |              0.3646 |          0.3684 |
| P1_Baseline           |                0.3172 |                0.4993 |              0.3003 |              0.2873 |          0.2558 |

![Visualizacion](attachments/3.png)

### Classification Report — P4_Ensemble

|                      | precision | recall | f1-score | support |
| :------------------- | :-------- | :----- | -------: | ------: |
| Northern Renaissance | 0.514     | 0.701  |    0.593 |     532 |
| High Renaissance     | 0.470     | 0.110  |    0.178 |     501 |
| Baroque              | 0.718     | 0.721  |    0.719 |     501 |
| Impressionism        | 0.691     | 0.807  |    0.744 |     763 |
| Symbolism            | 0.213     | 0.446  |    0.288 |     287 |
| Post-Impressionism   | 0.365     | 0.289  |    0.323 |     370 |
| Primitivism          | 0.252     | 0.249  |     0.25 |     269 |
| Expressionism        | 0.308     | 0.251  |    0.277 |     279 |
| Cubism               | 0.392     | 0.345  |    0.367 |     200 |
| Surrealism           | 0.567     | 0.332  |    0.419 |     241 |
| accuracy             |           |        |    0.488 |    3943 |
| macro avg            | 0.449     | 0.425  |    0.416 |    3943 |
| weighted avg         | 0.497     | 0.488  |     0.47 |    3943 |

### Top 5 Fallos

![Visualizacion](attachments/4.png)

|     | painter            | file_name                 | width | height | genre_top10        | pred_top1     | prob_top1 | top3_preds                                          |
| --- | ------------------ | ------------------------- | ----- | ------ | ------------------ | ------------- | --------- | --------------------------------------------------- |
| 0   | Georges Seurat     | Georges_Seurat_21.jpg     | 604   | 473    | Post-Impressionism | Impressionism | 0.938161  | Impressionism (93.8%) \| Post-Impressionism (4....  |
| 1   | Gustav Klimt       | Gustav_Klimt_33.jpg       | 1457  | 2048   | Symbolism          | Impressionism | 0.922392  | Impressionism (92.2%) \| Post-Impressionism (4....  |
| 2   | Vasiliy Kandinskiy | Vasiliy_Kandinskiy_16.jpg | 711   | 536    | Expressionism      | Cubism        | 0.921929  | Cubism (92.2%) \| Symbolism (3.0%) \| Primitivis... |
| 3   | Joan Miro          | Joan_Miro_47.jpg          | 700   | 599    | Surrealism         | Primitivism   | 0.909031  | Primitivism (90.9%) \| Surrealism (3.2%) \| Symb... |
| 4   | Salvador Dali      | Salvador_Dali_129.jpg     | 622   | 800    | Surrealism         | Symbolism     | 0.902757  | Symbolism (90.3%) \| Surrealism (3.5%) \| High R... |

# C: Indice y reto

| Método de Búsqueda              | Indexación (ms) | Consulta Total 4.981 obras (ms) | Tiempo Medio / Consulta (µs) | Speedup vs Sklearn | Recall@10 vs Exacto | Painter 1-NN Acc | Painter P@5 | Movement 1-NN Acc | Movement Vote@5 Acc |
| ------------------------------- | --------------- | ------------------------------- | ---------------------------- | ------------------ | ------------------- | ---------------- | ----------- | ----------------- | ------------------- |
| Exhaustiva (Sklearn Brute)      | 5.61            | 2295.19                         | 460.79                       | 1.00x              | 1.0                 | 0.7633           | 0.6621      | 0.8424            | 0.8462              |
| Exhaustiva (NumPy MatMul)       | 0.0             | 1007.55                         | 202.28                       | 2.28x              | 1.0                 | 0.7633           | 0.6621      | 0.8424            | 0.8462              |
| FAISS Exacto (IndexFlatIP)      | 34.72           | 1454.62                         | 292.03                       | 1.58x              | 1.0                 | 0.7633           | 0.6621      | 0.8424            | 0.8462              |
| FAISS IVF (nlist=64, nprobe=12) | 355.3           | 2563.01                         | 514.56                       | 0.90x              | 0.9854              | 0.7627           | 0.6612      | 0.8416            | 0.8448              |
| FAISS HNSW (M=32, efSearch=64)  | 2188.34         | 1762.46                         | 353.84                       | 1.30x              | 0.9993              | 0.7629           | 0.662       | 0.8422            | 0.8466              |

# Reto : Vecinos mas cercanos

![Visualizacion](attachments/7.png)

![Visualizacion](attachments/8.png)

| Artista                   | Movimiento                        | Latencia_us | Vecino_1                  | Sim_Vecino_1 | Aciertos_Mismo_Autor_Top5 |
| :------------------------ | :-------------------------------- | ----------: | :------------------------ | -----------: | ------------------------: |
| Albrecht Dürer            | Northern Renaissance              |      4997.1 | Pablo Picasso             |       0.8459 |                         0 |
| Alfred Sisley             | Impressionism                     |      5870.9 | Paul Gauguin              |       0.8571 |                         0 |
| Amedeo Modigliani         | Expressionism                     |      6330.5 | Henri Matisse             |       0.8325 |                         0 |
| Camille Pissarro          | Impressionism, Post-Impressionism |      6990.3 | Alfred Sisley             |        0.824 |                         0 |
| Caravaggio                | Baroque                           |      6169.7 | Rembrandt                 |       0.7916 |                         0 |
| Claude Monet              | Impressionism                     |      7672.6 | Alfred Sisley             |       0.8339 |                         0 |
| Diego Velazquez           | Baroque                           |      6500.3 | Rembrandt                 |       0.8284 |                         0 |
| Edgar Degas               | Impressionism                     |      6305.3 | Pablo Picasso             |       0.7673 |                         0 |
| Edouard Manet             | Impressionism                     |      9931.6 | Camille Pissarro          |       0.8068 |                         0 |
| Edvard Munch              | Symbolism, Expressionism          |      6246.2 | Henri de Toulouse-Lautrec |       0.7902 |                         0 |
| Frida Kahlo               | Primitivism, Surrealism           |        7084 | Henri Matisse             |       0.7325 |                         0 |
| Georges Seurat            | Post-Impressionism                |        6445 | Edouard Manet             |       0.7239 |                         0 |
| Gustav Klimt              | Symbolism                         |      6048.3 | Paul Klee                 |        0.747 |                         0 |
| Henri Matisse             | Impressionism, Post-Impressionism |     11156.5 | Pablo Picasso             |       0.7872 |                         0 |
| Henri Rousseau            | Primitivism                       |      6560.7 | Paul Klee                 |       0.7157 |                         0 |
| Henri de Toulouse-Lautrec | Post-Impressionism                |      7045.6 | Edouard Manet             |        0.778 |                         0 |
| Hieronymus Bosch          | Northern Renaissance              |      6439.4 | Leonardo da Vinci         |       0.7543 |                         0 |
| Jan van Eyck              | Northern Renaissance              |      6553.4 | Raphael                   |       0.8139 |                         0 |
| Joan Miro                 | Surrealism                        |      6341.2 | Henri Matisse             |       0.8086 |                         0 |
| Leonardo da Vinci         | High Renaissance                  |      6897.1 | Albrecht Dürer            |       0.8454 |                         0 |
| Marc Chagall              | Primitivism                       |     14044.9 | Vincent van Gogh          |       0.7792 |                         0 |
| Michelangelo              | High Renaissance                  |      6515.6 | Raphael                   |       0.7814 |                         0 |
| Mikhail Vrubel            | Symbolism                         |        6542 | Marc Chagall              |       0.7675 |                         0 |
| Pablo Picasso             | Cubism                            |      6305.9 | Paul Klee                 |         0.81 |                         0 |
| Paul Cezanne              | Post-Impressionism                |      6434.6 | Paul Gauguin              |       0.8057 |                         0 |
| Paul Gauguin              | Symbolism, Post-Impressionism     |     14559.5 | Pablo Picasso             |       0.7598 |                         0 |
| Paul Klee                 | Expressionism, Surrealism         |      6283.3 | Vasiliy Kandinskiy        |       0.8328 |                         0 |
| Peter Paul Rubens         | Baroque                           |      5810.6 | Titian                    |       0.8643 |                         0 |
| Pierre-Auguste Renoir     | Impressionism                     |     10760.5 | Henri de Toulouse-Lautrec |       0.7826 |                         0 |
| Pieter Bruegel            | Northern Renaissance              |      6603.4 | Albrecht Dürer            |       0.7682 |                         0 |
| Raphael                   | High Renaissance                  |      9334.2 | Leonardo da Vinci         |       0.8447 |                         0 |
| Rembrandt                 | Baroque                           |      9689.7 | Titian                    |       0.8028 |                         0 |
| Rene Magritte             | Impressionism, Surrealism         |      9899.4 | Salvador Dali             |       0.7089 |                         0 |
| Salvador Dali             | Surrealism                        |      5948.1 | Raphael                   |        0.709 |                         0 |
| Titian                    | High Renaissance                  |      9963.9 | Peter Paul Rubens         |       0.8239 |                         0 |
| Vasiliy Kandinskiy        | Expressionism                     |      6619.8 | Marc Chagall              |       0.8257 |                         0 |
| Vincent van Gogh          | Post-Impressionism                |      6167.5 | Marc Chagall              |       0.7537 |                         0 |

# Reto Artista mas original

#### Michelangelo (High Renaissance)

- Vecino más cercano: Raphael
  - | Similitud=0.8783 | Distancia=0.1217
- Similitud media con los otros 36 pintores: 0.7620

# Reto Artistas mas parecidos

#### Alfred Sisley ↔ Claude Monet

- Movimientos: [Impressionism] ↔ [Impressionism]
  - Similitud coseno=0.9694 | Distancia=0.0306

#### Artista mas original y artistas mas parecidos

![Visualizacion](attachments/5.png)

#### Mapa t-SNE Coloreado por movimiento

![Visualizacion](attachments/6.png)

# Pregunta Wooclap

### ¿Que artista es el más "original" (alejado del resto) de nuestro dataset?

Opciones:

Pablo Picasso

Vincent van Gogh

Salvador Dali

Michelangelo

#### Setup (las imagenes estan disponibles en attachments):

![Visualizacion](attachments/pregunta.png)
