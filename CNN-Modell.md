## Struktur:
- hintereinander 6 Convolutional Layer, alle mit:
    - 64 Filtern, kernel size 3
    - Batch Norm
    - relu
    - max pool mit Faktor 2

- Flatten
- mit Hilfe von einem Dense Layer mapping auf Anzahl Coin Klassen
- danach Batch Norm 
- danach sigmoid
- Loss: Cross Entropy