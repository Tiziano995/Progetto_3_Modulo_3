Progetto 3 - Classificazione su Wine con PCA, KNN e SVM
Questo progetto è stato sviluppato per il Progetto 3 del Modulo 3 "M3 Machine Learning (Master in Python, AI & Machine Learning)" del corso Epicode. L'obiettivo principale è implementare e confrontare due diversi algoritmi di classificazione, K-Nearest Neighbors (KNN) e Support Vector Machine (SVM), dopo aver ridotto la dimensionalità del dataset Wine utilizzando la PCA.

==================================================================================================================================
Scenario del progetto
==================================================================================================================================
Il dataset utilizzato è Wine, un dataset classico di machine learning con 178 campioni, 13 feature numeriche e 3 classi target che rappresentano tre diversi coltivatori di vino.
Le feature originali vengono ridotte a 2 componenti principali tramite PCA per consentire la visualizzazione dei decision boundary in 2D e il confronto diretto tra i due classificatori.

==================================================================================================================================
Struttura del progetto
==================================================================================================================================
PROGETTO_3_MODULO_3
    ├── Progetto_3_Modulo_3.ipynb   # Notebook principale del progetto
    └── README.md                   # Documentazione del progetto

==================================================================================================================================
Schema dei dati
==================================================================================================================================
Feature del dataset Wine (X) - 13 attributi numerici:

alcohol
malic_acid
ash
alcalinity_of_ash
magnesium
total_phenols
flavanoids
nonflavanoid_phenols
proanthocyanins
color_intensity
hue
od280/od315_of_diluted_wines
proline

Target (y) - 3 classi:

0 (class_0)
1 (class_1)
2 (class_2)

==================================================================================================================================
Descrizione dettagliata delle sezioni
==================================================================================================================================

==================================================================================================================================
## Sezione 1: Data Exploration & Preprocessing
Obiettivo: analizzare il dataset e preparare le feature per il training.
==================================================================================================================================

Passaggi eseguiti:

- Caricamento del dataset Wine con sklearn
- Creazione di un DataFrame Pandas per X con i nomi delle colonne originali
- Analisi descrittiva iniziale con df.describe() e df.dtypes
- Standardizzazione delle feature X con StandardScaler
- Verifica esplicita: media circa 0 e deviazione standard circa 1 per X

Risultato: dati standardizzati e pronti per la riduzione dimensionale.

==================================================================================================================================
## Sezione 2: Riduzione della dimensionalità con PCA
Obiettivo: comprimere le 13 feature originali in 2 componenti principali per la visualizzazione e il training.
==================================================================================================================================

- Applicazione PCA(n_components=2) ai dati standardizzati
- Varianza spiegata per componente:
  - PC1: 0.3620 (36.20%)
  - PC2: 0.1921 (19.21%)
  - Varianza totale spiegata: 0.5541 (55.41%)
- Scatter plot del dataset nello spazio PCA con punti colorati per classe

Risultato: dataset ridotto a 2 dimensioni (PC1, PC2) pronto per classificazione e visualizzazione.

==================================================================================================================================
## Sezione 3: Addestramento e Valutazione
Obiettivo: addestrare e confrontare KNN e SVM sul dataset ridotto, calcolando l'accuracy sull'intero set.
==================================================================================================================================

Modelli utilizzati:

- KNeighborsClassifier (n_neighbors=5)
- SVC (kernel='linear')

Entrambi i modelli vengono addestrati sull'intero dataset ridotto (X_pca) e valutati sullo stesso set.

Risultati principali (training e valutazione sull'intero dataset):

- KNN (n_neighbors=5)  -> Accuratezza: 0.9663
- SVM (kernel=linear)  -> Accuratezza: 0.9719

Risultato: SVM ottiene un'accuratezza leggermente superiore rispetto a KNN nello spazio PCA a 2 componenti.

==================================================================================================================================
## Sezione 4: Analisi e Visualizzazione
Obiettivo: visualizzare i decision boundary dei due modelli nello spazio PCA a 2 componenti.
==================================================================================================================================

Passaggi eseguiti:

- Definizione di una funzione plot_boundary riutilizzabile per entrambi i modelli
- Creazione di una mesh grid con passo 0.03 che copre l'intero spazio PC1/PC2
- Calcolo delle predizioni su ogni punto della griglia (contourf) per visualizzare le regioni di decisione
- Overlay degli scatter point colorati per classe
- Grafico finale con due subplot affiancati (1x2), uno per KNN e uno per SVM

Accuratezza riportata in legenda nel titolo di ciascun subplot:

- KNN: accuratezza = 0.966
- SVM: accuratezza = 0.972

Risultato: SVM mostra un confine lineare netto, mentre KNN produce un confine più frastagliato tipico dei classificatori basati sulla distanza.

==================================================================================================================================
Guida all'esecuzione
==================================================================================================================================
1. Requisiti di Sistema
- Python 3.10+
- Jupyter Notebook o VS Code con estensione Jupyter

2. Installazione dipendenze
Utilizzare la seguente stringa in PowerShell o nel virtual environment:
pip install numpy pandas matplotlib scikit-learn jupyter

3. Avvio notebook
jupyter notebook

Aprire:
Progetto_3_Modulo_3.ipynb


Eseguire le celle in ordine sequenziale dall'alto verso il basso.

==================================================================================================================================
Risultati ottenuti
==================================================================================================================================
| Sezione                                |              Output                                  |              Dettaglio                              |
|----------------------------------------|------------------------------------------------------|-----------------------------------------------------|
| 1                                      |        Data exploration                              |              Statistiche descrittive + standardizzazione |
| 2                                      |        Riduzione dimensionale PCA                    |              2 componenti, varianza totale spiegata 55.41% |
| 3                                      |        Classificazione comparativa                   |              Accuracy KNN=0.9663, SVM=0.9719         |
| 4                                      |        Visualizzazione decision boundary             |              Subplot KNN vs SVM su spazio PC1/PC2    |

==================================================================================================================================

Note tecniche
- La standardizzazione è fondamentale prima della PCA: feature su scale diverse altererebbero le componenti principali
- La valutazione è svolta sul training set completo, quindi i punteggi non rappresentano generalizzazione out-of-sample
- Con 2 componenti principali si cattura circa il 55% della varianza totale originale
- Il decision boundary di SVM con kernel lineare produce separatori iperplanari, mentre KNN genera confini non lineari basati sulla vicinanza locale

Tecnologie utilizzate
| Tecnologia               |           Utilizzo                          |
|--------------------------|---------------------------------------------|
| NumPy                    | Calcolo numerico e generazione mesh grid    |
| Pandas                   | Esplorazione e gestione dati                |
| Matplotlib               | Visualizzazione grafici e decision boundary |
| Scikit-learn             | Dataset, scaling, PCA, KNN, SVM, metriche   |
| Jupyter Notebook         | Sviluppo e presentazione del progetto       |

==================================================================================================================================

Progetto svolto da: Tiziano Russo
Corso: M3 Machine Learning (Master in Python, AI & Machine Learning)
